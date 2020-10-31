### `\http`
Métodos útiles para realizar consultas HTTP.

### Métodos

#### `obtenerInstanciaCurl` (estático)
Devuelve la última instancia de CURL.  
**Devuelve:** `resource`

#### `obtenerCodigoHttp` (estático)
Devuelve el código HTTP de retorno de la última solicitud.  
**Devuelve:** `int`

#### `obtenerError` (estático)
Devuelve el error de la última solicitud.  
**Devuelve:** `string`

#### `solicitud` (protegido, estático)
Realiza una solicitud HTTP y devuelve el cuerpo de la respuesta  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$tipo` | `string` | Tipo de solicitud, 'get' o 'post'. |  |  |
| `$url` | `string` | URL. |  |  |
| `$campos` | `array` | Array asociativo de campos. |  |  |
| `$encabezados` | `array` | Array de encabezados adicionales. | Si | `null` |
| `$opciones` | `array` | Array de opciones de CURL adicionales. | Si | `null` |
| `$mantener` | `bool` | Si es true, no se cerrará la instancia de CURL luego de realizar la solicitud. | Si | `false` |

**Devuelve:** `string`|`bool`

#### `post` (estático)
Realiza una solicitud HTTP GET y devuelve el cuerpo de la respuesta  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL. |  |  |
| `$campos` | `array` | Array asociativo de campos. |  |  |
| `$encabezados` | `array` | Array de encabezados adicionales. | Si | `null` |

**Devuelve:** `string`|`bool`

#### `get` (estático)
Realiza una solicitud HTTP POST y devuelve el cuerpo de la respuesta  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL. |  |  |
| `$campos` | `array` | Array asociativo de campos. |  |  |
| `$encabezados` | `array` | Array de encabezados adicionales. | Si | `null` |

**Devuelve:** `string`|`bool`

