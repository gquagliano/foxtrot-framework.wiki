# `\modulos\email`
Módulo concreto email. Implementa PHPMailer versión 6.1.8.

Extiende: [`\modulo`](phpdoc-modulo)

## Propiedades

### `usarMail`
**Tipo:** `bool`  
Fuerza el uso de la función mail() de php. Mantener en false para usar la configuración SMTP de Foxtrot.

### `usarSendmail`
**Tipo:** `bool`  
Fuerza el uso de sendmail ($usarMail=true tiene prioridad). Mantener en false para usar la configuración SMTP de Foxtrot.

## Métodos

### `enviar($destinatarios,$asunto,$cuerpo[,$parametros])`
Envía un mensaje de email.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$destinatarios` | `string`\|`array` | Destinatario, listado de destinatarios separados por comas, o array de destinatarios. |  |  |
| `$asunto` | `string` | Asunto. |  |  |
| `$cuerpo` | `string` | Cuerpo. |  |  |
| `$parametros` | `object`\|`array` | Parámetros adicionales. | Si | `null` |
#### Propiedades o elementos de `$parametros`
| Nombre | Tipo | Descripción |
|--|--|--|
| `remitente` | `string` | Dirección del remitente. |
| `nombreRemitente` | `string` | Nombre del remitente. |
| `responder` | `string` | Dirección de respuesta. |
| `retorno` | `string` | Dirección de retorno. |
| `plantilla` | `string` | Plantilla (actualmente el único valor que acepta es `falso` para enviar el uso de la plantilla HTML básica y enviar el cuerpo tal cual fue provisto). |
| `depuracion` | `bool` | Habilita la salida de depuración por HTTP. |
| `embeber` | `array` | Listado de imagenes a embeber. Array de objetos [ruta,cid]. |
| `alternativo` | `string` | Texto alternativo. |


**Devuelve:** `bool`

### `generarAlternativo($html)` (protegido)
Genera y devuelve el texto alternativo a partir del código HTML.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$html` | `string` |  |  |  |


**Devuelve:** `string`

