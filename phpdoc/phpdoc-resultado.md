# `\resultado`
Gestor/iterador de resultados de consultas a la base de datos.

## Métodos

### `__destruct()`  


### `establecer($r)`
Establece el objeto resultado con el que se va a trabajar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$r` | [`mysqli_result`](phpdoc-mysqli-result) |  |  |  |


**Devuelve:** [`resultado`](phpdoc-resultado)

### `establecerStmt($r)`
Establece el objeto STMT con el que se va a trabajar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$r` | [`mysqli_stmt`](phpdoc-mysqli-stmt) |  |  |  |


**Devuelve:** [`resultado`](phpdoc-resultado)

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


**Devuelve:** [`resultado`](phpdoc-resultado)

### `primero()`
**Devuelve:** `object`|`null`  
Devuelve el primer resultado, moviendo el puntero (vuelve al comienzo y avanza la posición al segundo resultado).

### `rebobinar()`
**Devuelve:** [`resultado`](phpdoc-resultado)  
Mueve el puntero al primer resultado (alias de `irA(0)`).

### `siguiente()`
**Devuelve:** [`resultado`](phpdoc-resultado)  
Devuelve la fila actual como objeto y avanza el resultado (alias de `aObjeto()`.)

### `remover()`
**Devuelve:** [`resultado`](phpdoc-resultado)  
Remueve la última fila recuperada del set de resultados actual.

### `obtenerNumeroFilas()`
**Devuelve:** `int`  
Devuelve el número de filas en el resultado actual.

