### `expresion`
Intérprete de expresiones (Versión provisoria simplificada).

##### Parámetros del constructor

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `expr` | `` |  |  | `` |


### Métodos

#### `establecerVariables`


| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `` |  |  | `` |

#### `establecerFunciones`


| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `` |  |  | `` |

#### `obtenerVariables`


#### `obtenerFunciones`


#### `establecerExpresion`


| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `expr` | `` |  |  | `` |

#### `ejecutar`


#### `esExpresion`
Determina si un objeto es una expresión o no.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `` |  |  | `` |

#### `contieneExpresion`
Determina si una cadena probablemente contiene expresiones o no.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `` |  |  | `` |

#### `establecerVariablesGlobales`
Establece las variables que estarán siempre disponibles al utilizar expresion.evaluar().

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto cuyas propiedades se corresponden con los nombres de variables. |  | `` |

#### `establecerFuncionesGlobales`
Establece las funciones que estarán siempre disponibles al utilizar expresion.evaluar().

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto cuyas propiedades se corresponden con los nombres de funciones. |  | `` |

#### `evaluar`
Busca y ejecuta todas las expresiones presentes en una cadena. Las llaves pueden escaparse con \{ \} para evitar que una expresión sea evaluada.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cadena` | `` |  |  | `` |

