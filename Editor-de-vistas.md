![](img/editor.jpg)

El editor de vistas *WYSIWYG Drag&Drop* trabaja con el HTML/CSS de la vista, sin perder la relación entre elementos del DOM y los objetos del framework. Permite editar la versión real de la vista, con todos sus estilos y preservando cualquier modificación que se realice externamente.

El editor también permite configurar visualmente estructuras de control (bucles, condicionales, etc)., variables (acceso a datos) e integraciones con los controladores JS y PHP de la vista.

**Importante:** Es necesario deshabilitar todas las extensiones del navegador que puedan alterar el cuerpo de la página, como bloqueadores de publicidad y *trackers*.

(Idea/TODO) El el futuro, debe también ofrecer la posibilidad de construir controladores vinculados al origen de datos automáticamente mediante programación visual o un lenguaje imperativo simple, incluyendo validaciones y llamados a funciones PHP/JS para procesos específicos más complejos.

El editor se acerca a su versión final. En líneas generales, falta (entre otros detalles y TODOs):
- Barra de formatos (negrita, cursiva, etc.) al editar textos.
- Determinar si un elemento puede ser hijo o no de otro al arrastrar y soltar (actualmente cualquier componente puede soltarse dentro de cualquier componente).

La siguiente etapa consistirá en:
- Definición de nuevas propiedades comunes a todos los componentes.
- Completar el desarrollo de componentes concretos (ya están planteados los componentes básicos).

### Consejos de usabilidad

![](img/zonas.jpg)

- Al arrastrar un componente sobre otro, tanto si se trata de uno nuevo o se está moviendo uno existente, esperando un segundo aparecerán zonas azules alrededor del componente de destino para poder soltarlo antes/arriba o después/debajo, y zonas amarillas alrededor del componente padre.  
  
    Un caso de uso frecuente de esta funcionalidad es cuando se trabaja con contenedores, filas y columnas. Por ejemplo: Cuando una fila contiene columnas, es posible agregar una columna entre medio de otras dos utilizando las zonas azules. Por otro lado, en este caso, la única forma de soltar un componente entre dos filas es haciendo uso de las zonas amarillas.

![](img/menu.jpg)

- Para seleccionar un componente sobre el cual no se puede hacer click, haciendo click secundario sobre uno de sus hijos se desplegará un menú contextual con opciones para seleccionar cualquier componente en su ascendencia.  

    También es posible seleccionar el padre del componente mediante *Control + click*: Cada vez que se haga click manteniendo presionado *Control*, se seleccionará el elemento superior al actual.
  
    Un caso de uso de esta funcionalidad es cuando una fila contiene columnas y es imposible hacer click en la fila porque las columnas ocupan toda su superficie. Haciendo click con el botón secundario sobre cualquier columna, es posible seleccionar la fila, el contenedor o cualquier componente de su ascendencia.

![](img/asa.jpg)

- Al seleccionar un componente, una pequeña pestaña (también la llamamos [*asa*](https://dle.rae.es/asa)) se muestra en su equina superior izquierda. Esta pestaña no solo muestra el ícono del componente para ayudar a identificarlo, también sirve para arrastrar y recibir componentes (soltar otros componentes dentro del seleccionado).

![](img/texto.jpg)

- Haciendo doble click sobre un componente que tenga texto editable (*Texto*, *Botón*, *Alternar*) se iniciará la edición de texto. Presionando la tecla *Escape* finalizará la edición. El borde color verde indica que la edición de texto está activa en el componente.

- Pueden seleccionarse múltiples componetes manteniendo presionada la tecla *Shift*.

- Cuando se seleccionen múltiples componentes, la barra de propiedades mostrará las propiedades combinadas de *todos* ellos, pero no mostrará ningún valor. Cualquier modificación en las propiedades, será aplicada por igual a todos los componentes seleccionados.

- Para **copiar o cortar** los componentes seleccionados puede presionarse Ctrl+C / Ctrl+X. Asimismo, para **pegar** los componentes copiados, luego de seleccionar el destino o el cuerpo de la vista, se debe presionar Ctrl+V. **Es posible copiar y pegar entre distintas ventanas**.

*Nota:* El editor solo está probado en la última versión de Opera (WebKit).