# `\solicitud\tipos\controladorApi`
Tipo de solicitud concreta que representa el acceso a un método de un controlador mediante la ruta `/controlador/metodo`.

Extiende: [`\solicitud\tipos\controlador`](phpdoc-solicitud-tipos-controlador)

## Métodos

### `ejecutarMetodo($obj[,$metodo,$params])` (protegido)
Intenta ejecutar el método en el objeto especificado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$obj` | `object` | Instancia. |  |  |
| `$metodo` | `string` | Nombre del método. Si es nulo, utilizará el parámetro __m o -metodo (CLI) de la solicitud. | Si | `null` |
| `$params` | `array` | Parámetros. Si es nulo, utilizará los parámetros de la instancia. | Si | `null` |


**Devuelve:** [`\solicitud\tipos\controladorApi`](phpdoc-solicitud-tipos-controladorapi)

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

### `obtenerControlador()`
**Devuelve:** `string`  
Devuelve el nombre del controlador solicitado.

### `obtenerMetodo()`
**Devuelve:** `string`  
Devuelve el nombre del método solicitado.

