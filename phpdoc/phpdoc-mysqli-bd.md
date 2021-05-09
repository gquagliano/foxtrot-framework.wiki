# `\mysqli\bd`
Interfaz de bases de datos MySQL.

Extiende: [`\datos\bd`](phpdoc-datos-bd)

## Propiedades

### `e` (protegido)
**Tipo:** [`\mysqli`](phpdoc-mysqli)  


## Métodos

### `fabricarConstructor()`
**Devuelve:** [`\mysqli\constructor`](phpdoc-mysqli-constructor)  
Fabrica y devuelve una instancia del constructor de consultas.

### `conectar()`
**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)  
Abre la conexión a la base de datos.

### `desconectar()`
**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)  
Cierra la conexión a la base de datos.

### `comenzarTransaccion($modo)`
Abre una transacción.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` |  |  |  |  |


**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)

### `finalizarTransaccion()`
**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)  
Finaliza la transacción.

### `descartarTransaccion()`
**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)  
Revierte y descarta la transacción.

### `bloquear($modo,$tablas[,$alias])`
Bloquea las tablas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` | `string` | Modo: 'bd::soloLectura' o 'bd::lecturaEscritura'. |  |  |
| `$tablas` | `array` | Tablas a bloquear. Cada elemento puede ser una cadena (nombre de la tabla) o un arreglo [tabla,alias]. |  |  |
| `$alias` | `null` | No aplica. | Si | `null` |


**Devuelve:** [`\datos\bd`](phpdoc-datos-bd)

#### Sobrecarga 2: `bloquear($modo,$tablas[,$alias])`
Bloquea las tablas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` | `string` | Modo: 'bd::soloLectura' o 'bd::lecturaEscritura'. |  |  |
| `$tablas` | `string` | Nombre de la tabla a bloquear (solo una). |  |  |
| `$alias` | `string` | Alias (solo uno). | Si | `null` |


**Devuelve:** [`\datos\bd`](phpdoc-datos-bd)

### `desbloquear()`
**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)  
Desbloquea las tablas.

### `consulta($q[,$parametros,$tipos])`
Ejecuta una consulta MySQL y devuelve una instancia de resultado. Pueden utilizarse parámetros con nombre precedidos por `@` y la cadena `#__` previo a un nombre
de tabla representando el prefijo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |
| `$tipos` |  |  | Si | `null` |


**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)

### `preparar($q[,$parametros,$tipos])`
Comienza una consulta preparada. Pueden utilizarse parámetros con nombre precedidos por `@` y la cadena `#__` previo a un nombre
de tabla representando el prefijo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$q` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |
| `$tipos` |  |  | Si | `null` |


**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)

### `reemplazarVariables($consulta[,$variables,$tipos,&$parametros,&$tiposParametros])` (protegido)
Reemplaza las variables `@foo` por `?` y los prefijos de tabla `#__`, rellenando `$parametros` y `$tiposParametros`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$consulta` | `string` | Consulta SQL. |  |  |
| `$variables` | `array` | Variables. | Si | `null` |
| `$tipos` | `array` | Tipos para las variables. | Si | `null` |
| `&$parametros` | `array` | Salida de los parámetros en orden. | Si | `null` |
| `&$tiposParametros` | `string` | Cadena de tipos para `$parametros`. | Si | `null` |


**Devuelve:** `string`

### `reemplazarVariables_procesarBufer($bufer,$variables,$tipos,$parametros,$tiposParametros)` (protegido)
Proceso intermedio de `reemplazarVariables()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$bufer` | `string` |  |  |  |
| `$variables` | `array` |  |  |  |
| `$tipos` | `array` |  |  |  |
| `$parametros` | `array` |  |  |  |
| `$tiposParametros` | `array` |  |  |  |


**Devuelve:** `string`

### `establecer($resultado)`
Establece el resultado de una consulta anterior (ej. una consulta preparada) para continuar con su ejecución.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$resultado` | [`\mysqli\resultado`](phpdoc-mysqli-resultado) | Resultado. |  |  |


**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)

### `ejecutar()`
**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)  
Ejecuta una sentencia preparada y devuelve una instancia de resultado.

### `estimarTipo($valor)` (protegido)
Estima el tipo para un valor dado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valor` | `mixed` | Valor a evaluar. |  |  |


**Devuelve:** `string`

### `asignar($parametros[,$tipos])`
Asigna nuevos parámetros a una sentencia preparada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$parametros` | `array` | Array de parámetros ordenados. |  |  |
| `$tipos` | `string` | Cadena de tipos (`i`, `d`, `s`, `b`). Opcional, si se omite, se autodetectarán los tipos. | Si | `null` |


**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)

### `actualizarParametros($parametros)`
Actualiza los valores de los parámetros para volver a ejecutar la consulta preparada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$parametros` |  |  |  |  |


**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)

### `liberar()`
**Devuelve:** [`\mysqli\bd`](phpdoc-mysqli-bd)  
Destruye la sentencia preparada.

### `escape($cadena)`
Escapa los caracteres especiales de una cadena para usarla en una sentencia SQL, tomando en cuenta el conjunto de caracteres
actual de la conexión.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` |  |  |  |


**Devuelve:** `string`

