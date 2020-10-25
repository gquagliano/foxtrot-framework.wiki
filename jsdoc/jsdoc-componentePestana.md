### `componentePestana`
Componente concreto Pestaña.

Extiende: [`componente`](jsdoc-componente)

### Métodos

#### `inicializar`
Inicializa la instancia tras ser creada o restaurada.

#### `crear`
Crea el elemento del DOM para esta instancia (método para sobreescribir).

#### `insertado`
Evento 'Insertado' (componente creado o movido en modo de edición).

#### `propiedadModificada`
Actualiza el componente tras la modificación de una propiedad.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

#### `actualizarContenedor`
Actualiza el contenedor de pestañas (componente Pestañas).

#### `activar`
Activa, o trae al frente, la pestaña.

#### `desactivar`
Desactiva la pestaña.

#### `esActiva`
Devuelve si la pestaña es la pestaña activa o no.

#### `eliminar`
Elimina el componente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `*` | Parámetro de uso interno. |  |  |

