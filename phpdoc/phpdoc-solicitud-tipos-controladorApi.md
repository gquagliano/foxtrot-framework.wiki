### `\solicitud\tipos\controladorApi`
Tipo de solicitud concreta que representa el acceso a un método de un controlador mediante la ruta `/controlador/metodo`.

Extiende: [`\solicitud\tipos\controlador`](phpdoc-solicitud-tipos-controlador)

### Métodos

#### `es` (estático)
Determina si los parámetros dados a una solicitud de este tipo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |

**Devuelve:** `bool`

#### `obtenerControlador`
Devuelve el nombre del controlador solicitado.

**Devuelve:** `string`

#### `obtenerMetodo`
Devuelve el nombre del método solicitado.

**Devuelve:** `string`

