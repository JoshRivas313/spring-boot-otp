# Un Solo Uso

### ¿Qué pasa si alguien intenta usar dos veces el mismo código?

[![CI](https://github.com/JoshRivas313/spring-boot-otp/actions/workflows/ci.yml/badge.svg)](https://github.com/JoshRivas313/spring-boot-otp/actions/workflows/ci.yml) ![Java 21](https://img.shields.io/badge/Java-21-orange) ![Spring Boot 4.1](https://img.shields.io/badge/Spring%20Boot-4.1-green) ![MongoDB opcional](https://img.shields.io/badge/MongoDB-opcional-47A248) ![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-lightgrey)

Son los códigos que te llegan por SMS o correo para entrar a una cuenta o confirmar un pago. Este servicio los crea, los envía y comprueba que **cada uno sirva una sola vez**.

**[Pruébalo en línea](https://otp-service-78yu.onrender.com)** con tu correo y sin crear una cuenta. Si nadie lo usó hace rato, la primera carga tarda cerca de un minuto.

[Un ejemplo](#un-ejemplo) · [Los tres tipos](#los-tres-tipos-de-código) · [Pruébalo en tu equipo](#pruébalo-en-tu-equipo) · [Para desarrolladores](#para-desarrolladores)

![Pantalla de inicio: un tablero muestra cómo cambia cada tipo de código](docs/capturas/inicio.png)

## Un ejemplo

Pides un código para **iniciar sesión** y te llega `494519`. Esto pasa después:

| Intentas | El servicio responde |
|---|---|
| Escribir `000000` | El código es incorrecto (intento 1 de 3) |
| Usarlo para confirmar un pago | No existe un código para este destino |
| Escribir `494519` | ✅ Código verificado |
| Escribirlo otra vez | El código ya fue utilizado |

Aunque dos personas envíen el código correcto en el mismo instante, **solo una entra**.

## Los tres tipos de código

| Tipo | De dónde sale | Cuándo deja de servir |
|---|---|---|
| **OTP** | Un número al azar | A los segundos, o al pedir otro |
| **HOTP** | Un secreto y un contador | Cuando se usa; no vence por tiempo |
| **TOTP** | Un secreto y la hora | Cambia solo, como en Google Authenticator |

![Pantalla para pedir un código por correo](docs/capturas/correo.png)

[La explicación completa](docs/PROTOCOLOS.md).

## Pruébalo en tu equipo

Solo necesitas Java 21.

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

Abre **http://localhost:8080** y pide un código por correo. No se envía de verdad: aparece en la terminal. En Windows usa `.\mvnw.cmd` y pon la opción `-D…` entre comillas.

¿Algo falla? Mira la [instalación](docs/INSTALACION.md).

> **In English:** a one-time-code service (random OTP, HOTP and TOTP) built with Java 21 and Spring Boot. It sends codes by SMS or email and verifies them atomically, so each one works exactly once, even with concurrent requests. Codes are bound to a purpose, never stored in plain text, and protected by attempt and rate limits.

---

# Para desarrolladores

[Cómo funciona](#cómo-funciona) · [Tecnologías](#tecnologías) · [Decisiones](#decisiones) · [API](#api) · [Documentación](#documentación) · [Límites](#límites)

## Cómo funciona

```mermaid
flowchart LR
    P[Persona] -->|pide un código| A[API]
    A --> L{¿Pidió demasiados?}
    L -->|sí| N[429, espera]
    L -->|no| G[Crear el código]
    G --> S[(Guardar solo su hash)]
    G --> E[Enviar por SMS o correo]
    P -->|escribe el código| V[Verificar]
    S --> V
    V -->|correcto y sin usar| OK[Entra, y queda usado]
    V -->|3 fallos| B[Bloqueado]
```

En HOTP y TOTP no se guarda ni el hash: se guarda el secreto cifrado y el código se vuelve a calcular.

## Tecnologías

| Pieza | Tecnología | Para qué |
|---|---|---|
| Servidor | Java 21, Spring Boot 4.1 | API y página web |
| Datos | Memoria o MongoDB | Guardar los códigos; se elige al arrancar |
| SMS | Twilio o Infobip | Enviar mensajes; en pruebas, la terminal |
| Correo | Brevo | Enviar correos; en pruebas, la terminal |
| Seguridad | HMAC-SHA256, AES-256-GCM | Proteger códigos y secretos |
| Pantalla | HTML, CSS y JavaScript | Probarlo, sin frameworks |
| Pruebas | JUnit, Testcontainers | 241 pruebas, con MongoDB real |

## Decisiones

- **Comprobar y marcar como usado es una sola operación.** Si fueran dos, dos personas podrían entrar con el mismo código.
- **El código nunca se guarda.** Solo su hash, o el secreto cifrado en HOTP y TOTP.
- **El proveedor solo entrega el mensaje.** Quien crea y comprueba el código es este servicio.
- **Cada código tiene un propósito.** Uno para entrar no sirve para pagar.
- **Sin claves propias no arranca.** Las de ejemplo solo funcionan en modo de desarrollo.
- **La IP del visitante no se puede inventar.** Solo se acepta la que indica un proxy de confianza.
- **Arquitectura hexagonal.** Las reglas no conocen a Spring, MongoDB ni Twilio, y agregar un proveedor es agregar una clase.

## API

| Método y ruta | Qué hace |
|---|---|
| `POST /otps` | Envía un código por SMS |
| `POST /otps/verify` | Lo verifica |
| `POST /api/email/otps` | Envía un código por correo |
| `POST /api/email/otps/verify` | Lo verifica |
| `POST /api/twilio/connect` | Conecta tu cuenta de Twilio por 15 minutos |
| `GET /health` | Dice si está funcionando |

Con la aplicación abierta, Swagger está en `http://localhost:8080/swagger-ui.html`.

## Documentación

| Si quieres saber… | Abre |
|---|---|
| Cómo instalarlo y configurarlo | [Instalación](docs/INSTALACION.md) |
| Qué diferencia a OTP, HOTP y TOTP | [Protocolos](docs/PROTOCOLOS.md) |
| La URL, la entrada y la salida de cada ruta | [API](docs/API.md) |
| Qué pasa en cada paso | [Flujos](docs/FLUJOS.md) |
| Cómo está organizado el código | [Arquitectura](docs/ARQUITECTURA.md) |
| Qué se guarda y por cuánto tiempo | [Base de datos](docs/BASE_DE_DATOS.md) |
| Cómo enviar SMS o correos reales | [SMS](docs/PROVEEDORES_SMS.md) y [correo](docs/CORREO.md) |
| Cómo publicarlo | [Render](docs/DESPLIEGUE.md) |

## Límites

- Solo acepta celulares de Perú. Los correos pueden ser de cualquier país.
- La API no pide contraseña; se protege con límites de envíos y de intentos.
- En la demo, los códigos pendientes se pierden si el servidor se reinicia.
- Para enviar SMS desde la página necesitas tu propia cuenta de Twilio.

[Todos los límites](docs/LIMITES.md).

---

Hecho por **[José Hurtado](https://www.linkedin.com/in/jose-hurtado-rivas-8150b0231/)** · Licencia [MIT](LICENSE)
