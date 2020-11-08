# `\solicitud\tipos\aplicacion`
Tipo de solicitud concreta que representa el acceso a un método del controlador público de la aplicación. Parámetro POST: `__a`. Parámetro CLI: `-metodo-apl`.

Extiende: [`\tipoSolicitud`](phpdoc-tiposolicitud)

## Métodos

### `ejecutar()`
**Devuelve:** [`\tipoSolicitud\tipos\aplicacion`](phpdoc-tiposolicitud-tipos-aplicacion)  
Ejecuta la solicitud.

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

### `obtenerMetodo()`
**Devuelve:** `string`  
Devuelve el nombre del método solicitado.

### `establecerMetodo($nombre)`
Establece el nombre del método. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\aplicacion`](phpdoc-tiposolicitud-tipos-aplicacion)

