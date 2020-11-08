# `componenteArchivo`
Componente concreto Campo de carga de archivo.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `establecerEventos()`  
Establece los eventos predeterminados.

### `abortar([limpiar])`
Aborta la carga en curso.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `limpiar` | `boolean` | Si es true, limpiará el valor del componente y del campo de archivo. | Si | `true` |


**Devuelve:** [`componente`](jsdoc-componente)

### `subirArchivos()`
**Devuelve:** [`componente`](jsdoc-componente)  
Envía los archivos seleccionados al servidor.

### `procesarArchivos()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Genera el valor de archivos.

### `subiendo()`
**Devuelve:** `boolean`  
Devuelve true si la carga de archivos se encuentra en curso.

### `obtenerArchivos()`
**Devuelve:** `Object[]`  
Devuelve el listado de archivos con todas sus propiedades, incluyendo la instancia nativa de File y el contenido del archivo en base 64 (luego de,
haber invocado obtenerBase64()), a diferencia de valor() que devuelve un listado de objetos resumidos para la carga en el servidor.

### `obtenerBase64(funcion)`
Devuelve a la función de retorno un array de objetos {nombre,datos}, donde nombre es el nombre local del archivo y datos es el contenido codificado en Base64.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `funcion` | `function` |  |  |  |


**Devuelve:** `Object[]`

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `valor([valor])`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `null` | Valor a establecer. Si se omite, devolverá el valor actual. Nótese que el único valor admitido es null para reestablecer el campo. | Si |  |


**Devuelve:** `*`|[`Componente`](jsdoc-componente)

