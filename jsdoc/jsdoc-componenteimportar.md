# `componenteImportar`
Componente concreto Importar.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `obtenerControladorInterior()`
**Devuelve:** [`controlador`](jsdoc-controlador)|`null`  
Devuelve la instancia del controlador de la vista que contiene.

### `obtenerVistaInterior()`
**Devuelve:** [`componente`](jsdoc-componente)|`null`  
Devuelve la instancia de la vista que contiene.

### `obtenerNombreVistaInterior()`
**Devuelve:** `string`  
Devuelve el nombre de la vista que contiene.

### `cargando()`
**Devuelve:** `boolean`  
Devuelve `true` si se encuentra en curso la carga de una vista.

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `listo()`  
Evento Listo.

### `eventoExterno(valor,evento)`
Recepción de eventos externos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` |  |  |  |
| `evento` | `Object` |  |  |  |



### `actualizar()`
**Devuelve:** [`componenteImportar`](jsdoc-componenteimportar)  
Actualiza el componente y la vista que contiene.

### `navegacion(nombreNuevaVista)`
Evento 'navegación'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreNuevaVista` | `string` |  |  |  |



### `abortar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Aborta la carga en curso.

### `cargarVista(nombre)`
Inicia la carga de una vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrarVistaActual(retorno)`
Cierra la vista actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `retorno` | `function` |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `valor([valor])`
Devuelve o establece los valores de la vista que contiene.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `Object` | Valores a establecer. | Si |  |



### `obtenerValores()`
**Devuelve:** `Object`  
Devuelve los valores de la vista que contiene.

