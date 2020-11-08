# `\solicitud\tipos\componente`
Tipo de solicitud concreta que representa el acceso a un método de un componente. Parámetros POST: `__o` y `__m`. Parámetros CLI: `-componente` y `-metodo`.

Extiende: [`\tipoSolicitud`](phpdoc-tiposolicitud)

## Métodos

### `ejecutar()`
Ejecuta la solicitud.  

**Devuelve:** [`\tipoSolicitud\tipos\componente`](phpdoc-tiposolicitud-tipos-componente)

### `es($url,$parametros)` (estático)
Determina si los parámetros dados a una solicitud de este tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL |  |  |
| `$parametros` | `object` | Parámetros de la solicitud. |  |  |


**Devuelve:** `bool`

### `obtenerComponente()`
Devuelve el nombre del componente solicitado.  

**Devuelve:** `string`

### `obtenerMetodo()`
Devuelve el nombre del método solicitado.  

**Devuelve:** `string`

### `establecerComponente($nombre)`
Establece el nombre del componente. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del componente. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\componente`](phpdoc-tiposolicitud-tipos-componente)

### `establecerMetodo($nombre)`
Establece el nombre del método. Nota: Este valor no será sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  |  |


**Devuelve:** [`\tipoSolicitud\tipos\componente`](phpdoc-tiposolicitud-tipos-componente)

