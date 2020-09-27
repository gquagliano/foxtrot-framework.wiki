[Documentación general de los módulos](Módulos).

Permite implementar [Recaptcha V3](https://developers.google.com/recaptcha/docs/v3) en cualquier vista, en forma automatizada.

**Nombre:** `recaptcha`

### Configuración
Se deben agregar los parámetros `recaptchaPrivado` y `recaptchaPublico` en la configuración de la aplicación o global.

### Métodos cliente

`cargar([clave])` Carga Recaptcha en la vista actual. Si se omite `clave`, la misma será solicitada al servidor.

`recaptchaInvisible(retorno[,accion])` Genera un nuevo token y lo devuelve como único parámetro a la función `retorno`.

### Métodos servidor (Públicos)

`obtenerConfiguracion()` Devuelve la configuración pública.

### Métodos servidor (Privados)

`verificar(token)` Verifica el token provisto.