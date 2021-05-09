# `\mysqli\condicion`
Condición del constructor de consultas MySQL.

Extiende: [`\datos\condicion`](phpdoc-datos-condicion)

## Métodos

### `obtenerSql([$condicionPrevia,$incluirAlias])`
Devuelve el código SQL de la condición.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicionPrevia` | [`\datos\condicion`](phpdoc-datos-condicion) | Condición previa, o `null`. | Si | `null` |
| `$incluirAlias` | `bool` | Incluir los alias de campos en la salida. | Si | `true` |


**Devuelve:** `string`

