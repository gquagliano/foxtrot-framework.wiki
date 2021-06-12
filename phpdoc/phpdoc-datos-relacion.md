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
Devuelve el código SQL de la relación.  
**Devuelve:** `string`

### `obtenerTipo()`
Devuelve el tipo de relación.  
### `obtenerEsquema()`
Devuelve el nombre del esquema (tabla) foráneo.  
**Devuelve:** `string`

### `obtenerAlias()`
Devuelve el alias.  
**Devuelve:** `string`

### `obtenerCondicion()`
Devuelve la condición.  
**Devuelve:** [`\datos\condicion`](phpdoc-datos-condicion)

