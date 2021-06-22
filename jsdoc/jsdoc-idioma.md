# `idioma`


## Métodos

### `registrarIdioma(nombre,funcion)`
Registra una definición de idiomas.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del idioma. |  |  |
| `funcion` | `function` | Función. |  |  |

**Devuelve:** [`idioma`](jsdoc-idioma)

### `establecerIdioma(idioma)`
Establece el idioma de la aplicación y, en modo de edición, del gestor y el editor.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `idioma` | `string` | Nombre del idioma. |  |  |

**Devuelve:** [`idioma`](jsdoc-idioma)

### `inicializar()`
Inicializa la traducción.  
**Devuelve:** [`idioma`](jsdoc-idioma)

### `traducir(cadena)`
Traduce una cadena.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cadena` | `string` | Cadena. |  |  |

**Devuelve:** `string`

### `obtenerFuncion()`
Devuelve la función de traducción.  
**Devuelve:** `function`

