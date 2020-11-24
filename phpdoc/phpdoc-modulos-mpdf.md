# `\modulos\mpdf`
Módulo concreto mpdf. Implementa mPDF versión 8.0. El propósito de este módulo es abstaer la creación de archivos PDF y ofrecer métodos útiles como plantillas, etc.

Extiende: [`\modulo`](phpdoc-modulo)

## Propiedades

### `mpdf` (protegido)
**Tipo:** [`\Mpdf\Mpdf`](phpdoc-mpdf-mpdf)  
Instancia de mPDF

## Métodos

### `crear([$formato,$config])`
Crea un nuevo archivo PDF.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$formato` | `string` | Formato de página. | Si | `'A4'` |
| `$config` | `array` | Parámetros de configuración adicionales. | Si | `null` |


**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)

### `obtenerInstancia()`
**Devuelve:** [`\Mpdf\Mpdf`](phpdoc-mpdf-mpdf)  
Devuelve la instancia de mPDF.

### `escribirHtml($html)`
Escribe el código HTML en el archivo PDF.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$html` |  |  |  |  |


**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)

### `gregarPagina([$formato])`
Agrega un salto de página.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$formato` | `string` | Formato de la nueva página. | Si | `'A4'` |


**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)

### `enviar()`
**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)  
Envía el archivo PDF al cliente.

### `guardar($ruta)`
Guarda el archivo PDF.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` | `string` | Ruta absoluta de destino. |  |  |


**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)

### `marcaDeAgua($texto[,$config])`
Establece un texto de marca de agua.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$texto` | `string` | Texto. |  |  |
| `$config` | `array` | Configuración adicional. | Si | `null` |


**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)

### `establecerFondo($ruta)`
Establece el fondo de la página.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` | `string` | Ruta absoluta de la imagen de fondo. |  |  |


**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)

### `configurar($parametros)`
Aplica los parámetros de configuración especificados.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$parametros` | `array` | Array asociativo [propiedad/método=>valor]. |  |  |


**Devuelve:** [`\modulos\mpdf`](phpdoc-modulos-mpdf)

