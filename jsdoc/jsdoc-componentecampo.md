# `componenteCampo`
Componente concreto Campo.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `establecerEventos()`  
Establece los eventos predeterminados.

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



### `valor([valor])`
Devuelve o establece el valor del campo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. Si se omite, devolverá el valor actual. | Si |  |


**Devuelve:** `*`|`undefined`

### `cargarTinymce()`
**Devuelve:** [`componente`](jsdoc-componente)  
Carga y configura el editor de texto.

### `removerTinymce()`
**Devuelve:** [`componente`](jsdoc-componente)  
Remueve el editor de texto.

### `obtenerTinymce()`
**Devuelve:** `Object`|`null`  
Devuelve la instancia de TinyMCE.

