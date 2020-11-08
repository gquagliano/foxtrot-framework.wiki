# `\enrutadorUnaPagina`
Enrutador de solicitudes predeterminado para aplicaciones de una sola página.

Extiende: [`\enrutador`](phpdoc-enrutador)

## Propiedades

### `tipo` (protegido)
**Tipo:** [`\tipoSolicitud\tipos\vista`](phpdoc-tiposolicitud-tipos-vista)  


## Métodos

### `establecerVistaInicio($nombre)`
Establece el nombre de la vista de inicio. Este método puede ser invocado en el constructor del controlador de la aplicación, el cual es instanciado previo al análisis.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` |  |  |  |  |


**Devuelve:** [`\enrutador`](phpdoc-enrutador)

### `analizar()`
Analiza la URL provista, estableciendo las propiedades del entutador.  

**Devuelve:** [`\enrutador`](phpdoc-enrutador)

