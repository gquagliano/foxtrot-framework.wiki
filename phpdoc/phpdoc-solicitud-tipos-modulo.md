### `\solicitud\tipos\modulo`
Tipo de solicitud concreta que representa el acceso a un método de la clase pública de un módulo.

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

#### `obtenerModulo`
Devuelve el nombre del módulo solicitado.

#### `obtenerMetodo`
Devuelve el nombre del método solicitado.

#### `establecerModulo`
Establece el nombre del módulo. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del módulo. |  | `` |

#### `establecerMetodo`
Establece el nombre del método. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  | `` |

