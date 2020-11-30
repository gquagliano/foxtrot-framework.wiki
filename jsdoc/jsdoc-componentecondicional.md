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

### `establecerDatos(obj[,actualizar])`
Establece el origen de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `valor([valor])`
Establece el valor del componente. Nótese que este componente no tiene valor propio, solo se ofrece este método como sinónimo de `establecerDatos()`; invocarlo sin
especificar `valor` devolverá `null`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. | Si |  |


**Devuelve:** `undefined`|[`componente`](jsdoc-componente)

