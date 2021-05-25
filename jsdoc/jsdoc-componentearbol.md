# `componenteArbol`
Componente concreto Lista jerárquica (árbol).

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

### `obtenerItemsAbiertos()`
**Devuelve:** `string[]`  
Devuelve un listado de las rutas de los items abiertos.

### `abrirItems(rutas)`
Abre los ítems especificados dadas sus rutas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `rutas` | `string[]` |  |  |  |


**Devuelve:** [`componenteArbol`](jsdoc-componentearbol)

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `actualizar()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Actualiza el componente.

### `mostrarMensajeSinDatos()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Genera el mensaje de bloque sin datos.

### `generarItem(elemento,elementoPadre,obj,nivel,ruta,indice)`
Genera y devuelve un nuevo item.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `elemento` | [`Componente`](jsdoc-componente) | Elemento a clonar. |  |  |
| `elementoPadre` | `Node`\|`Element` | Elemento de destino donde insertar el componente. |  |  |
| `obj` | `Object` | Objeto a representar (datos del item). |  |  |
| `nivel` | `number` | Nivel actual dentro del árbol. |  |  |
| `ruta` | `string` | Ruta como concatenación de índices. |  |  |
| `indice` | `number` | Indice del origen de datos (índice del elemento). |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `generarItems([listado,padre,nivel,ruta,propiedad,expandido])`
Genera los items del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `listado` | `object[]` | Listado de items a utilizar. Por defecto, utilizará el origen de datos y avanzará recursivamente a por la propiedad establecida. | Si |  |
| `padre` | `Node`\|`Element` | Elemento padre. Por defecto, utilizará el elemento del componente. En el nivel `0`, el `<ul>` generado será asignado a `this.listado`. | Si |  |
| `nivel` | `number` | Nivel actual. | Si |  |
| `ruta` | `string[]` | Ruta actual. | Si |  |
| `propiedad` | `string` | Nombre de la propiedad que contiene la descendencia. Por defecto, utilizará el valor de *Propiedad* (`propiedad`). | Si |  |
| `expandido` | `boolean` | Crear expandido. Por defecto, utilizará el valor de *Estado inicial* (`estadoInicial`). | Si |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `valor([valor])`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer | Si |  |


**Devuelve:** `*`

### `extraerValor()`
**Devuelve:** `*`  
Genera y devuelve el valor de retorno según las propiedades `devuelve`, `filtrarPropiedades` y `filtrarItems`.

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

### `removerElemento(indice)`
Remueve un elemento dado su índice.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Número de fila (basado en 0). |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `expandir([ruta])`
Expande o abre un nivel dada su ruta.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Ruta como índices separados por punto, comenzando desde `0` (por ejemplo `0.1.0`). Si se omite, se expandirá el árbol completo. Para expandir todo el primer nivel, especificar `-1`. | Si |  |


**Devuelve:** [`componenteArbol`](jsdoc-componentearbol)

### `contraer([ruta])`
Contrae o cierra un nivel dada su ruta.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Ruta como índices separados por punto, comenzando desde `0` (por ejemplo `0.1.0`). Si se omite, se expandirá el árbol completo. Para contraer todo el primer nivel, especificar `-1`. | Si |  |


**Devuelve:** [`componenteArbol`](jsdoc-componentearbol)

### `alternar([ruta])`
Alterna el estado de un nivel dada su ruta.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Ruta como índices separados por punto, comenzando desde `0` (por ejemplo `0.1.0`). Si se omite, se expandirá/contraerá el árbol completo. Para alternar todo el primer nivel, especificar `-1`. | Si |  |


**Devuelve:** [`componenteArbol`](jsdoc-componentearbol)

### `expandido([ruta])`
Determina si un nivel se encuentra expandido o no.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Ruta como índices separados por punto, comenzando desde `0` (por ejemplo `0.1.0`). | Si |  |


**Devuelve:** `boolean`

### `obtenerObjeto([ruta,actualizarValores])`
Devuelve un objeto correspondiente a un nivel e índice.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Ruta como índices separados por punto, comenzando desde `0` (por ejemplo `0.1.0`). | Si |  |
| `actualizarValores` | `boolean` | Determina si se debe utilizar el listado de valores actualizados (`true`) o el origen de datos actual. | Si | `true` |


**Devuelve:** `object`|`null`

### `obtenerItem([ruta])`
Devuelve el elemento (`<li>`) correspondiente a un nivel.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Ruta como índices separados por punto, comenzando desde `0` (por ejemplo `0.1.0`). | Si |  |


**Devuelve:** `Node`

### `obtenerRuta(elemento)`
Dado un elemento del árbol, devuelve su ruta.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `elemento` | `Element`\|`Node` | Elemento `<li>`. |  |  |


**Devuelve:** `string`|`null`

### `click(evento)`
Evento Click. Por defecto, expande/contrae el nivel.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | [`MouseEvent`](jsdoc-mouseevent) | Parámetros del evento. |  |  |


**Devuelve:** `boolean`

