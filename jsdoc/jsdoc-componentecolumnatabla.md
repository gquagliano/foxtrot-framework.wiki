# `componenteColumnaTabla`
Componente concreto Columna de tabla.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia (método para sobreescribir).

### `editor()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Evento `editor`.

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `generarTh()`
**Devuelve:** `Node`  
Genera y devuelve la celda <th> para el encabezado de la tabla.

### `generarTd(obj,indice)`
Genera y devuelve la celda <td> para el cuerpo de la tabla.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a representar (datos de la fila). |  |  |
| `indice` | `number` | Indice del origen de datos (índice del elemento). |  |  |


**Devuelve:** `Node`

