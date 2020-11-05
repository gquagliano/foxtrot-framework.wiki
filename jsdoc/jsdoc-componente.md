# `componente`
Objeto base para los componentes.

## Métodos

### `obtenerId`
Devuelve el ID de la instancia.  
### `obtenerNombreVista`
Devuelve el nombre de la vista a la cual pertenece.  
### `establecerNombreVista`
Asigna el nombre de la vista a la cual pertenece el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la vista. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerVista`
Devuelve la instancia de la vista (componente) a la cual pertenece.  
### `obtenerNombre`
Devuelve el nombre de la instancia.  
### `esComponenteOculto`
Devuelve si el componente está oculto o no.  
### `establecerComponenteOculto`
Establece que el componente está oculto.  

**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerTipo`
Devuelve el nombre del tipo de componente.  

**Devuelve:** `string`

### `obtenerSelector`
Devuelve el selector para el elemento.  

**Devuelve:** `string`

### `generarSelector`
Genera y asigna un selector automático para el elemento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `asignar` | `boolean` | Determina si debe asignarse el nuevo selector o no. | Si | `true` |


**Devuelve:** `string`

### `establecerSelector`
Establece el selector para el elemento, actualizando los estilos preexistentes.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nuevo` | `string`\|`null` | Nuevo selector. Puede ser un ID (#id), clase (.clase) o NULL para remover. |  |  |
| `actualizar` | `boolean` | Determina si se deben actualizar el elemento y los estilos. | Si | `true` |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerElemento`
Devuelve el elemento correspondiente a esta instancia, o uno nuevo si es una nueva instancia.  
### `obtenerCampo`
Devuelve el elemento del campo de esta instancia.  
### `obtenerContenedor`
Devuelve el elemento correspondiente al contenedor de los hijos de esta instancia.  
### `obtenerPropiedades`
Devuelve un objeto con todos los parámetros de configuración.  
### `esArrastrable`
Determina si el componente debe poder arrastrarse para reposicionarse o no.  
### `obtenerPadre`
Devuelve el componente padre.  

**Devuelve:** `Object`|`null`

### `establecerDatos`
Establece el origen de datos. El mismo será aplicado a toda la descendencia en forma recursiva (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `establecerDatosComponente`
Establece el origen de datos. El mismo será aplicado a toda la descendencia en forma recursiva.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |


**Devuelve:** [`Componente`](jsdoc-componente)

### `obtenerDatos`
Devuelve el origen de datos actual.  

**Devuelve:** `Object`

### `obtenerParametrosPropiedad`
Busca una propiedad por su nombre y devuelve sus parámetros.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la propiedad. |  |  |


**Devuelve:** `Object`|`null`

### `fabricarComponente`
Fabrica una instancia de un componente concreto dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `fn` |  |  |  |  |

### `clonar`
Genera y devuelve un nuevo componente con las mismas propiedades y una copia del elemento del DOM.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `padre` | [`componente`](jsdoc-componente) | Padre del nuevo componente. Puede ser null si se especificará elemento. |  |  |
| `oculto` | `boolean` | Determina si el componente debe ser visible o permanecer anónimo aunque tenga un nombre asignado (a nivel API, no interfaz). | Si | `false` |
| `elemento` | `Node`\|`Element` | Elemento del DOM. Si se especifica, en lugar de duplicar el actual, se intentará recuperar el mismo. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `inicializar`
Inicializa la instancia (método para sobreescribir).  
### `inicializarComponente`
Inicializa la instancia (método común para todos los componentes).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `omitirEventos` | `boolean` | Si es true, se omitirá la asignación de los eventos predefinidos. | Si | `false` |

### `procesarPropiedades`
Verifica y procesa las propiedades al inicializarse la instancia.  

**Devuelve:** [`componente`](jsdoc-componente)

### `crear`
Crea el elemento del DOM para esta instancia (método para sobreescribir).  
### `crearComponente`
Crea el elemento del DOM para esta instancia.  
### `eliminar`
Elimina el componente (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `boolean` | Si está definido y es `true`, indica que se está eliminando el componente por ser descendencia de otro componente eliminado. Parámetro de uso interno; omitir al solicitar eliminar este componente. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `eliminarComponente`
Elimina el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `boolean` | Si está definido y es `true`, indica que se está eliminando el componente por ser descendencia de otro componente eliminado. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `restaurar`
Inicializa la instancia en base a su ID y sus parámetros (método para sobreescribir).  
### `restaurarComponente`
Inicializa la instancia en base a su ID y sus parámetros.  
### `establecerId`
Establece el ID de la instancia. Si se omite id, intentará configurar el DOM de la instancia con un id previamente asignado (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `id` |  |  |  |  |

### `establecerIdComponente`
Establece el ID de la instancia. Si se omite id, intentará configurar el DOM de la instancia con un id previamente asignado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `id` |  |  |  |  |

### `establecerNombre`
Establece el nombre de la instancia (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nuevo nombre. |  |  |
| `oculto` | `boolean` | Si es true, permanecerá oculto, es decir que no se publicará en componentes. | Si | `false` |


**Devuelve:** [`componente`](jsdoc-componente)

### `establecerNombreComponente`
Establece el nombre de la instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |

### `actualizar`
Actualiza el componente y sus hijos en forma recursiva (método para sobreescribir.) Este método no redibuja el componente ni reasigna todas sus propiedades. Está diseñado
para poder solicitar al componente que se refresque o vuelva a cargar determinadas propiedades, como el origen de datos. Cada componente concreto lo implementa, o no, de
forma específica.  
### `actualizarComponente`
Actualiza el componente y sus hijos en forma recursiva.  
### `obtenerEstilos`
Devuelve los estilos del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` |  |  |  |  |

### `normalizarValorCss`
Valida, corrige y agrega unidades a los valores de propiedades CSS.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` |  |  |  |  |
| `tipo` |  |  |  |  |

### `propiedadAsignada`
Determina si la propiedad tiene un valor asignado, no vacío y distinto de null, ya sea global o en algún tamaño de pantalla.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Propiedad a evaluar. |  |  |


**Devuelve:** `boolean`|`null`

### `propiedadModificada`
Actualiza el componente tras la modificación de una propiedad (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

### `propiedadModificadaComponente`
Actualiza el componente tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` |  |  |  |  |
| `valor` |  |  |  |  |
| `tamano` |  |  |  |  |
| `valorAnterior` |  |  |  |  |

### `propiedadAdaptada`
Devuelve el valor efectivo de la propiedad, que puede ser heredado desde un tamaño de pantalla menor al solicitado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño de pantalla. |  |  |
| `nombre` | `string` | Nombre de la propiedad. |  |  |


**Devuelve:** `string`|`null`

### `propiedadObj`
Establece o devuelve el valor de una propiedad como objeto (sin filtrar por tamaño).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `valor` |  |  |  |  |

### `buscarPropiedad`
Devuelve la definición de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |

### `propiedad`
Establece o devuelve el valor de una propiedad.  

#### Sobrecarga 1
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` |  |  |  |  |
| `b` |  |  |  |  |
| `c` |  |  |  |  |

#### Sobrecarga 2
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `a` |  |  |  |  |
| `b` |  |  |  |  |
| `c` |  |  |  |  |

### `obtenerListadoPropiedades`
Devuelve el listado de propiedades ordenadas por grupo con valores.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` |  |  |  |  |

### `establecerPropiedades`
Reestablece la configuración a partir de un objeto previamente generado con obtenerPropiedades().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` |  |  |  |  |

### `valor`
Devuelve o establece el valor del componente (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. Si se omite, devolverá el valor actual. | Si |  |


**Devuelve:** `*`|`undefined`

### `establecerEventos`
Establece los eventos predeterminados (método para sobreescribir).  
### `establecerEventosComponente`
Establece los eventos predeterminados.  
### `procesarCadenaEvento`
Procesa una cadena que representa el manejador de un evento, almacenada en las propiedades del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la propiedad a leer. |  |  |
| `evento` | `Object` | Objeto del evento. | Si |  |


**Devuelve:** `*`

### `procesarEvento`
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

### `eventoExterno`
Recepción de eventos externos (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` |  |  |  |
| `evento` | `Object` |  |  |  |


**Devuelve:** `*`

### `click`
Evento Click (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `clickComponente`
Evento Click.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `menuContextual`
Evento Menú contextual (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `menuContextualComponente`
Evento Menú contextual.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `intro`
Evento intro (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `introComponente`
Evento intro.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `modificacion`
Evento Modificacion (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `modificacionComponente`
Evento keydown.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | `Object` | Parámetros del evento. |  |  |

### `inicializado`
Evento 'Inicializado' (método para sobreescribir).  
### `insertado`
Evento 'Insertado'. El evento Insertado es invocado cuando el component es insertado en el DOM, ya sea tras ser creado o al
ser movido, únicamente en modo de edición.  
### `listo`
Evento Listo (método para sobreescribir).  

**Devuelve:** [`componente`](jsdoc-componente)

### `listoComponente`
Evento Listo.  

**Devuelve:** [`componente`](jsdoc-componente)

### `editor`
Evento `editor` (método para sobreescribir).  

**Devuelve:** [`componente`](jsdoc-componente)

### `editorComponente`
Evento `editor`.  

**Devuelve:** [`componente`](jsdoc-componente)

### `editorDesactivado`
Evento `editorDesactivado` (método para sobreescribir).  

**Devuelve:** [`componente`](jsdoc-componente)

### `editorDesactivadoComponente`
Evento `editorDesactivado`.  

**Devuelve:** [`componente`](jsdoc-componente)

### `seleccionado`
Evento 'Seleccionado' (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `estado` | `boolean` |  |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `seleccionadoComponente`
Evento 'Seleccionado'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `estado` | `boolean` |  |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `navegacion`
Evento 'Navegación' (método para sobreescribir).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreVista` | `string` | Nombre de la vista de destino. |  |  |

### `volver`
Evento 'Volver' (método para sobreescribir).  

**Devuelve:** `boolean`

### `enviarFormulario`
Intenta enviar el formulario (componente Formulario) al que pertenece el componente.  

**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerConfigComponente`
Devuelve la configuración del tipo de componente.  

**Devuelve:** `Object`

### `foco`
Da foco al componente.  
### `habilitado`
Devuelve si el componente se encuentra habilitado.  

**Devuelve:** `boolean`

### `habilitar`
Habilita el componente (acceso directo a establecer la propiedad deshabilitado=false).  

**Devuelve:** [`componente`](jsdoc-componente)

### `deshabilitar`
Deshabilita el componente (acceso directo a establecer la propiedad deshabilitado=true).  

**Devuelve:** [`componente`](jsdoc-componente)

### `ocultar`
Oculta el componente (acceso directo a establecer la propiedad visibilidad=oculto).  

**Devuelve:** [`componente`](jsdoc-componente)

### `mostrar`
Muestra el componente (acceso directo a establecer la propiedad visibilidad=visible).  

**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerPadre`
Devuelve el componente padre.  

**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerHijos`
Devuelve un array de componentes hijos.  

**Devuelve:** [`Componente[]`](jsdoc-componente)

### `mover`
Mueve el componente a una nueva posición dentro del padre.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `orden` | `number` | Nueva posición, comenzando desde `0`. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `ocultarDescendencia`
Establece toda la descendencia como oculta.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `comp` | [`componente`](jsdoc-componente) | Uso interno. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerValores`
Busca todos los componentes con nombre que desciendan de este componente y devuelve un objeto con sus valores.  

**Devuelve:** `Object`

### `establecerValores`
Establece los valores de todos los componentes cuyos nombres coincidan con las propiedades del objeto.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valores` | `Object` | Pares nombre/valor a asignar. |  |  |


**Devuelve:** [`\Componente`](jsdoc-componente)

### `limpiarValores`
Limpia los valores de todos los componentes con nombre que desciendan de este componente.  

**Devuelve:** [`\Componente`](jsdoc-componente)

