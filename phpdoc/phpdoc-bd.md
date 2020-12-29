# `\bd`
Interfaz de bases de datos MySQL.

## Propiedades

### `e` (protegido)
**Tipo:** [`\mysqli`](phpdoc-mysqli)  


## Métodos

### `__construct([$conectar,$servidor,$usuario,$contrasena,$nombre,$prefijo,$puerto])`
Constructor. Los parámetros omitidos o nulos serán recuperados desde \configuracion.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$conectar` | `bool` | Conectar inmediatamente. | Si | `false` |
| `$servidor` | `string` | Dirección del servidor. | Si | `null` |
| `$usuario` | `string` | Nombre de usuario. | Si | `null` |
| `$contrasena` | `string` | Contraseña. | Si | `null` |
| `$nombre` | `string` | Nombre de la base de datos. | Si | `null` |
| `$prefijo` | `string` | Prefijo de las tablas (el prefijo `#__` en los nombres de tablas será reemplazado automáticamente por este valor). | Si | `null` |
| `$puerto` | `int` | Puerto del servidor. | Si | `3306` |



### `__destruct()`  
Destructor.

### `obtenerId()`
**Devuelve:** `int`  
Devuelve el último ID insertado.

### `obtenerNumeroFilas()`
**Devuelve:** `int`  
Devuelve el número de filas afectadas por la última consulta, ya sea una selección (cantidad de filas seleccionadas) como una actualización (cantidad de filas afectadas.)

### `obtenerError()`
**Devuelve:** `string`  
Devuelve la descripción del último error.

### `obtenerNumeroError()`
**Devuelve:** `int`  
Devuelve el número o código del último error.

### `establecerCredenciales([$servidor,$usuario,$contrasena,$nombre,$prefijo,$puerto])`
Establece las credenciales. Los parámetros omitidos o nulos serán recuperados desde \configuracion. No afectará la conexión actualmente establecida.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$servidor` | `string` | Dirección del servidor. | Si | `null` |
| `$usuario` | `string` | Nombre de usuario. | Si | `null` |
| `$contrasena` | `string` | Contraseña. | Si | `null` |
| `$nombre` | `string` | Nombre de la base de datos. | Si | `null` |
| `$prefijo` | `string` | Prefijo de las tablas (el prefijo `#__` en los nombres de tablas será reemplazado automáticamente por este valor). | Si | `null` |
| `$puerto` | `int` | Puerto del servidor. | Si | `3306` |


**Devuelve:** [`\bd`](phpdoc-bd)

### `conectar()`
**Devuelve:** [`\bd`](phpdoc-bd)  
Abre la conexión a la base de datos.

### `desconectar()`
**Devuelve:** [`\bd`](phpdoc-bd)  
Cierra la conexión a la base de datos.

### `reemplazarPrefijo($q)`
Reemplaza el prefijo `#__` antes de los nombres de tabla por el prefijo real de las mismas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` | `string` | Consulta. |  |  |


**Devuelve:** `string`

### `comenzarTransaccion([$modo])`
Abre una transacción.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` |  |  | Si | `null` |


**Devuelve:** [`\bd`](phpdoc-bd)

### `finalizarTransaccion()`
**Devuelve:** [`\bd`](phpdoc-bd)  
Finaliza la transacción.

### `descartarTransaccion()`
**Devuelve:** [`\bd`](phpdoc-bd)  
Revierte y descarta la transacción.

### `bloquear($modo,$tablas[,$alias])`
Bloquea las tablas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` | `string` | Modo: 'lectura' o 'escritura'. |  |  |
| `$tablas` | `array` | Tablas a bloquear. Cada elemento puede ser una cadena (nombre de la tabla) o un arreglo [tabla,alias]. |  |  |
| `$alias` | `null` | No aplica. | Si | `null` |


**Devuelve:** [`\bd`](phpdoc-bd)

#### Sobrecarga 2: `bloquear($modo,$tablas[,$alias])`
Bloquea las tablas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` | `string` | Modo: 'lectura' o 'escritura'. |  |  |
| `$tablas` | `string` | Nombre de la tabla a bloquear (solo una). |  |  |
| `$alias` | `string` | Alias (solo uno). | Si | `null` |


**Devuelve:** [`\bd`](phpdoc-bd)

### `desbloquear()`
**Devuelve:** [`\bd`](phpdoc-bd)  
Desbloquea las tablas.

### `consulta($q[,$parametros,$tipos])`
Ejecuta una consulta MySQL y devuelve una instancia de resultado. La cadena `#__` previo a un nombre de tabla se reemplazará
por el prefijo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |
| `$tipos` |  |  | Si | `null` |


**Devuelve:** [`\resultado`](phpdoc-resultado)

### `preparar($q[,$parametros,$tipos])`
Comienza una consulta preparada. La cadena `#__` previo a un nombre de tabla se reemplazará
por el prefijo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |
| `$tipos` |  |  | Si | `null` |


**Devuelve:** [`\bd`](phpdoc-bd)

### `ejecutar()`
**Devuelve:** [`\resultado`](phpdoc-resultado)  
Ejecuta una sentencia preparada y devuelve una instancia de resultado.

### `asignar($parametros[,$tipos])`
Asigna nuevos parámetros a una sentencia preparada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$parametros` |  |  |  |  |
| `$tipos` |  |  | Si | `null` |


**Devuelve:** [`\bd`](phpdoc-bd)

### `liberar()`
**Devuelve:** [`\bd`](phpdoc-bd)  
Destruye la sentencia preparada.

### `escape($cadena)`
Escapa los caracteres especiales de una cadena para usarla en una sentencia SQL, tomando en cuenta el conjunto de caracteres actual de la conexión.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` |  |  |  |


**Devuelve:** `string`

