# `\idioma`
Clase de gestión del idioma.

## Métodos

### `establecerIdioma($idioma)` (estático)
Establece el idioma actual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$idioma` | `string` | Nombre del idioma. |  |  |

### `traducir($cadena)` (estático)
Traduce una cadena.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` | Cadena a traducir. |  |  |

**Devuelve:** `string`

### `__($cadena)`
Traduce una cadena. Alias de `idioma::traducir()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` | Cadena a traducir. |  |  |

**Devuelve:** `string`

