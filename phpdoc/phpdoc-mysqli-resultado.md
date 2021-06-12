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
Destruye el resultado o la sentencia preparada.  
**Devuelve:** [`\datos\resultado`](phpdoc-datos-resultado)

### `obtenerStmt()`
Devuelve la sentencia actual.  
**Devuelve:** [`\mysqli_stmt`](phpdoc-mysqli-stmt)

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

**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)

### `remover()`
Remueve la última fila recuperada del set de resultados actual.  
**Devuelve:** [`\mysqli\resultado`](phpdoc-mysqli-resultado)

### `obtenerNumeroFilas()`
Devuelve el número de filas en el resultado actual.  
**Devuelve:** `int`

### `obtenerId()`
Devuelve el ID insertado.  
**Devuelve:** `int`

