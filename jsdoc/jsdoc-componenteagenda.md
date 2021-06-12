# `componenteAgenda`
Componente concreto Agenda.

Extiende: [`componente`](jsdoc-componente)
## Métodos

### `inicializar()`
Inicializa la instancia tras ser creada o restaurada.  
### `crear()`
Crea el elemento del DOM para esta instancia.  
### `listo()`
Evento Listo.  
### `procesarEvento(nombre,propiedad[,metodo,evento,parametros,retorno,silencioso,nuevaVentana])`
Procesa un evento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del evento. |  |  |
| `propiedad` | `string` | Nombre de la propiedad. |  |  |
| `metodo` | `string` | Método interno del componente. | Si |  |
| `evento` | `Event` | Objeto nativo del evento. | Si |  |
| `parametros` | `*` | Parámetros a pasar a la función. | Si |  |
| `retorno` | `function` | Función de retorno. | Si |  |
| `silencioso` | `boolean` | Deshabilita la precarga en caso de llamados al servidor. | Si | `false` |
| `nuevaVentana` | `boolean` | En caso de navegación, abrir la nueva vista o URL en una nueva ventana. | Si | `false` |

**Devuelve:** [`ajax`](jsdoc-ajax)|`*`|`undefined`

### `propiedadModificada(propiedad,valor,tamano,valorAnterior)`
Actualiza el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

### `sincronizar(parametros)`
Sincroniza el componente con otros componentes Agenda.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `parametros` |  |  |  |  |

**Devuelve:** [`componenteAgenda`](jsdoc-componenteagenda)

### `obtenerParametros()`
Devuelve los parámetros para la sincronización.  
**Devuelve:** `Object`

### `actualizarIterativo()`
Actualiza el componente.  
**Devuelve:** [`componenteAgenda`](jsdoc-componenteagenda)

### `generarFondo()`
Genera y asigna la imagen de fondo.  
### `construirHorarios()`
Construye la barra lateral de horarios.  
### `generarItem(destino,objeto,indice)`
Genera y agrega un nuevo item correspondiente a un elemento del origen de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `destino` | `Node` | Elemento de destino. |  |  |
| `objeto` | `*` | Objeto o elemento del origen de datos. |  |  |
| `indice` | `number` | Indice del elemento en el listado u origen de datos. |  |  |

**Devuelve:** `Node`

### `generarItems([indice,listado,destino])`
Genera los items del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `indice` | `number` | Índice del objeto de datos que se desea generar. Si se omite, iterará sobre todo el origen de datos.  | Si |  |
| `listado` | `object[]` | Listado a utilizar. Por defecto, utilizará el origen de datos. | Si |  |
| `destino` | `Node` | Elemento de destino. Por defecto, utilizará el elemento del componente. | Si |  |

**Devuelve:** [`componenteAgenda`](jsdoc-componenteagenda)

### `posicionarEventos([preservarLimites])`
Calcula el posicionamiento de los eventos de acuerdo a su horario.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `preservarLimites` | `boolean` | Preservar límites de horarios mínimos - máximos. | Si | `false` |

**Devuelve:** `Object[]`

### `deshabilitarHorarios([horarios])`
Deshabilita los rangos horarios especificados. No afecta los horarios mínimos o máximos. Nótese que se descartarán horarios que hayan sido
deshabilitados previamente, y que no puede utilizarse en combinación con la propiedad *Horarios deshabilitados* (`deshabilitados`).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `horarios` | `Object[]` | Listado de horarios a deshabilitar. Cada uno debe presentar dos propiedades, *hora desde* y *hora hasta*, respetando la configuración de *Propiedad desde* (`propiedadDesde`), *Propiedad hasta* (`propiedadHasta`) y *Modo* (`modo`). | Si |  |

**Devuelve:** [`componenteAgenda`](jsdoc-componenteagenda)

### `actualizarEventos(datos)`
Actualiza los contenedores de los eventos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `datos` | `Object[]` | Listado de eventos. |  |  |

**Devuelve:** [`componenteAgenda`](jsdoc-componenteagenda)

### `construirHorariosDeshabilitados()`
Genera y posiciona los elementos para cubrir los horarios deshabilitados.  
**Devuelve:** [`componenteAgenda`](jsdoc-componenteagenda)

### `senalarHoraActual()`
Genera el indicador de la hora actual, si corresponde.  
**Devuelve:** [`componenteAgenda`](jsdoc-componenteagenda)

