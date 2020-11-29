# `\sesion`
Gestión de la sesión.

## Métodos

### `inicializar()` (estático)  
Inicializa la sesión.

### `establecerUsuario($usuario[,$datosPublicos])` (estático)
Establece la sesión.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$usuario` | `mixed` | Datos de la sesión. |  |  |
| `$datosPublicos` | `mixed` | Datos públicos de la sesión (el cliente podrá solicitarlos en forma directa al framework). Si es `null`, se preservará el valor actual (utilizar `establecerDatosPublicos(null)` para reestablecer su valor). | Si | `null` |



### `establecerDatosPublicos($datosPublicos)` (estático)
Establece los datos públicos de la sesión (el cliente podrá solicitarlos en forma directa al framework).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$datosPublicos` | `mixed` | Datos públicos de la sesión. |  |  |



### `actualizarUsuario($datos)` (estático)
Actualiza los datos de usuario, reemplazando sólo las propiedades (o elementos si es un array) presentes en `$datos`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$datos` | `array`\|`object` | Datos a asignar. |  |  |



### `actualizarDatosPublicos($datos)` (estático)
Actualiza los datos públicos de la sesión, reemplazando sólo las propiedades (o elementos si es un array) presentes en `$datos`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$datos` | `array`\|`object` | Datos a asignar. |  |  |



### `establecer($clave,$valor)` (estático)
Establece un elemento en la sesión.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$clave` | `string` | Clave. |  |  |
| `$valor` | `mixed` | Valor. |  |  |



### `obtener($clave)` (estático)
Devuelve el valor de un elemento de la sesión, o `null`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$clave` | `string` | Clave. |  |  |


**Devuelve:** `mixed`

### `cerrarSesion()` (estático)  
Termina la sesión.

### `obtenerUsuario()` (estático)
**Devuelve:** `mixed`  
Devuelve los datos del usuario.

### `obtenerDatosPublicos()` (estático)
**Devuelve:** `mixed`  
Devuelve los datos del usuario.

### `verificarUsuario()` (estático)
**Devuelve:** `bool`  
Verifica si hay una sesión iniciada con datos establecidos.

### `responderSolicitud()` (estático)
**Devuelve:** `mixed`  
Responde a la solicitud HTTP por los datos de usuario (`__f`=`sesion`).

