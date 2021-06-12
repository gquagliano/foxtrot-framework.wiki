# `componenteImportar`
Componente concreto Importar.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `obtenerControladorInterior()`
Devuelve la instancia del controlador de la vista que contiene.  
**Devuelve:** [`controlador`](jsdoc-controlador)|`null`

### `obtenerVistaInterior()`
Devuelve la instancia de la vista que contiene.  
**Devuelve:** [`componente`](jsdoc-componente)|`null`

### `obtenerNombreVistaInterior()`
Devuelve el nombre de la vista que contiene.  
**Devuelve:** `string`

### `cargando()`
Devuelve `true` si se encuentra en curso la carga de una vista.  
**Devuelve:** `boolean`

### `inicializar()`
Inicializa la instancia tras ser creada o restaurada.  
### `crear()`
Crea el elemento del DOM para esta instancia.  
### `listo()`
Evento Listo.  
### `eventoExterno(valor,evento)`
Recepción de eventos externos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` |  |  |  |
| `evento` | `Object` |  |  |  |

### `actualizar()`
Actualiza el componente y la vista que contiene.  
**Devuelve:** [`componenteImportar`](jsdoc-componenteimportar)

### `navegacion(nombreNuevaVista)`
Evento 'navegación'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreNuevaVista` | `string` |  |  |  |

### `abortar()`
Aborta la carga en curso.  
**Devuelve:** [`componente`](jsdoc-componente)

### `cargarVista(nombre)`
Inicia la carga de una vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` |  |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrarVistaActual(retorno)`
Cierra la vista actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `retorno` | `function` |  |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

### `valor([valor])`
Devuelve o establece los valores de la vista que contiene.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `Object` | Valores a establecer. | Si |  |

### `obtenerValores()`
Devuelve los valores de la vista que contiene.  
**Devuelve:** `Object`

