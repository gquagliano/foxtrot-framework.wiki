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
**Devuelve:** `boolean`|`undefined`  
Evento `editorDesactivado`.

### `editor()`
**Devuelve:** `boolean`|`undefined`  
Evento `editor`.

### `obtenerPestanaActiva()`
**Devuelve:** `number`  
Devuelve *el índice* de la pestaña activa.

### `actualizarEncabezados([regenerar])`
Regenera los botones del encabezado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `regenerar` | `boolean` | Regenerar botones. | Si | `true` |


**Devuelve:** [`componentePestanas`](jsdoc-componentepestanas)

### `desactivarTodas()`
**Devuelve:** [`componentePestanas`](jsdoc-componentepestanas)  
Desactiva todas las pestañas.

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

