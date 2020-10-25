### `componenteBuscador`
Componente concreto Campo de búsqueda.

Extiende: [`componente`](jsdoc-componente)

### Métodos

#### `inicializar`
Inicializa la instancia tras ser creada o restaurada.

#### `crear`
Crea el elemento del DOM para esta instancia.

#### `establecerEventos`
Establece los eventos predeterminados.

#### `buscar`
Inicia una nueva búsqueda.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `texto` | `string` | Búsqueda por texto. |  |  |
| `valor` | `string` | Busca un elemento específico. | Si |  |

#### `abortarBusqueda`
Aborta la búsqueda actual.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `revertir` | `boolean` | Revertir el valor del campo. | Si | `false` |

#### `cerrarResultados`
Cierra el desplegable de resultados.

#### `mostrarResultados`
Muestra el desplegable de resultados.

#### `establecerValor`
Establece el valor entre los resultados de la búsqueda.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number\|null` | Índice del elemento a seleccionar, o null para reestablecer el valor. |  |  |

#### `moverSeleccion`
Mueve la selección arriba/abajo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` |  |  |  |  |

#### `procesarIntro`
Procesa la tecla Intro (distinto al evento Intro).

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` |  |  |  |  |

#### `modificacion`
Evento Modificacion.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` |  |  |  |  |

#### `propiedadModificada`
Actualiza el componente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

#### `listo`
Evento Listo.

#### `valor`
Devuelve o establece el valor del componente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. Si se omite, devolverá el valor actual. | Si |  |

#### `obtenerItem`
Devuelve el objeto correspondiente al item seleccionado.

