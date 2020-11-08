# `componenteCampo`
Componente concreto Campo.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia (método para sobreescribir).

### `intro(ev)`
Evento Intro.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` |  |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `cargarTinymce()`
**Devuelve:** [`componente`](jsdoc-componente)  
Carga y configura el editor de texto.

### `removerTinymce()`
**Devuelve:** [`componente`](jsdoc-componente)  
Remueve el editor de texto.

