# `componenteImagen`
Componente concreto Imagen.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `recuperarPropiedades()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Recupera desde el DOM los valores de las propiedades.

### `crear()`  
Crea el elemento del DOM para esta instancia (método para sobreescribir).

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `obtenerPropiedades()`  
Devuelve un objeto con todos los parámetros de configuración.

### `actualizar()`  
Actualiza el componente.

### `editor()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Evento `editor`.

### `editorDesactivado()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Evento `editorDesactivado`.

