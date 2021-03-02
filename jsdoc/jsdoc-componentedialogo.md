# `componenteDialogo`
Componente concreto Diálogo (pop-up).

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente tras modificarse el valor de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `crear()`  
Crea el elemento del DOM para esta instancia.

### `abierto()`
**Devuelve:** `boolean`  
Devuelve `true` si el diálog se encuentra actualmente abierto.

### `abrir([retorno])`
Abre el diálogo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `retorno` | `function` | Función de retorno al cerrar el diálogo. | Si |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `cerrar()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Cierra el diálogo.

