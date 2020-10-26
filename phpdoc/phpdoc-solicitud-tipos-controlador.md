### `\solicitud\tipos\controlador`
Tipo de solicitud concreta que representa el acceso a un método de un controlador.

Extiende: [`\solicitud`](phpdoc-solicitud)

### Métodos

#### `ejecutar`
Ejecuta la solicitud.

**Devuelve:** `\solicitud\tipos\controlador`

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

#### `establecerControlador`
Establece el controlador. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del controlador. |  |  |

**Devuelve:** `\solicitud\tipos\controlador`

#### `establecerMetodo`
Establece el método. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  |  |

**Devuelve:** `\solicitud\tipos\controlador`

