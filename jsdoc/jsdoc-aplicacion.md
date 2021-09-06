# `aplicacion`
Objeto base para las aplicaciones.

## Propiedades

### `servidor`
**Tipo:** [`servidor`](jsdoc-servidor)  
Acceso al controlador de servidor.

### `prototipo`
**Tipo:** [`aplicacion`](jsdoc-aplicacion)  
Instancia de `aplicacion`.

### `nombre`
**Tipo:** `string`  
Nombre de la aplicación.

## Métodos

### `obtenerServidor()`
Devuelve la instancia del gestor de la interfaz con el servidor.  
**Devuelve:** [`servidor`](jsdoc-servidor)

### `fabricarAplicacion([nombre])`
Fabrica una instancia de una aplicación concreta dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la aplicación. | Si |  |

**Devuelve:** `Object`

### `inicializar()`
Inicializa la instancia.  
**Devuelve:** [`aplicacion`](jsdoc-aplicacion)

### `inicializarAplicacion()`
Inicializa la instancia.  
**Devuelve:** [`aplicacion`](jsdoc-aplicacion)

### `obtenerNombre(valor)`
Establece el nombre de la aplicación concreta.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `string` | Valor a asignar. |  |  |

**Devuelve:** [`aplicacion`](jsdoc-aplicacion)

### `obtenerNombre()`
Devuelve el nombre de la aplicación concreta.  
**Devuelve:** `string`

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
Evento 'Volver'.  
**Devuelve:** `boolean`

### `errorServidor()`
Evento 'Error Servidor'.  
