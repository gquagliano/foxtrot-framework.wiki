# `aplicacion`
Objeto base para las aplicaciones.

## Propiedades

### `servidor`
**Tipo:** [`servidor`](jsdoc-servidor)  
Acceso al controlador de servidor.

### `clasePadre`
**Tipo:** [`aplicacion`](jsdoc-aplicacion)  
Clase `aplicacion` (equivalente a `parent` en OOP).

## Métodos

### `obtenerServidor()`  
Devuelve la instancia del gestor de la interfaz con el servidor.

### `fabricarAplicacion(fn)`
Fabrica una instancia de una aplicación concreta dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `fn` |  |  |  |  |



### `inicializar()`  
Inicializa la instancia (método para sobreescribir).

### `inicializarAplicacion()`  
Inicializa la instancia.

### `inicializado()`  
Evento 'Inicializado' (método para sobreescribir).

### `listo()`  
Evento 'Listo' (método para sobreescribir).

### `navegacion(nombreVista)`
Evento 'Navegación' (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreVista` | `string` | Nombre de la vista de destino. |  |  |



### `volver()`
**Devuelve:** `boolean`  
Evento 'Volver' (método para sobreescribir).

### `errorServidor()`  
Evento 'Error Servidor' (método para sobreescribir).

