# `\entidad`
Clase base de los repositorios del modelo de datos.

Extiende: [`\entidadBase`](phpdoc-entidadbase)

## Métodos

### `procesarValores()`
**Devuelve:** [`\entidad`](phpdoc-entidad)  
Realiza post-procesamiento de los valores tras ser asignados. Si se sobreescribe, *debe* invocarse `parent::procesarValores()`.

### `prepararValores($operacion)`
Realiza pre-procesamiento de los valores antes de una operación de alta o actualización. Si se sobreescribe, *debe* invocarse 
`parent::prepararValores($operacion)`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` | `int` | Operación que se realizará (`modelo::crear`, `modelo::actualizar`, `modelo::seleccionar`). |  |  |


**Devuelve:** [`\entidad`](phpdoc-entidad)

