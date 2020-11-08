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
Devuelve la instancia del gestor de la interfaz con el servidor.  

**Devuelve:** [`Servidor`](jsdoc-servidor)

### `fabricarModulo(fn)`
Fabrica una instancia de un módulo concreto dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `fn` |  |  |  |  |


**Devuelve:** [`modulo`](jsdoc-modulo)

### `inicializar()`
Inicializa la instancia tras ser creada (método para sobreescribir).  

**Devuelve:** [`modulo`](jsdoc-modulo)

### `inicializarModulo()`
Inicializa la instancia tras ser creada.  

**Devuelve:** [`modulo`](jsdoc-modulo)

