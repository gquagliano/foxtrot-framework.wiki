### `\solicitud\tipos\componente`
Tipo de solicitud concreta que representa el acceso a un método de un componente.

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

#### `obtenerComponente`
Devuelve el nombre del componente solicitado.

#### `obtenerMetodo`
Devuelve el nombre del método solicitado.

#### `establecerComponente`
Establece el nombre del componente. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del componente. |  | `` |

#### `establecerMetodo`
Establece el nombre del método. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  | `` |

