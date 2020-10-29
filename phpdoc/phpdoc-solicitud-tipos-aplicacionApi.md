### `\solicitud\tipos\aplicacionApi`
Tipo de solicitud concreta que representa el acceso a un método del controlador público de la aplicación mediante la ruta `/metodo`.

Extiende: [`\solicitud\tipos\aplicacion`](phpdoc-solicitud-tipos-aplicacion)

### Métodos

#### `es` (estático)
Determina si los parámetros dados a una solicitud de este tipo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |

**Devuelve:** `bool`

#### `obtenerMetodo`
Devuelve el nombre del método solicitado.

**Devuelve:** `string`

