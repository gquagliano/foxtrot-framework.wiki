### `\bd`
Interfaz de bases de datos MySQL.

### Métodos

#### `__construct`
Constructor. Los parámetros omitidos o nulos serán recuperados desde \configuracion.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$conectar` |  |  | Si | `false` |
| `$servidor` |  |  | Si | `null` |
| `$usuario` |  |  | Si | `null` |
| `$contrasena` |  |  | Si | `null` |
| `$nombre` |  |  | Si | `null` |
| `$prefijo` |  |  | Si | `null` |
| `$puerto` |  |  | Si | `3306` |

#### `__destruct`


#### `obtenerId`
Devuelve el último ID insertado.

#### `obtenerNumeroFilas`
Devuelve el número de filas afectadas por la última consulta, ya sea una selección (cantidad de filas seleccionadas) como una actualización (cantidad de filas afectadas.)

#### `obtenerError`
Devuelve la descripción del último error.

#### `obtenerNumeroError`
Devuelve el número o código del último error.

#### `establecerCredenciales`
Establece las credenciales. Los parámetros omitidos o nulos serán recuperados desde \configuracion. No afectará la conexión actualmente establecida.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$servidor` |  |  | Si | `null` |
| `$usuario` |  |  | Si | `null` |
| `$contrasena` |  |  | Si | `null` |
| `$nombre` |  |  | Si | `null` |
| `$prefijo` |  |  | Si | `null` |
| `$puerto` |  |  | Si | `3306` |

**Devuelve:** `\bd`

#### `conectar`
Abre la conexión a la base de datos.

#### `desconectar`
Cierra la conexión a la base de datos.

#### `reemplazarPrefijo`
Reemplaza el prefijo #__ antes de los nombres de tabla por el prefijo real de las mismas.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` |  |  |  |  |

#### `comenzarTransaccion`
Abre una transacción.

#### `finalizarTransaccion`
Finaliza la transacción.

#### `descartarTransaccion`
Descarta la transacción, revirtiendo sus efectos.

#### `bloquear`
Bloquea las tablas.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` |  |  |  |  |
| `$tablas` |  |  |  |  |

#### `desbloquear`
Desbloquea las tablas.

#### `consulta`
Ejecuta una consulta MySQL y devuelve una instancia de resultado. La cadena #__ previo a un nombre de tabla se reemplazará
por el prefijo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |
| `$tipos` |  |  | Si | `null` |

#### `preparar`
Comienza una consulta preparada. La cadena #__ previo a un nombre de tabla se reemplazará
por el prefijo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |
| `$tipos` |  |  | Si | `null` |

#### `ejecutar`
Ejecuta una sentencia preparada y devuelve una instancia de resultado.

#### `asignar`
Asigna nuevos parámetros a una sentencia preparada.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$parametros` |  |  |  |  |
| `$tipos` |  |  | Si | `null` |

#### `liberar`
Destruye la sentencia preparada.

#### `escape`
Escapa los caracteres especiales de una cadena para usarla en una sentencia SQL, tomando en cuenta el conjunto de caracteres actual de la conexión.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` |  |  |  |  |

**Devuelve:** `string`

