# `EventTarget`
Métodos y propiedades añadidos al prototipo de `EventTarget`.

## Métodos

### `eventos()`  
Devuelve todos los eventos con las funciones asignadas.

### `evento(nombre,funcion,captura)`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `*` |  |  |  |
| `funcion` | `*` |  |  |  |
| `captura` | `*` |  |  |  |



### `ejecutarEvento(nombre)`
Ejecuta todos los controladores asignados a un evento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del evento. |  |  |



### `eventoFiltrado(nombre,filtro,funcion,estricto,captura)`
Establece una función que será invocada cuando el evento suceda en los hijos que coincidan con el filtro. Si estricto es true, sólo se invocará cuando el 
elemento coincida con el filtro, pero no cuando se produzca en uno de sus hijos (por defecto es false).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `filtro` |  |  |  |  |
| `funcion` |  |  |  |  |
| `estricto` |  |  |  |  |
| `captura` |  |  |  |  |



### `removerEventos()`
**Devuelve:** [`EventTarget`](jsdoc-eventtarget)  
Remueve todos los controladores de eventos asignados.

### `removerEvento(nombre,funcion[,captura])`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `*` |  |  |  |
| `funcion` | `*` |  |  |  |
| `captura` | `boolean` | Si un controlador se registró dos veces, uno con captura y otro sin, cada uno debe ser eliminado por separado. | Si | `false` |



