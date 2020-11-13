**Documentación:** 
- [Enrutador de aplicación](phpdoc-enrutadoraplicacion)

***

Una instalación de Foxtrot puede servir una o múltiples aplicaciones.

La aplicación a ejecutar en cada solicitud es determinada por la clase `enrutadorAplicacionPredeterminado` o cualquier clase que extienda `enrutadorAplicacion`. Una instancia de esta clase se establece en el archivo `config.php` mediante el método `foxtrot::establecerEnrutadorAplicacion()`.

`enrutadorAplicacionPredeterminado` determina la aplicación a en base al dominio, a partir de un listado de expresiones regulares. En el archivo `config.php` puede encontrarse este listado. Ejemplo:

    $dominios=[
        '.+?\.dominio\.com'=>'nombre_aplicacion'
    ];

Nótese que las expresiones regulares no deben incluir delimitadores.

En caso de escribir un enrutador nuevo, todo lo que debe hacer es implementar `determinarAplicacion()`:

    class miEnrutadorDeAplicaciones extends enrutadorAplicacion {
        public function determinarAplicacion() {
            return 'mi_aplicacion';
        }
    }

Y se instala modificando el `config.php` global de la siguiente forma:

    include(_raiz.'mi-enrutador-apl.php');
    foxtrot::establecerEnrutadorAplicacion(new miEnrutadorDeAplicaciones);