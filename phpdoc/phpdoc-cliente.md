### `\cliente`
Gestor de comunicación servidor->cliente.

### Métodos

#### `__construct`


| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$controlador` |  |  | Si | `null` |

#### `establecerAplicacion`
Establece que la instancia del cliente es para comunicación, por defecto, con el controlador de aplicación.

#### `responder` (estático)
Envía una respuesta como texto plano al cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$data` |  |  |  |  |

#### `invocar` (estático)


| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$controlador` |  |  |  |  |
| `$metodo` |  |  |  |  |
| `$args` |  |  | Si | `null` |

#### `invocarAplicacion` (estático)
Invoca un método en el controlador JS de la aplicación.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$metodo` | `string` | Nombre del método. |  |  |
| `$args` |  |  | Si | `null` |

#### `irA` (estático)


| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$ruta` |  |  |  |  |

#### `__call`
Redirige los llamados a métodos hacia el cliente.

| Parámetro | Tipo | Descripción | Opcional | Predeterminado |
|--|--|--|--|--|
| `$nombre` |  |  |  |  |
| `$args` | `array` | - Argumentos. |  |  |

