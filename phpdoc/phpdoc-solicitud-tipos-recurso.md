## `\solicitud\tipos\recurso`
Tipo de solicitud concreta que representa el acceso a recursos (CSS, JS, imágenes, etc.) de la aplicación.
Extiende: [`\solicitud`](phpdoc-solicitud.md)

### Métodos

### `ejecutar`
Ejecuta la solicitud.

### `es` (estático)
Determina si los parámetros dados a una solicitud de este tipo.

| Parámetro | Tipo | Descripción | Opcional | Valor predeterminado |
|--|--|--|--|--|
| $url | string | URL |  |  |
| $parametros | object | Parámetros de la solicitud. |  |  |

### `obtenerRuta`
Devuelve la ruta local al recurso solicitado.

### `establecerRuta`
Establece el recurso a devolver. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Valor predeterminado |
|--|--|--|--|--|
| $ruta | string | Ruta local al archivo. |  |  |

