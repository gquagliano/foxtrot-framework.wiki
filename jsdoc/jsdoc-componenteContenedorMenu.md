### `componenteContenedorMenu`
Componente concreto Contenedor de menú.

### Métodos

#### `inicializar`
Inicializa la instancia tras ser creada o restaurada.

#### `crear`
Crea el elemento del DOM para esta instancia (método para sobreescribir).

#### `editor`
Evento 'Editor'.

#### `propiedadModificada`
Actualiza el componente. propiedad puede estar definido tras la modificación de una propiedad.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` | `` |  |  | `` |
| `valor` | `` |  |  | `` |
| `tamano` | `` |  |  | `` |
| `valorAnterior` | `` |  |  | `` |

#### `seleccionado`
Evento 'Seleccionado'.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `estado` | `` |  |  | `` |

#### `gestionarAncla`
Crea, configura o elimina el elemento utilizado en el editor para poder seleccionar el menú cuando es invisible.

#### `abrir`
Abre el menú flotante o deslizable de acuerdo a su configuración.

##### Sobrecarga 1
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `` |  |  | `` |
| `b` | `` |  |  | `` |
##### Sobrecarga 2
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `Componente` | Componente relativo al cual se posicionará el menú. |  | `` |
| `b` | `` |  |  | `` |
##### Sobrecarga 3
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `number` | Posición lateral izquierda, en píxeles. |  | `` |
| `b` | `number` | Posición lateral superior, en píxeles. |  | `` |

#### `cerrar`
Cierra el menú flotante o deslizable.

#### `alternar`
Abre o cierra el menú flotante o deslizable.

##### Sobrecarga 1
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `` |  |  | `` |
| `b` | `` |  |  | `` |
##### Sobrecarga 2
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `Componente` | Componente relativo al cual se posicionará el menú. |  | `` |
| `b` | `` |  |  | `` |
##### Sobrecarga 3
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `number` | Posición lateral izquierda, en píxeles. |  | `` |
| `b` | `number` | Posición lateral superior, en píxeles. |  | `` |

