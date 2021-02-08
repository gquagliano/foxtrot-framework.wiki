# `controlador`
Objeto base para los controladores.

## Propiedades

### `nombre`
**Tipo:** `string`  
Nombre del controlador.

### `servidor`
**Tipo:** [`servidor`](jsdoc-servidor)  
Acceso al controlador de servidor.

### `vista`
**Tipo:** [`componente`](jsdoc-componente)  
Componente vista.

### `aplicacion`
**Tipo:** [`aplicacion`](jsdoc-aplicacion)  
Acceso a la clase de la aplicación.

### `controladorServidor`
**Tipo:** `string`  
Nombre del controlador de servidor. Por defecto, coincide con el nombre propio.

### `componentes`
**Tipo:** `Object`  
Componentes por nombre.

### `instanciasComponentes`
**Tipo:** [`componente[]`](jsdoc-componente)  
Listado de todos los componentes.

### `valores`
**Tipo:** `Object`  
Valores a informar por `obtenerValores()`. Estos valores serán recuperados automáticamente por `ui.obtenerValores()`, por lo que,
entre otros casos, serán enviados automáticamente al servidor en eventos con prefijo `enviar:`.

### `clasePadre`
**Tipo:** [`aplicacion`](jsdoc-aplicacion)  
Clase `componente` (equivalente a `parent` en OOP).

## Métodos

### `obtenerNombre()`
**Devuelve:** `string`  
Devuelve el nombre de la instancia.

### `obtenerServidor()`
**Devuelve:** [`servidor`](jsdoc-servidor)  
Devuelve la instancia del gestor de la interfaz con el servidor.

### `obtenerNombreVista()`
**Devuelve:** `string`  
Devuelve el nombre de la vista que está controlando actualmente.

### `establecerVista(vista)`
Establece la instancia de la vista que está controlando actualmente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `vista` | [`Componente`](jsdoc-componente) |  |  |  |


**Devuelve:** [`controlador`](jsdoc-controlador)

### `establecerAplicacion(aplicacion)`
Establece la propiedad `aplicacion`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `aplicacion` | [`aplicacion`](jsdoc-aplicacion) |  |  |  |


**Devuelve:** [`controlador`](jsdoc-controlador)

### `obtenerVista(vista)`
Devuelve la instancia de la vista que está controlando actualmente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `vista` | [`Componente`](jsdoc-componente) |  |  |  |



### `obtenerComponentes()`
**Devuelve:** [`componente[]`](jsdoc-componente)  
Devuelve el listado de componentes.

### `obtenerComponente(nombre)`
Devuelve la instancia de un componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del componente. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)|`null`

### `agregarComponente(componente[,nombre])`
Agrega la instancia del componente al repositorio.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `componente` | [`componente`](jsdoc-componente) | Componente. |  |  |
| `nombre` | `string` | Si se especifica el nombre, será agregado a componentes en lugar de instanciasComponentes. | Si |  |


**Devuelve:** [`controlador`](jsdoc-controlador)

### `removerComponente(componente)`
Elimina las referencias a la instancia del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `componente` | [`componente`](jsdoc-componente)\|`string` | Componente, instancia o nombre. |  |  |


**Devuelve:** [`controlador`](jsdoc-controlador)

### `establecerNombre(nombre)`
Establece el nombre de la instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |



### `establecerNombreControlador(nombre)`
Establece el nombre de la instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |



### `fabricarControlador(nombre,fn)`
Fabrica una instancia de un controlador concreto dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `fn` |  |  |  |  |



### `inicializar()`  
Inicializa la instancia.

### `inicializarControlador()`  
Inicializa la instancia.

### `obtenerPropiedades()`  
Devuelve los parámetros del controlador para su almacenamiento.

### `obtenerValores()`
**Devuelve:** `Object`  
Devuelve los valores del controlador (propiedades asignadas en this.valores).

### `establecerValores(obj)`
Establece los valores del controlador.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto {valores:propiedades} a asignar. |  |  |


**Devuelve:** [`controlador`](jsdoc-controlador)

### `inicializado()`  
Evento 'Inicializado'.

### `tamano(tamano,tamanoAnterior)`
Evento 'Tamaño'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño actual (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'`). |  |  |
| `tamanoAnterior` | `string`\|`null` | Tamaño anterior (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'` o `null` si es la primer invocación al cargar la vista). |  |  |



### `listo()`  
Evento 'Listo'.

### `fin()`  
Evento `fin`.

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

