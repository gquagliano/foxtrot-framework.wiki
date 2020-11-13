![](img/tick.jpg) Gestor de aplicaciones (*¡adiós línea de comandos!*).

![](img/tick.jpg) Editor de vistas completamente funcional.

![](img/tick.jpg) Integración *vista - controlador JS - controlador PHP* completa.

![](img/tick.jpg) Acceso a datos y ORM, completos.

![](img/tick.jpg) Ciclo de ejecución de la aplicación y la vista, completos.

![](img/tick.jpg) Integración de múltiples vistas en una sola página.

![](img/tick.jpg) Compilación para producción, funcionando (las aplicaciones ya se pueden ejecutar e implementar).

![](img/tick.jpg) Compilación para embeber en Cordova, funcionando (las aplicaciones ya se pueden compilar con Cordova y ejecutar en dispositivos).

## Pendientes

En líneas generales,

- (En curso) Implementar todos los componentes.
- (En curso) Revisar y completar JSDOC y PHPDOC; ~~mover la documentación al Wiki~~.
- (En curso, son los nuevos [módulos](Módulos)) Sumar librerías y clases útiles para generación de PDF, ~~lectura y generación de archivos Excel~~, generación de archivos HTML desde plantillas, etc.
- Nueva implementación del intérprete de expresiones; sumar versión PHP.
- Completar funcionalidad útil del editor, como deshacer, rehacer y la barra de formato de texto.
- Revisar TODOs en el código.
- Completar la funcionalidad del gestor de aplicaciones: ~~Renombrar, duplicar, eliminar vistas~~; gestionar controladores (actualmente solo se pueden crear desde el gestor); gestionar el modelo de datos (actualmente solo se pueden crear y sincronizar desde el gestor).
- Testing.
- ~~Se deben normalizar los nombres de clases (CSS), algunos tienen prefijo `foxtrot-`, otros no.~~ Todo lo que es estilos internos, temporales o funcionales del editor y del framework debe quedar con prefijo `foxtrot-` (ejemplo `.foxtrot-arrastrable-destino`); las clases útiles y estilos de componentes, sin prefijo (ejemplo `.contenedor`).
- Preprocesamiento de los componentes y expresiones (construcción *opcional* del contenido de la vista en PHP).

Luego seguirá:  
- Profundizar el desarrollo del editor; mejorar usabilidad; implementar seguridad para trabajo en equipo.
- Plantear las ideas propuestas como funcionalidad futura.

### Errores conocidos

Se comenzarán a trabajar en [Issues](https://github.com/gquagliano/experimental-foxtrot-framework/issues).

### Funcionalidad futura

- *Preintérprete de vistas:* Procesamiento de los componentes del lado del servidor, que sea opcional en cada componente.
- *Automatización:* Posibilidad de construir controladores vinculados al origen de datos automáticamente mediante programación visual o un lenguaje imperativo simple, incluyendo validaciones y llamados a funciones PHP/JS para procesos específicos más complejos.