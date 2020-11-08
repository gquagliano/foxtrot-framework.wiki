# `\solicitud\tipos\vista`
Tipo de solicitud concreta que representa el acceso a una vista.

Extiende: [`\tipoSolicitud`](phpdoc-tiposolicitud)

## Métodos

### `ejecutar()`
Ejecuta la solicitud.  

**Devuelve:** [`\tipoSolicitud\tipos\vista`](phpdoc-tiposolicitud-tipos-vista)

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

### `obtenerVista()`
Devuelve el nombre de la vista solicitada  

**Devuelve:** `string`

### `establecerVista($nombre)`
Establece el nombre de la vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre de la vista. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\vista`](phpdoc-tiposolicitud-tipos-vista)

