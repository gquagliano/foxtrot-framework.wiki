*(En redacción)*

**Documentación:**  
- [UI](jsdoc-ui)
- [Vista](jsdoc-componentevista)
- [Componente](jsdoc-componente) Métodos y propiedades comunes a todos los componentes
- [Controlador](jsdoc-controlador)
- [Aplicación](jsdoc-aplicacion)

***

## Valores y datos de componentes

Los componentes que tengan nombre (propiedad *Nombre* `nombre`) recibirán automáticamente el valor de la propiedad correspondiente cuando se establezcan los valores con `ui.establecerValores(objeto)` o `componente.establecerValores(objeto)` en su ascendencia (cualquier contenedor, formulario, etc.).

Asimismo, su valor se incluirá al recuperar los valores con `ui.obtenerValores()` o `componente.obtenerValores()` y será enviado automáticamente al servidor ante eventos con prefijo `enviar:...`.

También es posible establecer u obtener el valor de un componente en particular mediante `valor()`.

Por su parte, el *origen de datos* se utiliza en general para las expresiones, y en algunos componentes en particular, como las tablas y los bucles, para construir el componente. Nótese que cuando se asigne la propiedad *Propiedad* (`propiedad`), solo se tendrá en cuenta dicha propiedad cuando se asigneel origen de datos. El origen de datos se establece mediante `establecerDatos()`.

Algunos componentes, como las tablas, los bucles y los condicionales, también asumen que el valor asignado mediante `valor()` es el origen de datos. Esto implica, por el motivo que veíamos al principio, que si el componente tiene nombre recibirá su origen de datos cuando se establezcan los valores de la vista o del formulario.