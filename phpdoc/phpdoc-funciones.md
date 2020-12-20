# Funciones globales (PHP)

### `redir($uri[,$params])`
Realiza un redireccionamiento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$uri` | `string` | URI o URL. |  |  |
| `$params` | `array`\|`object` | Parámetros adicionales. Utilizando esta opción, se codificarán los valores y se tendrá en cuenta si la URL ya presenta o no parámetros. | Si | `null` |



### `h($cadena)`
Alias de `htmlentites()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` |  |  |  |


**Devuelve:** `string`

### `uh($cadena)`
Alias de `html_entity_decode()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` |  |  |  |


**Devuelve:** `string`

### `str_replace_array($arr,$cadena)`
Equivalente a `str_replace()` utilizando un array asociativo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$arr` | `array` | Array [buscar=>reemplazar]. |  |  |
| `$cadena` | `string` | Cadena de origen. |  |  |


**Devuelve:** `string`

### `preg_replace_array($arr,$cadena)`
Equivalente a `preg_replace()` utilizando un array asociativo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$arr` | `array` | Array [expresión=>reemplazar]. |  |  |
| `$cadena` | `string` | Cadena de origen. |  |  |


**Devuelve:** `string`

