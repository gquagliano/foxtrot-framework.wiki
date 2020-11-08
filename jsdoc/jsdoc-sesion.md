# `sesion`
Gestor de acceso a los datos públicos de la sesión en el servidor.

## Métodos

### `obtenerUsuario(funcion,opciones)`
Obtiene los datos públicos de usuario desde la sesión del servidor.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `funcion` | `function` | Retorno. Recibirá como parámetro el valor público establecido en el servidor. |  |  |
| `opciones` | `Object` | Parámetros de la solicitud. Ver documentación de servidor.invocarMetodo(). |  |  |


**Devuelve:** [`sesion`](jsdoc-sesion)

### `mantenerSesion([activar])`
Mantiene la sesión abierta realizando solicitudes periódicamente para prevenir el vencimiento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `activar` | `boolean` | Si se especifica false, detendrá este comportamiento. | Si | `true` |


**Devuelve:** [`sesion`](jsdoc-sesion)

