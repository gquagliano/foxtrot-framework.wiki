# `componenteItemMenu`
Componente concreto Item de menú.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `editorDesactivado()`  
Evento `editorDesactivado`.

### `obtenerSubmenu()`
**Devuelve:** [`componente`](jsdoc-componente)  
Devuelve el componente submenú.

### `establecerEventos()`  
Establece los eventos.

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `establecerEtiqueta(valor)`
Modifica el texto de la etiqueta del menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `string` | Valor a establecer (puede contener HTML.) |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `eliminar([descendencia])`
Elimina el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `boolean` | Si está definido y es true, indica que se está eliminando el componente por ser descendencia de otro componente eliminado. Parámetro de uso interno; omitir al solicitar eliminar este componente. | Si |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrarContenedor()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Determina si el item pertenece a un menú que, a su vez, se encuentre en un contenedor de menú y, en caso afirmativo, cierra el contenedor.

