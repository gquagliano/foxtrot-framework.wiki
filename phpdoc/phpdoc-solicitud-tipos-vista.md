### `\solicitud\tipos\vista`
Tipo de solicitud concreta que representa el acceso a una vista.

Extiende: [`\solicitud`](phpdoc-solicitud)

### Métodos

#### `ejecutar`
Ejecuta la solicitud.

#### `es` (estático)
Determina si los parámetros dados a una solicitud de este tipo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  | `` |
| `$parametros` | `object` | Parámetros de la solicitud. |  | `` |

#### `obtenerVista`
Devuelve el nombre de la vista solicitada

#### `establecerVista`
Establece el nombre de la vista.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre de la vista. |  | `` |

