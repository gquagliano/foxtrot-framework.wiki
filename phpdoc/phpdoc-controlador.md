# `\controlador`
Clase base de los controladores.

## Propiedades

### `nombre` (protegido)
**Tipo:** `string`  
Nombre del controlador.

### `cliente` (protegido)
**Tipo:** [`\cliente`](phpdoc-cliente)  
Instancia de la interfaz con el cliente.

### `publica` (protegido)
**Tipo:** `bool`  
Indica si es la versión pública del controlador.

### `privado` (protegido)
**Tipo:** [`\controlador`](phpdoc-controlador)  
Si es una clase pública, instancia de la versión privada del controlador.

### `aplicacion` (protegido)
**Tipo:** [`\aplicacion`](phpdoc-aplicacion)  
Instancia de la clase privada de la aplicación.

## Métodos

### `__construct()`  
Constructor.

### `obtenerNombre()`
**Devuelve:** `string`  
Devuelve el nombre del controlador.

### `obtenerCliente()`
**Devuelve:** [`\cliente`](phpdoc-cliente)  
Devuelve la interfaz con el cliente.

### `obtenerClasePrivada()`
**Devuelve:** [`\controlador`](phpdoc-controlador)  
Devuelve la instancia de la versión privada del controlador.

### `html($html)`
Procesa y devuelve el código HTML de la vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$html` | `string` |  |  |  |


**Devuelve:** `string`

