🡐 [Volver a la descripción general de los módulos](Módulos)

**Documentación:**  
- [Módulo Recaptcha (PHP)](phpdoc-modulos-recaptcha)
- [Módulo Recaptcha (JS)](phpdoc-modulos-recaptcha)
- [Controlador de servidor, métodos públicos](phpdoc-modulos-publico-recaptcha)

***

Permite implementar [Recaptcha V3 invisible](https://developers.google.com/recaptcha/docs/v3) en cualquier vista, en forma automatizada.

**Nombre:** `recaptcha`

### Configuración
Se deben agregar los parámetros `recaptchaPrivado` y `recaptchaPublico` en la configuración de la aplicación o global.

### Métodos cliente

`cargar([clave])` Carga Recaptcha en la vista actual. Si se omite `clave`, la misma será solicitada al servidor.

`recaptchaInvisible(retorno[,accion])` Genera un nuevo token y lo devuelve como único parámetro a la función `retorno`.

[Ver documentación](jsdoc-modulorecaptcha)

### Métodos servidor (Públicos)

`obtenerConfiguracion()` Devuelve la configuración pública.

[Ver documentación](phpdoc-modulos-publico-recaptcha)

### Métodos servidor (Privados)

`verificar(token)` Verifica el token provisto.

[Ver documentación](phpdoc-modulos-recaptcha)