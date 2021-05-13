# `\foxtrot`
Clase principal del sistema (prototipo).

## Métodos

### `__destruct()`  


### `destructor()` (estático)  


### `obtenerUrl()` (estático)  


### `url()` (estático)
**Devuelve:** `string`  
Alias de `obtenerUrl()`.

### `esCli()` (estático)
**Devuelve:** `bool`  
Devuelve true si la solicitud proviene de la línea de comandos.

### `esHttps()` (estático)  


### `establecerEnrutador($obj)` (estático)
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$obj` |  |  |  |  |



### `obtenerEnrutador()` (estático)  


### `establecerEnrutadorAplicacion($obj)` (estático)
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$obj` |  |  |  |  |



### `obtenerAplicacion()` (estático)
**Devuelve:** [`\aplicacion`](phpdoc-aplicacion)  
Devuelve la instancia de la clase de aplicación.

### `aplicacion()` (estático)
**Devuelve:** [`\aplicacion`](phpdoc-aplicacion)  
Alias de `obtenerAplicacion()`.

### `obtenerAplicacionPublica()` (estático)
**Devuelve:** [`\aplicacion`](phpdoc-aplicacion)  
Devuelve la instancia de la clase pública de aplicación.

### `publica()` (estático)
**Devuelve:** [`\aplicacion`](phpdoc-aplicacion)  
Alias de `obtenerAplicacionPublica()`.

### `obtenerJsonAplicacion()` (estático)
**Devuelve:** `object`  
Devuelve el objeto de parámetros de la aplicación ("JSON").

### `obtenerNombreAplicacion()` (estático)
**Devuelve:** `string`  
Devuelve el nombre de la aplicación.

### `definirConstantes()` (protegido, estático)  


### `definirConstantesAplicacion()` (protegido, estático)  


### `incluirArchivos()` (protegido, estático)  


### `cargarAplicacion([$aplicacion])` (estático)
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$aplicacion` |  |  | Si | `null` |



### `instanciarAplicacion()` (protegido, estático)  


### `fabricarEnrutador($enrutador,$uri,$params)` (estático)
Crea la instancia del enrutador. Devuelve la URI final, en caso de que haya sido removida la base (prefijo).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$enrutador` | `mixed` | Nombre del enrutador, array [base=>nombre] o función. |  |  |
| `$uri` | `string` | URI actual. |  |  |
| `$params` | `mixed` | Parámetros de la solicitud actual. |  |  |


**Devuelve:** `string`

### `obtenerSolicitud()` (protegido, estático)
**Devuelve:** `object`  
Devuelve un objeto `[uri,parametros]` con la URI actual y los parámetros de la solicitud, respectivamente.

### `inicializarEnrutador()` (protegido, estático)  
Prepara de enrutador para la ejecución.

### `inicializar([$aplicacion])` (estático)
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$aplicacion` |  |  | Si | `null` |



### `inicializarCli()` (estático)  
Inicializa el framework desde la línea de comandos.

### `error()` (estático)  


### `procesarConfiguracion()` (protegido, estático)  
Procesa los valores de configuración establecidos.

### `ejecutar()` (estático)  


### `detener()` (estático)  
Aborta la ejecución de la solicitud.

### `prepararUri($uri)` (estático)
Limpia una URI.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$uri` | `string` | Ruta a procesar. |  |  |


**Devuelve:** `string`

### `prepararNombreClase($nombre[,$comoCadena,$namespace])` (estático)
Valida y corrije un nombre de clase, devolviendo un objeto con las propiedades 'nombre' y 'espacio' con el nombre de la clase y el espacio
de nombres relativo respectivamente. Removerá caracteres inválidos y convertirá las barras y los nombres con guión (ejemplo:
`espacio/sub-espacio/consulta-producto` -> `[nombre=>consultaProducto,espacio=>\espacio\subEspacio\]`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre a procesar. |  |  |
| `$comoCadena` | `boolean` | Por defecto, el método devuelve un objeto `[nombre,espacio]`. Si `$comoCadena` es `true`, devolverá el espacio de nombre como cadena, sanitizado.  | Si | `false` |
| `$namespace` | `boolean` | Su es `true`, devolverá una cadena compatible con la sentencia `namespace` (sin `\` inicial ni final). | Si | `false` |


**Devuelve:** `object`|`string`

### `prepararNombreMetodo($nombre)` (estático)
Valida y corrije un nombre de método. Removerá caracteres inválidos y convertirá los nombres con guión (ejemplo: `consulta-producto` -> `consultaProducto`).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre a procesar. |  |  |


**Devuelve:** `string`

### `prepararComponenteEspacio($parte)` (estático)
Valida y corrije una cadena a utilizar en un espacio de nombres. Removerá caracteres inválidos y convertirá los nombres con guión (ejemplo: `consulta-producto` -> `consultaProducto`).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$parte` | `string` | Nombre a procesar. |  |  |


**Devuelve:** `string`

### `obtenerDatosClase($this,$base)` (estático)
Obtiene y devuelve el nombre, la ruta relativa y la clase a partir de una instancia de un objeto, o `null` si no corresponde.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$this` | `mixed` | Objeto a analizar. |  |  |
| `$base` | `string` | Espacio base relativo a `\aplicacion\nombreApl\`. |  |  |


**Devuelve:** `object`|`null`

### `obtenerBd()` (estático)
**Devuelve:** [`\datos\bd`](phpdoc-datos-bd)  
Devuelve la instancia de la clase \bd, creándola si es necesario.

### `bd()` (estático)
**Devuelve:** [`\datos\bd`](phpdoc-datos-bd)  
Alias de `obtenerBd()`.

### `obtenerModelos()` (estático)
**Devuelve:** `object[]`  
Devuelve el listado de las clases de modelo de datos cargadas. Cada elemento del listado es un objeto `[nombre,clase]`.

### `fabricarModelo($nombre[,$bd])` (estático)
Crea y deuvelve una instancia de un modelo de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del modelo a crear. |  |  |
| `$bd` | [`\datos\bd`](phpdoc-datos-bd) | Instancia de la base de datos. | Si | `null` |


**Devuelve:** [`\modelo`](phpdoc-modelo)

### `fabricarEntidad($nombre)` (estático)
Crea y deuvelve una instancia de una entidad del modelo de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre de la entidad a crear. |  |  |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `fabricarModeloPorEntidad($nombre[,$bd])` (estático)
Crea y deuvelve una instancia de un modelo de datos correspondiente a una entidad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre de la entidad cuyo modelo se desea crear. |  |  |
| `$bd` | [`\datos\bd`](phpdoc-datos-bd) | Instancia de la base de datos. | Si | `null` |


**Devuelve:** [`\modelo`](phpdoc-modelo)

### `fabricarModulo($nombre[,$publico])` (estático)
Crea y deuvelve una instancia de un módulo dado su nombre.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del módulo a crear. |  |  |
| `$publico` | `bool` | Determina si debe devolver la clase pública (true) o la clase privada (false). | Si | `false` |


**Devuelve:** [`\modulo`](phpdoc-modulo)

### `fabricarComponente($nombre[,$publico])` (estático)
Crea y deuvelve una instancia de un componente dado su nombre.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del componente a crear. |  |  |
| `$publico` | `bool` | Determina si debe devolver la clase pública (true) o la clase privada (false). | Si | `false` |


**Devuelve:** [`\modulo`](phpdoc-modulo)

### `fabricarControlador($nombre[,$publico])` (estático)
Crea y devuelve una instancia de un controlador dado su nombre.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del controlador a crear. |  |  |
| `$publico` | `bool` | Determina si debe devolver la clase pública (`true`) o privada (`false`). | Si | `false` |


**Devuelve:** [`\controlador`](phpdoc-controlador)

### `obtenerVista($nombre)` (estático)
Devuelve un objeto los parámetros y el cuerpo de una vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre de la vista. |  |  |


**Devuelve:** `object`

### `devolverVista($nombre)` (estático)
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` |  |  |  |  |



