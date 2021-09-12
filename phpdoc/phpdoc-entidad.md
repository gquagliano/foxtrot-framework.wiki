# `\entidad`
Clase base de los repositorios del modelo de datos.

Extiende: [`\entidadBase`](phpdoc-entidadbase)

## Métodos

### `procesarValores($operacion)`
Realiza post-procesamiento de los valores tras ser asignados. Si se sobreescribe, *debe* invocarse `parent::procesarValores()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` | `int` | Operación que se realizará (`modelo::crear`, `modelo::seleccionar`, `modelo::eliminar`). |  |  |

**Devuelve:** [`\entidad`](phpdoc-entidad)

### `prepararValores($operacion)`
Realiza pre-procesamiento de los valores antes de una operación de alta o actualización. Si se sobreescribe, *debe* invocarse 
`parent::prepararValores($operacion)`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$operacion` | `int` | Operación que se realizará (`modelo::crear`, `modelo::actualizar`). |  |  |

**Devuelve:** [`\entidad`](phpdoc-entidad)

### `instalar()`
Inicializa la tabla luego de la primer sincronización desde el gestor de aplicaciones.  
