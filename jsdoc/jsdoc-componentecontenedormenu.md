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

### `abrir(a,b)`
Abre el menú flotante o deslizable de acuerdo a su configuración.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` |  |  |  |  |
| `b` |  |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

#### Sobrecarga 2: `abrir(a)`
Abre el menú flotante o deslizable de acuerdo a su configuración.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | [`Componente`](jsdoc-componente) | Componente relativo al cual se posicionará el menú. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

#### Sobrecarga 3: `abrir(a,b)`
Abre el menú flotante o deslizable de acuerdo a su configuración.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` | `number` | Posición lateral izquierda, en píxeles. |  |  |
| `b` | `number` | Posición lateral superior, en píxeles. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrar()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Cierra el menú flotante o deslizable.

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

