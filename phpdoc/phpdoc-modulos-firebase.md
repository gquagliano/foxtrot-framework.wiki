# `\modulos\firebase`
Módulo Firebase.
El módulo define múltiples propiedades en la configuración de Foxtrot (global o de la aplicación):  
 - `firebaseApiKey`
 - `firebaseAuthDomain`
 - `firebaseProjectId`
 - `firebaseStorageBucket`
 - `firebaseMessagingSenderId`
 - `firebaseAppId`
 - `firebaseVapid`
 - `firebaseClaveServidor`

Extiende: [`\modulo`](phpdoc-modulo)

## Métodos

### `enviarNotificacion($para,$notificacion[,$datos])`
Envia una notificación FCM (Firebase Cloud Messaging).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$para` | `string` | Destino (token de usuario o tema). |  |  |
| `$notificacion` | `object`\|`array` | Cuerpo de la notificación. Puede incluir las propiedades: `titulo`, `cuerpo`, `icono`, `accion` (URL). No debe incluirse `accion` cuando la notificación esté destinada a aplicaciones Cordova. |  |  |
| `$datos` | `object`\|`array` | Datos a enviar junto con la notificación. | Si | `null` |


**Devuelve:** `bool`

### `obtenerError()`
**Devuelve:** `string`  
Devuelve el último mensaje de error, o `null`.

### `obtenerRespuesta()`
**Devuelve:** `string`  
Devuelve el cuerpo de respuesta de la última solicitud.

