# `\eventos`
Clase de gestión de eventos.

## Propiedades

### `instancias` (protegido, estático)
**Tipo:** `array`  
Listado de instancias suscriptas.

## Métodos

### `suscribir($objeto)` (estático)
Permite suscribir una instancia de `\controladorEventos`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$objeto` | [`\controladorEventos`](phpdoc-controladoreventos) | Instancia del controlador de eventos. |  |  |



### `desuscribir($objeto)` (estático)
Desuscribe una instancia de `\controladorEventos`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$objeto` | [`\controladorEventos`](phpdoc-controladoreventos) | Instancia del controlador de eventos. |  |  |



### `__callStatic($nombre,$argumentos)` (estático)
Método mágico `__callStatic`. Dispersa la invocación del método a los controladores de eventos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` |  |  |  |  |
| `$argumentos` |  |  |  |  |



