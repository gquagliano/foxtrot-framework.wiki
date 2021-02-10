# `componenteBuscador`
Componente concreto Campo de búsqueda.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `establecerEventos()`  
Establece los eventos predeterminados.

### `establecerResultados(resultados[,buscandoUnico])`
Establece el listado de resultados.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `resultados` | `object[]` | Listado. |  |  |
| `buscandoUnico` | `boolean` | Indica si se está buscando un valor único (para mostrar el valor del campo) o, si es `false`, un listado. | Si | `false` |


**Devuelve:** [`componente`](jsdoc-componente)

### `buscar(texto[,valor,todo])`
Inicia una nueva búsqueda.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `texto` | `string` | Búsqueda por texto. |  |  |
| `valor` | `string` | Busca un elemento específico. | Si |  |
| `todo` | `boolean` | Ejecuta la búsqueda de todos los resultados, aunque `texto` esté vacío. | Si | `false` |


**Devuelve:** [`componente`](jsdoc-componente)

### `abortarBusqueda([revertir])`
Aborta la búsqueda actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `revertir` | `boolean` | Revertir el valor del campo. | Si | `false` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrarResultados()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Cierra el desplegable de resultados.

### `mostrarResultados()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Muestra el desplegable de resultados.

### `establecerValor(indice)`
Establece el valor entre los resultados de la búsqueda.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number`\|`null` | Índice del elemento a seleccionar, o null para reestablecer el valor. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `moverSeleccion(ev)`
Mueve la selección arriba/abajo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` | `Event` |  |  |  |



### `procesarIntro(ev)`
Procesa la tecla Intro (distinto al evento Intro).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` |  |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `modificacion(evento)`
Evento Modificacion.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |



### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `listo()`  
Evento Listo.

### `valor([valor])`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. Si se omite, devolverá el valor actual. | Si |  |


**Devuelve:** `*`|[`componente`](jsdoc-componente)

### `obtenerItem()`
**Devuelve:** `Object`  
Devuelve el objeto correspondiente al item seleccionado.

