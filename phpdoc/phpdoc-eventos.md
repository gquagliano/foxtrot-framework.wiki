# `\eventos`
Clase de gestión de eventos.

## Propiedades

### `instancias` (protegido, estático)
**Tipo:** `array`  
Listado de instancias suscriptas.

## Métodos

### `suscribir($objeto)` (estático)
Permite suscribir una instancia de `\manejador`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$objeto` | [`\manejador`](phpdoc-manejador) | Instancia del manejador de eventos. |  |  |



### `desuscribir($objeto)` (estático)
Desuscribe una instancia de `\manejador`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$objeto` | [`\manejador`](phpdoc-manejador) | Instancia del manejador de eventos. |  |  |



### `__callStatic($nombre,$argumentos)` (estático)
Método mágico `__callStatic`. Dispersa la invocación del método a los manejadores.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` |  |  |  |  |
| `$argumentos` |  |  |  |  |



