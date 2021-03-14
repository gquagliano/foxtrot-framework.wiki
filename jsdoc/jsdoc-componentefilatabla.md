# `componenteFilaTabla`
Componente concreto Fila de tabla.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `generarFila(padre,obj,indice)`
Genera y devuelve la fila con sus celdas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `padre` | [`Componente`](jsdoc-componente) | Componente padre (tabla). |  |  |
| `obj` | `Object` | Objeto a representar (datos de la fila). |  |  |
| `indice` | `number` | Indice del origen de datos (índice del elemento). |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `actualizarFila(obj)`
Asigna un nuevo origen de datos a la fila existente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a representar (datos de la fila). |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `click(evento)`
Evento Click.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |



