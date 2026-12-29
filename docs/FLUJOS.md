# Flujos

[Volver al README](../README.md)

## Los tres caminos

### Por correo

```mermaid
sequenceDiagram
    participant Usuario
    participant correo.html
    participant Backend
    participant Store as Almacén de códigos
    participant Correo as Proveedor de correo

    Usuario->>correo.html: Elige "Probar con mi correo" e ingresa su email
    correo.html->>Backend: POST /api/email/otps<br/>{email, digits, durationSeconds, message}
    Backend->>Backend: Comprobar el límite de envíos (destino e IP)
    alt Límite superado
        Backend-->>correo.html: 429 RATE_LIMIT_EXCEEDED
    else Permitido
        Backend->>Store: Invalidar códigos anteriores del correo
        Backend->>Backend: Generar código + hashear con HMAC-SHA256
        Backend->>Store: Guardar {hash, intentos, expira}
        Backend->>Correo: Enviar el mensaje con el código
        Correo-->>Usuario: Correo con el código
        Backend-->>correo.html: 201 Código enviado
    end

    Usuario->>correo.html: Ingresa el código recibido
    correo.html->>Backend: POST /api/email/otps/verify<br/>{email, code}
    Backend->>Store: Reclamar el código (operación atómica)
    alt Correcto
        Backend-->>correo.html: 200 verificado
    else Incorrecto, expirado o bloqueado
        Backend-->>correo.html: 401, 410 o 423 con su código de error
    end
```

**Cuándo usarlo:** probar el flujo completo sin ninguna cuenta. El backend hace exactamente lo mismo que con SMS; solo cambia el canal de entrega.

### Por SMS, con tu cuenta de Twilio

```mermaid
sequenceDiagram
    participant Usuario
    participant Backend
    participant Twilio
    participant sms.html
    participant Store as Almacén de códigos

    Usuario->>sms.html: Abre sms.html
    Usuario->>sms.html: Ingresa credenciales Twilio
    sms.html->>Backend: POST /api/twilio/connect<br/>{accountSid, authToken, verifyServiceSid, phoneNumber}
    Backend->>Twilio: Validar credenciales (consulta el Verify Service)
    Twilio-->>Backend: OK / Error
    alt Credenciales válidas
        Backend->>Backend: Guardar en HttpSession (15 min)
        Backend-->>sms.html: 200 connected
        sms.html->>sms.html: Muestra el paso de envío
    else Inválidas
        Backend-->>sms.html: 401 TWILIO_CREDENTIALS_INVALID
    end

    Usuario->>sms.html: Ingresa celular, dígitos y expiración
    sms.html->>Backend: POST /api/twilio/otps<br/>{cellphone, digits, durationSeconds}
    Backend->>Backend: Generar código + hashear
    Backend->>Store: Guardar hash, expiración e intentos
    Backend->>Twilio: Enviar SMS con las credenciales de la sesión
    Twilio-->>Usuario: SMS con el código
    Backend-->>sms.html: 201

    Usuario->>sms.html: Ingresa el código recibido
    sms.html->>Backend: POST /api/twilio/otps/verify<br/>{cellphone, code}
    Backend->>Store: Reclamar el código (operación atómica)
    alt Correcto
        Backend-->>sms.html: 200 verificado
        sms.html->>sms.html: Resultado
    else Incorrecto, expirado o bloqueado
        Backend-->>sms.html: 401, 410 o 423 con su código de error
    end

    Usuario->>sms.html: Botón Cambiar configuración
    sms.html->>Backend: POST /api/twilio/disconnect
    Backend->>Backend: Borrar las credenciales de la sesión
    sms.html->>sms.html: Vuelve a pedir las credenciales
```

**Cuándo usarlo:** probar el flujo completo con SMS reales desde la interfaz web, con la cuenta de Twilio propia. Twilio solo valida las credenciales y entrega el SMS; el código lo genera y lo verifica el backend.

### Directo por la API

```mermaid
sequenceDiagram
    participant Cliente
    participant Backend
    participant SMS as SMS Provider
    participant Store as Almacén de códigos

    Cliente->>Backend: POST /otps<br/>{cellphone, digits, durationSeconds}
    Backend->>Store: Invalidar códigos anteriores del celular
    Backend->>Backend: Generar código con SecureRandom
    Backend->>Backend: Hashear con HMAC-SHA256
    Backend->>Store: Guardar {hash, intentos, expira}
    Backend->>SMS: Mandar SMS con código
    SMS-->>Cliente: SMS recibido
    Backend-->>Cliente: 201 Código enviado

    Cliente->>Backend: POST /otps/verify<br/>{cellphone, code}
    Backend->>Store: Buscar código por celular
    Backend->>Backend: Validar estado, intentos, expiración
    alt Código válido
        Backend->>Store: Marcar como usado
        Backend-->>Cliente: 200 Código verificado
    else Código incorrecto
        Backend->>Store: Incrementar intentos
        Backend-->>Cliente: 401 OTP_INVALID (423 OTP_BLOCKED si fue el último intento)
    else Expirado, usado, invalidado, bloqueado o inexistente
        Backend-->>Cliente: 410, 409, 423 o 404 con su código de error
    end
```

**Cuándo usarlo:** pruebas de la API, demo local y cuando no se tiene una cuenta de Twilio. Con el proveedor `console` el código aparece en el log de la aplicación en lugar de llegar por SMS.

---

## Generar un código, paso a paso

`POST /otps` y `POST /api/twilio/otps` usan el mismo caso de uso (`GenerateOtpUseCase`); solo cambia el `SmsSender` que recibe.

1. Invalida los códigos anteriores del mismo celular que no estén usados ni invalidados.
2. Genera el código (`OtpCode.generate`, `SecureRandom`).
3. Calcula el hash con HMAC-SHA256 y la clave `OTP_HASH_SECRET`.
4. Guarda el `Otp` con su ventana de validez y `purgeAt = expiresAt + retención`.
5. Envía el mensaje con el `SmsSender` correspondiente.
6. Devuelve `demoCode` solo si `OTP_DEMO_MODE` está activo.

---

## Verificar un código

`POST /otps/verify` y `POST /api/twilio/otps/verify`.

```mermaid
flowchart TD
    A["POST /otps/verify"] --> B{"¿Existe un código para el celular?"}
    B -->|No| E1["404 OTP_NOT_FOUND"]
    B -->|Sí| C{"¿Fue invalidado por uno más nuevo?"}
    C -->|Sí| E2["409 OTP_INVALIDATED"]
    C -->|No| D{"¿Ya se usó?"}
    D -->|Sí| E3["409 OTP_ALREADY_USED"]
    D -->|No| F{"¿Expiró?"}
    F -->|Sí| E4["410 OTP_EXPIRED"]
    F -->|No| G{"¿Alcanzó el máximo de intentos?"}
    G -->|Sí| E5["423 OTP_BLOCKED"]
    G -->|No| H{"¿El hash coincide? claimIfMatches, una sola operación atómica"}
    H -->|Sí| OK["200 Verificado, el código queda marcado como usado"]
    H -->|No| I["registerFailedAttempt suma un intento"]
    I --> J{"¿Llegó al máximo?"}
    J -->|Sí| E6["423 OTP_BLOCKED"]
    J -->|No| E7["401 OTP_INVALID con el número de intento"]
```

Las comprobaciones se hacen sobre el código más reciente del celular. El intento fallido que alcanza el máximo (3 por defecto) ya responde `423`.

---

## Ciclo de vida de un código

No hay un campo de estado: el estado se deduce de los datos (ver [BASE_DE_DATOS.md](./BASE_DE_DATOS.md#ciclo-de-vida-de-un-código)).

```mermaid
stateDiagram-v2
    [*] --> Activo: se genera el código
    Activo --> Usado: verificación correcta
    Activo --> Invalidado: se genera un código nuevo para el celular
    Activo --> Bloqueado: los intentos fallidos llegan al máximo
    Activo --> Expirado: pasa la hora de expiración
    Usado --> Purgado: llega purgeAt
    Invalidado --> Purgado: llega purgeAt
    Bloqueado --> Purgado: llega purgeAt
    Expirado --> Purgado: llega purgeAt
    Purgado --> [*]
```

La purga la hace la propia aplicación al guardar códigos nuevos (modo memoria) o el índice TTL de `purgeAt` (perfil `mongo`). Ver [BASE_DE_DATOS.md](./BASE_DE_DATOS.md#índices).

---

## Qué proveedor envía cada flujo

```mermaid
flowchart LR
    A["POST /otps"] --> B["SmsSender global, elegido con SMS_PROVIDER"]
    B --> C["console: escribe el mensaje en el log"]
    B --> D["twilio: cuenta de Twilio del servidor"]
    B --> E["infobip: cuenta de Infobip del servidor"]
    F["POST /api/twilio/otps"] --> G["SmsSender de la sesión, con las credenciales del usuario"]
    G --> H["Twilio: cuenta de Twilio del usuario"]
```

Más detalle en [PROVEEDORES_SMS.md](./PROVEEDORES_SMS.md).

---

## Verificar un código HOTP o TOTP

Con HOTP y TOTP no hay hash guardado: el servidor recalcula el código con el secreto del destino y lo compara.

```mermaid
flowchart TD
    A["POST .../verify con type HOTP o TOTP"] --> R{"¿Límite de verificaciones por destino o IP?"}
    R -- superado --> X0["429 RATE_LIMIT_EXCEEDED"]
    R -- ok --> B{"¿Hay secreto para destino, tipo y propósito?"}
    B -- no --> X1["404 OTP_NOT_FOUND"]
    B -- sí --> D{"¿Bloqueado?"}
    D -- sí --> X3["423 OTP_BLOCKED"]
    D -- no --> E["Descifrar el secreto (AES-256-GCM)"]
    E --> F{"Tipo"}
    F -- TOTP --> G["Recalcular para las ventanas T-1, T y T+1"]
    F -- HOTP --> H["Recalcular los últimos 10 contadores enviados y sin usar"]
    G --> I{"¿Coincide?"}
    H --> I
    I -- "sí, con una ventana o contador ya usado" --> X4["409 OTP_ALREADY_USED"]
    I -- "TOTP de una ventana ya cerrada" --> X6["410 OTP_EXPIRED"]
    I -- "HOTP emitido pero detrás de 10 más nuevos" --> X7["409 OTP_INVALIDATED"]
    I -- no --> J["Sumar un fallo"]
    J --> K{"¿3 fallos seguidos?"}
    K -- sí --> X3
    K -- no --> X5["401 OTP_INVALID (intento n de 3)"]
    I -- sí --> L["Claim atómico: guardar la ventana o el contador siguiente"]
    L -- "otra petición llegó antes" --> X4
    L -- ok --> OK["200 Código verificado"]
```

El bloqueo dura `OTP_LOCK_SECONDS` (600 s por defecto) y solo afecta a ese destino, tipo y propósito. Pedir un código nuevo **no** lo levanta: mientras dura, enviar también responde `423 OTP_BLOCKED`.
