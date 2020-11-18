# `\tipoSolicitud`
Clase base de los tipos de solicitudes.

## Métodos

### `__construct($enrutador,$url,$parametros)`
Constructor.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$enrutador` |  |  |  |  |
| `$url` |  |  |  |  |
| `$parametros` |  |  |  |  |



### `obtenerTipo()`
**Devuelve:** `string`  
Devuelve el nombre del tipo de solicitud.

### `ejecutar()`
**Devuelve:** [`\tipoSolicitud`](phpdoc-tiposolicitud)  
Ejecuta la solicitud.

### `ejecutarMetodo($obj[,$metodo,$params])` (protegido)
Intenta ejecutar el método en el objeto especificado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$obj` | `object` | Instancia. |  |  |
| `$metodo` | `string` | Nombre del método. Si es nulo, utilizará el parámetro __m o -metodo (CLI) de la solicitud. | Si | `null` |
| `$params` | `array` | Parámetros. Si es nulo, utilizará los parámetros de la instancia. | Si | `null` |


**Devuelve:** [`\tipoSolicitud`](phpdoc-tiposolicitud)

### `error()` (protegido)
**Devuelve:** [`\tipoSolicitud`](phpdoc-tiposolicitud)  
Establece que la solicitud es errónea.

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

