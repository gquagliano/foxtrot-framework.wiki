# `componenteTexto`
Componente concreto Texto.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia.

### `crear()`  
Crea el elemento del DOM para esta instancia (método para sobreescribir).

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente tras la modificación de una propiedad (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `establecerHtml(html)`
Reemplaza el contenido del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `html` | `string` | Contenido. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `establecerTexto(texto)`
Reemplaza el contenido del componente como texto plano (sin HTML).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `texto` | `string` | Contenido. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

