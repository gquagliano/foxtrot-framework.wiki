🡐 [Volver a la descripción general de los módulos](Módulos)

**Documentación:**  
- [Módulo Firebase (PHP)](phpdoc-modulos-firebase)
- [Módulo Firebase (JS)](jsdoc-modulofirebase)
- [Controlador de servidor, métodos públicos](phpdoc-modulos-publico-firebase)

***

Permite implementar en forma simple Firebase y todas sus librerías. Al momento, **incluye métodos para implementar notificaciones Push en navegadores web de escritorio y móviles** mediante FCM (Firebase Cloud Messaging). Otras librerías de Firebase pueden importarse, pero no hay aún métodos útiles para ellas.

Con respecto a las notificaciones Push, el módulo se encargará de generar el *Service Worker* automáticamente y de3 gestionar las credenciales establecidas, todas ellas, en el archivo `config.php`.

Próximamente se ajustarán los métodos para implementar notificaciones en aplicaciones Android e iOS (Cordova), y en el futuro pueden sumarse utilidades para abstraer o automatizar la implementación de otras librerías Firebase.

**Nombre:** `recaptcha`

### Configuración

Se deben agregar los siguientes parámetros en la configuración de la aplicación o global:

    //Estos valores provienen de la configuración que nos muestra Firebase al configurar la aplicación web
    'firebaseApiKey'=>'...',
    'firebaseAuthDomain'=>'...',
    'firebaseProjectId'=>'...',
    'firebaseStorageBucket'=>'...',
    'firebaseMessagingSenderId'=>'...',
    'firebaseAppId'=>'...',
    //Clave pública del certificado de notificaciones Push web (VAPID)
    'firebaseVapid'=>'...',
    //Clave del servidor de Cloud Messaging del proyecto
    'firebaseClaveServidor'=>'...'

[Ver más información para obtener estas credenciales](https://firebase.google.com/docs/cloud-messaging/js/client).

### Métodos cliente

`cargar([opciones])` Carga Firebase y, según las opciones, obtiene la configuración e incluye librerías.

`notificaciones(opciones)` Inicia las notificaciones Push, solicitando autorización si corresponde.

[Ver documentación completa](jsdoc-modulofirebase).

### Métodos servidor (Públicos)

`obtenerConfiguracion()` Devuelve la configuración pública.

[Ver documentación completa](phpdoc-modulos-publico-firebase).

### Métodos servidor (Privados)

`enviarNotificacion($para,$notificacion)` Envía una notificación Push al tema o dispositivo (*token*) `$para`.

[Ver documentación completa](jsdoc-modulofirebase).

### Ejemplo de autorización (cliente) y envío (servidor) de notificaciones Push

#### Cliente

Puede realizarse ante un evento (ej. click en un botón de "Activar notificaciones") o al cargar la aplicación (función `listo()` del controlador).

    var firebase=ui.obtenerInstanciaModulo("firebase")
        .cargar({
            //No es necesario especificar la configuración, se obtendrá desde el config.php automáticamente
            //Si es solo para notificaciones Push, no es necesario especificar las librerías, 'messaging' se incluirá por defecto

            retorno:function() {
                //Firebase y messaging están listos, activar notificaciones Push
                firebase.notificaciones({
                    retorno:function(token) {
                        //Notificaciones activadas, podemos enviar el token al servidor para asociarlo al usuario actual, ejemplo:
                        //t.servidor.registrarTokenFirebase(token);
                    }
                });
            }
         });

#### Servidor

    \foxtrot::fabricarModulo('firebase');
        ->enviarNotificacion($token,[
            'titulo'=>'¡Hola!',
            'cuerpo'=>'Esta es una notificación Push',
            'icono'=>\foxtrot::url().'recursos/img/icono.png', //opcional
            'accion'=>\foxtrot::url() //opcional, URL a abrir al clickear la notificación
        ]);
