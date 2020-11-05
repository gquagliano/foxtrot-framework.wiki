# `util`
Utilidades varias.

## Métodos

### `esIndefinido`
Determina si una expresión es indefinida o no.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `expr` | `*` | Expresión a evaluar. |  |  |


**Devuelve:** `boolean`

### `esCadena`
Determina si una expresión es una cadena.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `expr` | `*` | Expresión a evaluar. |  |  |


**Devuelve:** `boolean`

### `esArray`
Determina si un objeto es un array.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Objeto a evaluar. |  |  |


**Devuelve:** `boolean`

### `esObjeto`
Determina si un objeto es estrictamente un objeto (está definido y no es un array).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Objeto a evaluar. |  |  |


**Devuelve:** `boolean`

### `esComponente`
Determina si un objeto es un componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Objeto a evaluar. |  |  |


**Devuelve:** `boolean`

### `esExpresionRegular`
Determina si un valor es una expresión regular.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Valor a evaluar. |  |  |


**Devuelve:** `boolean`

### `esElemento`
Determina si un valor es un elemento del `DOM` (`Node` o `Element`).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Valor a evaluar. |  |  |


**Devuelve:** `boolean`

### `esListaDeElementos`
Determina si un valor es una lista de elementos del `DOM` (`NodeList` o `HTMLCollection`).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Valor a evaluar. |  |  |


**Devuelve:** `boolean`

### `obtenerPropiedad`
Busca una propiedad anidada dada su ruta separada por puntos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `objeto` | `Object` | Objeto. |  |  |
| `ruta` | `string` | Ruta a evaluar. |  |  |


**Devuelve:** `*`|`undefined`

### `cadenaAzar`
Genera y devuelve una cadena de caracteres al azar.  

**Devuelve:** `string`

### `trim`
Trim con expresión regular.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cadena` | `string` | Cadena. |  |  |
| `caracteres` | `string` | Caracteres (debe se compatible con expresiones regulares, escapando los caracteres necesarios). |  |  |


**Devuelve:** `string`

### `esObjetoVacio`
Determina si el valor dado es un objeto vacío.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Valor a evaluar. |  |  |


**Devuelve:** `boolean`

### `archivoADataUrl`
Convierte un archivo a una cadena (Data URL).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `archivo` | [`File`](jsdoc-file) | Archivo. |  |  |
| `retorno` | `function` | Función de retorno. |  |  |

### `azar`
Devuelve un entero aleatoreo en el rango dado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `min` | `number` | Mínimo. |  |  |
| `max` | `number` | Máximo. |  |  |


**Devuelve:** `number`

### `nombreDirectorio`
Devuelve el directorio donde se encuentra el archivo especificado. Siempre incluye `/` al final.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Ruta a analizar. |  |  |


**Devuelve:** `string`

### `hexARgba`
Dado un color en hexagesimal en formato `#RRGGBB`, `#RRGGBBAA`, `#RGB` o `#RGBA`, devuelve un objeto con sus componentes RGB y Alpha.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `hex` |  |  |  |  |

### `hexARgb`
Dado un color en hexagesimal en formato `#RRGGBB`, `#RRGGBBAA`, `#RGB` o `#RGBA`, devuelve un objeto con sus componentes RGB y Alpha.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `hex` |  |  |  |  |

### `rgbaAString`
Convierte y devuelve la representación CSS del color.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `color` |  |  |  |  |

### `separarUnaVez`
Separa la cadena por el delimitador solo una vez, aunque el delimitador vuelva a aparecer posteriormente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cadena` |  |  |  |  |
| `delimitador` |  |  |  |  |

### `separarGrupos`
Divide una cadena por dos delimitadores (comienzo y fin) siempre y cuando estén emparejados y no estén escapados (no tiene en cuenta la presencia de comillas).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `delimitadorComienzo` |  |  |  |  |
| `delimitadorFinal` |  |  |  |  |
| `cadena` |  |  |  |  |
| `escape` |  |  |  |  |

### `procesarValores`
Procesa una cadena o un array de cadenas y los convierte a sus tipos correspondientes.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `data` |  |  |  |  |

### `validarEmail`
Valida una dirección de email.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `nl2br`
Convierte los saltos de línea en `<br>`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `t` |  |  |  |  |

### `periodo`
Genera la descripción de un período de tiempo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |
| `format` |  |  |  |  |

### `tamanoArchivo`
Convierte bytes a formato legible.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `bytes` |  |  |  |  |
| `si` |  |  |  |  |

### `completarIzquierda`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `str` |  |  |  |  |
| `len` |  |  |  |  |
| `pad` |  |  |  |  |

### `completarDerecha`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `str` |  |  |  |  |
| `len` |  |  |  |  |
| `pad` |  |  |  |  |

### `minutosAHoras`
Convierte una cantidad de minutos (entero) a `horas:minutos`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `q` |  |  |  |  |
| `str` |  |  |  |  |

### `horasAMinutos`
Convierte una hora (string con formato `horas:minutos`) a un entero representando la cantidad de minutos correspondiente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `q` |  |  |  |  |

### `horasAMinutosUtc`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `q` |  |  |  |  |

### `horasASegundos`
Convierte una hora (string con formato `horas:minutos`) a un entero representando la cantidad de segundos correspondientes.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `q` |  |  |  |  |

### `horasASegundosUtc`
Convierte una hora (string con formato `horas:minutos`) a un entero representando la cantidad de segundos correspondientes. Convierte
la salida a UTC según la zona horaria actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `q` |  |  |  |  |

### `segundosAHoras`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `segundosAHorasUtc`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `epochAMinutos`
Obtiene la cantidad de minutos desde las 0:00 de la fecha epoch especificada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `q` |  |  |  |  |

### `epochAFecha`
Convierte una fecha epoch (UTC) a un objeto Date.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `diasEntre`
Devuelve la cantidad de días transcurridos entre dos fechas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` |  |  |  |  |
| `b` |  |  |  |  |

### `obtenerSegundosZonaHoraria`
Devuelve la diferencia UTC en segundos.  
### `fecha`
Convierte una fecha a string. La salida será UTC.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `d` |  |  |  |  |
| `f` |  |  |  |  |

### `fechaHora`
Convierte una fecha a cadena, incluyendo horas y minutos. La salida será UTC. Esta función es alias de `this.dateToString(v,f)` con distinto valor predeterminado para `f`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |
| `f` |  |  |  |  |

### `fechaLocal`
Convierte una fecha a cadena. La salida se convertirá a hora local.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `d` |  |  |  |  |
| `f` |  |  |  |  |

### `fechaHoraLocal`
Convierte una fecha a string, incluyendo horas y minutos. La salida se convertirá a hora local. Esta función es alias de `this.dateToStringLocal(v,f)` con distinto valor predeterminado para `f`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |
| `f` |  |  |  |  |

### `cadenaAFecha`
Convierte un string representando una fecha en formato `d/m/Y H:i:s` o `Y-m-d H:i:s` a un objeto `Date`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `cadenaAEpoch`
Convierte un string representando una fecha en formato `d/m/Y H:i:s` (se asume UTC) a tiempo epoch.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `convertirAFecha`
Convierte una fecha a un objeto `Date`, autodetectando su formato.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `convertirAEpoch`
Convierte una fecha a tiempo epoch, autodetectando su formato.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `fechaAEpoch`
Convierte un objeto Date a tiempo epoch (UTC).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `d` |  |  |  |  |

### `epoch`
Devuelve el tiempo epoch actual (UTC).  
### `epochLocal`
Devuelve el tiempo epoch actual (zona local).  
### `epochAUtc`
Convierte un epoch local a UTC.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `epochALocal`
Convierte un epoch UTC a local.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |

### `medianoche`
Devuelve un objeto `Date` a las 0:00 (local) del día de la fecha especificada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `d` |  |  |  |  |

### `formatoNumero`
Trunca y formatea a string un número a la cantidad de decimales.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |
| `decimalPlaces` |  |  |  |  |

### `redondear`
Trunca un número a la cantidad de decimales manteniendo el tipo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `v` |  |  |  |  |
| `decimalPlaces` |  |  |  |  |

### `recorrerSinRecursion`
Recorre un array de objetos multidimensional sin recursión (utilizando una pila) para mayor eficiencia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `arr` |  |  |  |  |
| `prop` |  |  |  |  |
| `fn` |  |  |  |  |
| `afterFn` |  |  |  |  |
| `par` |  |  |  |  |

### `buscar`
Permite buscar un elemento de un array de objetos comparando por una propiedad determinada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `arr` |  |  |  |  |
| `prop` |  |  |  |  |
| `val` |  |  |  |  |
| `returnIndex` |  |  |  |  |

