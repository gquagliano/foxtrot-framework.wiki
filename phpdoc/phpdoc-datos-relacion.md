# `\datos\relacion`
Interfaz de las relaciones del constructor de consultas.

## Métodos

### `establecer($tipo,$esquemaForaneo,$alias,$condicion)`
Establece los parámetros de la relación.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$tipo` | `int` | Tipo de relación, `relacion::izquierda` (`LEFT JOIN`), `relacion::derecha` (`RIGHT JOIN`), `relacion::interior` (`INNER JOIN`). |  |  |
| `$esquemaForaneo` | `string` | Nombre del esquema (tabla) foráneo. |  |  |
| `$alias` | `string` | Alias del esquema (tabla) foráneo. |  |  |
| `$condicion` | [`\datos\condicion`](phpdoc-datos-condicion) | Condición (`ON ...`). |  |  |


**Devuelve:** [`\datos\relacion`](phpdoc-datos-relacion)

### `obtenerSql()`
**Devuelve:** `string`  
Devuelve el código SQL de la relación.

### `obtenerTipo()`  
Devuelve el tipo de relación.

### `obtenerEsquema()`
**Devuelve:** `string`  
Devuelve el nombre del esquema (tabla) foráneo.

### `obtenerAlias()`
**Devuelve:** `string`  
Devuelve el alias.

### `obtenerCondicion()`
**Devuelve:** [`\datos\condicion`](phpdoc-datos-condicion)  
Devuelve la condición.

