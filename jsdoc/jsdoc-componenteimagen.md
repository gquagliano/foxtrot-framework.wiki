# `componenteImagen`
Componente concreto Imagen.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `establecerOrigen([tamano])`
Establece el atributo `src` de la imagen según el tamaño de pantalla.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño actual. | Si |  |



### `tamano(tamano,tamanoAnterior)`
Evento 'Tamaño'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño actual. |  |  |
| `tamanoAnterior` | `string`\|`null` | Tamaño anterior. |  |  |



### `propiedadModificada(propiedad[,valor,tamano,valorAnterior])`
Actualiza el componente tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` | `string` | Nombre de la propiedad. |  |  |
| `valor` | `*` | Valor asignado. | Si |  |
| `tamano` | `string` | Tamaño de pantalla. | Si | `"g"` |
| `valorAnterior` | `*` | Valor anterior. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `actualizar()`  
Actualiza el componente.

### `editor()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Evento `editor`.

### `editorDesactivado()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Evento `editorDesactivado`.

