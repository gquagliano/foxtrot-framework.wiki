# Funciones globales (PHP)

### `redir($uri[,$params])`
Realiza un redireccionamiento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$uri` | `string` | URI o URL. |  |  |
| `$params` | `array`\|`object` | Parámetros adicionales. Utilizando esta opción, se codificarán los valores y se tendrá en cuenta si la URL ya presenta o no parámetros. | Si | `null` |



### `h($cadena)`
Alias de htmlentites().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` |  |  |  |


**Devuelve:** `string`

### `uh($cadena)`
Alias de html_entity_decode().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` |  |  |  |


**Devuelve:** `string`

### `mime($ruta)`
Determina y devuelve el tipo MIME de un archivo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` | `string` | Ruta local. |  |  |


**Devuelve:** `string`

### `str_replace_array($arr,$cadena)`
Alias de str_replace() donde $arr es un array asociativo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$arr` | `array` | Array [buscar=>reemplazar]. |  |  |
| `$cadena` | `string` | Cadena de origen. |  |  |


**Devuelve:** `string`

### `minutosAHoras($min)`
Convierte el número de minutos en H:i.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$min` | `integer` | Minutos. Admite valores negativos. |  |  |


**Devuelve:** `string`

