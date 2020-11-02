[Documentación general de los módulos](Módulos).

Abstrae el envío de correo electrónico implementando [PHPMailer](https://github.com/PHPMailer/PHPMailer).

**Nombre:** `email`

### Configuración
Se deben agregar los siguientes parámetros de la aplicación o global:
- `servidorSmtp`
- `puertoSmtp`
- `usuarioSmtp`
- `contrasenaSmtp`

### Métodos cliente

Ninguno.

### Métodos servidor (Públicos)

Ninguno.

### Métodos servidor (Privados)

`enviar($destinatarios,$asunto,$cuerpo,$parametros=null)` Envia un mensaje de correo.

`$parametros` es un array u objeto con las siguientes propiedades o elementos (opcionales):

- `remitente` Dirección del remitente.
- `nombreRemitente` Nombre del remitente.
- `responder` Dirección de respuesta.
- `retorno` Dirección de retorno.
- `plantilla` Plantilla (actualmente sin efecto).
- `depuracion` Habilita la salida de depuración por HTTP.
- `embeber` Listado de imagenes a embeber. Array de objetos [ruta,cid].
- `alternativo` Texto alternativo.