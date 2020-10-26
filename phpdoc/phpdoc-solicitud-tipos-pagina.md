### `\solicitud\tipos\pagina`
Tipo de solicitud concreta que representa una página HTML, existente en el sistema de archivos.

Extiende: [`\solicitud`](phpdoc-solicitud)

### Métodos

#### `ejecutar`
Ejecuta la solicitud.

**Devuelve:** `\solicitud\tipos\pagina`

#### `es` (estático)
Determina si los parámetros dados a una solicitud de este tipo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |

**Devuelve:** `bool`

#### `obtenerRuta`
Devuelve la ruta local a la página solicitada.

**Devuelve:** `string`

#### `establecerRuta`
Establece la página a mostrar. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` | `string` | Ruta local al archivo. |  |  |

**Devuelve:** `\solicitud\tipos\pagina`

