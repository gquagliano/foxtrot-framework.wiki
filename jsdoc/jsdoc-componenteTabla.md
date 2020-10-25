### `componenteTabla`
Componente concreto Tabla de datos.

Extiende: [`componente`](jsdoc-componente)

### Métodos

#### `inicializar`
Inicializa la instancia tras ser creada o restaurada.

#### `crear`
Crea el elemento del DOM para esta instancia (método para sobreescribir).

#### `propiedadModificada`
Actualiza el componente tras la modificación de una propiedad.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

#### `establecerDatos`
Establece el origen de datos. El mismo será aplicado a toda la descendencia en forma recursiva.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |

#### `actualizar`
Actualiza el componente.

#### `mostrarMensajeSinDatos`
Genera la fila con el mensaje de tabla sin datos.

#### `buscarFilas`
Devuelve los componentes fila que no sean autogenerados.

#### `generarEncabezados`
Genera el encabezado de la tabla

#### `generarFilas`
Genera las filas de la tabla

#### `valor`
Devuelve o establece el valor del componente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer | Si |  |

#### `obtenerDatosActualizados`
Obtiene una copia del origen de datos actualizado con las propiedades que hayan cambiado por tratarse de componentes de ingreso de datos (campos, etc.)

#### `obtenerValores`
Busca todos los componentes con nombre que desciendan de este componente y devuelve un objeto con sus valores.

#### `agregarFila`
Agrega una nueva fila.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Elemento a insertar. |  |  |

#### `removerFila`
Remueve una fila dado su índice.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Número de fila (basado en 0). |  |  |

