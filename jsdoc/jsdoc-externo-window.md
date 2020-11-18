# `Window`
Métodos y propiedades añadidos al prototipo de `Window`.

## Métodos

### `obtenerId()`
Devuelve el ID del elemento, inicializandolo si es necesario.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| (Ninguno) |


**Devuelve:** `number`

### `inicializarMetadatos()`
Inicializa los metadatos de un elemento del DOM. Trabaja con una instancia de Element (no objetoDom).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| (Ninguno) |



### `metadato(clave,valor)`
Establece o devuelve matadatos del elemento. Trabaja con un almacén de metadatos común a todos los elementos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `clave` | `*` |  |  |  |
| `valor` | `*` |  |  |  |



### `metadatos()`
Devuelve todos los metadatos del elemento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| (Ninguno) |



### `propiedad(nombre,valor)`
Devuelve o asigna una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `*` |  |  |  |
| `valor` | `*` |  |  |  |



### `ancho()`
Devuelve el ancho del elemento, incluyendo bordes (pero no márgenes). Si el elemento es document, devolverá el ancho de la página. Si el elemento
es window, devolverá el ancho de la ventana (viewport).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| (Ninguno) |



### `alto()`
Devuelve el alto del elemento, incluyendo bordes (pero no márgenes). Si el elemento es document, devolverá el alto de la página. Si el elemento
es window, devolverá el alto de la ventana (viewport).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| (Ninguno) |



