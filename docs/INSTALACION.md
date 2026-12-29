# Instalación

[Volver al README](../README.md)

## Qué necesitas

- Java 21.
- Docker, solo si quieres guardar los códigos en MongoDB.
- Una cuenta de Twilio, Infobip o Brevo, solo si quieres enviar mensajes reales.

Maven no hace falta: el proyecto trae el suyo. En Windows usa `.\mvnw.cmd`; en Linux y macOS, `./mvnw`.

## Opción A. En tu equipo

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

En PowerShell pon la opción entre comillas: `.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=dev"`.

El perfil `dev` trae claves de ejemplo públicas y escribe los códigos en el registro. **Es solo para probar.** Sin él, la aplicación pide claves propias y no arranca hasta tenerlas.

Los códigos se guardan en memoria y se pierden al reiniciar. Para guardarlos en MongoDB:

```bash
docker run -d -p 127.0.0.1:27017:27017 --name otp-mongo mongo:7
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev,mongo
```

## Opción B. Con Docker Compose

Crea una vez un archivo `.env` con claves propias. Git lo ignora:

```bash
printf "MONGO_PASSWORD=%s\nOTP_HASH_SECRET=%s\nOTP_SECRET_ENCRYPTION_KEY=%s\n" \
  "$(openssl rand -hex 16)" "$(openssl rand -hex 32)" "$(openssl rand -base64 32)" > .env
docker compose up --build
```

Los códigos aparecen con `docker compose logs -f app`. Para borrar los datos de prueba: `docker compose down -v`.

## Con claves propias

```bash
export OTP_HASH_SECRET="$(openssl rand -hex 32)"
export OTP_SECRET_ENCRYPTION_KEY="$(openssl rand -base64 32)"
./mvnw spring-boot:run
```

## Variables de entorno

Fuera de Docker Compose, el archivo `.env` **no se carga solo**: define las variables en la terminal o en tu IDE. [`.env.example`](../.env.example) solo las enumera.

| Variable | Por defecto | Descripción |
|---|---|---|
| `SPRING_PROFILES_ACTIVE` | vacío (`prod` en la imagen Docker) | `dev`: claves de ejemplo públicas, códigos en el log y mensaje personalizado; solo para local y no se combina con `prod`. `mongo`: almacenamiento en MongoDB (sin él, en memoria). `prod`: marca un servidor real. Se combinan con coma: `dev,mongo` |
| `MONGODB_URI` | `mongodb://localhost:27017/otp_service` | Conexión a MongoDB. Solo se lee con el perfil `mongo` |
| `OTP_HASH_SECRET` | **obligatoria** | Clave del HMAC-SHA256 (`openssl rand -hex 32`). Sin ella la aplicación no arranca; solo el perfil `dev` trae una de ejemplo |
| `OTP_SECRET_ENCRYPTION_KEY` | **obligatoria** | Clave AES-256 en Base64 (32 bytes) que cifra los secretos de HOTP y TOTP. Génerala con `openssl rand -base64 32`. Si se pierde o se cambia, los secretos guardados dejan de servir y cada destino necesita un código nuevo. Sin ella la aplicación no arranca; solo el perfil `dev` trae una de ejemplo |
| `OTP_DEMO_MODE` | `false` | Si es `true`, `POST /otps` devuelve el código en `demoCode`. No se puede combinar con `twilio` ni `infobip` |
| `SMS_PROVIDER` | `console` | `console`, `twilio` o `infobip` |
| `TWILIO_ACCOUNT_SID` | vacío | Obligatoria si `SMS_PROVIDER=twilio` |
| `TWILIO_AUTH_TOKEN` | vacío | Obligatoria si `SMS_PROVIDER=twilio` |
| `TWILIO_PHONE_NUMBER` | vacío | Número de Twilio remitente. Obligatoria si `SMS_PROVIDER=twilio` |
| `INFOBIP_BASE_URL` | vacío | Obligatoria si `SMS_PROVIDER=infobip` |
| `INFOBIP_API_KEY` | vacío | Obligatoria si `SMS_PROVIDER=infobip` |
| `INFOBIP_SENDER` | vacío | Obligatoria si `SMS_PROVIDER=infobip` |
| `EMAIL_PROVIDER` | `console` | `console` o `brevo` |
| `BREVO_API_KEY` | vacío | Clave de la API de Brevo. Obligatoria si `EMAIL_PROVIDER=brevo` |
| `EMAIL_SENDER_ADDRESS` | vacío | Correo remitente, validado en Brevo. Obligatoria si `EMAIL_PROVIDER=brevo` |
| `EMAIL_SENDER_NAME` | `Un Solo Uso` | Nombre que ve el destinatario como remitente |
| `OTP_RATE_LIMIT_PER_DESTINATION` | `5` | Envíos permitidos por celular o correo en la ventana. `0` desactiva el límite |
| `OTP_RATE_LIMIT_PER_IP` | `20` | Envíos permitidos por IP en la ventana. `0` desactiva el límite |
| `OTP_RATE_LIMIT_WINDOW_SECONDS` | `600` | Duración de la ventana de ambos límites (envíos y verificaciones) |
| `OTP_VERIFY_RATE_LIMIT_PER_DESTINATION` | `10` | Verificaciones permitidas por celular o correo en la ventana, correctas o no. `0` desactiva el límite |
| `OTP_VERIFY_RATE_LIMIT_PER_IP` | `30` | Verificaciones permitidas por IP en la ventana. `0` desactiva el límite |
| `OTP_LOCK_SECONDS` | `600` | Cuánto dura el bloqueo de HOTP y TOTP tras 3 fallos. Es independiente de la retención de datos |
| `OTP_LOG_CODES` | `false` (`true` con `dev`) | Si los proveedores de consola escriben el código en el log. Apagado, solo se escribe `Código enviado a j***@gmail.com` |
| `OTP_CUSTOM_MESSAGE_ENABLED` | `false` (`true` con `dev`) | Si quien pide el código puede escribir el texto del mensaje. Apagado, el servidor lo escribe según el propósito. En modo demo siempre se permite porque nada se envía |
| `OTP_CONNECT_RATE_LIMIT_PER_IP` | `10` | Conexiones de Twilio permitidas por IP en la ventana. `0` desactiva el límite |
| `OTP_CREDENTIAL_RETENTION_SECONDS` | `2592000` (30 días) | Cuánto se conserva la credencial HOTP/TOTP de un destino sin actividad antes de que Mongo la borre |
| `OTP_DAILY_SEND_LIMIT` | `0` (sin tope) | Tope global de envíos en 24 horas, para no agotar la cuota del proveedor. Al llegar responde `503 DAILY_QUOTA_EXCEEDED` con un mensaje amable. Con el plan gratuito de Brevo (300 al día) usa `250` |
| `SERVER_TOMCAT_REMOTEIP_INTERNAL_PROXIES` | redes privadas y localhost | Expresión regular con las IP de los proxies de confianza. Solo de ellos se lee `X-Forwarded-For`. Ver [IP del cliente](#ip-del-cliente) |
| `PORT` | `8080` | Puerto HTTP. Las plataformas como Render lo definen solas |
| `SESSION_COOKIE_SECURE` | `false` | Si es `true`, la cookie de sesión solo viaja por HTTPS. Actívalo al publicar |
| `OTP_LOCAL_API_ENABLED` | `true` | Si es `false`, se deshabilitan `POST /otps` y `POST /otps/verify`; quedan solo los endpoints de Twilio por sesión |
| `SWAGGER_ENABLED` | `true` | Si es `false`, se deshabilitan Swagger UI y `/v3/api-docs`. La imagen Docker lo trae en `false`; `docker-compose.yml` lo activa |
| `OTP_MEMORY_MAX_ENTRIES` | `10000` | Tope de códigos guardados en memoria; al llegar se descartan los más antiguos |

## Valores del código

Los parámetros del código se definen en `src/main/resources/application.yaml`:

| Propiedad | Valor | Descripción |
|---|---|---|
| `otp.digits` | `6` | Dígitos por defecto |
| `otp.duration-seconds` | `30` | Duración por defecto, en segundos |
| `otp.max-attempts` | `3` | Intentos fallidos antes de bloquear |
| `otp.retention-seconds` | `86400` | Segundos que se conserva un código tras expirar (en memoria lo purga la propia aplicación; en MongoDB, el índice TTL) |

`digits` y `durationSeconds` también se pueden enviar en cada petición.

## IP del cliente

Los dos limitadores (`SendRateLimiter` y `VerifyRateLimiter`) cuentan por `HttpServletRequest.getRemoteAddr()`. Ese valor no sale de leer la cabecera a mano: lo fija Tomcat con `RemoteIpValve` (`server.forward-headers-strategy: native`).

```
CLIENTE ──► PROXY (Render) ──► SPRING BOOT (Tomcat)
            agrega la IP real    RemoteIpValve: si la conexión viene de un proxy de confianza,
            al final de          recorre X-Forwarded-For de derecha a izquierda y se queda con la
            X-Forwarded-For      primera IP que no es un proxy ──► getRemoteAddr() ──► limitadores
```

- Si la conexión **no** viene de un proxy de confianza, `X-Forwarded-For` se ignora y cuenta la IP de la conexión.
- Si viene de un proxy de confianza, lo que el cliente escribió a la izquierda de la cabecera se descarta: cuenta la IP que agregó el proxy.
- Los proxies de confianza se definen con `SERVER_TOMCAT_REMOTEIP_INTERNAL_PROXIES`. Por defecto son las redes privadas (10.x, 192.168.x, 172.16–31.x) y localhost.

La estrategia anterior (`framework`) tomaba el primer valor de la cabecera, que elige el cliente: con una IP falsa por petición el límite por IP no frenaba nada. `ClientIpHttpTest` prueba los dos casos y deja la estrategia anterior como control.

## Pruebas

```bash
./mvnw test
```

Con Docker en marcha, también prueban una MongoDB real. Sin Docker, esas se omiten.
