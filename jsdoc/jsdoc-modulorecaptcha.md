# `moduloRecaptcha`
Módulo concreto Recaptcha.

Extiende: [`modulo`](jsdoc-modulo)
## Métodos

### `cargar([clave,opciones])`
Carga Recaptcha en la página.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `clave` | `string` | Clave pública de Recaptcha. Si se omite o es nulo, intentará obtener la configuración desde el servidor. | Si |  |
| `opciones` | `Object` | Opciones para la comunicación cliente-servidor (ver documentación de servidor.invocarMetodo). | Si |  |


**Devuelve:** [`Modulo`](jsdoc-modulo)

### `recaptchaInvisible(retorno[,accion])`
Genera un nuevo token. No es necesario verificar que la carga de Recaptcha esté completa antes de invocar esta función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `retorno` | `function` | Función de retorno. Recibirá como único parámetro el token. |  |  |
| `accion` | `string` | Acción. | Si | `submit` |


**Devuelve:** [`Modulo`](jsdoc-modulo)

