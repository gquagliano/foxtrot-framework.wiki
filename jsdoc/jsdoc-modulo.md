# `modulo`
Objeto base para los módulos.

## Propiedades

### `servidor`
**Tipo:** [`servidor`](jsdoc-servidor)  
Acceso al controlador de servidor.

### `nombre`
**Tipo:** `string`  
Nombre del módulo.

### `prototipo`
**Tipo:** [`modulo`](jsdoc-modulo)  
Instancia de `modulo`.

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
Inicializa la instancia tras ser creada.  
**Devuelve:** [`modulo`](jsdoc-modulo)

