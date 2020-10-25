## `\solicitud`
Clase base de los tipos de solicitudes.

### Métodos

### `__construct`
Constructor.

| Parámetro | Tipo | Descripción | Opcional | Valor predeterminado |
|--|--|--|--|--|
| $enrutador |  |  |  |  |
| $url |  |  |  |  |
| $parametros | object | Parámetros de la solicitud. |  |  |

### `obtenerTipo`
Devuelve el nombre del tipo de solicitud.

### `ejecutar`
Ejecuta la solicitud.

### `ejecutarMetodo`
Intenta ejecutar el método en el objeto especificado.

| Parámetro | Tipo | Descripción | Opcional | Valor predeterminado |
|--|--|--|--|--|
| $obj | object | Instancia. |  |  |
| $metodo | string | Nombre del método. Si es nulo, utilizará el parámetro __m de la solicitud. | Si | null |
| $params |  |  | Si | null |

### `error`
Establece que la solicitud es errónea.

### `es` (estático)
Determina si los parámetros dados a una solicitud de este tipo.

| Parámetro | Tipo | Descripción | Opcional | Valor predeterminado |
|--|--|--|--|--|
| $url | string | URL |  |  |
| $parametros | object | Parámetros de la solicitud. |  |  |

