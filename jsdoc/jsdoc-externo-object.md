# `Object`
Métodos y propiedades añadidos al prototipo de `Object`.

## Métodos

### `esComponente()`  
Determina si un objeto es instancia de un componente.

### `esControlador()`  
Determina si un objeto es instancia de un controlador.

### `porCada(fn)`
Implementación de forEach en objetos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `fn` |  |  |  |  |



### `porCada(fn)`
Implementación de forEach en objetos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `fn` |  |  |  |  |



### `intercambiar()`
**Devuelve:** `Object`  
Genera y devuelve un nuevo objeto intercambiando las claves por los valores.

### `aArray()`  
Devuelve un array con los valores del objeto (descartando las propiedades).

### `vacio()`  
Determina si el objeto es un objeto vacío.

### `clonar(asignar)`
Clona el objeto. El parámetro asignar permite asignar o reemplazar propiedades en la nueva instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `asignar` |  |  |  |  |



### `copiarDe(obj,reemplazar)`
Copia las propiedades desde el objeto asignado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` |  |  |  |  |
| `reemplazar` |  |  |  |  |



### `obtenerPrototipo()`  
Devuelve el prototipo del objeto (atajo).

### `cttr()`  
Devuelve el prototipo del objeto (atajo).

### `entries(obj)`
*Polyfill* para `Object.entries()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto de entrada. |  |  |


**Devuelve:** `*[]`

### `values(obj)`
*Polyfill* para `Object.values()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto de entrada. |  |  |


**Devuelve:** `*[]`

### `assign(obj)`
*Polyfill* para `Object.assign()`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto de entrada. |  |  |


**Devuelve:** `*[]`

### `esModulo()`
**Devuelve:** `boolean`  
Determina si un objeto es instancia de un módulo.

