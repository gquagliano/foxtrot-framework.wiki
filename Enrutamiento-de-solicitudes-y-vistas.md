Foxtrot determina el significado de cada solicitud HTTP mediante la clase `enrutador`. Existen dos clases concretas que realizan el enrutamiento predeterminado:

- `enrutadorPredetermiando` Procesa todas las solicitudes al API de Foxtrot y además las solicitudes de vistas y recursos
- `enrutadorUnaPagina` Procesa todas las solicitudes al API de Foxtrot y solicitudes de recursos, pero cuando se solicita una vista siempre carga la vista inicial; este enrutador sirve para crear una aplicación de una sola página con vistas embebibles.

Además, existen diferentes tipos de solicitudes que responden de diferente forma. Estos son (en orden de evaluación):

- `foxtrot` Acceso a operaciones del núcleo de Foxtrot (`sesion`, `obtenerVista`, `noop`)
- `recurso` URLs de archivos de recursos (CSS, JS)
- `pagina` URLs de páginas estáticas (ejemplo `/error/`)
- `controlador` Método del controlador
- `aplicacion` Método del controlador principal de la aplicación
- `componente` Método de un componente
- `modulo` Método de un módulo
- `vista` URLs de las vistas

Es posible escribir otros tipos de solicitudes que extiendan `solicitud`.

Por defecto, se realiza el enrutamiento de la siguiente forma:

#### Vistas

- `/ruta/a/la/vista` se cargará desde `aplicaciones/aplicacion/cliente/vistas/ruta/a/la/vista.html` o `.php`

#### Recursos

- `/recursos/**` Se sirve tal cual desde el directorio `/recursos`
- `/aplicacion/**` Se sirve tal cual desde el directorio `/aplicaciones/aplicacion` (donde `aplicacion` es el nombre de la aplicación actual)
- `/cliente/**` Se sirve tal cual desde el directorio `/cliente`

#### Solicitudes

Foxtrot ejecuta automáticamente métodos de diferentes clases, tras estrictas validaciones de seguridad, en base a los valores de distintos parámetros POST como `__c`, `__m`, `__a`, etc.

Desde el cliente, se debe utilizar la clase de servidor, la cual abstrae toda la capa de comunicación. Los controladores y el controlador principal de la aplicación presentan, además, una propiedad `servidor` (accesible también mediante `obtenerServidor()`) que redireccionará automáticamente toda llamada a métodos de la misma (`this.servidor.metodo()`) al controlador PHP correspondiente. Ver [Comunicación cliente<->servidor](Comunicación-cliente---servidor) para más información.

Si se está escribiendo un API REST, se debe crear un enrutador que procese las solicitudes, evitando proporcionar al usuario externo URLs que contengan estos parámetros.

#### Personalizar el enrutamiento

Cada aplicación puede implementar su propia clase extendiendo `enrutador` o cualquiera de los enrutadores predefinidos para modificar su comportamiento.

En enrutador a utilizar se especifica en el archivo `config.php` (global o de aplicación), o en la clase `configuracion`, propiedad `enrutador`:

    configuracion::establecer([
        'enrutador'=>'miEnrutador',
        ...
    ]);

El valor predeterminado de `enrutador` es `enrutadorPredeterminado`. Cuando su valor difiera de uno de los enrutadores predefinidos, el mismo será buscado en `/aplicaciones/aplicacion/servidor`. Debe pertenecer al espacio de nombres `\aplicaciones\aplicacion\enrutadores` (donde `aplicacion` es el nombre de la aplicación).

Ejemplo:

    namespace aplicaciones\foxtrot\enrutadores;

    defined('_inc') or exit;

    class miEnrutadorextends \enrutadorPredetermiando {
        public function analizar() {
            $uri=$this->obtenerUri(); //La URI ya fue sanitizada y validada, no incluye ? ni barras inicial ni final

            if($uri=='api/metodo') {
                //Crear una instancia del tipo de recurso 'controlador' que ejecute miControlador::metodo
                $this->fabricarRecurso('controlador')
                    ->establecerControlador('mi-controlador')
                    ->establecerMetodo('metodo');
                return $this;
            }

            //Continuar el analisis predeterminado
            return parent::analizar();
        }
    }