### `\foxtrot`
Clase principal del sistema (prototipo).

### Métodos

#### `obtenerAplicacion` (estático)
Devuelve la instancia de la clase de aplicación.

#### `aplicacion` (estático)
Alias de obtenerAplicacion().

#### `obtenerAplicacionPublica` (estático)
Devuelve la instancia de la clase pública de aplicación.

#### `obtenerJsonAplicacion` (estático)
Devuelve el objeto de parámetros de la aplicación ("JSON").

#### `obtenerNombreAplicacion` (estático)
Devuelve el nombre de la aplicación.

#### `prepararUri` (estático)
Limpia una URI.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$uri` | `string` | Ruta a procesar. |  | `` |

#### `prepararNombreClase` (estático)
Valida y corrije un nombre de clase, devolviendo un objeto con las propiedades 'nombre' y 'espacio' con el nombre de la clase y el espacio
de nombres relativo respectivamente. Removerá caracteres inválidos y convertirá los nombres con guión (ejemplo:
espacio/consulta-producto -> [nombre=>consultaProducto,espacio=>\espacio).

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre a procesar. |  | `` |

#### `prepararNombreMetodo` (estático)
Valida y corrije un nombre de método. Removerá caracteres inválidos y convertirá los nombres con guión (ejemplo: consulta-producto -> consultaProducto).

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre a procesar. |  | `` |

#### `obtenerInstanciaBd` (estático)
Devuelve la instancia de la clase \bd, creándola si es necesario.

#### `obtenerInstanciaModelo` (estático)
Crea y deuvelve una instancia de un modelo de datos.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del modelo a crear. |  | `` |

#### `obtenerInstanciaModulo` (estático)
Crea y deuvelve una instancia de un módulo dado su nombre.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del módulo a crear. |  | `` |
| `$publico` | `bool` | Determina si debe devolver la clase pública (true) o la clase privada (false). | Si | `false` |

#### `obtenerInstanciaComponente` (estático)
Crea y deuvelve una instancia de un componente dado su nombre.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre del componente a crear. |  | `` |
| `$publico` | `bool` | Determina si debe devolver la clase pública (true) o la clase privada (false). | Si | `false` |

#### `obtenerVista` (estático)
Devuelve un objeto los parámetros y el cuerpo de una vista.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `string` | Nombre de la vista. |  | `` |

