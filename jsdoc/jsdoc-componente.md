# `componente`
Objeto base para los componentes.

## Propiedades

### `id`
**Tipo:** `string`  
ID del componente (interno).

### `selector`
**Tipo:** `string`  
Selector CSS del componente.

### `componente`
**Tipo:** `string`  
Tipo de componente.

### `nombre`
**Tipo:** `string`  
Nombre del componente.

### `elemento`
**Tipo:** `Element`|`Node`  
Elemento del componente.

### `contenedor`
**Tipo:** `Element`|`Node`  
Elemento contenedor de la descendencia del componente (puede diferir de `elemento`).

### `contenidoEditable`
**Tipo:** `boolean`  
Indica si presenta contenido editable mediante el editor de texto (doble click).

### `elementoEditable`
**Tipo:** `boolean`  
Si `contenidoEditable` es `true`, este es el elemento que admite edición de texto.

### `elementoEventos`
**Tipo:** `Element`|`Node`  
Elemento al cual se asignan los controladores de eventos por defecto.

### `arrastrable`
**Tipo:** `boolean`  
Indica si el componente se puede arrastrar y soltar.

### `fueInicializado`
**Tipo:** `boolean`  
Indica si la instancia ya fue inicializada.

### `modoEdicionListo`
**Tipo:** `boolean`  
Indica si la instancia ya fue preparado para editar el componente en el editor de vistas.

### `nombreVista`
**Tipo:** `string`  
Nombre de la vista a la cual pertenece la instancia.

### `datos`
**Tipo:** `Object`  
Origen de datos asignado.

### `oculto`
**Tipo:** `boolean`  
Indica si el componente está oculto, lo cual significa que el mismo no se publica en `componentes`, aunque tenga un nombre asignado (es independiente de la visiblidad del elemento del DOM).

### `campo`
**Tipo:** `Element`|`Node`  
Elemento campo, si el componente presenta algún tipo de campo de ingreso (`input`, `textarea`, etc.)

### `prototipo`
**Tipo:** [`componente`](jsdoc-componente)  
Instancia de `componente`.

### `valoresPropiedades`
**Tipo:** `Object`  
Almacen de valores de parámetros.

### `listoEjecutado`
**Tipo:** `boolean`  
Indica si ya fue ejecutado el evento *Listo*.

### `actualizacionEnCurso`
**Tipo:** `boolean`  
Determina si el componente se encuentra en proceso de actualización o redibujado.

### `controlador`
**Tipo:** [`controlador`](jsdoc-controlador)  
Instancia del controlador de la vista a la cual pertenece.

### `clasesCss`
**Tipo:** `*[]`  
Listado todas las de clases CSS propias del componente posibles. Cada componente concreto debe agregar las propias.

### `propiedadesComunes`
**Tipo:** [`Obejct`](jsdoc-obejct)  
Propiedades comunes a todos los componentes.

### `propiedadesConcretas`
**Tipo:** `Object`  
Propiedades del componente concreto (a sobreescribir por el componente concreto).

## Métodos

### `obtenerId()`
**Devuelve:** `string`  
Devuelve el ID de la instancia.

### `obtenerNombreVista()`
**Devuelve:** `string`  
Devuelve el nombre de la vista a la cual pertenece.

### `establecerNombreVista(nombre)`
Asigna el nombre de la vista a la cual pertenece el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la vista. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerVista()`
**Devuelve:** [`componenteVista`](jsdoc-componentevista)  
Devuelve la instancia de la vista (componente `Vista`) a la cual pertenece.

### `obtenerControlador()`
**Devuelve:** [`controlador`](jsdoc-controlador)  
Devuelve la instancia del controlador de la vista a la cual pertenece.

### `obtenerNombre()`
**Devuelve:** `string`  
Devuelve el nombre de la instancia.

### `esComponenteOculto()`  
Devuelve si el componente está oculto o no.

### `establecerComponenteOculto()`
**Devuelve:** [`componente`](jsdoc-componente)  
Establece que el componente está oculto.

### `obtenerTipo()`
**Devuelve:** `string`  
Devuelve el nombre del tipo de componente.

### `obtenerSelector()`
**Devuelve:** `string`  
Devuelve el selector para el elemento.

### `generarSelector([asignar])`
Genera y asigna un selector automático para el elemento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `asignar` | `boolean` | Determina si debe asignarse el nuevo selector o no. | Si | `true` |


**Devuelve:** `string`

### `establecerSelector(nuevo[,actualizar])`
Establece el selector para el elemento, actualizando los estilos preexistentes.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nuevo` | `string`\|`null` | Nuevo selector. Puede ser un ID (#id), clase (.clase) o NULL para remover. |  |  |
| `actualizar` | `boolean` | Determina si se deben actualizar el elemento y los estilos. | Si | `true` |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerElemento()`  
Devuelve el elemento correspondiente a esta instancia, o uno nuevo si es una nueva instancia.

### `obtenerCampo()`  
Devuelve el elemento del campo de esta instancia.

### `obtenerContenedor()`  
Devuelve el elemento correspondiente al contenedor de los hijos de esta instancia.

### `obtenerPropiedades()`  
Devuelve un objeto con todos los parámetros de configuración.

### `esArrastrable()`  
Determina si el componente debe poder arrastrarse para reposicionarse o no.

### `obtenerPadre()`
**Devuelve:** `Object`|`null`  
Devuelve el componente padre.

### `establecerDatos(obj[,actualizar,dispersar,ignorarPropiedad])`
Establece el origen de datos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object` | Objeto a asignar. |  |  |
| `actualizar` | `boolean` | Actualizar el componente luego de establecer el origen de datos. | Si | `true` |
| `dispersar` | `boolean` | Si es `true`, los datos serán aplicados a toda la descendencia en forma recursiva. | Si | `true` |
| `ignorarPropiedad` | `boolean` | Si es `true` no tendrá en cuenta el valor de la propiedad *Propiedad* (`propiedad`) del componente. | Si | `false` |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerDatos()`
**Devuelve:** `Object`  
Devuelve el origen de datos actual.

### `obtenerDatosActualizados([buscarEn])`
Devuelve el origen de datos actualizado con las propiedades que hayan cambiado por tratarse de componentes de ingreso de datos (campos, etc.)  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `buscarEn` | [`componente[]`](jsdoc-componente) | Parámetro de uso interno. Listado de componentes donde realizar la búsqueda de campos. | Si |  |


**Devuelve:** `Object[]`

### `obtenerParametrosPropiedad(nombre)`
Busca una propiedad por su nombre y devuelve sus parámetros.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la propiedad. |  |  |


**Devuelve:** `Object`|`null`

### `fabricarComponente(fn)`
Fabrica una instancia de un componente concreto dada su función.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `fn` |  |  |  |  |



### `clonar(padre[,oculto,elemento])`
Genera y devuelve un nuevo componente con las mismas propiedades y una copia del elemento del DOM.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `padre` | [`componente`](jsdoc-componente) | Padre del nuevo componente. Puede ser null si se especificará elemento. |  |  |
| `oculto` | `boolean` | Determina si el componente debe ser visible o permanecer anónimo aunque tenga un nombre asignado (a nivel API, no interfaz). | Si | `false` |
| `elemento` | `Node`\|`Element` | Elemento del DOM. Si se especifica, en lugar de duplicar el actual, se intentará recuperar el mismo. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `inicializar([omitirEventos])`
Inicializa la instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `omitirEventos` | `boolean` | Si es true, se omitirá la asignación de los eventos predefinidos. | Si | `false` |


**Devuelve:** [`componente`](jsdoc-componente)

### `procesarPropiedades()`
**Devuelve:** [`componente`](jsdoc-componente)  
Verifica y procesa las propiedades al inicializarse la instancia.

### `crear()`  
Crea el elemento del DOM para esta instancia.

### `crearComponente()`  
Crea el elemento del DOM para esta instancia.

### `eliminar([descendencia])`
Elimina el componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `descendencia` | `boolean` | Si está definido y es `true`, indica que se está eliminando el componente por ser descendencia de otro componente eliminado. Parámetro de uso interno; omitir al solicitar eliminar este componente. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `restaurar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Inicializa la instancia en base a su ID y sus parámetros.

### `establecerId(id)`
Establece el ID de la instancia. Si se omite id, intentará configurar el DOM de la instancia con un id previamente asignado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `id` |  |  |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `establecerNombre([nombre,oculto])`
Establece el nombre de la instancia.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nuevo nombre. Si se omite, se mantendrá el valor actual (especificar `null` o `""` para remover el nombre). | Si |  |
| `oculto` | `boolean` | Si es `true`, permanecerá oculto, es decir que no se publicará en componentes. Si se omite, se mantendrá el valor actual. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `actualizando()`  
Devuelve `true` si el componente se encuentra en proceso de actualización o redibujado.

### `actualizar([actualizarHijos])`
Actualiza el componente y sus hijos en forma recursiva (método para sobreescribir.) Este método no redibuja el componente ni reasigna todas sus propiedades. Está diseñado
para poder solicitar al componente que se refresque o vuelva a cargar determinadas propiedades, como el origen de datos. Cada componente concreto lo implementa, o no, de
forma específica.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `actualizarHijos` | `boolean` | Determina si se debe desencadenar la actualización de la descendencia del componente. | Si | `true` |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerEstilos(tamano)`
Devuelve los estilos del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` |  |  |  |  |



### `normalizarValorCss(valor,tipo)`
Valida, corrige y agrega unidades a los valores de propiedades CSS.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` |  |  |  |  |
| `tipo` |  |  |  |  |



### `propiedadAsignada(nombre)`
Determina si la propiedad tiene un valor asignado, no vacío y distinto de null, ya sea global o en algún tamaño de pantalla.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Propiedad a evaluar. |  |  |


**Devuelve:** `boolean`|`null`

### `actualizarPropiedadesExpresiones()`
**Devuelve:** [`componente`](jsdoc-componente)  
Busca las propiedades que tengan asignado un valor con expresiones y aplica los valores resultantes.

### `propiedadModificada(propiedad[,valor,tamano,valorAnterior])`
Actualiza el componente tras la modificación de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `propiedad` | `string` | Nombre de la propiedad. |  |  |
| `valor` | `*` | Valor asignado. | Si |  |
| `tamano` | `string` | Tamaño de pantalla. | Si | `"g"` |
| `valorAnterior` | `*` | Valor anterior. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `preservarClasesCss()`  
Actualiza `clasesCssEstablecidas` con las clases internas actualmente asignadas, a fin de poder reestablecerse mediante `establecerClasesCss()`.

### `establecerClasesCss()`  
Establece o reestablece las clases CSS propias del componente.

### `postPropiedadModificada()`
**Devuelve:** [`componente`](jsdoc-componente)  
Realiza tareas de mantenimiento tras modificarse una propiedad (método de uso interno). Este método se implementa porque en los componentes
concretos no es obligatorio invocar `propiedadModificada()` en el padre (es decir, en esta clase), por lo que buscamos hacer la limpieza en
un paso posterior.

### `propiedadAdaptada(tamano,nombre)`
Devuelve el valor efectivo de la propiedad, que puede ser heredado desde un tamaño de pantalla menor al solicitado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño de pantalla. |  |  |
| `nombre` | `string` | Nombre de la propiedad. |  |  |


**Devuelve:** `string`|`null`

### `propiedadObj(nombre,valor)`
Establece o devuelve el valor de una propiedad como objeto (sin filtrar por tamaño).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `valor` |  |  |  |  |



### `buscarPropiedad(nombre)`
Devuelve la definición de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |



### `propiedad(tamano,nombre[,valor])`
Establece o devuelve el valor de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño de pantalla (xl, lg, md, sm, xs). Especificar xs, g o NULL trabajará con el valor global. |  |  |
| `nombre` | `string` | Nombre de la propiedad. |  |  |
| `valor` | `*` | Valor a asignar. Si se omite, devolverá el valor de `nombre`. | Si |  |



#### Sobrecarga 2: `propiedad(nombre[,valor])`
Establece o devuelve el valor de una propiedad en forma global.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la propiedad. |  |  |
| `valor` | `*` | Valor a asignar. Si se omite, devolverá el valor de `nombre`. | Si |  |



#### Sobrecarga 3: `propiedad(evaluarExpresiones,tamano,nombre[,valor])`
Establece o devuelve el valor de una propiedad.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evaluarExpresiones` | `boolean` | Determina si se deben evaluar, o no, las expresiones. |  |  |
| `tamano` | `string` | Tamaño de pantalla (xl, lg, md, sm, xs). Especificar xs, g o NULL trabajará con el valor global. |  |  |
| `nombre` | `string` | Nombre de la propiedad. |  |  |
| `valor` | `*` | Valor a asignar. Si se omite, devolverá el valor de `nombre`. | Si |  |



#### Sobrecarga 4: `propiedad(evaluarExpresiones,nombre[,valor])`
Establece o devuelve el valor de una propiedad en forma global.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evaluarExpresiones` | `boolean` | Determina si se deben evaluar, o no, las expresiones. |  |  |
| `nombre` | `string` | Nombre de la propiedad. |  |  |
| `valor` | `*` | Valor a asignar. Si se omite, devolverá el valor de `nombre`. | Si |  |



### `obtenerListadoPropiedades(tamano)`
Devuelve el listado de propiedades ordenadas por grupo con valores.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` |  |  |  |  |



### `establecerPropiedades(obj)`
Reestablece la configuración a partir de un objeto previamente generado con obtenerPropiedades().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` |  |  |  |  |



### `valor([valor])`
Devuelve o establece el valor del componente. Si el componente no es un campo, devolverá `null`.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` | Valor a establecer. Si se omite, devolverá el valor actual. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)|`undefined`|`*`

### `establecerEventos()`
**Devuelve:** [`componente`](jsdoc-componente)  
Establece los eventos predeterminados.

### `evaluarExpresion(cadena[,objeto])`
Evalúa una expresión incluyendo las variables relacionadas al componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cadena` | `string` | Cadena a evaluar. |  |  |
| `objeto` | `*` | Valor de `objeto`. | Si | `this.datos` |


**Devuelve:** `*`

### `procesarCadenaEvento(nombre[,evento])`
Procesa una cadena que representa el controlador de un evento, almacenada en las propiedades del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la propiedad a leer. |  |  |
| `evento` | `Object` | Objeto del evento. | Si |  |


**Devuelve:** `*`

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

### `eventoExterno(valor,evento)`
Recepción de eventos externos. Los eventos externos son desencadenados por aquellos navegadores con el formato `nombre:...` donde `nombre` es el nombre del componente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `*` |  |  |  |
| `evento` | `Object` |  |  |  |


**Devuelve:** `*`

### `click(evento)`
Evento Click. Devolver `true` suprimirá el evento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | [`MouseEvent`](jsdoc-mouseevent) | Parámetros del evento. |  |  |


**Devuelve:** `boolean`

### `menuContextual(evento)`
Evento Menú contextual. Devolver `true` suprimirá el evento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | [`MouseEvent`](jsdoc-mouseevent) | Parámetros del evento. |  |  |


**Devuelve:** `boolean`

### `intro(evento)`
Evento intro. Devolver `true` suprimirá el evento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | [`KeyboardEvent`](jsdoc-keyboardevent) | Parámetros del evento. |  |  |


**Devuelve:** `boolean`

### `modificacion(evento)`
Evento keydown. Devolver `true` suprimirá el evento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `evento` | [`KeyboardEvent`](jsdoc-keyboardevent) | Parámetros del evento. |  |  |


**Devuelve:** `boolean`

### `inicializado()`
**Devuelve:** `boolean`|`undefined`  
Evento 'Inicializado'.

### `insertado()`
**Devuelve:** `boolean`|`undefined`  
Evento 'Insertado'. El evento Insertado es invocado cuando el component es insertado en el DOM, ya sea tras ser creado o al
ser movido, únicamente en modo de edición.

### `listo()`
**Devuelve:** `boolean`|`undefined`  
Evento Listo.

### `fin()`  
Evento `fin`.

### `tamano(tamano,tamanoAnterior)`
Evento 'Tamaño'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tamano` | `string` | Tamaño actual (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'`). |  |  |
| `tamanoAnterior` | `string`\|`null` | Tamaño anterior (`'xl'`,`'lg'`,`'md'`,`'sm'`,`'xs'` o `null` si es la primer invocación al cargar la vista). |  |  |



### `editor()`
**Devuelve:** `boolean`|`undefined`  
Evento `editor`.

### `editorDesactivado()`
**Devuelve:** `boolean`|`undefined`  
Evento `editorDesactivado`.

### `editando()`
**Devuelve:** `boolean`  
Devuelve si ya fue preparado para editar.

### `seleccionado(estado)`
Evento 'Seleccionado'.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `estado` | `boolean` |  |  |  |


**Devuelve:** `boolean`|`undefined`

### `navegacion(nombreVista)`
Evento 'Navegación'. Devolver `true` suspenderá la navegación.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreVista` | `string` | Nombre de la vista de destino. |  |  |


**Devuelve:** `boolean`|`undefined`

### `volver()`
**Devuelve:** `boolean`|`undefined`  
Evento 'Volver'. Devolver `true` suspenderá la navegación.

### `enviarFormulario()`
**Devuelve:** [`componente`](jsdoc-componente)  
Intenta enviar el formulario (componente Formulario) al que pertenece el componente.

### `obtenerConfigComponente()`
**Devuelve:** `Object`  
Devuelve la configuración del tipo de componente.

### `foco()`  
Da foco al componente.

### `habilitado()`
**Devuelve:** `boolean`  
Devuelve si el componente se encuentra habilitado.

### `habilitar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Habilita el componente (acceso directo a establecer la propiedad deshabilitado=false).

### `deshabilitar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Deshabilita el componente (acceso directo a establecer la propiedad deshabilitado=true).

### `visible()`
**Devuelve:** `boolean`  
Devuelve si el componente se encuentra visible *de acuerdo a su propiedad `visibilidad`* (no tiene en cuentra otros
posibles estilos que puedan mantenerlo oculto).

### `ocultar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Oculta el componente (acceso directo a establecer la propiedad visibilidad=oculto).

### `mostrar()`
**Devuelve:** [`componente`](jsdoc-componente)  
Muestra el componente (acceso directo a establecer la propiedad visibilidad=visible).

### `obtenerPadre([filtro])`
Devuelve el componente padre o un componente de su ascendencia que coincida con el filtro.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `filtro` | `Object` | Filtro para la búsqueda en la asecendencia. Si se omite, devolverá el padre del componente. | Si |  |
#### Propiedades de `filtro`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `componente` | `string` | Tipo de componente. | Si |  |
| `nombre` | `string` | Nombre del componente. | Si |  |
| `elemento` | `Object` | Filtro por propiedades del elemento del DOM (filtro compatible con `Node.es()`). | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerHijos([filtro])`
Devuelve un array de componentes hijos o un listado de componentes de su descendencia que coincidan con el filtro.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `filtro` | `Object` | Filtro para la búsqueda en la asecendencia. Si se omite, devolverá el padre del componente. | Si |  |
#### Propiedades de `filtro`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `componente` | `string` | Tipo de componente. | Si |  |
| `nombre` | `string` | Nombre del componente. | Si |  |
| `elemento` | `Object` | Filtro por propiedades del elemento del DOM (filtro compatible con `Node.es()`). | Si |  |


**Devuelve:** [`Componente[]`](jsdoc-componente)

### `mover(orden)`
Mueve el componente a una nueva posición dentro del padre.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `orden` | `number` | Nueva posición, comenzando desde `0`. |  |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `ocultarDescendencia([comp])`
Establece toda la descendencia como oculta.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `comp` | [`componente`](jsdoc-componente) | Uso interno. | Si |  |


**Devuelve:** [`componente`](jsdoc-componente)

### `obtenerValores()`
**Devuelve:** `Object`  
Busca todos los componentes con nombre que desciendan de este componente y devuelve un objeto con sus valores.

### `establecerValores(valores[,inclusoOcultos])`
Establece los valores de todos los componentes cuyos nombres coincidan con las propiedades del objeto.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valores` | `Object` | Pares nombre/valor a asignar. |  |  |
| `inclusoOcultos` | `boolean` | Asignar componentes ocultos también. | Si | `false` |


**Devuelve:** [`componente`](jsdoc-componente)

### `limpiarValores()`
**Devuelve:** [`componente`](jsdoc-componente)  
Limpia los valores de todos los componentes con nombre que desciendan de este componente.

