# `componenteBucle`
Componente concreto Bucle.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia (método para sobreescribir).

### `listo()`  
Evento Listo.

### `establecerDatos(obj[,actualizar])`
Establece el origen de datos. El mismo será aplicado a toda la descendencia en forma recursiva.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `actualizar()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Actualiza el componente.

### `mostrarMensajeSinDatos()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Genera el mensaje de bloque sin datos.

### `generarItem(hijo,obj,indice)`
Genera y devuelve un nuevo item.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `hijo` |  |  |  |  |
| `obj` | `Object` | Objeto a representar (datos del item). |  |  |
| `indice` | `number` | Indice del origen de datos (índice del elemento). |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `generarItems()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Genera los items del componente.

### `valor([valor])`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer | Si |  |


**Devuelve:** `*`

### `obtenerDatosActualizados()`
**Devuelve:** `Object[]`  
Obtiene una copia del origen de datos actualizado con las propiedades que hayan cambiado por tratarse de componentes de ingreso de datos (campos, etc.)

### `obtenerValores()`
**Devuelve:** `Object`  
Busca todos los componentes con nombre que desciendan de este componente y devuelve un objeto con sus valores.

### `agregarElemento(obj)`
Agrega un nuevo elemento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Elemento a insertar. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `removerElemento(indice)`
Remueve un elemento dado su índice.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Número de fila (basado en 0). |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

