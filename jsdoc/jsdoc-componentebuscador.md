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

**Devuelve:** [`Componente`](jsdoc-componente)

#### `abortarBusqueda`
Aborta la búsqueda actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `revertir` | `boolean` | Revertir el valor del campo. | Si | `false` |

**Devuelve:** [`Componente`](jsdoc-componente)

#### `cerrarResultados`
Cierra el desplegable de resultados.  
**Devuelve:** [`Componente`](jsdoc-componente)

#### `mostrarResultados`
Muestra el desplegable de resultados.  
**Devuelve:** [`Componente`](jsdoc-componente)

#### `establecerValor`
Establece el valor entre los resultados de la búsqueda.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number`\|`null` | Índice del elemento a seleccionar, o null para reestablecer el valor. |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

#### `moverSeleccion`
Mueve la selección arriba/abajo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` | `Event` |  |  |  |

#### `procesarIntro`
Procesa la tecla Intro (distinto al evento Intro).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` |  |  |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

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
**Devuelve:** [`componente`](jsdoc-componente)

#### `valor`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. Si se omite, devolverá el valor actual. | Si |  |

**Devuelve:** `*`|`undefined`

#### `obtenerItem`
Devuelve el objeto correspondiente al item seleccionado.  
**Devuelve:** `Object`

