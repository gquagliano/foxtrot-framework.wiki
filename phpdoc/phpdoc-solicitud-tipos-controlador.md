# `\solicitud\tipos\controlador`
Tipo de solicitud concreta que representa el acceso a un método de un controlador. Parámetros POST: `__c` y `__m`. Parámetros CLI: `-controlador` y `-metodo`.

Extiende: [`\tipoSolicitud`](phpdoc-tiposolicitud)

## Métodos

### `ejecutar()`
**Devuelve:** [`\tipoSolicitud\tipos\controlador`](phpdoc-tiposolicitud-tipos-controlador)  
Ejecuta la solicitud.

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

### `establecerControlador($nombre)`
Establece el controlador. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del controlador. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\controlador`](phpdoc-tiposolicitud-tipos-controlador)

### `establecerMetodo($nombre)`
Establece el método. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\controlador`](phpdoc-tiposolicitud-tipos-controlador)

