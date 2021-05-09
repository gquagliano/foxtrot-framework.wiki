# `\mysqli\resultado`
Gestor/iterador de resultados de consultas a la base de datos.

Extiende: [`\datos\resultado`](phpdoc-datos-resultado)

## Propiedades

### `variables`
**Tipo:** `array`  
Almacena el índice dentro de `$asignaciones` donde está almacenado el valor de cada variable.

### `asignaciones`
**Tipo:** `array`  
Valores asignados a la consulta preparada.

## Métodos

### `establecer($r)`
Establece el objeto resultado con el que se va a trabajar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$r` | [`\mysqli_result`](phpdoc-mysqli-result) |  |  |  |


**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)

### `establecerStmt($r)`
Establece la sentencia con la que se va a trabajar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$r` | [`\mysqli_stmt`](phpdoc-mysqli-stmt) |  |  |  |


**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)

### `liberar()`
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)  
Destruye el resultado o la sentencia preparada.

### `obtenerStmt()`
**Devuelve:** [`\mysqli_stmt`](phpdoc-mysqli-stmt)  
Devuelve la sentencia actual.

### `aObjeto()`
**Devuelve:** `object`|`null`  
Devuelve la fila actual como objeto y avanza el resultado.

### `aArray()`
**Devuelve:** `array`|`null`  
Devuelve la fila actual como arreglo asociativo y avanza el resultado.

### `campo($nombre)`
Devuelve el valor de un campo de la fila actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` |  |  |  |  |


**Devuelve:** `mixed`

### `irA($numero)`
Mueve el puntero al número de fila especificado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$numero` | `int` | Número de fila de destino. |  |  |


**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)

### `remover()`
**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)  
Remueve la última fila recuperada del set de resultados actual.

### `obtenerNumeroFilas()`
**Devuelve:** `int`  
Devuelve el número de filas en el resultado actual.

### `obtenerId()`
**Devuelve:** `int`  
Devuelve el ID insertado.

