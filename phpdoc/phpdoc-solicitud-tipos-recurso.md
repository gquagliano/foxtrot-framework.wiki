# `\solicitud\tipos\recurso`
Tipo de solicitud concreta que representa el acceso a recursos (CSS, JS, imágenes, etc.) de la aplicación.

Extiende: [`\tipoSolicitud`](phpdoc-tiposolicitud)

## Métodos

### `ejecutar()`
**Devuelve:** [`\tipoSolicitud\tipos\recurso`](phpdoc-tiposolicitud-tipos-recurso)  
Ejecuta la solicitud.

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

### `obtenerRuta()`
**Devuelve:** `string`  
Devuelve la ruta local al recurso solicitado.

### `establecerRuta($ruta)`
Establece el recurso a devolver. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` | `string` | Ruta local al archivo. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\recurso`](phpdoc-tiposolicitud-tipos-recurso)

