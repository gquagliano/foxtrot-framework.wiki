# `componenteEtiqueta`
Componente concreto Etiqueta.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`
Inicializa la instancia tras ser creada o restaurada.  
### `crear()`
Crea el elemento del DOM para esta instancia.  
### `editorDesactivado()`
Evento `editorDesactivado`.  
### `editor()`
Evento `editor`.  
### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

### `actualizar()`
Actualiza el componente.  
### `establecerHtml(html)`
Reemplaza el contenido del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `html` | `string` | Contenido. |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

### `establecerTexto(texto)`
Reemplaza el contenido del componente como texto plano (sin HTML).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `texto` | `string` | Contenido. |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

### `establecerDatos(obj[,actualizar])`
Establece el origen de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |

**Devuelve:** [`Componente`](jsdoc-componente)

### `valor([valor])`
Establece el valor del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. | Si |  |

**Devuelve:** `undefined`|[`componente`](jsdoc-componente)

