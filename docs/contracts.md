# Contratos

Endpoints HTTP y eventos de cada servicio. Los endpoints públicos (Snippet Service) requieren un JWT de Auth0
en el header `Authorization: Bearer <token>`; el `userId` se obtiene del token (`sub`), nunca del body.
Permission Service y los servicios de lenguaje no se exponen por nginx: solo se acceden desde la red interna.
Permission Service recibe el `userId` como parámetro desde Snippet Service; los servicios de lenguaje no
reciben datos del usuario.

## Formato de error común

Cuando un snippet es inválido, los endpoints responden `422 Unprocessable Entity` con una lista de problemas:

```json
{
  "errors": [
    { "rule": null, "message": "Se esperaba ';'", "line": 3, "column": 14 }
  ]
}
```

| Campo | Descripción |
|---|---|
| `rule` | Nombre de la regla de lint que no se cumple; `null` en errores de sintaxis |
| `message` | Descripción legible del problema |
| `line`, `column` | Posición donde empieza el problema, contando desde 1. La columna cuenta caracteres |

Las violaciones de lint (`violations`) usan este mismo formato.

Cuando el pedido está mal armado, la respuesta es `400 Bad Request` con `{ "message": "..." }`.

Cuando Snippet Service no puede responder porque otro servicio no está disponible (permisos, archivos o un
lenguaje), la respuesta es `503 Service Unavailable` con `{ "message": "..." }`.

---

## Snippet Service (público, vía nginx bajo `/api`)

### Snippets

| Método | Ruta | Descripción | US |
|---|---|---|---|
| POST | `/snippets` | Crear snippet (archivo o editor) | #1, #3 |
| PUT | `/snippets/{id}` | Actualizar contenido y/o datos (solo owner) | #2, #4 |
| GET | `/snippets` | Listar snippets accesibles con filtros y orden | #5 |
| GET | `/snippets/{id}` | Detalle del snippet | #6 |
| GET | `/snippets/{id}/download?formatted=true\|false` | Descargar original o formateado | #13 |
| DELETE | `/snippets/{id}` | Borrar snippet, sus tests, su contenido y sus permisos (solo owner) | — |
| POST | `/snippets/{id}/share` | Compartir con otro usuario (solo owner) | #7 |
| GET | `/users?search={texto}` | Buscar usuarios para compartir | #7 |

**POST `/snippets`**

```json
{
  "name": "Hola mundo",
  "description": "Imprime un saludo",
  "language": "printscript",
  "version": "1.1",
  "content": "println(\"Hola\");"
}
```

Respuesta `201 Created`: el snippet creado. Respuesta `422`: lista de errores (ver formato común).

**GET `/snippets`** — query params:

| Param | Valores | Default |
|---|---|---|
| `relation` | `owned`, `shared`, `all` | `all` |
| `name` | texto (búsqueda parcial) | — |
| `language` | cualquier lenguaje configurado (hoy `printscript`) | — |
| `valid` | `true`, `false` | — |
| `sort` | `name`, `language`, `valid` (+ `,asc` / `,desc`) | `name,asc` |
| `page`, `size` | números | `0`, `20` |

**GET `/snippets/{id}`** — respuesta:

```json
{
  "id": "6f1c2a9e-3b7d-4c1e-9a52-0d8e7f4b1c23",
  "name": "Hola mundo",
  "description": "Imprime un saludo",
  "language": "printscript",
  "version": "1.1",
  "ownerId": "auth0|abc",
  "ownerName": "Martina",
  "content": "println(\"Hola\");",
  "lintStatus": "INVALID",
  "formatStatus": "DONE",
  "violations": [
    { "rule": "identifier_format", "message": "Se esperaba camel case", "line": 1, "column": 5 }
  ]
}
```

`rule` es `null` si es un error de sintaxis: pasa cuando una versión nueva del lenguaje deja de aceptar un snippet
que ya estaba guardado.

`ownerName` también viene en el listado. Es `null` si Auth0 o Permission Service no responden: el snippet se
muestra igual.

`lintStatus`: `PENDING` (en proceso), `VALID`, `INVALID`, `FAILED` (no se pudo procesar).
La validez se calcula con las reglas de lint del **owner** del snippet.

`formatStatus`: `PENDING`, `DONE`, `FAILED`.

**GET `/snippets/{id}/download`** — devuelve el archivo como `text/plain` con
`Content-Disposition: attachment`. El archivo se llama como el snippet, con la extensión de su lenguaje. Con `formatted=true` devuelve la versión formateada; si todavía no está
lista (`formatStatus` distinto de `DONE`), Snippet Service la formatea en el momento con `POST /format` del servicio de su lenguaje.

Contenido en Asset Service (que lo guarda en Azurite), contenedor `snippets`:

| Blob | Contenido |
|---|---|
| `snippets/{contentId}` | Lo que subió el usuario |
| `snippets/{formattedContentId}` | Última versión formateada con las reglas del owner |

Un blob nunca se pisa: cada versión del código se guarda con un id nuevo, y la fila del snippet dice cuál es
el vigente.

### Lenguajes

| Método | Ruta | Descripción | US |
|---|---|---|---|
| GET | `/languages` | Lenguajes y versiones que se pueden elegir | #1, #3 |

```json
[{ "language": "printscript", "versions": ["1.0", "1.1"], "defaultVersion": "1.1", "extension": "ps" }]
```

Se arma con el `/info` de cada servicio de lenguaje. Si uno no responde, no aparece en la lista.

### Tests

| Método | Ruta | Descripción | US |
|---|---|---|---|
| GET | `/snippets/{id}/tests` | Listar tests del snippet | #6, #9 |
| POST | `/snippets/{id}/tests` | Crear test (solo owner) | #8 |
| PUT | `/snippets/{id}/tests/{testId}` | Editar test (solo owner) | #8 |
| DELETE | `/snippets/{id}/tests/{testId}` | Borrar test (solo owner) | #8 |
| POST | `/snippets/{id}/tests/{testId}/run` | Correr un test | #9 |

```json
{
  "name": "Saluda",
  "inputs": ["Juan"],
  "expectedOutputs": ["Hola Juan"]
}
```

Respuesta de `/run`: `{ "passed": false, "outputs": ["Hola"], "error": null }`

Snippet Service corre el test con `POST /test` del servicio del lenguaje del snippet.

`GET /snippets/{id}/tests` incluye el resultado del último run de cada test: `lastStatus` (`NOT_RUN`, `PENDING`,
`PASSED`, `FAILED`, `ERROR`), `lastOutputs` y `lastError`. También se actualiza con los tests automáticos (#16).

### Reglas

| Método | Ruta | Descripción | US |
|---|---|---|---|
| GET | `/rules/lint?language=` | Reglas de lint del usuario (catálogo + config) | #14 |
| PUT | `/rules/lint?language=` | Cambiar reglas → dispara re-linteo async | #14, #15 |
| GET | `/rules/format?language=` | Reglas de formato del usuario | #11 |
| PUT | `/rules/format?language=` | Cambiar reglas → dispara re-formateo async | #11, #12 |

`language` es obligatorio: cada lenguaje tiene sus propias reglas.

`GET` devuelve el catálogo de la `defaultVersion` del lenguaje, con el mismo formato que `GET /rules/*` de los
servicios de lenguaje (tipo, opciones y descripción), y `enabled` y `value` como los dejó el usuario.

`PUT` recibe las reglas elegidas y reemplaza a las anteriores. Las que no vienen quedan con el valor del catálogo:

```json
[
  { "name": "identifier_format", "enabled": true, "value": "camel_case" },
  { "name": "println_identifier_or_literal_only", "enabled": false, "value": null }
]
```

Responde `400` si el lenguaje rechaza alguna regla: no se guarda nada. Si no, responde `202 Accepted`: los
cambios se guardan y el reprocesamiento continúa en segundo plano.
Las reglas son por usuario y se aplican a los snippets de los que es owner.
Los nombres, tipos y valores por defecto de las reglas los define cada lenguaje (ver "Servicios de lenguaje").
Snippet Service los guarda y los reenvía sin interpretarlos. Para saber si son válidas se las manda al lenguaje
con un programa vacío, que las controla antes que el código.

Una versión anterior del lenguaje puede tener menos reglas. Al procesar un snippet, Snippet Service solo envía
las que existen en la versión de ese snippet.

### Ejecución en vivo

| Protocolo | Ruta | Descripción | US |
|---|---|---|---|
| WebSocket | `/snippets/{id}/run` | El servidor envía outputs y pedidos de input; el cliente responde inputs | #9, #10 |

Cada conexión es una ejecución. Los mensajes son JSON con un campo `type`:

| Quién | Mensaje | Cuándo |
|---|---|---|
| Cliente | `{ type: "start", token, testId }` | El primero. Con `testId` corre ese test; sin él, ejecuta el snippet |
| Servidor | `{ type: "output", text }` | En el momento en que se imprime |
| Servidor | `{ type: "input", text }` | El snippet necesita un input; `text` es el mensaje de `readInput` |
| Cliente | `{ type: "input", value }` | La respuesta |
| Servidor | `{ type: "end", error, passed }` | Al terminar; después cierra la conexión. `passed` solo en un test |

El token va en el primer mensaje porque un navegador no puede mandar headers al abrir un WebSocket. No va en la URL,
que queda en los logs. Snippet Service lo valida, controla el permiso y recién ahí se conecta al WebSocket `/run` del
servicio de lenguaje, con los mismos mensajes pero con `content` y `version` en lugar del token.

Si el usuario se va, la ejecución se corta. Dura como mucho 5 minutos. nginx reenvía los headers `Upgrade` y
`Connection` para esta ruta.

---

## Permission Service (interno)

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/permissions` | Crear permiso `{ userId, snippetId, role: OWNER \| READ }`; si ya existe, no hace nada |
| GET | `/permissions/check?userId=&snippetId=` | Rol del usuario sobre el snippet; `404` si no tiene |
| GET | `/permissions/snippets?userId=&relation=` | IDs de snippets accesibles |
| DELETE | `/permissions/snippets/{snippetId}` | Borrar permisos de un snippet |
| GET | `/users?search=` | Buscar usuarios en Auth0 (Management API): `[{ id, name, email }]` |
| GET | `/users?ids=a,b` | Los datos de esos usuarios, con el mismo formato. Los que no existen no vienen |

Los datos de los usuarios se recuerdan una hora en memoria: se piden en cada listado y Auth0 limita la cantidad de
pedidos por segundo.

---

## Servicios de lenguaje (internos, stateless)

Cada lenguaje es un servicio propio que implementa este contrato. Snippet Service no conoce ningún lenguaje
en particular: tiene un mapa `lenguaje → URL` (`languages.<lenguaje>.url`) y les habla a todos igual.
Agregar un lenguaje es desplegar su servicio y sumar una línea a ese mapa.

- Los servicios en Java implementan el contrato con la librería `language-core`. Uno en otra tecnología lo
  implementa directamente sobre HTTP.
- Todos tienen que pasar el kit de tests de contrato de `language-core`.
- No guardan nada: todo lo que necesitan viaja en el pedido.

Versión del contrato: **1**. PrintScript Service es el primer servicio de lenguaje.

### Endpoints

| Método | Ruta | Request | Respuesta |
|---|---|---|---|
| GET | `/info` | — | Datos del lenguaje |
| GET | `/rules/lint?version=` | — | Catálogo de reglas de lint de esa versión |
| GET | `/rules/format?version=` | — | Catálogo de reglas de formato de esa versión |
| POST | `/validate` | `{ content, version }` | `200 { valid: true }` |
| POST | `/lint` | `{ content, version, rules }` | `200 { violations: [...] }` |
| POST | `/format` | `{ content, version, rules }` | `200 { content: "..." }` |
| POST | `/execute` | `{ content, version, inputs }` | `200 { outputs: [...], error }` |
| POST | `/test` | `{ content, version, inputs, expectedOutputs }` | `200 { passed, outputs, error }` |

`rules` e `inputs` son opcionales: sin reglas se usan las del catálogo, y sin inputs se ejecuta sin entrada.
Si `version` no se envía en `/rules/*`, se usa `defaultVersion`.

### `GET /info`

```json
{
  "language": "printscript",
  "versions": ["1.0", "1.1"],
  "defaultVersion": "1.1",
  "implementationVersion": "3.1.0",
  "contractVersion": "1",
  "extension": "ps"
}
```

`extension` es la extensión de los archivos del lenguaje, sin punto; puede ser `null`.

`implementationVersion` es la versión del motor del lenguaje. Cuando cambia, los snippets de ese lenguaje
se vuelven a validar (#17).

### Validación

Un snippet es válido si es correcto según el parser del lenguaje (léxico y sintaxis). `/validate` no ejecuta
el código: un snippet que lee inputs es válido aunque no se le pasen.

### Errores

| Código | Cuándo | Body |
|---|---|---|
| `400` | Pedido mal armado: JSON inválido, falta `content` o `version`, versión no soportada, regla desconocida o repetida, valor de regla inválido | `{ message }` |
| `422` | El código es inválido (en `/validate`, `/lint`, `/format`, `/execute` y `/test`) | `{ errors: [...] }` (formato común) |
| `500` | Error interno del servicio | `{ message }` |

Un error **durante la ejecución** (variable no declarada, faltan inputs, tiempo excedido) no es un error del
pedido: `/execute` responde `200` con `error` y las salidas producidas hasta ese momento.

### Límites de ejecución

- La ejecución se corta en el primer error.
- Tiempo máximo de ejecución: 5 segundos (configurable). Si se excede, `error` es `"Tiempo de ejecución excedido"`.
  Las salidas producidas antes del corte no se devuelven: `outputs` viene vacío.

### Tests

`/test` ejecuta el snippet con los `inputs` y decide si pasó. La implementación por defecto de `language-core`
compara `outputs` con `expectedOutputs` de forma exacta: `passed` es `true` solo si no hubo error y las salidas
coinciden. Un lenguaje puede redefinir qué significa pasar (por ejemplo, cómo comparar números o tests que
esperan un error) sin que cambie el contrato.

Si el código es inválido responde `422`; un error durante la ejecución da `passed: false` con `error`.

### Reglas

Cada regla del catálogo describe su tipo y su valor por defecto, así cualquier cliente puede mostrarla sin
conocer el lenguaje:

```json
[
  {
    "name": "identifier_format",
    "description": "Formato de los nombres de variables",
    "type": "enum",
    "options": ["camel_case", "snake_case"],
    "enabled": true,
    "value": "camel_case"
  },
  { "name": "if_indent_size", "description": "Espacios de indentación dentro de un if", "type": "number", "enabled": true, "value": 2 },
  { "name": "single_space_separation", "description": "Un solo espacio entre tokens", "type": "flag", "enabled": false, "value": null }
]
```

| Tipo | `value` |
|---|---|
| `flag` | Siempre `null`: la regla solo se activa o desactiva |
| `boolean` | `true` / `false` |
| `number` | Número entero |
| `enum` | Uno de los valores de `options` |

En los pedidos (`/lint`, `/format`) las reglas se envían como `{ name, enabled, value }`, con `value` en su
tipo JSON:

- Una regla que no se envía toma el valor del catálogo.
- Una regla con `value: null` toma el valor por defecto del catálogo (en las `flag`, `null` ya es su valor):
  así un cliente puede enviar solo `{ name, enabled }`.
- `enabled: false` significa que la regla no se aplica.
- Una regla desconocida o repetida, o un valor de otro tipo o fuera de `options`, responde `400`.

---

## Eventos (Redis Streams)

Cada lenguaje consume sus propios streams de pedidos (`<operación>-requests.<lenguaje>`), así se escala por
separado. Los resultados de todos los lenguajes vuelven por un mismo stream, que consume Snippet Service.

Cada mensaje tiene un solo campo, `payload`, con el JSON de la tabla. Los workers de los lenguajes en Java los
trae `language-core`.

| Stream | Publica | Consume | Payload |
|---|---|---|---|
| `lint-requests.<lenguaje>` | Snippet | Servicio del lenguaje | `{ snippetId, revision, content, version, rules }` |
| `lint-results` | Servicios de lenguaje | Snippet | `{ language, snippetId, revision, status: VALID \| INVALID \| FAILED, violations, error }` |
| `format-requests.<lenguaje>` | Snippet | Servicio del lenguaje | `{ snippetId, revision, content, version, rules }` |
| `format-results` | Servicios de lenguaje | Snippet | `{ language, snippetId, revision, status: DONE \| FAILED, content, error }` |
| `test-requests.<lenguaje>` | Snippet | Servicio del lenguaje | `{ snippetId, testId, revision, content, version, inputs, expectedOutputs }` |
| `test-results` | Servicios de lenguaje | Snippet | `{ language, snippetId, testId, revision, passed, outputs, error }` |
| `language-versions` | Servicios de lenguaje | Snippet | `{ language, implementationVersion }` (al arrancar) |

`error` dice por qué falló; es `null` si salió bien. En `lint-results`, si la versión actual del lenguaje ya no
acepta el código, el `status` es `INVALID` y `violations` trae los errores de sintaxis, sin `rule`.

**Tolerancia a fallos (#12, #15):**
- Cada consumidor usa un *consumer group* y hace `ACK` recién después de procesar el mensaje y
  publicar el resultado. Después borra el pedido, para que el stream no crezca.
- Si un worker se cae, los mensajes sin `ACK` quedan pendientes; otro worker los retoma cuando llevan más de
  30 segundos inactivos (`XPENDING` y `XCLAIM`). Ningún trabajo puede durar más de la mitad de ese tiempo, así nadie
  retoma uno que todavía se está procesando.
- Si un mensaje ya se entregó más de 3 veces, el worker publica el resultado con `status: FAILED` y hace `ACK`:
  el snippet queda marcado y el proceso sigue con el resto.
- Si el error es del pedido (por ejemplo, una regla que no existe), el resultado `FAILED` se publica enseguida:
  reintentar daría lo mismo.
- Un resultado puede llegar repetido si el worker se cae entre publicarlo y confirmar. Es inofensivo: es el mismo,
  con la misma `revision`.
- Redis guarda la cola en disco (AOF): si se reinicia, los trabajos pendientes siguen ahí.
  Ante un corte brusco se puede perder, como mucho, el último segundo.
- Cada pedido lleva la `revision` del snippet. Si llega un resultado con una revisión vieja (las reglas o el
  contenido cambiaron después), Snippet Service lo descarta.

**Tests automáticos (#16):** al actualizar un snippet se publica un `test-requests.<lenguaje>` por cada uno de
sus tests. El resultado no afecta al update. Cada test lleva su propia `revision`, que sube cuando se edita el test
o el snippet: un resultado viejo se descarta, venga de la cola o de alguien que lo corrió a mano.

**Re-validación por nueva versión del lenguaje (#17):** al arrancar, cada servicio de lenguaje publica su
`implementationVersion` en `language-versions`. Snippet Service la compara con la última registrada para ese
lenguaje; si cambió, publica un `lint-requests.<lenguaje>` por cada snippet de ese lenguaje. Antes espera 2 minutos
sin avisos nuevos, para que no queden réplicas con la versión anterior tomando trabajos de la misma cola.
