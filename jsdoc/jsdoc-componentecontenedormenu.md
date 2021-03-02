# `componenteContenedorMenu`
Componente concreto Contenedor de menú.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `editor()`  
Evento 'Editor'.

### `editorDesactivado()`
**Devuelve:** `boolean`|`undefined`  
Evento `editorDesactivado`.

### `tamano(tamano,tamanoAnterior)`
Evento *Tamaño*.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño actual (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'`). |  |  |
| `tamanoAnterior` | `string`\|`null` | Tamaño anterior (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'` o `null` si es la primer invocación al cargar la vista). |  |  |



### `volver()`
**Devuelve:** `boolean`|`undefined`  
Evento `volver`

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente. propiedad puede estar definido tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `seleccionado(estado)`
Evento 'Seleccionado'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `estado` | `boolean` |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `gestionarAncla()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Crea, configura o elimina el elemento utilizado en el editor para poder seleccionar el menú cuando es invisible.

### `abierto()`
**Devuelve:** `boolean`  
Devuelve `true` si el menú (flotante o deslizable) se encuentra actualmente abierto.

### `abrir(a,b,c,d)`
Abre el menú flotante o deslizable de acuerdo a su configuración. Si el menú se encuentra en modo bloque, no tiene fecto.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` |  |  |  |  |
| `b` |  |  |  |  |
| `c` |  |  |  |  |
| `d` |  |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

#### Sobrecarga 2: `abrir(a)`
Abre el menú flotante o deslizable de acuerdo a su configuración. Si el menú se encuentra en modo bloque, no tiene fecto.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | [`Componente`](jsdoc-componente) | Componente relativo al cual se posicionará el menú. En este caso el posicionamiento será automático según el espacio disponible en pantalla. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

#### Sobrecarga 3: `abrir(a,b[,c,d])`
Abre el menú flotante o deslizable de acuerdo a su configuración. Si el menú se encuentra en modo bloque, no tiene fecto.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `number`\|`null` | Posición lateral izquierda, en píxeles, o `null`si se desea especificar posición derecha. |  |  |
| `b` | `number`\|`null` | Posición superior, en píxeles, o `null` si se desea especificar posición inferior. |  |  |
| `c` | `number`\|`null` | Posición lateral derecha, en píxeles. | Si | `null` |
| `d` | `number`\|`null` | Posición inferior, en píxeles. | Si | `null` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrar()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Cierra el menú flotante o deslizable. Si el menú se encuentra en modo bloque, no tiene fecto.

### `alternar(a,b)`
Abre o cierra el menú flotante o deslizable.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` |  |  |  |  |
| `b` |  |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

#### Sobrecarga 2: `alternar(a)`
Abre o cierra el menú flotante o deslizable.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | [`Componente`](jsdoc-componente) | Componente relativo al cual se posicionará el menú. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

#### Sobrecarga 3: `alternar(a,b)`
Abre o cierra el menú flotante o deslizable.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `number` | Posición lateral izquierda, en píxeles. |  |  |
| `b` | `number` | Posición lateral superior, en píxeles. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `navegacion(nombreVista)`
Evento `navegación`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreVista` | `string` | Nombre de la vista de destino. |  |  |



### `eliminar([descendencia])`
Elimina el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `boolean` | Si está definido y es `true`, indica que se está eliminando el componente por ser descendencia de otro componente eliminado. Parámetro de uso interno; omitir al solicitar eliminar este componente. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

