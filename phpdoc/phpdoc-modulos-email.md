### `\modulos\email`
Módulo concreto email. Implementa PHPMailer versión 6.1.8.

Extiende: [`\modulo`](phpdoc-modulo)

### Métodos

#### `enviar`
Envía un mensaje de email.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$destinatarios` | `string`\|`array` | Destinatario, listado de destinatarios separados por comas, o array de destinatarios. |  |  |
| `$asunto` | `string` | Asunto. |  |  |
| `$cuerpo` | `string` | Cuerpo. |  |  |
| `$parametros` | `object`\|`array` | Parámetros adicionales. | Si | `null` |

**Devuelve:** `bool`

#### `generarAlternativo` (protegido)
Genera y devuelve el texto alternativo a partir del código HTML.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$html` |  |  |  |  |

**Devuelve:** `string`

