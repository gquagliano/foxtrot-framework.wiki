# `\enrutador`
Clase base de los enrutadores.

## Métodos

### `__construct()`
Constructor.  
### `establecerSolicitud($uri,$params)`
Establece la solicitud a analizar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$uri` | `string` | URI. |  |  |
| `$params` | `object`\|`array` | Parámetros. |  |  |

**Devuelve:** [`\enrutador`](phpdoc-enrutador)

### `obtenerUrlVista($vista)`
Determina la URL de una vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$vista` | `string` | Nombre de la vista. |  |  |

**Devuelve:** `string`

### `obtenerUrlRecursosAplicacion()`
Devuelve la URL de recursos de la aplicación.  
**Devuelve:** `string`

### `obtenerUrlEstilosVista($vista)`
Determina la URL del archivo CSS de una vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$vista` | `string` | Nombre de la vista. |  |  |

**Devuelve:** `string`

### `obtenerUrlControlador($vista)`
Determina la URL del controlador de una vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$vista` | `string` | Nombre de la vista. |  |  |

**Devuelve:** `string`

### `obtenerNombreVistaPrincipal()`
Devuelve el nombre de la vista principal.  
**Devuelve:** `string`

### `analizar()`
Analiza la URL provista, estableciendo las propiedades del entutador.  
**Devuelve:** [`\enrutador`](phpdoc-enrutador)

### `solicitudValida()` (protegido)
Determina si el último análisis resultó en una solicitud válida.  
**Devuelve:** `bool`

### `obtenerUri()`
Devuelve la URI actual.  
**Devuelve:** `string`

### `obtenerParametros()`
Devuelve los parámetros actuales.  
**Devuelve:** `object`

### `obtenerError()`
Devuelve si el análisis resultó o no en un error.  
**Devuelve:** `bool`

### `obtenerRecurso()`
Devuelve el recurso establecido.  
**Devuelve:** [`\tipoSolicitud`](phpdoc-tiposolicitud)

### `establecerRecurso($recurso)`
Establece el recurso que responderá a la solicitud.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$recurso` | [`\tipoSolicitud`](phpdoc-tiposolicitud) | Instancia del recurso. |  |  |

**Devuelve:** [`\enrutador`](phpdoc-enrutador)

### `fabricarRecurso($tipo)`
Crea una instancia del recurso y lo establece como el que responderá a la solicitud. Devuelve la instancia del recurso creada. Nota: Este valor no será
sanitizado, no debe pasarse un valor obtenido desde el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$tipo` | `string` | Nombre del tipo de recurso. |  |  |

**Devuelve:** [`\tipoSolicitud`](phpdoc-tiposolicitud)

### `obtenerRedireccionamiento()`
Devuelve un objeto con el redireccionamiento a realizar, o null.  
**Devuelve:** `object`

### `establecerRedireccionamiento($destino[,$codigo])`
Establece un redireccionamiento. Únicamente válido durante la etapa de análisis.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$destino` | `string` |  |  |  |
| `$codigo` | `string` |  | Si | `'301'` |

**Devuelve:** [`\enrutador`](phpdoc-enrutador)

### `establecerError()`
Establece que la solicitud es errónea. Únicamente válido durante la etapa de análisis.  
**Devuelve:** [`\enrutador`](phpdoc-enrutador)

