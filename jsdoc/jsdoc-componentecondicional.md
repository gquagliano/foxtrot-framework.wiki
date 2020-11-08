# `componenteCondicional`
Componente concreto Condicional.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `establecerVisibilidad(estado)`
Muestra u oculta el contenido independientemente de la condición. Este estado *no* se preserva al actualizar el componente y reevaluar la condición.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `estado` | `boolean` | Estado a asignar. Establecer a `true` para forzar la visibilidad del componente, `false` para ocultarlo. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `actualizar()`  
Actualiza el componente.

### `listo()`  
Evento Listo.

### `valor([valor])`
Establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. | Si |  |


**Devuelve:** `null`|[`componente`](jsdoc-componente)

