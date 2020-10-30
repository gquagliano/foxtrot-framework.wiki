### `\modelo`
Clase base de los repositorios del modelo de datos.

### Métodos

#### `__construct`


| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$bd` |  |  | Si | `null` |

#### `fabricarEntidad`
Crea y devuelve una instancia de la entidad de este modelo.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$fila` |  |  | Si | `null` |

#### `obtenerNombreTabla`
Devuelve el nombre de la tabla.

**Devuelve:** `string`

#### `obtenerNombre`
Devuelve el nombre del modelo.

**Devuelve:** `string`

#### `singular`
Devuelve el nombre de las entidades.

**Devuelve:** `string`

#### `fabricarModelo` (estático)
Crea y devuelve una instancia del modelo especificado.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modelo` |  |  |  |  |
| `$bd` |  |  | Si | `null` |

#### `cargarEstructura` (protegido)
Carga la configuración desde los metadatos de la clase de la entidad.

#### `obtenerCampos`
Devuelve los campos de las entidades de este modelo.

#### `reiniciar`
Reinicia el repositorio.

#### `obtenerUltimaConsulta`
Devuelve el código de la última consulta realizada.

#### `mostrarSql` (protegido)
Devuelve la última consulta SQL ejecutada en formato para exportar.

**Devuelve:** `string`

#### `obtenerId`
Devuelve el ID de la entidad. Tras la inserción de una fila, será el último ID insertado.

**Devuelve:** `int`|`null`

#### `id`
Alias de obtenerId().

**Devuelve:** `int`|`null`

#### `seleccionar`
Establece los campos a seleccionar.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `...$campos` |  |  |  |  |

#### `establecerAlias`
Establece el alias para la próxima consulta.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$alias` |  |  |  |  |

#### `relacionar`
Establece una relación con otro modelo, dado su nombre, clase o instancia. Pueden insertarse parámetros adicionales en la condición con el formato :nombre.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` |  |  |  |  |
| `$tipo` |  |  |  |  |
| `$modelo` |  |  |  |  |
| `$alias` |  |  |  |  |
| `$condicion` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |

#### `relacionarUnoAUno`
Establece una relación 1:1 con otro modelo, dado su nombre, clase o instancia. Pueden insertarse parámetros adicionales en la condición con el formato :nombre.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` |  |  |  |  |
| `$modelo` |  |  |  |  |
| `$alias` |  |  |  |  |
| `$condicion` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |

#### `relacionarUnoAUnoNulo`
Establece una relación 1:0 con otro modelo, dado su nombre, clase o instancia. Pueden insertarse parámetros adicionales en la condición con el formato :nombre.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` |  |  |  |  |
| `$modelo` |  |  |  |  |
| `$alias` |  |  |  |  |
| `$condicion` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |

#### `relacionarUnoAMuchos`
Establece una relación 1:n con otro modelo, dado su nombre, clase o instancia. Pueden insertarse parámetros adicionales en la condición con el formato :nombre.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` |  |  |  |  |
| `$modelo` |  |  |  |  |
| `$alias` |  |  |  |  |
| `$condicion` |  |  |  |  |
| `$parametros` |  |  | Si | `null` |

#### `omitirRelaciones`
Omite los campos relacionales.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `...$campos` |  |  |  |  |

#### `omitirRelacionesUnoAMuchos`
Omite solo las relaciones 1:n.

#### `incluirOcultos`
Incluye los valores de campos ocultos en la próxima consulta.

**Devuelve:** [`\modelo`](phpdoc-modelo)

#### `excluirOcultos`
Excluye los valores de campos ocultos en la próxima consulta.

**Devuelve:** [`\modelo`](phpdoc-modelo)

#### `seleccionarEliminados`
Permite que se seleccionen registros eliminados en la próxima consulta.

#### `procesarRelaciones`
Procesa los campos relacionados sobre la instancia especificada luego de haber realizado una consulta con las relaciones desactivadas, o cuando la entidad tenga
campos con @omitir.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$item` | [`\entidad`](phpdoc-entidad) | Item a procesar. |  |  |
| `$procesarOmitidos` | `bool` | Procesar los campos con @omitir. | Si | `true` |
| `$procesar1n` | `bool` | Procesar las relaciones 1:n. | Si | `true` |

**Devuelve:** [`\modelo`](phpdoc-modelo)

#### `donde`
Agrega una condición.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Instancia de la entidad cuyos campos se utilizarán como filtro. |  |  |
| `$parametros` |  |  | Si | `null` |

#### `dondeComparar`
Agrega una condición.

##### Sobrecarga 1
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Nombre del campo a filtrar. |  |  |
| `$operador` | `string` | Operador, como cadena ('<','<=','<>','>','>=','like'). |  |  |
| `$valor` | `mixed` | Valor a evaluar. | Si | `null` |

##### Sobrecarga 2
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Array campo=>valor a utilizar como filtro. |  |  |
| `$operador` | `string` | Operador, como cadena ('<','<=','<>','>','>=','like'). |  |  |
| `$valor` | `mixed` | Valor a evaluar. | Si | `null` |

##### Sobrecarga 3
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Instancia de la entidad cuyos campos se utilizarán como filtro. |  |  |
| `$operador` | `string` | Operador, como cadena ('<','<=','<>','>','>=','like'). |  |  |
| `$valor` | `mixed` | Valor a evaluar. | Si | `null` |

#### `oDonde`
Agrega una condición OR.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Instancia de la entidad cuyos campos se utilizarán como filtro. |  |  |
| `$parametros` |  |  | Si | `null` |

#### `oDondeComparar`
Agrega una condición.

##### Sobrecarga 1
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Nombre del campo a filtrar. |  |  |
| `$operador` | `string` | Operador, como cadena ('<','<=','<>','>','>=','like'). |  |  |
| `$valor` | `mixed` | Valor a evaluar. | Si | `null` |

##### Sobrecarga 2
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Array campo=>valor a utilizar como filtro. |  |  |
| `$operador` | `string` | Operador, como cadena ('<','<=','<>','>','>=','like'). |  |  |
| `$valor` | `mixed` | Valor a evaluar. | Si | `null` |

##### Sobrecarga 3
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Instancia de la entidad cuyos campos se utilizarán como filtro. |  |  |
| `$operador` | `string` | Operador, como cadena ('<','<=','<>','>','>=','like'). |  |  |
| `$valor` | `mixed` | Valor a evaluar. | Si | `null` |

#### `dondeEn`
Agrega una condición IN().

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valores` | `array` | Listado de valores posibles. |  |  |

#### `dondeNoEn`
Agrega una condición NOT IN() (negado).

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valores` | `array` | Listado de valores a excluir. |  |  |

#### `oDondeEn`
Agrega una condición OR IN().

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valores` | `array` | Listado de valores posibles. |  |  |

#### `oDondeNoEn`
Agrega una condición OR NOT IN() (negado).

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valores` | `array` | Listado de valores a excluir. |  |  |

#### `dondeComo`
Agrega una condición LIKE.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valor` | `array` | Valor a evaluar. |  |  |

#### `dondeNoComo`
Agrega una condición NOT LIKE (negado).

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valor` | `array` | Valor a evaluar. |  |  |

#### `oDondeComo`
Agrega una condición OR LIKE.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valor` | `array` | Valor a evaluar. |  |  |

#### `oDondeNoComo`
Agrega una condición OR NOT LIKE (negado).

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo. |  |  |
| `$valor` | `array` | Valor a evaluar. |  |  |

#### `agrupadoPor`
Establece el o los campos por los cuales se agruparán los

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `...$campos` |  |  |  |  |

#### `teniendo`
Establece la condición HAVING.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` | `object` | Instancia de la entidad cuyos campos se utilizarán como filtro. |  |  |
| `$parametros` |  |  | Si | `null` |

#### `generarCondicion` (protegido)
Genera un objeto representando intermanente una condición a partir de cualquera de los tres formatos que admiten donde() y teniendo().

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$condicion` |  |  |  |  |
| `$parametros` |  |  |  |  |
| `$union` |  |  | Si | `'and'` |
| `$operador` |  |  | Si | `'='` |

#### `limite`
Establece el límite.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$limite` |  |  |  |  |
| `$cantidad` |  |  |  |  |

#### `paginacion`
Establece la paginación.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cantidad` |  |  |  |  |
| `$pagina` |  |  | Si | `1` |

#### `ordenadoPor`
Establece el ordenamiento. Puede invocarse múltiples veces para establecer múltiples columnas de ordenamiento.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Campo o expresión. |  |  |
| `$orden` | `string` | Orden ascendente o descendente. Omitir si se establece una expresión en $campo. | Si | `null` |

#### `establecerValores`
Establece los valores a guardar. En una segunda llamada a este método con un objeto o array, se asignarán los valores a la entidad establecida previamente. Especificar
una entidad siempre sobreescribirá la entidad previamente asignada.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$objeto` | `object`\|`array`\|[`\entidad`](phpdoc-entidad) | Entidad u objeto o array [propiedad=>valor]. |  |  |

**Devuelve:** [`\modelo`](phpdoc-modelo)

#### `establecerValor`
Establece un valor a guardar.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$propiedad` | `string` | Nombre de la propiedad. |  |  |
| `$valor` | `mixed` | Valor a asignar. |  |  |

**Devuelve:** [`\modelo`](phpdoc-modelo)

#### `establecerValoresPublicos`
Crea una nueva entidad, asignando los valores provistos mediante entidad::establecerValoresPublicos(), y la asigna a los valores para la próxima consulta.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object`\|`array` | Valores a asignar. |  |  |

**Devuelve:** [`\modelo`](phpdoc-modelo)

#### `obtenerEntidad`
Devuelve los valores establecidos para guardar, que pueden haber sido actualizados tras la última consulta (por ejemplo, los IDs tras una inserción.)

#### `prepararConsulta`
Prepara la consulta.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` |  |  | Si | `'seleccionar'` |

#### `reutilizarConsulta`
Reutiliza la consulta preparada en la próxima consulta, reemplazando los parámetros, en lugar de crear una nueva.

#### `ejecutarConsulta`
Ejecuta la consulta, sin devolver ningún elemento.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` |  |  | Si | `'seleccionar'` |

#### `ejecutarConsultasRelacionadas`
Ejecuta las consultas de inserción o actualización en los campos relacionales.

#### `ejecutarConsultasRelacionadasUnoAMuchos`
Ejecuta las consultas de inserción o actualización en los campos relacionales 1:n.

#### `obtenerUno`
Ejecuta la consulta devolviendo un único elemento.

#### `obtenerItem`
Devuelve un registro dado su ID.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$id` | `object` | ID. |  |  |

**Devuelve:** [`\entidad`](phpdoc-entidad)

#### `obtenerListado`
Ejecuta la consulta y devuelve un array de elementos.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$objetoEstandar` | `boolean` | Si es true, devolverá un listado de objetos anónimos (stdClass) en lugar de instancias de la entidad. | Si | `false` |
| `...$campos` |  |  |  |  |

**Devuelve:** `array`

#### `obtenerListadoAsociativo`
Ejecuta la consulta y devuelve un array asociativo [clave=>valor].

##### Sobrecarga 1
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$clave` | `string` | Campo a utilizar como clave del array. |  |  |
| `$valor` | `string` | Campo a utilizar como valor del array. Si se omite, se asignará la entidad completa. | Si | `null` |

**Devuelve:** `array`

##### Sobrecarga 2
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$clave` | `string` | Campo a utilizar como clave del array. |  |  |
| `$valor` | `callable` | Función que devuelve el valor dada la entidad. Si se omite, se asignará la entidad completa. | Si | `null` |

**Devuelve:** `array`

#### `obtenerCantidad`
Devuelve la cantidad de elementos encontrados o afectados por la última consulta.

#### `estimarCantidad`
Calcula la cantidad de elementos totales que arrojaría la consulta (puede ser aproximado) sin considerar el límite.

#### `eliminar`
Elimina los elementos que coincidan con la consulta.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$e` |  |  | Si | `1` |

#### `restaurar`
Restaura los elementos que coincidan con la consulta.

#### `guardar`
Guarda el elemento establecido con establecerValores(). El mismo será insertado si no cuenta con campo `id`, o actualizado en caso contrario.

#### `insertar`
Inserta el elemento establecido con establecerValores().

#### `crear`
Alias de insertar().

#### `actualizar`
Actualiza los elementos que coincidan con la consulta utilizando los campos del el elemento establecido con establecerValores(). Si no se ha establecido una
condición, utilizará la propiedad `id`.

#### `comenzarTransaccion`
Comienza una transacción.

#### `finalizarTransaccion`
Finaliza la transacción.

#### `descartarTransaccion`
Descarta y revierte la transacción.

#### `bloquear`
Bloquea las tablas dadas las instancias de los modelos.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$modo` |  |  |  |  |
| `...$modelos` |  |  |  |  |

#### `desbloquear`
Desbloquea las tablas.

#### `obtenerError`


#### `prepararRelaciones`
Genera las relaciones automáticas a partir de los campos relacionales.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `&$alias` |  |  |  |  |
| `$recursivo` |  |  |  |  |
| `&$cadenaRelaciones` |  |  |  |  |

#### `construirCamposYRelaciones`
Genera el listado de porciones SQL para selección de campos y tablas relacionadas.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `&$campos` |  |  |  |  |
| `&$relaciones` |  |  |  |  |

#### `construirConsulta` (protegido)
Construye la consulta SQL.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` |  |  | Si | `'seleccionar'` |

#### `construirConsultaInsercion` (protegido)
Construye la consulta SQL para insertar una fila.

#### `asignarCamposRelacionales` (protegido)
Asigna los valores de las propiedades relacionales a partir de las relaciones 1:1 o 1:0 en consultaValores.

#### `construirCamposInsercionActualizacion` (protegido)
Construye la porción SQL que contiene los campos a insertar o actualizar.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `&$parametros` |  |  |  |  |
| `&$tipos` |  |  |  |  |
| `$alias` |  |  | Si | `true` |

#### `determinarTipo` (protegido)
Determina (o estima) y establece el tipo de un valor dado, devolviendo 'i', 'd', 's' o 'b'.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valor` |  |  |  |  |

#### `instalar`
Instalación de la base de datos. Devuelve el SQL de las consultas ejecutadas (método para sobreescribir).

**Devuelve:** `string`

#### `prepararCadenaBusquedaFonetica`
Procesa una cadena para realizar una búsqueda fonética o almacenar en el caché de búsqueda fonética.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` | Cadena. |  |  |

**Devuelve:** `array`

#### `generarConsultaBusquedaFonetica`
Devuelve la porción de código SQL para realizar una búsqueda fonética. Devuelve un objeto [sql,parametros].

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$campo` | `string` | Nombre del campo de búsqueda, listo para usar (incluyendo alias, apóstrofes, etc.). |  |  |
| `$cadena` | `string` | Cadena a buscar. |  |  |

**Devuelve:** `object`

