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
Actualiza el contenedor de pestañas (componente Pestañas).  
**Devuelve:** [`componentePestana`](jsdoc-componentepestana)

### `activar()`
Activa, o trae al frente, la pestaña.  
**Devuelve:** [`componentePestana`](jsdoc-componentepestana)

### `desactivar()`
Desactiva la pestaña.  
**Devuelve:** [`componentePestana`](jsdoc-componentepestana)

### `esActiva()`
Devuelve si la pestaña es la pestaña activa o no.  
**Devuelve:** `boolean`

### `eliminar(descendencia)`
Elimina el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `*` | Parámetro de uso interno. |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

### `ocultar()`
Oculta el componente (acceso directo a establecer la propiedad visibilidad=oculto).  
**Devuelve:** [`componente`](jsdoc-componente)

### `mostrar()`
Muestra el componente (acceso directo a establecer la propiedad visibilidad=visible).  
**Devuelve:** [`componente`](jsdoc-componente)

