# `\cliente`
Gestor de comunicación servidor->cliente.

## Métodos

### `__construct([$controlador])`
Constructor.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$controlador` | `string` | Nombre del controlador. | Si | `null` |



### `establecerResponderCrudo([$activar])` (estático)
Activa o desactiva en envío de la respuesta sin procesar, en formato JSON. Cuando esta opción está desactivada, la respuesta se enviará de acuerdo al protocolo
de comunicación con el cliente de Foxtrot.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$activar` | `bool` | Activar o desactivar la opción. | Si | `true` |



### `establecerFormatearSalida([$activar])` (estático)
Activa o desactiva el formateo de la respuesta, para depuración, en las respuestas web.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$activar` | `bool` | Activar o desactivar la opción. | Si | `true` |



### `establecerAplicacion()`
**Devuelve:** [`\cliente`](phpdoc-cliente)  
Establece que la instancia del cliente es para comunicación, por defecto, con el controlador de aplicación.

### `responder($data)` (estático)
Envía una respuesta como texto plano al cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$data` | `mixed` | Datos a devolver. |  |  |



### `invocar($controlador,$metodo[,$args])` (estático)
Invoca un método del lado del cliente (solo como respuesta a solicitudes desde el cliente de Foxtrot).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$controlador` | `string` | Nombre del controlador (cliente). |  |  |
| `$metodo` | `string` | Nombre del método. |  |  |
| `$args` | `array`\|`object` | Argumentos. | Si | `null` |



### `invocarAplicacion($metodo[,$args])` (estático)
Invoca un método en el controlador JS de la aplicación (solo como respuesta a solicitudes desde el cliente de Foxtrot).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$metodo` | `string` | Nombre del método. |  |  |
| `$args` | `mixed` |  | Si | `null` |



### `irA($ruta)` (estático)
Realiza un redireccionamiento del lado del cliente (solo como respuesta a solicitudes desde el cliente de Foxtrot).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` | `string` | Ruta o URL de destino. |  |  |



### `descargar($url)` (estático)
Inicia la descarga de la URL especificada en el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$url` | `string` | URL a descargar. |  |  |



### `__call($nombre,$args)`
Redirige los llamados a métodos no definidos hacia el cliente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del método. |  |  |
| `$args` | `array` | Argumentos. |  |  |



