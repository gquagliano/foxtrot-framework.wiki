### `\cliente`
Gestor de comunicación servidor->cliente.

### Métodos

#### `establecerAplicacion`
Establece que la instancia del cliente es para comunicación, por defecto, con el controlador de aplicación.

#### `responder` (estático)
Envía una respuesta como texto plano al cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$data` | `` |  |  | `` |

#### `invocarAplicacion` (estático)
Invoca un método en el controlador JS de la aplicación.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$metodo` | `` |  |  | `` |
| `$args` | `` |  | Si | `null` |

#### `__call`
Redirige los llamados a métodos hacia el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` | `` |  |  | `` |
| `$args` | `` |  |  | `` |

