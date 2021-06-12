# `componentePestanas`
Componente concreto Bloque de pestañas.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`
Inicializa la instancia tras ser creada o restaurada.  
### `crear()`
Crea el elemento del DOM para esta instancia.  
### `listo()`
Evento 'Listo'.  
### `editorDesactivado()`
Evento `editorDesactivado`.  
**Devuelve:** `boolean`|`undefined`

### `editor()`
Evento `editor`.  
**Devuelve:** `boolean`|`undefined`

### `obtenerPestanaActiva()`
Devuelve *el índice* de la pestaña activa.  
**Devuelve:** `number`

### `actualizarEncabezados([regenerar])`
Regenera los botones del encabezado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `regenerar` | `boolean` | Regenerar botones. | Si | `true` |

**Devuelve:** [`componentePestanas`](jsdoc-componentepestanas)

### `desactivarTodas()`
Desactiva todas las pestañas.  
**Devuelve:** [`componentePestanas`](jsdoc-componentepestanas)

### `activarPestana(pestana)`
Activa una pestaña dado su orden o instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `pestana` | `number`\|[`Componente`](jsdoc-componente) | Pestaña a activar. |  |  |

**Devuelve:** [`componentePestanas`](jsdoc-componentepestanas)

### `pestanaActivada(pestana)`
Ejecuta el evento pestanaActivada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `pestana` | [`componentePestana`](jsdoc-componentepestana) | Pestaña activada. |  |  |

**Devuelve:** [`componentePestanas`](jsdoc-componentepestanas)

