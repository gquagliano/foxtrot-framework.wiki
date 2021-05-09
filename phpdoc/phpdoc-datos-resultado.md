# `\datos\resultado`
Interfaz del gestor/iterador de resultados de consultas.

## Métodos

### `establecer($r)`
Establece el objeto resultado con el que se va a trabajar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$r` | `mixed` |  |  |  |


**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)

### `liberar()`
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)  
Realiza las tareas de cierre y limpieza del objeto de resultados.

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


**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)

### `remover()`
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)  
Remueve la última fila recuperada del set de resultados actual.

### `obtenerNumeroFilas()`
**Devuelve:** `int`  
Devuelve el número de filas en el resultado actual.

### `obtenerId()`
**Devuelve:** `int`  
Devuelve el ID insertado.

### `primero()`
**Devuelve:** `object`|`null`  
Devuelve el primer resultado, moviendo el puntero (vuelve al comienzo y avanza la posición al segundo resultado).

### `rebobinar()`
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)  
Mueve el puntero al primer resultado (alias de `irA(0)`).

### `siguiente()`
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)  
Devuelve la fila actual como objeto y avanza el resultado (alias de `aObjeto()`.)

