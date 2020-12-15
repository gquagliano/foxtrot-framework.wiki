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
Inicializa la instancia.

### `inicializarAplicacion()`  
Inicializa la instancia.

### `inicializado()`  
Evento 'Inicializado'.

### `listo()`  
Evento 'Listo'.

### `fin()`  
Evento `fin`.

### `tamano(tamano,tamanoAnterior)`
Evento 'Tamaño'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño actual (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'`). |  |  |
| `tamanoAnterior` | `string`\|`null` | Tamaño anterior (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'` o `null` si es la primer invocación al cargar la vista). |  |  |



### `navegacion(nombreVista)`
Evento 'Navegación'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreVista` | `string` | Nombre de la vista de destino. |  |  |



### `volver()`
**Devuelve:** `boolean`  
Evento 'Volver'.

### `errorServidor()`  
Evento 'Error Servidor'.

