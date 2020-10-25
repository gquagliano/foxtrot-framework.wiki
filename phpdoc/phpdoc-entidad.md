### `\entidad`
Clase base de los repositorios del modelo de datos.

### Métodos

#### `__construct`
Constructor.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object\|array` | Valores a asignar en las propiedades de la instancia. | Si | `null` |

#### `establecerValores`
Asigna los elementos o propiedades en las propiedades de esta instancia.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object\|array` | Valores a asignar en las propiedades de la instancia. |  | `` |

#### `establecerValoresPublicos`
Asigna los elementos o propiedades provistos en las propiedades de esta instancia que cuenten con la etiqueta @publico. Cuando se reciban datos desde el cliente,
debe utilizarse este método en lugar de establecerValores().

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object\|array` | Valores a asignar en las propiedades de la instancia. |  | `` |

#### `procesarValores`
Método para sobreescribir a ser invocado tras asignarse las propiedades de la instancia, a fin de realizar cualquier postproceso que requiera
la entidad concreta.

#### `fabricarModelo`
Fabrica y devuelve una instancia del modelo o repositorio de este tipo de entidades.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$bd` | `` |  | Si | `null` |

#### `obtenerObjeto`
Devuelve un objeto estándar con los valores de la instancia.

#### `procesarRelaciones`
Procesa los campos relacionales que no hayan sido asignados.

#### `obtenerCampos` (estático)
Devuelve el listado de campos con la configuración de cada uno.

