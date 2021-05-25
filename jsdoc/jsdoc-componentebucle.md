# `componenteBucle`
Componente concreto Bucle.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `listo()`  
Evento Listo.

### `establecerDatos(obj[,actualizar])`
Establece el origen de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `actualizar([redibujar])`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `redibujar` | `boolean` | Si es `true`, descartará el contenido y forzará el redibujado del componente completo. | Si | `false` |


**Devuelve:** [`componente`](jsdoc-componente)

### `removerMensajeSinDatos()`
**Devuelve:** [`componente`](jsdoc-componente)  
Elimina el mensaje de bloque sin datos, si existe.

### `mostrarMensajeSinDatos()`
**Devuelve:** [`componente`](jsdoc-componente)  
Genera el mensaje de bloque sin datos.

### `generarItem(indice)`
Genera y agrega un nuevo item.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Indice del origen de datos (índice del elemento). |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `generarItems([indice])`
Genera los items del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Índice del objeto de datos que se desea generar. Si se omite, iterará sobre todo el origen de datos.  | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `valor([valor])`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer | Si |  |


**Devuelve:** `*`

### `extraerValor()`
**Devuelve:** `*`  
Genera y devuelve el valor de retorno según las propiedades `filtrarPropiedades` y `filtrarItems`.

### `obtenerDatosActualizados()`
**Devuelve:** `Object[]`  
Devuelve el origen de datos actualizado con las propiedades que hayan cambiado por tratarse de componentes de ingreso de datos (campos, etc.)

### `obtenerValores()`
**Devuelve:** `Object`  
Busca todos los componentes con nombre que desciendan de este componente y devuelve un objeto con sus valores.

### `agregarElemento(obj)`
Agrega un nuevo elemento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Elemento a insertar. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `agregarElementos(listado)`
Agrega los elementos del listado provisto.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `listado` | `*[]` | Listado (*array*) de elementos a insertar. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `removerElemento(indice)`
Remueve un elemento dado su índice.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Número de fila (basado en 0). |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

