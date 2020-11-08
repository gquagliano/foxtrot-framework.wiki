# `\solicitud\tipos\foxtrot`
Tipo de solicitud concreta que representa una solicitud a una función interna de Foxtrot. Parámetro POST: `__f`. Parámetro CLI: `-foxtrot`.

Extiende: [`\tipoSolicitud`](phpdoc-tiposolicitud)

## Métodos

### `ejecutar()`
**Devuelve:** [`\tipoSolicitud\tipos\foxtrot`](phpdoc-tiposolicitud-tipos-foxtrot)  
Ejecuta la solicitud.

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

### `obtenerOperacion()`
**Devuelve:** `string`  
Devuelve el nombre de la operación solicitada.

### `establecerOperacion($nombre)`
Establece la operación. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre de la operación. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\foxtrot`](phpdoc-tiposolicitud-tipos-foxtrot)

