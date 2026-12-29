# OTP, HOTP y TOTP

[Volver al README](../README.md)

Los tres dan un código corto que sirve una vez. Cambia **de dónde sale** y **cuándo deja de servir**.

## En simple

- **OTP aleatorio:** el servidor inventa un número. Vence en segundos y pedir otro anula el anterior.
- **HOTP:** sale de un secreto y un **contador**. No vence por tiempo.
- **TOTP:** sale de un secreto y la **hora**. Cambia solo cada cierto tiempo; es lo que hace Google Authenticator.

## En detalle

| | OTP aleatorio | HOTP | TOTP |
|---|---|---|---|
| Cómo se obtiene el código | Número aleatorio (`SecureRandom`) | `Truncar(HMAC-SHA1(secreto, contador)) mod 10^dígitos` · [RFC 4226](https://www.rfc-editor.org/rfc/rfc4226) | `HOTP(secreto, T)` con `T = ⌊hora Unix ÷ ventana⌋` · [RFC 6238](https://www.rfc-editor.org/rfc/rfc6238) |
| Qué guarda el servidor | El hash del código enviado | El secreto cifrado y el contador | El secreto cifrado y la última ventana usada |
| Cómo verifica | Compara con el hash guardado | Recalcula los últimos 10 contadores emitidos sin usar (`hmac.hotp-look-ahead`); nunca uno no emitido | Recalcula la ventana actual ± la tolerancia (`hmac.totp-tolerance-steps`, 1) |
| Qué lo invalida | El uso, el tiempo y pedir otro | El uso (suyo o de uno posterior) o quedar detrás de 10 más nuevos | El fin de su ventana y la tolerancia (30–60 s), y el uso |
| Pedir otro código | Invalida el anterior | Avanza el contador; los 10 más recientes siguen valiendo hasta que se usa uno posterior | En la misma ventana llega el mismo código |
| Canales | SMS y correo | SMS y correo | SMS y correo |

En las aplicaciones autenticadoras, el código lo calcula tu teléfono. Aquí lo calcula el servidor y te lo envía por SMS o correo.

## El propósito

Cada código sirve para una sola cosa: iniciar sesión, registrarse, recuperar el acceso o confirmar un pago. **Uno pedido para iniciar sesión no confirma un pago.**
