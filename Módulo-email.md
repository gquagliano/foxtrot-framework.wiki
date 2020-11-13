🡐 [Volver a la descripción general de los módulos](Módulos)

**Documentación:**  
- [Módulo email](phpdoc-modulos-email)

***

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

[Ver documentación](phpdoc-modulos-email)