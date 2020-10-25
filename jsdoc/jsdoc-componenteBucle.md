### `componenteBucle`
Componente concreto Bucle.

Extiende: [`componente`](jsdoc-componente)

### Métodos

#### `inicializar`
Inicializa la instancia tras ser creada o restaurada.

#### `crear`
Crea el elemento del DOM para esta instancia (método para sobreescribir).

#### `listo`
Evento Listo.

#### `establecerDatos`
Establece el origen de datos. El mismo será aplicado a toda la descendencia en forma recursiva.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |

#### `actualizar`
Actualiza el componente.

#### `mostrarMensajeSinDatos`
Genera el mensaje de bloque sin datos.

#### `generarItem`
Genera y devuelve un nuevo item.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `hijo` |  |  |  |  |
| `obj` | `Object` | Objeto a representar (datos del item). |  |  |
| `indice` | `number` | Indice del origen de datos (índice del elemento). |  |  |

#### `generarItems`
Genera los items del componente.

#### `valor`
Devuelve o establece el valor del componente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer | Si |  |

#### `obtenerDatosActualizados`
Obtiene una copia del origen de datos actualizado con las propiedades que hayan cambiado por tratarse de componentes de ingreso de datos (campos, etc.)

#### `obtenerValores`
Busca todos los componentes con nombre que desciendan de este componente y devuelve un objeto con sus valores.

#### `agregarElemento`
Agrega un nuevo elemento.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Elemento a insertar. |  |  |

#### `removerElemento`
Remueve un elemento dado su índice.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Número de fila (basado en 0). |  |  |

