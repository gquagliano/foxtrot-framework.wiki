# `componenteTabla`
Componente concreto Tabla de datos.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`
Inicializa la instancia tras ser creada o restaurada.  
### `crear()`
Crea el elemento del DOM para esta instancia (método para sobreescribir).  
### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

### `establecerDatos(obj[,actualizar])`
Establece el origen de datos. El mismo será aplicado a toda la descendencia en forma recursiva.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `actualizar()`
Actualiza el componente.  

**Devuelve:** [`Componente`](jsdoc-componente)

### `mostrarMensajeSinDatos()`
Genera la fila con el mensaje de tabla sin datos.  

**Devuelve:** [`Componente`](jsdoc-componente)

### `buscarFilas()`
Devuelve los componentes fila que no sean autogenerados.  

**Devuelve:** [`Componente[]`](jsdoc-componente)

### `generarEncabezados()`
Genera el encabezado de la tabla  

**Devuelve:** [`Componente`](jsdoc-componente)

### `generarFilas()`
Genera las filas de la tabla  

**Devuelve:** [`Componente`](jsdoc-componente)

### `valor([valor])`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer | Si |  |


**Devuelve:** `*`

### `obtenerDatosActualizados()`
Obtiene una copia del origen de datos actualizado con las propiedades que hayan cambiado por tratarse de componentes de ingreso de datos (campos, etc.)  

**Devuelve:** `Object[]`

### `obtenerValores()`
Busca todos los componentes con nombre que desciendan de este componente y devuelve un objeto con sus valores.  

**Devuelve:** `Object`

### `agregarFila(obj)`
Agrega una nueva fila.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Elemento a insertar. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `removerFila(indice)`
Remueve una fila dado su índice.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Número de fila (basado en 0). |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

