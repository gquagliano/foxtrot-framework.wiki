# `enrutador`
Objeto base para los enrutadores.

## Propiedades

### `clasePadre`
**Tipo:** [`enrutador`](jsdoc-enrutador)  
Clase `enrutador` (equivalente a `parent` en OOP).

## Métodos

### `fabricarEnrutador(nombre,fn)`
Fabrica una instancia de un controlador concreto dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `fn` |  |  |  |  |



### `inicializar()`  
Inicializa la instancia (método para sobreescribir).

### `inicializarControlador()`  
Inicializa la instancia.

### `obtenerUrlVista(ruta)`
Devuelve la URL de una vista dado su nombre o ruta (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | Cadena a evaluar. |  |  |



### `obtenerNombreVista(url)`
Devuelve el nombre de una vista dada su URL (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `url` | `string` | URL a evaluar. |  |  |



