# `componenteAlternar`
Componente concreto Opción.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`
Inicializa la instancia tras ser creada o restaurada.  
### `crear()`
Crea el elemento del DOM para esta instancia.  
### `editor()`
Evento `editor`.  

**Devuelve:** [`Componente`](jsdoc-componente)

### `establecerEventos()`
Establece los eventos predeterminados.  

**Devuelve:** [`Componente`](jsdoc-componente)

### `buscarGrupo([desactivar])`
Busca y devuelve todos los componentes del grupo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `desactivar` | `boolean` | Desactiva todos los componentes excepto esta instancia. | Si | `false` |


**Devuelve:** `Object`

### `desactivarGrupo()`
Desactiva los demás componentes del grupo.  

**Devuelve:** [`Componente`](jsdoc-componente)

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

### `valorIndividual([valor])`
Establece o devuelve el valor del componente en forma individual, ignorando la propiedad Grupo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `boolean` | Valor a establecer. | Si |  |


**Devuelve:** `boolean`|[`componente`](jsdoc-componente)

### `valor([valor])`
Establece o devuelve el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `boolean` | Valor a establecer. | Si |  |


**Devuelve:** `boolean`|[`componente`](jsdoc-componente)

