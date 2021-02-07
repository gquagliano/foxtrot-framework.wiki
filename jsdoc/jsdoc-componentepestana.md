# `componentePestana`
Componente concreto Pestaña.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `insertado()`  
Evento 'Insertado' (componente creado o movido en modo de edición).

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `actualizarContenedor()`
**Devuelve:** [`componentePestana`](jsdoc-componentepestana)  
Actualiza el contenedor de pestañas (componente Pestañas).

### `activar()`
**Devuelve:** [`componentePestana`](jsdoc-componentepestana)  
Activa, o trae al frente, la pestaña.

### `desactivar()`
**Devuelve:** [`componentePestana`](jsdoc-componentepestana)  
Desactiva la pestaña.

### `esActiva()`
**Devuelve:** `boolean`  
Devuelve si la pestaña es la pestaña activa o no.

### `eliminar(descendencia)`
Elimina el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `*` | Parámetro de uso interno. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `ocultar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Oculta el componente (acceso directo a establecer la propiedad visibilidad=oculto).

### `mostrar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Muestra el componente (acceso directo a establecer la propiedad visibilidad=visible).

