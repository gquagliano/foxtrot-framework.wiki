# `\solicitud\tipos\modulo`
Tipo de solicitud concreta que representa el acceso a un método de la clase pública de un módulo. Parámetros POST: `__u` y `__m`. Parámetros CLI: `-modulo` y `-metodo`.

Extiende: [`\tipoSolicitud`](phpdoc-tiposolicitud)

## Métodos

### `ejecutar()`
Ejecuta la solicitud.  

**Devuelve:** [`\tipoSolicitud\tipos\modulo`](phpdoc-tiposolicitud-tipos-modulo)

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

### `obtenerModulo()`
Devuelve el nombre del módulo solicitado.  

**Devuelve:** `string`

### `obtenerMetodo()`
Devuelve el nombre del método solicitado.  

**Devuelve:** `string`

### `establecerModulo($nombre)`
Establece el nombre del módulo. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del módulo. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\modulo`](phpdoc-tiposolicitud-tipos-modulo)

### `establecerMetodo($nombre)`
Establece el nombre del método. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\modulo`](phpdoc-tiposolicitud-tipos-modulo)

