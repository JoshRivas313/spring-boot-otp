# Límites

[Volver al README](../README.md)

- **Los celulares son solo peruanos.** Se acepta `9XXXXXXXX` o `+519XXXXXXXX`. Los correos pueden ser de cualquier dominio.
- **El SMS de la interfaz web exige conectar una cuenta de Twilio.** El canal de correo no necesita ninguna cuenta.
- **Con el almacenamiento en memoria, un reinicio borra los códigos pendientes y las sesiones de Twilio.** Además, la memoria no se comparte entre instancias: para varias réplicas hay que usar el perfil `mongo`.
- **En memoria hay un tope de códigos** (`OTP_MEMORY_MAX_ENTRIES`). Al llegar, se descartan los más antiguos, incluso si aún estaban vigentes.
- **La API no tiene autenticación.** Sí hay límites de envíos y de verificaciones por destino y por IP, pero no reemplazan a la autenticación: no publiques `SMS_PROVIDER=twilio` ni `infobip` en internet, porque cualquiera podría generar SMS a cargo de esa cuenta. Para una instancia pública usa `OTP_LOCAL_API_ENABLED=false`. En el canal de correo, el límite y el tope diario de Brevo acotan el abuso.
- **Los errores de formato no dicen qué campo falló.** Un celular, un código, un `type` o un `purpose` mal formados responden `400 VALIDATION_ERROR` con un mensaje genérico.
- **El OTP aleatorio da 3 intentos nuevos con cada código nuevo.** A diferencia de HOTP y TOTP, no hay bloqueo por destino: lo acotan el límite de envíos (5 por destino cada 10 min) y el de verificaciones (10 por destino cada 10 min).
- **Los límites viven en la memoria de cada instancia.** Con varias réplicas, cada una cuenta por su lado.
- **Solo se envía a los números verificados de la cuenta de Twilio conectada.** Al conectar, el servicio consulta a Twilio qué números tiene verificados la cuenta (siempre en las cuentas de prueba) y solo permite enviar a esos; otro destino responde `403 DESTINATION_NOT_VERIFIED`. Una cuenta de pago sin números verificados puede enviar a cualquier celular peruano.
