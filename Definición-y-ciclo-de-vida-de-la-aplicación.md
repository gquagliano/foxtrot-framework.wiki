**Documentación:**  
- [UI (JS)](jsdoc-ui) 
- [Foxtrot (PHP](phpdoc-foxtrot)
- [Enrutador de aplicación](phpdoc-enrutadoraplicacion)
- [Enrutador de solicitudes](phpdoc-enrutador)
- [Configuracion](phpdoc-configuracion)
- [Aplicación (JS)](jsdoc-aplicacion)
- [Aplicación (PHP)](phpdoc-aplicacion)
- [Controlador (JS)](jsdoc-controlador)
- [Controlador (PHP)](phpdoc-controlador)

***

## Definición y configuración de una aplicación

La forma más fácil de crear una aplicación es mediante el [gestor](Gestor-de-aplicaciones), comando *![](img/gestor/aplicacion.png) Nueva aplicación*.

Cada aplicación debe residir en un subdirectorio de `/desarrollo/aplicaciones/` con la siguiente estructura (donde `nombre` es el nombre de la aplicación):  
- `nombre/servidor/controladores/` Controladores de servidor
- `nombre/servidor/modelo/` Modelo de datos
- `nombre/cliente/controladores/` Controladores de cliente
- `nombre/cliente/vistas/` Vistas
- `nombre/recursos/` Recursos (CSS, imágenes)

Como mínimo, se requieren los archivos:  
- `nombre/servidor/aplicacion.php` Controlador principal de servidor
- `nombre/cliente/aplicacion.js` Controlador principal de cliente
- `nombre/aplicacion.json` Metadatos y configuración (manejado por el gestor)
- `nombre/recursos/css/estilos.css` Estilos globales

Archivos opcionales:  
- `nombre/config.php` Configuración de la aplicación (solo las propiedades que se establezcan aquí sobreescribirán la configuración global)
- `nombre/servidor/aplicacion.pub.php` Controlador principal de servidor, métodos públicos (accesibles por HTTP)

Es necesario definir una forma de determinar cuál es la aplicación en ejecución. De forma predeterminada, Foxtrot hace esto a partir del dominio. En el archivo `config.php` global, puede encontrarse lo siguiente:

    $dominios=[
	'localhost'=>'nombre'
    ];

    foxtrot::establecerEnrutadorAplicacion(new enrutadorAplicacionPredeterminado($dominios));

En `$dominios` puede establecerse un listado `'dominio'=>'nombre-de-la-aplicacion'`. El dominio es una expresión regular *sin delimitadores*. Puede crearse otro tipo de enrutador de aplicación extendiendo [`\enrutadorAplicacion`](phpdoc-enrutadoraplicacion) y estableciendo una instancia del mismo en `foxtrot::establecerEnrutadorAplicacion()`.

## Ciclo de vida de la aplicación

En líneas generales, sin entrar en detalles de los procesos internos del framework:

*Servidor:*

1. Toda solicitud es dirigida a `index.php` donde se inicializa el framework.

2. Se determina la aplicación solicitada, se cargan todos sus archivos y configuración, se instancian las clases principales de la aplicación (privada y pública).

3. Se interpreta la solicitud utilizando el enrutador de la aplicación.

4. Se procesa la solicitud invocando el método correspondiente y devolviendo una orden (valor de retorno u otra acción) o bien la vista solicitada.

*Cliente:*

5. Se procesa el JSON de la aplicación.

6. Se cargan el controlador de la aplicación, el controlador de la vista y los componentes. `inicializar()` e `inicializado()` son invocados en cada uno de ellos, si existen, al crearse la instancia. Nótese que la carga aún no está completa en este punto.

La diferencia entre `inicializar` e `inicializado` es que `inicializar` es un método interno, que se puede sobreescribir pero al hacerlo se debe:
- Invocar `this.inicializarControlador()` o `this.inicializarAplicacion()`, según corresponda, y
- Devolver `this` siempre.
Mientras que `inicializar` es solo un evento, no necesita invocar un método del padre y puede no tener valor de retorno. La función es la misma, pero es más simple de escribir.

7. Se inicia la ejecución de `ui`. La vista es HTML+CSS puros, por lo que ya fue dibujada por el navegador. Esta acción preparará las instancias JS de los componentes, el controlador y el controlador de aplicación.

8. Se ejecuta el método `listo()` en el controlador de la vista, en el controlador de la aplicación y en los componentes, en ese orden, cuando existan.

9. Al modificarse la URL, el método `navegación(nombreVista)` es ejecutado en el controlador de la vista, en el controlador de la aplicación y en los componentes, en ese orden, cuando existan. Al presionarse el botón atrás del dispositivo, se invocarán los métodos `volver()`.

10. En caso de error en la comunicación cliente-servidor, se invocará `errorServidor()` el controlador de la vista y en el controlador de la aplicación.

*Eventos (cliente):*

Ver: [Controladores de cliente (JS)](Controladores-JS).