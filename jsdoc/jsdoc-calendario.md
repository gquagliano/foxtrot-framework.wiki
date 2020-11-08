# `calendario`
Constructor de calendarios HTML.

## Parámetros del constructor
### `calendario(opciones)`
Constructor de calendarios HTML.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `opciones` | `Object` | Opciones. |  |  |
#### Propiedades de `opciones`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `number` | Valor en tiempo epoch. | Si |  |
| `retorno` | `function` | Función a invocar cuando cambie el valor seleccionado. Recibirá como parámetros el nuevo valor y la instancia del calendario. | Si |  |


## Métodos

### `establecerOpciones(opciones)`
Establece las opciones de configuración del calendario. No actualizará ni reconstuirá el calendario si el mismo ya fue construído.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `opciones` | `Object` | Opciones. |  |  |
#### Propiedades de `opciones`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `number` | Valor en tiempo epoch. | Si |  |
| `retorno` | `function` | Función a invocar cuando cambie el valor seleccionado. Recibirá como parámetros el nuevo valor y la instancia del calendario. | Si |  |


**Devuelve:** [`Calendario`](jsdoc-calendario)

### `construir(destino)`
Construye el calendario dentro del elemento especificado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `destino` | `Node`\|`Element` | Elemento de destino. |  |  |


**Devuelve:** [`Calendario`](jsdoc-calendario)

### `construirCuerpo()`
Construye o reconstruye el cuerpo del calendario.  

**Devuelve:** [`Calendario`](jsdoc-calendario)

### `valor([valor])`
Establece o devuelve la fecha actual en tiempo epoch.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `number` | Valor a establecer. | Si |  |


**Devuelve:** `number`|`Object`

### `destruir()`
Remueve y destruye el DOM del calendario.  

**Devuelve:** [`Calendario`](jsdoc-calendario)

