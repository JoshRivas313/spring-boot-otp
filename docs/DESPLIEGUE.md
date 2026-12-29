# Publicarlo en Render

[Volver al README](../README.md)

La aplicación se despliega como un **Web Service con Docker** usando el `Dockerfile` del repositorio. Con el almacenamiento en memoria por defecto no hace falta ninguna base de datos.

1. En Render, crea un **New Web Service** y conecta el repositorio.
2. Elige **Language: Docker**. Render detecta el `Dockerfile` y toma el puerto de la variable `PORT`.
3. Define estas variables de entorno:

| Variable | Valor |
|---|---|
| `OTP_HASH_SECRET` | Una clave larga y aleatoria, por ejemplo la salida de `openssl rand -hex 32` |
| `OTP_SECRET_ENCRYPTION_KEY` | La salida de `openssl rand -base64 32`. No la cambies después: los secretos guardados de HOTP y TOTP dejarían de servir |
| `SESSION_COOKIE_SECURE` | `true` |
| `OTP_LOCAL_API_ENABLED` | `false` |
| `OTP_DAILY_SEND_LIMIT` | `250` si usas Brevo gratis (su tope es 300 al día). Sin esto, un pico de visitas agota los correos del día |

Para que el canal de correo envíe correos reales, agrega también estas variables (ver [CORREO.md](./CORREO.md)); sin ellas el correo se escribe solo en el log:

| Variable | Valor |
|---|---|
| `EMAIL_PROVIDER` | `brevo` |
| `BREVO_API_KEY` | La clave de API de tu cuenta de Brevo. Guárdala solo en Render, nunca en el repositorio |
| `EMAIL_SENDER_ADDRESS` | El correo remitente que validaste en Brevo |

4. En **Health Check Path** pon `/health`.
5. Despliega. La interfaz web queda disponible en la URL que asigna Render.

La imagen Docker deshabilita Swagger UI por defecto (`SWAGGER_ENABLED=false`); para activarlo en un despliegue, define `SWAGGER_ENABLED=true`.

Con esta configuración el servicio público expone dos canales: el correo (sin cuentas) y el SMS por sesión, donde cada visitante conecta su propia cuenta de Twilio y los envíos salen de ella. **No definas `SMS_PROVIDER=twilio` con tus propias credenciales en el servidor público**, porque cualquiera podría generar SMS a cargo de tu cuenta.

En el plan gratuito de Render el servicio se suspende tras un rato sin tráfico y, al despertar, empieza con la memoria vacía: los códigos pendientes, los secretos de HOTP y TOTP y las sesiones de Twilio se pierden. Para conservarlos, usa el perfil `mongo`.
