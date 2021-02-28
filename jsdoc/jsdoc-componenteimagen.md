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



### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `actualizar()`  
Actualiza el componente.

### `editor()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Evento `editor`.

### `editorDesactivado()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Evento `editorDesactivado`.

