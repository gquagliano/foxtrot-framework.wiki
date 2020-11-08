# `modulo`
Objeto base para los módulos.

## Propiedades

### `servidor`
**Tipo:** [`servidor`](jsdoc-servidor)  
Acceso al controlador de servidor.

### `nombre`
**Tipo:** `string`  
Nombre del módulo.

### `clasePadre`
**Tipo:** [`aplicacion`](jsdoc-aplicacion)  
Clase `componente` (equivalente a `parent` en OOP).

## Métodos

### `obtenerServidor()`
**Devuelve:** [`Servidor`](jsdoc-servidor)  
Devuelve la instancia del gestor de la interfaz con el servidor.

### `fabricarModulo(fn)`
Fabrica una instancia de un módulo concreto dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `fn` |  |  |  |  |


**Devuelve:** [`modulo`](jsdoc-modulo)

### `inicializar()`
**Devuelve:** [`modulo`](jsdoc-modulo)  
Inicializa la instancia tras ser creada (método para sobreescribir).

### `inicializarModulo()`
**Devuelve:** [`modulo`](jsdoc-modulo)  
Inicializa la instancia tras ser creada.

