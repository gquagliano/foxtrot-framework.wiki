# `\util`
Clase de utilidades.

## Métodos

### `separarRuta($ruta)` (estático)
Separa una cadena en un objeto con las propiedades 'nombre' y 'ruta' equivalentes a basename() y dirname() respectivamente pero en forma independiente
del sistema de archivos local y admitiendo únicamente / como separador. Nota: No limpia la cadena de entrada.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` | `string` | Ruta a procesar. |  |  |


**Devuelve:** `object`

### `limpiarValor($cadena[,$admiteBarra,$admitePunto,$otrosAdmitidos])` (estático)
Limpia un valor para ser utilizado como ruta, nombre de aplicación, nombre de clase, nombre de método y afines, removiendo caracteres no seguros, como caracteres
de control, ASCII extendido, unicode, caracteres codificados, entre otros.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` | Cadena a procesar. |  |  |
| `$admiteBarra` | `bool` | Determina si debe admitir barras (/) en la cadena. | Si | `false` |
| `$admitePunto` | `bool` | Determina si debe admitir puntos (.) en la cadena. | Si | `false` |
| `$otrosAdmitidos` | `string` | Otros caracteres admitidos. Escapar de acuerdo a expresiones regulares. | Si | `''` |


**Devuelve:** `string`

### `convertirGuiones($cadena)` (estático)
Dada una cadena, removerá los guiones con el formato: nombre-metodo -> nombreMetodo. Se recomienda utilizar limpiarValor() previamente.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$cadena` | `string` | Cadena a procesar. Nota: No limpia la cadena de entrada. |  |  |


**Devuelve:** `string`

### `cadenaAzar([$longitud])` (estático)
Genera y devuelve una cadena alfanumerica al azar.  

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$longitud` | `int` | Longitud. | Si | `10` |


**Devuelve:** `string`

