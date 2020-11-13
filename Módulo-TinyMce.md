🡐 [Volver a la descripción general de los módulos](Módulos)

**Documentación:**  
- [Módulo Tinymce](jsdoc-modulotinymce)

***

Importa y carga un editor de texto con formato (WYSIWYG) implementando [TinyMCE](https://www.tiny.cloud/docs/).

El componente **Campo** permite implementarlo en forma automática mediante su propiedad *Tipo* (`tipo`).

El editor importará automáticamente la hoja de estilos ubicada en `cliente/modulos/tinymce/css/tema-sistema.css` (aún cuando el tema *Sistema* no esté en uso; la configuración de este comportamiento está pendiente).

**Nombre:** `tinymce`

### Configuración

Ninguna.

### Métodos cliente

`crear(opciones)` Crea el editor. `opciones` es la configuración del editor TinyMCE ([documentación](https://www.tiny.cloud/docs/configure/)).

[Ver documentación](jsdoc-modulotinymce)

### Métodos servidor (Públicos)

Ninguno.

### Métodos servidor (Privados)

Ninguno.