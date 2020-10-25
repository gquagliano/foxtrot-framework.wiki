### `componentePestanas`
Componente concreto Bloque de pestañas.

Extiende: [`componente`](jsdoc-componente)

### Métodos

#### `inicializar`
Inicializa la instancia tras ser creada o restaurada.

#### `crear`
Crea el elemento del DOM para esta instancia (método para sobreescribir).

#### `listo`
Evento 'Listo'.

#### `actualizarEncabezados`
Regenera los botones del encabezado.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `regenerar` | `boolean` | Regenerar botones. | Si | `true` |

#### `desactivarTodas`
Desactiva todas las pestañas.

#### `activarPestana`
Activa una pestaña dado su orden o instancia.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `pestana` | `(number\|Componente)` | Pestaña a activar. |  |  |

#### `pestanaActivada`
Ejecuta el evento pestanaActivada.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `pestana` | `componentePestana` | Pestaña activada. |  |  |

