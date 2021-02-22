# `\entidad`
Clase base de los repositorios del modelo de datos.

## Propiedades

### `tipoModelo` (protegido, estático)
**Tipo:** `string`  
Tipo del modelo de datos (asignar `modelo::class`).

### `omitirFechas` (estático)
**Tipo:** `bool`  
Establecer a `true` para omitir la creación y el mantenimiento de los campos de fecha.

### `nombreModelo` (protegido, estático)
**Tipo:** `string`  
Nombre del modelo. Se utiliza para generar un modelo en blanco en tiempo de ejecución cuando la clase concreta
del modelo no existe. Es ignorado si `$tipoModelo` está definido.

### `aplicacion` (protegido)
**Tipo:** [`\aplicacion`](phpdoc-aplicacion)  
Instancia de la clase privada de la aplicación.

### `id`
**Tipo:** `int`  
ID.

### `e`
**Tipo:** `int`  
Baja lógica (`1` = Registro *e*liminado).

### `fecha_alta`
**Tipo:** `int`  
Fecha de alta, en tiempo Epoch.

### `fecha_actualizacion`
**Tipo:** `int`  
Fecha de alta, en tiempo Epoch.

### `fecha_baja`
**Tipo:** `int`  
Fecha de alta, en tiempo Epoch.

## Métodos

### `__construct([$valores])`
Constructor.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object`\|`array` | Valores a asignar en las propiedades de la instancia. **Importante:** Los valores son asignados mediante `establecerValores()`. Utilizá `(new entidad)->establecerValoresPublicos($valores)` si el objeto proviene del cliente. | Si | `null` |



### `establecerValores($valores[,$publicos])`
Asigna los elementos o propiedades en las propiedades de esta instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object`\|`array` | Valores a asignar en las propiedades de la instancia. |  |  |
| `$publicos` | `boolean` | Filtrar el objeto manteniendo solo los valores públicos. | Si | `false` |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `establecerValoresPublicos($valores)`
Asigna los elementos o propiedades provistos en las propiedades de esta instancia que cuenten con la etiqueta @publico. Cuando se reciban datos desde el cliente,
debe utilizarse este método en lugar de `establecerValores()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object`\|`array` | Valores a asignar en las propiedades de esta instancia. |  |  |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `procesarValores()`
**Devuelve:** [`\entidad`](phpdoc-entidad)  
Método para sobreescribir a ser invocado tras asignarse las propiedades de la instancia, a fin de realizar cualquier postproceso que requiera
la entidad concreta.  
En caso de sobreescribir el método, generalmente *debe* invocarse `parent::procesarValores()`.

### `prepararValores($operacion)`
Método para sobreescribir a ser invocado previo a almacenarse los valores de la instancia, a fin de realizar cualquier preproceso que requiera
la entidad concreta.  
En caso de sobreescribir el método, generalmente *debe* invocarse `parent::prepararValores($operacion)`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` | `string` | Operación en curso: `insertar` o `actualizar` |  |  |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `fabricarModelo([$bd])` (estático)
Fabrica y devuelve una instancia del modelo o repositorio de este tipo de entidades.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$bd` | [`\bd`](phpdoc-bd) | Instancia de la interfaz de la base de datos (por defecto, se utilizará la conexión abierta, no se iniciará una nueva instancia). | Si | `null` |


**Devuelve:** [`\modelo`](phpdoc-modelo)

### `obtenerNombreModelo()` (estático)
**Devuelve:** `string`  
Devuelve el nombre del modelo de datos. Cuando exista el modelo concreto, devolverá el nombre completo de la clase (con espacio de nombres).

### `obtenerObjeto([$incluirOcultos])`
Devuelve un objeto estándar con los valores de la instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$incluirOcultos` | `bool` | Si es `false`, se omitirán los campos ocultos (`@oculto`) y privados (`@privado`). | Si | `false` |


**Devuelve:** `object`

### `filtrarObjeto([$campos,$excluir])`
Similar a `obtenerObjeto()`, devuelve un objeto estándar con los valores de la instancia pero incluyendo únicamente con las propiedades especificadas, sin tener en cuenta
si los campos son ocultos o privados.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campos` | `mixed[]` | Listado de campos a incluir. Pueden utilizarse elementos asociativos para campos relacionales, por ejemplo: `['nombre','apellido','ciudad'=>['nombre','provincia']]`. | Si | `null` |
| `$excluir` | `mixed[]` | Listado de campos a excluir. Para utilizar esta opción, `$campos` debe ser `null` (se incluirán todos los campos *excepto* los especificados). Pueden utilizarse elementos asociativos para campos relacionales. | Si | `null` |


**Devuelve:** `object`

### `fabricarModeloCampo($campo)` (protegido)
Fabrica el modelo correspondiente a un campo relacional. Método de uso interno (no realiza validaciones).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `object` | Campo. |  |  |


**Devuelve:** [`\modelo`](phpdoc-modelo)

### `procesarRelaciones($campos)`
Procesa los campos relacionales que no hayan sido asignados.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `...$campos` | `array` | Nombres de los campos a procesar. Si se omite, se procesarán todos aquellos campos relacionales sin asignar. |  |  |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `procesarAscendencia([$nombreCampo])`
Procesa una cadena de relaciones recursivamente desde la instancia actual en forma ascendente. Este método sirve para procesar explícitamente relaciones
recursivas, las cuales son omitidas por el modelo ante el riesgo de una relación cíclica infinita, o relaciones no recursivas pero donde todos los modelos
compartan el mismo nombre de campo para la relación padre-hijo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombreCampo` | `string` | Nombre del campo relacional. | Si | `'superior'` |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `procesarDescendencia($nombreCampo[,$orden,$destino])`
Procesa una cadena de relaciones recursivamente desde la instancia actual en forma descendente. Este método sirve para procesar explícitamente relaciones
recursivas, las cuales son omitidas por el modelo ante el riesgo de una relación cíclica infinita, o relaciones no recursivas pero donde todos los modelos
compartan el mismo nombre de campo para la relación padre-hijo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombreCampo` | `string` | Nombre del campo relacional. |  |  |
| `$orden` | `string` | Ordenamiento del listado. | Si | `'`id` asc'` |
| `$destino` | `string` | Nombre de una propiedad donde almacenar el resultado. No es necesario que sea un campo. | Si | `null` |


**Devuelve:** `array`

### `obtenerRuta([$campo,$asignar,$comoCadena,$titulo,$union])`
Devuelve la ruta ascendente de relaciones hacia la instancia actual.Este método sirve para procesar explícitamente relaciones recursivas, las cuales son
omitidas por el modelo ante el riesgo de una relación cíclica infinita, o relaciones no recursivas pero donde todos los modelos compartan el mismo nombre de
campo para la relación padre-hijo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Nombre del campo relacional. | Si | `'superior'` |
| `$asignar` | `string` | Nombre de la propiedad donde asignar el resultado. | Si | `null` |
| `$comoCadena` | `bool` | Si es `true` devolverá una cadena; en caso contrario, un array de entidades. | Si | `false` |
| `$titulo` | `callable`\|`string` | Si `$comoCadena` es `true`, propiedad a utilizar como título de cada parte de la ruta o función que devuelva el mismo dados la entidad y el nivel como parámetros. | Si | `'titulo'` |
| `$union` | `string` | Si `$comoCadena` es `true`, especifica el caracter a utilizar como separador de títulos. | Si | `' › '` |


**Devuelve:** `string`|`array`

### `obtenerCampos()` (estático)
**Devuelve:** `object` Objeto nombre->parametros.  
Devuelve el listado de campos con la configuración de cada uno.

