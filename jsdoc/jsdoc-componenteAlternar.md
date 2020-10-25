### `componenteAlternar`
Componente concreto Opción.

Extiende: [`componente`](jsdoc-componente)

### Métodos

#### `inicializar`
Inicializa la instancia tras ser creada o restaurada.

#### `crear`
Crea el elemento del DOM para esta instancia.

#### `editor`
Evento `editor`.

#### `establecerEventos`
Establece los eventos predeterminados.

#### `buscarGrupo`
Busca y devuelve todos los componentes del grupo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `desactivar` | `boolean` | Desactiva todos los componentes excepto esta instancia. | Si | `false` |

#### `desactivarGrupo`
Desactiva los demás componentes del grupo.

#### `propiedadModificada`
Actualiza el componente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

#### `valorIndividual`
Establece o devuelve el valor del componente en forma individual, ignorando la propiedad Grupo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `boolean` | Valor a establecer. | Si |  |

#### `valor`
Establece o devuelve el valor del componente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `boolean` | Valor a establecer. | Si |  |

