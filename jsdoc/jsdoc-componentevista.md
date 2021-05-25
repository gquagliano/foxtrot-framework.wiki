# `componenteVista`
Componente concreto Vista.

Extiende: [`componente`](jsdoc-componente)
## Propiedades

### `componentes`
**Tipo:** [`componente[]`](jsdoc-componente)  
Listado de componentes *adicionales* a aquellos que le pertenecen por jerarquía del DOM.

## Métodos

### `establecerControlador(controlador)`
Asigna el controlador de la vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `controlador` | [`controlador`](jsdoc-controlador) | Instancia del controlador. |  |  |


**Devuelve:** [`componenteVista`](jsdoc-componentevista)

### `establecerNombreVista(nombre)`
Establece el nombre de la vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerNombreVista()`
**Devuelve:** `string`  
Devuelve el nombre de la vista.

### `establecerPrincipal()`
**Devuelve:** [`componente`](jsdoc-componente)  
Establece que esta vista es la vista principal.

### `esPrincipal()`
**Devuelve:** `boolean`  
Devuelve si la vista es la vista principal.

### `agregarComponente(componente)`
Agrega un componente a la descendencia de esta instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `componente` | [`componente`](jsdoc-componente) | Componente a agregar. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `removerComponente(componente)`
Remueve un componente de la descendencia de esta instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `componente` | [`componente`](jsdoc-componente) | Componente a remover. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `inicializar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Inicializa la instancia.

### `restaurar()`  
Inicializa la instancia en base a su ID y sus parámetros.

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `actualizar([actualizarHijos])`
Actualiza toda la vista. Este método no redibuja los componentes ni reasigna todas sus propiedades. Está diseñado para poder
solicitar a los componentes que se refresquen o vuelvan a cargar determinadas propiedades, como el origen de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `actualizarHijos` | `boolean` | Determina si se debe desencadenar la actualización de la descendencia del componente. | Si | `true` |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerHijos()`
**Devuelve:** [`componente[]`](jsdoc-componente)  
Devuelve un listado de componentes hijos (descendencia directa).

