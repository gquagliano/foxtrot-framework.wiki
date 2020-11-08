# `\entidad`
Clase base de los repositorios del modelo de datos.

## Propiedades

### `tipoModelo`
**Tipo:** `string`  
Tipo del modelo de datos (asignar `modelo::class`).

### `id`
**Tipo:** `int`  
ID.

### `e`
**Tipo:** `int`  
Baja lógica (`1` = Registro *e*liminado).

## Métodos

### `__construct([$valores])`
Constructor.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object`\|`array` | Valores a asignar en las propiedades de la instancia. | Si | `null` |

### `establecerValores($valores)`
Asigna los elementos o propiedades en las propiedades de esta instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object`\|`array` | Valores a asignar en las propiedades de la instancia. |  |  |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `establecerValoresPublicos($valores)`
Asigna los elementos o propiedades provistos en las propiedades de esta instancia que cuenten con la etiqueta @publico. Cuando se reciban datos desde el cliente,
debe utilizarse este método en lugar de establecerValores().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$valores` | `object`\|`array` | Valores a asignar en las propiedades de la instancia. |  |  |


**Devuelve:** [`\entidad`](phpdoc-entidad)

### `procesarValores()`
Método para sobreescribir a ser invocado tras asignarse las propiedades de la instancia, a fin de realizar cualquier postproceso que requiera
la entidad concreta.  

**Devuelve:** [`\entidad`](phpdoc-entidad)

### `fabricarModelo([$bd])`
Fabrica y devuelve una instancia del modelo o repositorio de este tipo de entidades.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$bd` | [`\bd`](phpdoc-bd) | Instancia de la interfaz de la base de datos (por defecto, se utilizará la conexión abierta, no se iniciará una nueva instancia). | Si | `null` |


**Devuelve:** [`\modelo`](phpdoc-modelo)

### `obtenerObjeto([$incluirOcultos])`
Devuelve un objeto estándar con los valores de la instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$incluirOcultos` | `bool` | Si es false, omitirá los campos ocultos (`@oculto`). | Si | `false` |


**Devuelve:** `object`

### `procesarRelaciones()`
Procesa los campos relacionales que no hayan sido asignados.  

**Devuelve:** [`\entidad`](phpdoc-entidad)

### `obtenerCampos()` (estático)
Devuelve el listado de campos con la configuración de cada uno.  

**Devuelve:** `object[]` Objeto nombre->parametros.

