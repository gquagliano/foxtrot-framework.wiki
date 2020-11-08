# `expresion`
Intérprete de expresiones (Versión provisoria simplificada).

## Parámetros del constructor
### `expresion(expr)`
Intérprete de expresiones (Versión provisoria simplificada).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `expr` |  |  |  |  |




## Métodos

### `establecerVariables(obj)`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` |  |  |  |  |



### `establecerFunciones(obj)`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` |  |  |  |  |



### `obtenerVariables()`  


### `obtenerFunciones()`  


### `establecerExpresion(expr)`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `expr` |  |  |  |  |



### `ejecutar()`  


### `esExpresion(obj)`
Determina si un objeto es una expresión o no.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` |  |  |  |  |



### `contieneExpresion(obj)`
Determina si una cadena probablemente contiene expresiones o no.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` |  |  |  |  |



### `establecerVariablesGlobales(obj)`
Establece las variables que estarán siempre disponibles al utilizar expresion.evaluar().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto cuyas propiedades se corresponden con los nombres de variables. |  |  |



### `establecerFuncionesGlobales(obj)`
Establece las funciones que estarán siempre disponibles al utilizar expresion.evaluar().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto cuyas propiedades se corresponden con los nombres de funciones. |  |  |



### `evaluar(cadena)`
Busca y ejecuta todas las expresiones presentes en una cadena. Las llaves pueden escaparse con \{ \} para evitar que una expresión sea evaluada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cadena` |  |  |  |  |


**Devuelve:** `*` Cuando la cadena contenga una única expresión, el valor de retorno puede ser cualquier tipo resultante de la misma. Cuando se trate de una cadena con múltiples expresiones, el retorno siempre será una cadena con las expresiones reemplazadas por sus valores.

