*(En redacción)*

**Documentación:**  
- [UI](jsdoc-ui)
- [Vista](jsdoc-componentevista)
- [Componente](jsdoc-componente)
- [Controlador](jsdoc-controlador)
- [Aplicación](jsdoc-aplicacion)

***

## Valores y datos de componentes

Los componentes que tengan nombre (propiedad *Nombre* `nombre`) recibirán automáticamente el valor de la propiedad correspondiente cuando se establezcan los valores con `ui.establecerValores(objeto)` o `componente.establecerValores(objeto)` en su ascendencia (cualquier contenedor, formulario, etc.).

Referencias a los componentes con nombre estarán disponibles en la variable global `componentes` (ej. `componentes.nombreComponente`) y en la propiedad `componentes` de todos los controladores. *Los componentes de las vistas embebibles no se registran en el objeto global*, solo en la propiedad de su controlador; por lo tanto, en los controladores de tales vistas solo se puede acceder a sus componentes mediante `this.componentes.nombreComponente`.

Asimismo, su valor se incluirá al recuperar los valores con `ui.obtenerValores()` o `componente.obtenerValores()` y será enviado automáticamente al servidor ante eventos con prefijo `enviar:...` o `apl-enviar:...`.

También es posible establecer u obtener el valor de un componente en particular mediante `valor()`. Ver documentación de la clase [Componente](jsdoc-componente) para todos los métodos y propiedades comunes a todos los componentes.

Por su parte, el *origen de datos* se utiliza en general para las expresiones, y en algunos componentes en particular, como las tablas y los bucles, para construir el componente. Nótese que cuando se asigne la propiedad *Propiedad* (`propiedad`), solo se tendrá en cuenta dicha propiedad cuando se asigneel origen de datos. El origen de datos se establece mediante `establecerDatos()`.

Algunos componentes, como las tablas, los bucles y los condicionales, también asumen que el valor asignado mediante `valor()` es el origen de datos. Esto implica, por el motivo que veíamos al principio, que si el componente tiene nombre recibirá su origen de datos cuando se establezcan los valores de la vista o del formulario.