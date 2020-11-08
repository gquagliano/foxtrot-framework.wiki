# `componenteFecha`
Componente concreto Campo de fecha o calendario.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`  
Inicializa la instancia tras ser creada o restaurada.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `establecerEventos()`  
Establece los eventos predeterminados.

### `intro(ev)`
Evento Intro.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ev` |  |  |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |



### `abrirCalendario()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Despliega el calendario.

### `cerrarCalendario()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Cierra el calendario.

### `establecerValor(epoch)`
Establece la fecha.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `epoch` | `number`\|`null` | Fecha epoch. |  |  |


**Devuelve:** [`Componente`](jsdoc-componente)

### `validarValor()`
**Devuelve:** [`Componente`](jsdoc-componente)  
Valida y convierte el valor actual del campo.

### `valor([valor])`
Devuelve o establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. Si se omite, devolverá el valor actual. | Si |  |


**Devuelve:** `*`|[`Componente`](jsdoc-componente)

