# `componenteDesplegable`
Componente concreto Campo desplegable.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia (método para sobreescribir).

### `listo()`  
Evento Listo.

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `establecerOpciones(obj)`
Establece las opciones del desplegable.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object`\|`Object[]` | Listado u objeto. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `actualizar()`  
Actualiza el componente.

### `obtenerItem()`
**Devuelve:** `Object`|`null`  
Devuelve el objeto correspondiente al item seleccionado.

