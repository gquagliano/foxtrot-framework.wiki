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
| `$datosPublicos` | `mixed` | Datos públicos de la sesión (el cliente podrá solicitarlos en forma directa al framework). | Si | `null` |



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

