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
Realiza las tareas de cierre y limpieza del objeto de resultados.  
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)

### `aObjeto()`
Devuelve la fila actual como objeto y avanza el resultado.  
**Devuelve:** `object`|`null`

### `aArray()`
Devuelve la fila actual como arreglo asociativo y avanza el resultado.  
**Devuelve:** `array`|`null`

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
Remueve la última fila recuperada del set de resultados actual.  
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)

### `obtenerNumeroFilas()`
Devuelve el número de filas en el resultado actual.  
**Devuelve:** `int`

### `obtenerId()`
Devuelve el ID insertado.  
**Devuelve:** `int`

### `primero()`
Devuelve el primer resultado, moviendo el puntero (vuelve al comienzo y avanza la posición al segundo resultado).  
**Devuelve:** `object`|`null`

### `rebobinar()`
Mueve el puntero al primer resultado (alias de `irA(0)`).  
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)

### `siguiente()`
Devuelve la fila actual como objeto y avanza el resultado (alias de `aObjeto()`.)  
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)

