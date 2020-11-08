# `\modulos\recaptcha`
Módulo concreto Recaptcha (privado).
El módulo define dos propiedades en la configuración de Foxtrot (global o de la aplicación):  
 - recaptchaPublico  
 - recaptchaPrivado

Extiende: [`\modulo`](phpdoc-modulo)

## Métodos

### `verificar($token)`
Verifica un token.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$token` | `string` | Token a verificar. |  |  |


**Devuelve:** `bool`

