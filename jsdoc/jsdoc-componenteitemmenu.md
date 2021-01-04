# `componenteItemMenu`
Componente concreto Item de menú.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `obtenerSubmenu()`
**Devuelve:** [`componente`](jsdoc-componente)  
Devuelve el componente submenú.

### `actualizar([actualizarHijos])`
Actualiza el componente y sus hijos en forma recursiva (método para sobreescribir.) Este método no redibuja el componente ni reasigna todas sus propiedades. Está diseñado
para poder solicitar al componente que se refresque o vuelva a cargar determinadas propiedades, como el origen de datos. Cada componente concreto lo implementa, o no, de
forma específica.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `actualizarHijos` | `boolean` | Determina si se debe desencadenar la actualización de la descendencia del componente. | Si | `true` |


**Devuelve:** [`componente`](jsdoc-componente)

### `establecerEventos()`  
Establece los eventos.

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `establecerEtiqueta(valor)`
Modifica el texto de la etiqueta del menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `string` | Valor a establecer (puede contener HTML.) |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `eliminar([descendencia])`
Elimina el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `boolean` | Si está definido y es true, indica que se está eliminando el componente por ser descendencia de otro componente eliminado. Parámetro de uso interno; omitir al solicitar eliminar este componente. | Si |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrarContenedor()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Determina si el item pertenece a un menú que, a su vez, se encuentre en un contenedor de menú y, en caso afirmativo, cierra el contenedor.

