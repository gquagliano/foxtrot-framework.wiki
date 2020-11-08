# `\resultado`
Gestor/iterador de resultados de consultas a la base de datos.

## Métodos

### `__destruct()`  


### `establecer($r)`
Establece el objeto resultado con el que se va a trabajar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$r` |  |  |  |  |



### `establecerStmt($r)`
Establece el objeto STMT con el que se va a trabajar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$r` |  |  |  |  |



### `aObjeto()`  
Devuelve la fila actual como objeto y avanza el resultado.

### `aArray()`  
Devuelve la fila actual como arreglo asociativo y avanza el resultado.

### `campo($nombre)`
Devuelve el valor de un campo de la fila actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` |  |  |  |  |



### `irA($numero)`
Mueve el puntero al número de fila especificado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$numero` |  |  |  |  |



### `primero()`  
Mueve el puntero al primer resultado.

### `siguiente()`  
Devuelve la fila actual como objeto y avanza el resultado (alias de aObjeto().)

### `obtenerNumeroFilas()`  
Devuelve el número de filas en el resultado actual.

