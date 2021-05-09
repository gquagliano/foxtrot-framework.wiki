# `\datos\constructor`
Interfaz de los constructores de consultas.

## Métodos

### `fabricarCondicion()`
**Devuelve:** [`\datos\condicion`](phpdoc-datos-condicion)  
Devuelve la instancia de una nueva condición.

### `fabricarRelacion()`
**Devuelve:** [`\datos\relacion`](phpdoc-datos-relacion)  
Devuelve la instancia de una nueva relación.

### `construirConsulta($operacion)`
Construye la consulta a partir de la configuración actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` | `int` | Operación a realizar (ver constantes `constructor::operacion...`). |  |  |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `obtenerCampos()`
**Devuelve:** `array`  
Devuelve los campos a seleccionar, insertar o actualizar.

### `obtenerConsulta()`
**Devuelve:** `object`  
Devuelve los parámetros de la consulta construida.

### `seleccionarCampo($aliasEsquema,$nombre[,$aliasCampo])`
Agrega un campo a seleccionar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$aliasEsquema` | `string` | Alias del esquema. |  |  |
| `$nombre` | `string` | Nombre del campo. |  |  |
| `$aliasCampo` | `string` | Alias del campo. | Si | `null` |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `seleccionarSql($sql)`
Agrega un fragmento SQL en la selección.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$sql` | `string` | Código SQL. |  |  |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `asignarCampo($nombre,$valor[,$tipo])`
Establece la asignación de un campo para consultas de inserción o actualización.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del campo. |  |  |
| `$valor` | `mixed` | Valor. |  |  |
| `$tipo` | `int` | Tipo del valor (ver constantes `constructor::tipo....`). Opcional; si se omite, se estimará el tipo automáticamente. | Si | `null` |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `establecerEsquema($nombre[,$alias])`
Establece el esquema (tabla).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre. |  |  |
| `$alias` | `string` | Alias. | Si | `null` |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `agregarCondicion($condicion)`
Agrega una condición.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | [`\datos\condicion`](phpdoc-datos-condicion) | Condición. |  |  |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `agregarRelacion($relacion)`
Agrega una relación.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$relacion` | [`\datos\relacion`](phpdoc-datos-relacion) | Relación. |  |  |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `obtenerRelaciones()`
**Devuelve:** `array`  
Devuelve las relaciones.

### `obtenerCondiciones()`
**Devuelve:** `array`  
Devuelve las condiciones.

### `establecerLimite($origen[,$cantidad])`
Establece el límite.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$origen` | `int`\|`null` | Orígen o registro inicial, comenzando de `0`. Si es `null`, se mantendrá cualquier valor previamente asignado. |  |  |
| `$cantidad` | `int`\|`null` | Cantidad de registros. Si es `null`, se mantendrá cualquier valor previamente asignado. | Si | `null` |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `establecerOrden($campo,$sentido)`
Establece el ordenamiento de la selección.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Nombre del campo. |  |  |
| `$sentido` | `string` | Sentido (`'asc'` o `'desc'`). |  |  |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

### `establecerAgrupamiento($campo)`
Establece el agrupamiento (`GROUP BY`).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Nombre del campo. |  |  |


**Devuelve:** [`\datos\constructor`](phpdoc-datos-constructor)

