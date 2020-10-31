### `ui`


### Métodos

#### `obtenerMarco`
  
#### `obtenerDocumento`
  
#### `obtenerCuerpo`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `vista` |  |  |  |  |

#### `obtenerElementoEstilos`
  
#### `obtenerUrlBase`
  
#### `esCordova`
  
#### `obtenerEstilos`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `selector` |  |  |  |  |
| `tamano` |  |  |  |  |
| `origen` |  |  |  |  |

#### `agregarHojaEstilos`
Agrega una hoja o un listado de hojas de estilos.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `url` |  |  |  |  |

#### `procesarObjetoEstilos`
Procesa un objeto de estilos y establece los estilos contenidos en el mismo para el selector dado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `selector` | `string` | Selector. |  |  |
| `obj` | `Object[]` | Estilos (objeto compatible con la salida de obtenerEstilos()). |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `establecerEstilosSelector`
Establece los estilos para un selector.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `selector` | `string` | Selector. |  |  |
| `css` | `string`\|`Object[]` | Estilos. Puede ser código CSS o un objeto compatible con la salida de obtenerEstilos(). |  |  |
| `tamano` | `string`\|`null` | Tamaño de pantalla. Si se omite, o si es null, se establecerán los estilos generales (sin media query). | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `removerEstilos`
Elimina los estilos para el selector especificado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `selector` | `string` | Selector. |  |  |
| `tamano` | `string` | Tamaño. Si se omite, se eliminarán todos los estilos para todos los tamaños. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `renombrarEstilos`
Renombra los estilos para un selector dado (todos los tamaños).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `selector` | `string` | Selector actual. |  |  |
| `selectorNuevo` | `string` | Selector nuevo. |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `registrarAplicacion`
Registra e instancia la clase principal de la aplicación.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `funcion` | `function` |  |  |  |

#### `obtenerAplicacion`
Devuelve la instancia de la clase principal de la aplicacion.  
**Devuelve:** [`Aplicacion`](jsdoc-aplicacion)

#### `aplicacion`
Devuelve la instancia de la clase principal de la aplicacion (alias de ui.obtenerAplicacion()).  
**Devuelve:** [`Aplicacion`](jsdoc-aplicacion)

#### `generarId`
  
#### `generarSelector`
Genera y devuelve un selector CSS único.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tipo` | `string` | Tipo de componente. | Si |  |
| `nombre` | `string` | Nombre del componente. | Si |  |

**Devuelve:** `string`

#### `registrarComponente`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `funcion` |  |  |  |  |
| `configuracion` |  |  |  |  |

#### `obtenerConfigComponente`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |

#### `obtenerComponentes`
  
#### `crearComponente`
Crea una instancia de un componente dado su nombre.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `comp` | `Object`\|`string` | Nombre del componente u objeto que representa el componente, si se está creando un componente previamente guardado (desde JSON). |  |  |
| `vista` | `string` | Nombre de la vista. | Si |  |

**Devuelve:** [`Componente`](jsdoc-componente)

#### `obtenerInstanciasComponentes`
Devuelve las instancias de los componentes existentes.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `vista` |  |  |  |  |

#### `obtenerInstanciaComponente`
Devuelve la instancia de un componente dado su ID, instancia, nombre o elemento del DOM.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `param` | `*` | Valor a evaluar. |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

#### `componente`
Devuelve la instancia de un componente dado su ID, instancia, nombre o elemento del DOM (alias de ui.obtenerInstanciaComponente(param)).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `param` | `*` | Valor a evaluar. |  |  |

**Devuelve:** [`Componente`](jsdoc-componente)

#### `eliminarInstanciaComponente`
Elimina la instancia de un componente dado su ID, instancia, nombre o elemento del DOM.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `param` |  |  |  |  |

#### `obtenerValores`
Busca todos los componentes con nombre y devuelve un objeto con sus valores.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreVista` | `string` | Nombre de la vista. Si se omite, se devolverán todos los campos de la página. | Si |  |

**Devuelve:** `Object`

#### `establecerValores`
Establece los valores de todos los componentes cuyos nombres coincidan con las propiedades del objeto.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `objeto` |  |  |  |  |
| `nombreVista` | `string` | Nombre de la vista. Si se omite, se aplicará sobre todos los campos de la página. | Si |  |

#### `obtenerHtml`
Devuelve el HTML de la vista.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `paginaCompleta` | `boolean` | Determina si debe devolver el HTML de la página completa o, por el contrario, solo del cuerpo. | Si | `true` |

**Devuelve:** `string`

#### `obtenerCss`
Devuelve el CSS de la vista.  
#### `obtenerJson`
Genera y devuelve un JSON con las relaciones entre el DOM y los componentes.  
#### `obtenerJsonComponente`
Genera y devuelve el objeto correspondiente a un componente en particular para ser almacenado en el JSON.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `*` | Instancia o cualquier valor que identifique al componente compatible con obtenerInstanciaComponente(). |  |  |

**Devuelve:** `Object`

#### `reemplazarHtml`
Inserta el código html en el cuerpo del editor. Este método solo debería utilizarse en modo edición.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `html` |  |  |  |  |

#### `establecerJson`
Almacena el JSON para la vista principal.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `valor` | `Object`\|`string` | Objeto o JSON codificado. |  |  |

#### `procesarJson`
Inicializa la vista y sus componentes dado su json.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `json` | `Object` | Objeto (JSON de la vista decodificado). |  |  |
| `controlador` | [`controlador`](jsdoc-controlador) | Instancia del controlador de la vista. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `crearControlador`
Crea la instancia del controlador.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `principal` |  |  |  |  |

#### `limpiar`
Limpia todos los parámetros de la ui.  
#### `obtenerInstanciasVistas`
  
#### `obtenerInstanciaVista`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |

#### `establecerNombreVistaPrincipal`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |

#### `obtenerNombreVistaPrincipal`
  
#### `obtenerInstanciaVistaPrincipal`
  
#### `vista`
Devuelve la instancia de la vista (es decir, del componente, no del controlador).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la vista embebible. Si se omite, devolverá la vista principal. | Si |  |

**Devuelve:** [`Componente`](jsdoc-componente)

#### `actualizar`
Desencadena la actualización de componentes en toda la vista. Este método no redibuja todos los componentes ni reasigna todas las propiedades de cada uno. Está diseñado  
para poder solicitar a los componentes que se refresquen o vuelvan a cargar determinadas propiedades, como el origen de datos. Cada componente lo implementa, o no, de  
forma específica.  
#### `obtenerVistaEmbebible`
Recupera el código HTML y JSON de una vista embebible y envía un objeto {json,html} a la función especificada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la vista. |  |  |
| `retorno` | `function` | Función de retoro. |  |  |
| `precarga` | `boolean`\|`string` | Mostrar precarga. TRUE para la precarga normal, "barra" para utilizar la barra de progreso o FALSE para deshabilitar. | Si | `"barra"` |

**Devuelve:** [`ui`](jsdoc-ui)

#### `registrarControlador`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `funcion` |  |  |  |  |

#### `obtenerInstanciaControladorPrincipal`
Devuelve el controlador de la vista principal.  
#### `controlador`
Devuelve la instancia del controlador.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del controlador de vista embebible. Si se omite, devolverá el controlador de la vista principal. | Si |  |

**Devuelve:** [`Controlador`](jsdoc-controlador)

#### `obtenerControladores`
Devuelve el listado de controladores disponibles.  
#### `obtenerInstanciasControladores`
Devuelve el listado de controladores instanciados.  
#### `obtenerInstanciaControlador`
Busca y devuelve un controlador dado su nombre, creándolo si no existe.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` |  |  |  |  |
| `principal` |  |  |  |  |

#### `obtenerInstanciaControladorVista`
Devuelve la instancia del controlador para la vista dada. No creará el controlador si no existe.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la vista. |  |  |

**Devuelve:** [`controlador`](jsdoc-controlador)|`null`

#### `registrarModulo`
Registra un módulo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del módulo. |  |  |
| `funcion` | `function` | Función. |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `obtenerInstanciaModulo`
Crea y devuelve una nueva instancia del módulo especificado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del módulo. |  |  |

**Devuelve:** [`Modulo`](jsdoc-modulo)

#### `establecerModoEdicion`
  
#### `enModoEdicion`
  
#### `obtenerTamano`
Devuelve el tamaño de pantalla como string: xs|sm|md|lg|xl.  
#### `obtenerTamanos`
Devuelve todos los posibles tamaños con formato {nombre:ancho máximo}.  
#### `obtenerArrayTamanos`
Devuelve los nombres de los posibles tamaños como array ordenado de menor a mayor.  
#### `obtenerTamanosPx`
Devuelve todos los posibles tamaños con formato {ancho máximo:nombre}.  
#### `cargarJs`
Inlcuye un archivo js, invocando el callback cuando el archivo haya sido cargado y ejecutado.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` |  |  |  |  |
| `funcion` |  |  |  |  |

#### `cargarCss`
Inlcuye un archivo CSS.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` |  |  |  |  |

#### `esMovil`
Determina si se está ejecutando en un dispositivo móvil.  
#### `evaluarExpresion`
Evalúa una expresión utilizando el intérprete configurado con diferentes objetos predefinidos relacionados a la interfaz y la aplicación.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cadena` |  |  |  |  |
| `variables` |  |  |  |  |
| `funciones` |  |  |  |  |
##### Propiedades de `cadena Cadena a evaluar`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `` | `string` |  |  |  |
##### Propiedades de `variables] Variables adicionales`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `` | `Object` |  | Si |  |
##### Propiedades de `funciones] Funciones adicionales`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `` | `Object` |  | Si |  |

#### `registrarEnrutador`
Registra un enrutador.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` |  |  |  |
| `funcion` | `function` |  |  |  |

#### `obtenerEnrutador`
Devuelve la instancia del enrutador.  
#### `enrutador`
Devuelve la instancia del enrutador (alias de ui.obtenerEnrutador()).  
#### `procesarUrl`
  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `url` |  |  |  |  |

#### `irA`
Navega a la vista o URL especificada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | URL o nombre de vista de destino. |  |  |
| `nuevaVentana` | `boolean` | Abrir en una nueva ventana. | Si | `false` |

**Devuelve:** [`ui`](jsdoc-ui)

#### `noIrA`
Cambia la URL hacia la vista o URL especificada, sin navegar hacia ella.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | URL o nombre de vista de destino. |  |  |
| `nuevaVentana` | `boolean` | Abrir en una nueva ventana. | Si | `false` |

**Devuelve:** [`ui`](jsdoc-ui)

#### `volver`
Vuelve a la URL anterior. Este método no invoca el evento 'volver'.  
**Devuelve:** [`ui`](jsdoc-ui)

#### `cambiarUrl`
Cambia la URL sin navegar hacia la misma.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `url` | `string` | URL de destino. |  |  |
| `estado` | `Object` | Estado. | Si | `null` |

**Devuelve:** [`ui`](jsdoc-ui)

#### `abrirVentana`
Abre una ventana emergente con la vista o URL especificada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `ruta` | `string` | URL o nombre de vista de destino. |  |  |

#### `establecerEventos`
Establece los eventos globales de la interfaz.  
**Devuelve:** [`ui`](jsdoc-ui)

#### `evento`
Invoca el método correspondiente al evento en todos los controladores.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre del evento. |  |  |
| `params` | `*` | Parámetros a pasar al método. | Si |  |

**Devuelve:** `boolean`

#### `eventoComponentes`
Invoca el método correspondiente al evento en todos los componentes.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `origen` | `Object` | Repositorio de componentes. Especificar NULL para ejecutar en todos los componentes del sistema. |  |  |
| `nombre` | `string` | Nombre del evento. |  |  |
| `soloImplementados` | `boolean` | Si es true, solo invocará aquellos métodos implementados en el componente concreto (no invocará métodos heredados). | Si | `false` |
| `params` | `*` | Parámetros a pasar al método. | Si |  |

**Devuelve:** `boolean`

#### `establecerCordova`
  
#### `salir`
Si es Cordova o cliente de escritorio, cierra la aplicación.  
**Devuelve:** [`ui`](jsdoc-ui)

#### `obtenerParametros`
Devuelve los parámetros de la URL.  
**Devuelve:** `Object`

#### `obtenerParametro`
Devuelve el valor de un parámetro de la URL, o null si no existe.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` |  |  |  |

**Devuelve:** `string`|`null`

#### `inicializar`
Inicializa el sistema.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombreVista` |  |  |  |  |
| `opciones` |  |  |  |  |

#### `preparar`
Prepara las referencias al documento.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nuevoDoc` |  |  |  |  |

#### `ejecutarVista`
Inicializa la vista y ejecuta su controlador.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `nombre` | `string` | Nombre de la vista. |  |  |
| `principal` | `boolean` | Determina si se trata de la vista principal. |  |  |
| `json` | `Object` | Objeto JSON decodificado de la vista. | Si |  |
| `html` | `string` | Código HTML, en caso de tratarse de una vista secundaria. | Si |  |
| `destino` | `Node`\|`Element` | Elemento de destino, en caso de tratarse de una vista secundaria. | Si |  |
| `retorno` | `function` | Función de retorno. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `ejecutar`
Inicia la ejecución del sistema.  
**Devuelve:** [`ui`](jsdoc-ui)

#### `construirMenu`
Construye un menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `items` | `Object[]` | Items del menú. |  |  |
| `clase` | `string` | Clase CSS. | Si |  |
##### Propiedades de `items[]`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `etiqueta` | `string` | Etiqueta. |  |  |
| `accion` | `function` | Función a ejecutar al seleccionarse la opción. | Si |  |
| `habilitado` | `function`\|`boolean` | Estado del item o función a ejecutar para determinar si el item se encuentra habilitado. | Si | `true` |
| `separador` | `boolean` | Determina si el item es seguido de un separador. | Si | `false` |
| `submenu` | `Object[]` | Items del submenú (admiten las mismas propiedades que items). | Si |  |

**Devuelve:** `Object`

#### `actualizarMenu`
Actualiza el estado de los items del menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `menu` | `Object` | Menú generado con ui.construirMenu(). |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `obtenerMenuAbierto`
Devuelve los menú actualmente abiertos.  
**Devuelve:** `Object[]`

#### `abrirMenu`
Abre un menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object[]`\|`Object` | Array de items de menú, un menú generado con ui.construirMenu() o cualquier elemento del DOM compatible. |  |  |
| `posicion` | `Node`\|`Element`\|`Object` | Si se especifica un elemento del DOM, se posicionará el menú sobre el mismo; en caso contrario, debe especificarse un objeto con las propiedades {x,y}. | Si |  |
| `clase` | `string` | Clase CSS. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `animarAparecer`
Hace aparecer el elemento en forma animada utilizando animaciones CSS.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `elem` | `Node`\|`Element` | Elemento. |  |  |
| `retorno` | `function` | Función de retorno. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `animarDesaparecer`
Hace desaparecer y oculta el elemento en forma animada utilizando animaciones CSS.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `elem` | `Node`\|`Element` | Elemento. |  |  |
| `retorno` | `function` | Función de retorno. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `desaparecer`
Oculta el elemento mediante el mismo mecanismo que animarDesaparecer(), pero de forma inmediata.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `elem` | `Node`\|`Element` | Elemento. |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `detenerAnimacion`
Detiene la animación en curso.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `elem` | `Node`\|`Element` | Elemento. |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `mostrarPrecarga`
Muestra una animación de precarga.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tipo` | `string` | Tipo de precarga. "barra" mostrará una barra de progreso superior que no bloquee la vista; cualquier otro valor mostrará la precarga normal a pantalla completa. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `ocultarPrecarga`
Oculta la animación de precarga.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `tipo` | `string` | Tipo de precarga. "barra" mostrará una barra de progreso superior que no bloquee la vista; cualquier otro valor mostrará la precarga normal a pantalla completa. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `construirDialogo`
Construye un cuadro de diálogo.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `parametros` | `Object` | Parámetros. |  |  |
##### Propiedades de `parametros[]`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `cuerpo` | `string`\|`Node`\|`Element` | Elemento o HTML a incluir en el cuerpo. | Si |  |
| `opciones` | `Object[]` | Botones de acción a generar. | Si |  |
| `opciones[].etiqueta` | `string` | Etiqueta del botón. | Si |  |
| `opciones[].clase` | `string` | Clase CSS del botón. | Si |  |
| `opciones[].predeterminado` | `boolean` | Determina si es la acción predeterminada. | Si |  |
| `retorno` | `function` | Función de retorno al cerrar el diálogo (Resultado). Recibirá como parámetro el índice del botón, o NULL si fue cancelado. | Si |  |
| `retornoAbierto` | `function` | Función de retorno al abrir el diálogo. | Si |  |
| `mostrarCerrar` | `boolean` | Determina si se debe mostrar la X para cancelar el diálogo. | Si | `false` |
| `eliminar` | `boolean` | Determina si el diálogo se debe eliminar luego de cerrado. | Si | `false` |
| `modal` | `boolean` | Si es true, deshabilitará las posibilidades de cancelar el diálogo. | Si | `false` |
| `sobreponer` | `boolean` | Si es true, se forzará que quede por encima de todo, incluso de la precarga. | Si | `false` |

**Devuelve:** [`Dialogo`](jsdoc-dialogo)

#### `abrirDialogo`
Abre un diálogo construido con construirDialogo().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `dialogo` | [`Dialogo`](jsdoc-dialogo) |  |  |  |

#### `obtenerDialogoAbierto`
Devuelve el diálogo actualmente abierto.  
**Devuelve:** [`Dialogo`](jsdoc-dialogo)|`null`

#### `obtenerDialogosAbiertos`
Devuelve todos los diálogos abiertos.  
**Devuelve:** [`Dialogo[]`](jsdoc-dialogo)

#### `cerrarDialogo`
Cierra un diálogo construido con construirDialogo().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `dialogo` | [`Dialogo`](jsdoc-dialogo) | Diálogo. | Si |  |
| `opcion` | `number` | Número de opción que cierra el diálogo, o NULL. | Si | `null` |
| `omitirAnimacion` | `boolean` | Si es true, ierra el diálogo inmediatamente. | Si | `false` |
| `eliminar` | `boolean` | Eliminar el diálogo luego de cerrar. Si se omite, se tomará de la configuración del diálogo. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `eliminarDialogo`
Elimina o destruye un diálogo construido con construirDialogo().  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `dialogo` | [`Dialogo`](jsdoc-dialogo) |  |  |  |

#### `crearDesplegable`
Crea un desplegable debajo de un componente.  

##### Sobrecarga 1
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `componente` | [`Componente`](jsdoc-componente) | Componente relativo al cual se posicionará el desplegable. |  |  |
| `b` |  |  |  |  |
| `c` |  |  |  |  |
##### Propiedades de `opciones`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `desplegar` | `string` | Dirección hacia la cual se desplegará, relativo al componente (actualmente "abajo" es el único valor disponible). | Si | `"abajo"` |
| `reposicionar` | `boolean` | Reposicionar el desplegable si no hay espacio suficiente hasta el borde de la ventana. Si es false, será redimensionado. | Si | `true` |
| `adaptativo` | `boolean` | Si es true, tendrá una presentación diferente en pantallas pequeñas para mejor usabilidad. | Si | `true` |
| `clase` | `string` | Clase CSS. | Si |  |
| `retornoCierre` | `function` | Función de retorno al cerrarse el desplegable en forma automática. | Si |  |
| `destruir` | `boolean` | Si es true, será destruido tras cerrarse. | Si | `true` |
| `mantener` | `boolean` | Si es true, evitará que el desplegable se cierre automáticamente al perderse el foco o desplazarse la página. | Si | `false` |

**Devuelve:** [`Desplegable`](jsdoc-desplegable)

##### Sobrecarga 2
| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `desplegar` | `string` | Dirección hacia la cual se desplegará, relativo al componente (actualmente "abajo" es el único valor disponible). | Si | `"abajo"` |
| `reposicionar` | `boolean` | Reposicionar el desplegable si no hay espacio suficiente hasta el borde de la ventana. Si es false, será redimensionado. | Si | `true` |
| `adaptativo` | `boolean` | Si es true, tendrá una presentación diferente en pantallas pequeñas para mejor usabilidad. | Si | `true` |
| `clase` | `string` | Clase CSS. | Si |  |
| `retornoCierre` | `function` | Función de retorno al cerrarse el desplegable en forma automática. | Si |  |
| `destruir` | `boolean` | Si es true, será destruido tras cerrarse. | Si | `true` |
| `mantener` | `boolean` | Si es true, evitará que el desplegable se cierre automáticamente al perderse el foco o desplazarse la página. | Si | `false` |
##### Propiedades de `opciones`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `desplegar` | `string` | Dirección hacia la cual se desplegará, relativo al componente (actualmente "abajo" es el único valor disponible). | Si | `"abajo"` |
| `reposicionar` | `boolean` | Reposicionar el desplegable si no hay espacio suficiente hasta el borde de la ventana. Si es false, será redimensionado. | Si | `true` |
| `adaptativo` | `boolean` | Si es true, tendrá una presentación diferente en pantallas pequeñas para mejor usabilidad. | Si | `true` |
| `clase` | `string` | Clase CSS. | Si |  |
| `retornoCierre` | `function` | Función de retorno al cerrarse el desplegable en forma automática. | Si |  |
| `destruir` | `boolean` | Si es true, será destruido tras cerrarse. | Si | `true` |
| `mantener` | `boolean` | Si es true, evitará que el desplegable se cierre automáticamente al perderse el foco o desplazarse la página. | Si | `false` |
| `desplegar` | `string` | Dirección hacia la cual se desplegará, relativo al componente (actualmente "abajo" es el único valor disponible). | Si | `"abajo"` |
| `reposicionar` | `boolean` | Reposicionar el desplegable si no hay espacio suficiente hasta el borde de la ventana. Si es false, será redimensionado. | Si | `true` |
| `adaptativo` | `boolean` | Si es true, tendrá una presentación diferente en pantallas pequeñas para mejor usabilidad. | Si | `true` |
| `clase` | `string` | Clase CSS. | Si |  |
| `retornoCierre` | `function` | Función de retorno al cerrarse el desplegable en forma automática. | Si |  |
| `destruir` | `boolean` | Si es true, será destruido tras cerrarse. | Si | `true` |
| `mantener` | `boolean` | Si es true, evitará que el desplegable se cierre automáticamente al perderse el foco o desplazarse la página. | Si | `false` |

**Devuelve:** [`Desplegable`](jsdoc-desplegable)

#### `abrirDesplegable`
Posiciona y muestra un desplegable.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `desplegable` | [`Desplegable`](jsdoc-desplegable) | Objeto generado con ui.crearDesplegable(). |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `cerrarDesplegable`
Cierra un desplegable.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `desplegable` | [`Desplegable`](jsdoc-desplegable) | Objeto generado con ui.crearDesplegable(). |  |  |
| `animar` | `boolean` | Cerrar con animación. | Si | `true` |

**Devuelve:** [`ui`](jsdoc-ui)

#### `alerta`
Muestra un diálogo de alerta o información (equivalente a alert()).  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `mensaje` | `string` | Mensaje. Admite HTML. |  |  |
| `funcion` | `function` | Función de retorno. | Si |  |
| `etiquetaBoton` | `string` | Etiqueta del botón. | Si | `"Aceptar"` |

#### `confirmar`
Muestra un diálogo de confirmación.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `mensaje` | `string` | Mensaje. Admite HTML. |  |  |
| `funcion` | `function` | Función de retorno. Recibirá un parámetro con la respuesta (true, false o null si fue cancelado). | Si |  |
| `cancelar` | `boolean` | Mostrar opción "Cancelar". | Si | `false` |
| `etiquetaSi` | `string` | Etiqueta del botón afirmativo. | Si | `"Si"` |
| `etiquetaNo` | `string` | Etiqueta del botón negativo. | Si | `"No"` |
| `etiquetaCancelar` | `string` | Etiqueta del botón de cancelar. | Si | `"Cancelar"` |

#### `mostrarSombra`
Muestra la sombra debajo de los diálogos.  
**Devuelve:** [`ui`](jsdoc-ui)

#### `ocultarSombra`
Oculta la sombra debajo de los diálogos.  
**Devuelve:** [`ui`](jsdoc-ui)

#### `obtenerElementoSombra`
Devuelve el emlemento de la sombra.  
**Devuelve:** `Node`

#### `construirMenu`
Construye un menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `items` | `Object[]` | Items del menú. |  |  |
| `clase` | `string` | Clase CSS. | Si |  |
##### Propiedades de `items[]`
| Propiedad | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `etiqueta` | `string` | Etiqueta. |  |  |
| `accion` | `function` | Función a ejecutar al seleccionarse la opción. | Si |  |
| `habilitado` | `function`\|`boolean` | Estado del item o función a ejecutar para determinar si el item se encuentra habilitado. | Si | `true` |
| `separador` | `boolean` | Determina si el item es seguido de un separador. | Si | `false` |
| `submenu` | `Object[]` | Items del submenú (admiten las mismas propiedades que items). | Si |  |

**Devuelve:** `Object`

#### `actualizarMenu`
Actualiza el estado de los items del menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `menu` | `Object` | Menú generado con ui.construirMenu(). |  |  |

**Devuelve:** [`ui`](jsdoc-ui)

#### `obtenerMenuAbierto`
Devuelve los menú actualmente abiertos.  
**Devuelve:** `Object[]`

#### `abrirMenu`
Abre un menú.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `obj` | `Object[]`\|`Object` | Array de items de menú, un menú generado con ui.construirMenu() o cualquier elemento del DOM compatible. |  |  |
| `posicion` | `Node`\|`Element`\|`Object` | Si se especifica un elemento del DOM, se posicionará el menú sobre el mismo; en caso contrario, debe especificarse un objeto con las propiedades {x,y}. | Si |  |
| `clase` | `string` | Clase CSS. | Si |  |

**Devuelve:** [`ui`](jsdoc-ui)

