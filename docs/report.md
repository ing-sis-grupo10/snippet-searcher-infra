# Snippet Searcher — Arquitectura

## Resumen

Snippet Searcher es una plataforma web para guardar, compartir, validar, formatear, lintear, ejecutar y testear
snippets de código. Por ahora el único lenguaje es PrintScript, pero la arquitectura está pensada para sumar
otros lenguajes sin cambiar los servicios existentes.

La plataforma se compone de una UI web, un proxy (nginx), Snippet Service, Permission Service, un servicio por
cada lenguaje (hoy PrintScript Service), dos bases de datos, un almacenamiento de archivos y un broker de
mensajes. La autenticación se delega en Auth0.

| Documento | Contenido |
|---|---|
| [user-stories.md](user-stories.md) | Historias de usuario con criterios de aceptación |
| [components/components.puml](components/components.puml) | Diagrama de componentes |
| [sequence/](sequence/) | Diagramas de secuencia de los workflows principales |
| [data-model.puml](data-model.puml) | Modelo de datos |
| [contracts.md](contracts.md) | Endpoints HTTP, WebSocket y eventos de cada servicio |
| [deploy.md](deploy.md) | Ambientes, CI/CD y secretos |
| [diagnostico.md](diagnostico.md) | Alertas y qué hacer ante una falla |

## Componentes

| Componente | Responsabilidad |
|---|---|
| **UI (Web)** | Interfaz provista por la cátedra; se configura para usar nuestros servicios. Hace el login con Auth0 y envía el JWT en cada request. |
| **nginx** | Único punto de entrada. Sirve la UI y reenvía `/api` a Snippet Service. |
| **Snippet Service** | Servicio principal y único expuesto. Valida el JWT; administra snippets, tests y reglas por usuario; guarda el contenido en Blob Storage; coordina a los demás servicios y publica los trabajos asíncronos. |
| **Permission Service** | Guarda quién tiene acceso a cada snippet (`OWNER` / `READ`) y busca usuarios en Auth0 para compartir. |
| **Servicios de lenguaje** | Uno por lenguaje, sin estado y con el mismo contrato. Validan, lintean, formatean, ejecutan y testean código de su lenguaje, tanto por REST como consumiendo pedidos de Redis. Hoy hay uno: **PrintScript Service**, que usa la librería PrintScript. |
| **language-core** (librería) | Contrato de los servicios de lenguaje para implementarlo en Java: controller, DTOs, errores, validación de reglas, `/info` y el kit de tests de contrato. |
| **Snippet DB** (PostgreSQL) | Metadata de snippets, violaciones de lint, tests y sus resultados, reglas por usuario y versión registrada de cada lenguaje. |
| **Permission DB** (PostgreSQL) | Permisos por snippet y usuario. |
| **Asset Service** | Servicio provisto por la cátedra: guarda y devuelve archivos por HTTP. Ahí está el contenido de los snippets, original y formateado. |
| **Azurite** | Emulador de Azure Blob Storage, donde Asset Service guarda los archivos. |
| **Redis Streams** | Cola de trabajos asíncronos (lint, formato, tests) y de sus resultados. |
| **New Relic** | Recibe logs, métricas y trazas de los servicios, chequea el sitio desde afuera y manda las alertas. |
| **Auth0** | Login de usuarios (OAuth) y Management API para buscar usuarios. |

## Comunicación

| Interacción | Tipo | Motivo |
|---|---|---|
| UI → nginx → Snippet Service | REST síncrono | El usuario espera la respuesta. |
| UI → nginx → Snippet Service → servicio de lenguaje (ejecución en vivo) | WebSocket | Los outputs se ven en el momento y los inputs se piden cuando hacen falta (#9, #10). |
| Snippet → Permission | REST síncrono | Cada operación necesita saber el rol antes de seguir. |
| Snippet → servicio de lenguaje (`/validate`, `/test`, `/format` al descargar) | REST síncrono | El resultado se muestra en el momento: un snippet inválido no se guarda. |
| Snippet → servicio de lenguaje (lint, formato, tests automáticos) | Redis Streams, asíncrono, un stream por lenguaje | Pueden ser muchos snippets; el usuario no debe esperar (#12, #15, #16). |
| Servicio de lenguaje → Snippet (resultados, versión del lenguaje) | Redis Streams, asíncrono | Desacopla a los workers de Snippet Service. |

## Decisiones de diseño

### Servicios separados por responsabilidad
Los permisos están en su propio servicio y base porque son un concepto transversal: hoy aplican a snippets y
tests, y es lo que se va a extender si en el futuro se habilitan funcionalidades por rol. La ejecución del
lenguaje está aislada en los servicios de lenguaje para que un snippet que consume mucha CPU o falla no afecte
al servicio que atiende al usuario, y para poder escalar los workers por separado.

### Los lenguajes como eje de escalabilidad
Es la parte del sistema que está pensada para crecer: la plataforma tiene que poder sumar muchos lenguajes, y
cada uno con su propia carga. Por eso cada lenguaje es **un servicio propio que implementa un contrato común**
(ver [contracts.md](contracts.md)), y Snippet Service no conoce ningún lenguaje en particular: tiene un mapa
`lenguaje → URL` (`languages.<lenguaje>.url`) y les habla a todos igual.

- **El contrato es HTTP**, no una interfaz de Java: cualquier lenguaje lo puede implementar, aunque su motor
  no corra en la JVM.
- **Para los servicios en Java, el contrato viene en una librería (`language-core`)** con el controller, los
  DTOs, los errores, la validación de reglas y `/info`. Cada servicio de lenguaje es `language-core` más el
  motor de su lenguaje; el contrato no se reescribe en cada uno.
- **Un kit de tests de contrato** (incluido en `language-core`) garantiza que todos los servicios se comporten
  igual: mismos códigos de error, posiciones desde 1, mismas reglas de validación. Es el mismo mecanismo que el
  TCK de PrintScript.
- **Cada lenguaje es su propio proceso**: se aísla, se escala y se despliega por separado, y consume sus
  propios streams de pedidos (`lint-requests.<lenguaje>`, etc.).
- **Agregar un lenguaje** es desplegar su servicio y sumar una línea a la configuración de Snippet Service.

Alternativas descartadas:

| Alternativa | Por qué no |
|---|---|
| Un único servicio con un motor por lenguaje adentro | Solo sirve para lenguajes con librería para la JVM. Un snippet que se cuelga o consume toda la memoria afecta a todos los lenguajes. Todo escala junto aunque la carga de cada lenguaje sea distinta. Con muchas librerías en un mismo proceso, las dependencias terminan chocando. |
| Un servicio por lenguaje que copia el contrato | Cada servicio reescribe controller, DTOs y errores. Con muchos lenguajes el contrato se desalinea (un servicio devuelve 400 donde otro devuelve 422) y cada cambio de contrato se hace a mano en todos. |

Costo de esta decisión: un despliegue por lenguaje (imágenes chicas y sin estado) y mantener versionada la
librería `language-core` (semver, como la librería de PrintScript).

### Servicios de lenguaje sin estado
Toda la información necesaria (contenido, versión, reglas, inputs) viaja en el request o en el mensaje, y el
servicio no guarda nada. Así se pueden levantar varias réplicas que compiten por los mismos mensajes. Las
reglas también las define cada lenguaje: su catálogo describe nombre, tipo y valor por defecto, así la UI y
Snippet Service las muestran y guardan sin conocer el lenguaje.

Los tests también los resuelve el servicio de lenguaje (`/test`): decidir si un test pasó puede depender del
lenguaje (cómo se comparan números, tests que esperan un error), y así Snippet Service no necesita saber nada
de cómo se ejecuta el código. `language-core` trae la comparación exacta de salidas como implementación por
defecto.

### Procesamiento asíncrono con Redis Streams
Cambiar una regla puede implicar reprocesar todos los snippets de un usuario. Por eso `PUT /rules/*` responde
`202 Accepted` enseguida y el trabajo se encola. Se eligió Redis Streams porque ofrece *consumer groups*
(varios workers se reparten los mensajes) y una lista de mensajes pendientes sin `ACK`, que es la base de la
tolerancia a fallos.

Se descartó Redis Pub/Sub porque no guarda los mensajes: si el worker está caído se pierden, y todas las réplicas
reciben el mismo mensaje, así que repetirían el trabajo. Tampoco se usa la librería de ejemplo de la materia:
confirma cada mensaje al recibirlo, y acá se necesita confirmar recién al terminar.

### Tolerancia a fallos (#12, #15)
- La lista de lo que falta hacer es la base, no la cola. Las reglas nuevas y los snippets en `PENDING` se guardan en
  una misma transacción, y un proceso los envía después. Si Redis está caído, la regla se guarda igual y los
  trabajos salen cuando vuelve.
- El `ACK` se hace recién después de procesar: si un worker se cae, el mensaje no se pierde y otro lo retoma
  (`XCLAIM`). Así el proceso continúa desde donde falló.
- Si un mismo mensaje se entregó más de 3 veces, se asume que el snippet hace fallar al worker: se marca
  `FAILED` y se saltea, sin frenar al resto.
- Cada pedido lleva una `revision` del snippet. Si llega un resultado viejo (por ejemplo, el usuario cambió las
  reglas dos veces seguidas), se descarta y no pisa al más nuevo.

### PostgreSQL para metadata, Blob Storage para contenido
Listar snippets requiere filtrar, ordenar y paginar por nombre, lenguaje y validez, y cruzar con permisos: eso
lo resuelve una base relacional. El contenido, en cambio, puede ser grande, se lee entero y nunca se consulta
por partes, así que se guarda en Blob Storage y la base solo guarda su metadata. El acceso es a
través de Asset Service, el servicio de la cátedra.

En las máquinas no se usa una cuenta de Azure Storage sino **Azurite**, el emulador oficial de Microsoft: no tiene
costo y es el mismo en local, dev y prod. Los archivos quedan en un volumen de Docker. Su contra es que están en el
disco de una sola máquina, sin las copias que hace Azure. Para pasar a Azure Storage alcanza con cambiar la dirección
y la clave de Asset Service: Snippet Service no se entera. La clave que figura en `docker-stack.yml` no es un secreto:
es la que Azurite trae de fábrica, pública e igual para todos, y no abre ninguna cuenta real.

### Operaciones que tocan varios servicios
Un snippet está repartido en tres lugares: los datos en la base, el código en Blob Storage y los permisos en
Permission Service. No hay una transacción que los abarque, así que el diseño hace que **un solo paso decida
todo**: guardar la fila en la base de Snippet Service, que sí es atómico. Cada operación sigue el mismo orden:

1. **Preguntar:** permisos, validación y linteo. No guarda nada.
2. **Preparar:** lo que va en otros servicios. Todavía no lo ve nadie.
3. **Confirmar:** una transacción corta en la base.

| Operación | Cómo se aplica | Si se corta antes de confirmar |
|---|---|---|
| Crear | Se suben el código y el permiso, y la fila se guarda última | El snippet no existe |
| Editar | El código nuevo va en un blob nuevo; la fila pasa a apuntarlo junto con los datos y el linteo | Sigue la versión anterior completa |
| Borrar | Primero se borra la fila (con sus tests); después, el permiso y el código | El snippet sigue completo |

Nunca queda un snippet a medias. Lo peor que puede pasar es que sobre un blob o un permiso, que no ve nadie.

Mientras se espera a otro servicio no se mantiene abierta una transacción: retendría una conexión a la base, y
un servicio lento terminaría frenando a todos los usuarios. Por lo mismo, todas las llamadas tienen un tiempo
máximo, y si se excede se responde `503`.

### Original y formateado
Se guardan las dos versiones, cada una en su blob. El formateo automático
(#12) solo escribe la formateada, así el usuario no pierde lo que subió y puede descargar cualquiera de las dos
(#13).

### Autenticación y autorización
Auth0 maneja el login. Solo Snippet Service valida el JWT, porque es el único servicio expuesto por nginx;
Permission Service y los servicios de lenguaje solo son accesibles desde la red interna. Permission Service
recibe el `userId` desde Snippet Service; los servicios de lenguaje no reciben datos del usuario. Esto evita
propagar el token a los mensajes de Redis.

La autorización es por snippet: `OWNER` puede editar, borrar, compartir y administrar tests; `READ` puede ver,
descargar y correr tests.

### Reglas por usuario
Las reglas de lint y formato se configuran por usuario y se aplican a los snippets de los que es owner. La
validez que ve un usuario con quien se compartió un snippet es la calculada con las reglas del owner.

Se guardan por lenguaje, porque cada uno tiene las suyas, y en una sola fila con la lista completa: siempre se
leen y se reemplazan todas juntas, así que no hay estados a medias.

Antes de guardarlas las controla el lenguaje. Una regla inválida guardada haría fallar todos los linteos
siguientes, y el usuario no podría crear ni editar snippets.

### Nueva versión de un lenguaje (#17)
Al arrancar, cada servicio de lenguaje publica la versión de su motor (`implementationVersion`; en PrintScript,
la versión de la librería). Snippet Service la compara con la última registrada para ese lenguaje y, si cambió,
encola el re-linteo de todos los snippets de ese lenguaje. Antes espera 2 minutos sin avisos nuevos: en un deploy
las réplicas se reemplazan de a una, y las viejas responderían con el motor anterior. El servicio sigue sin estado: solo informa su
versión, y reiniciar o escalar el servicio no dispara reprocesamientos.

### Ejecución en vivo con WebSocket
Para ver cada output en el momento y pedir los inputs cuando hacen falta (#9, #10), una respuesta HTTP no alcanza: hay
una sola, y al final. Con un WebSocket la conexión queda abierta y los dos lados hablan cuando quieren. El navegador
se conecta a Snippet Service, que controla el permiso y hace de puente con el servicio de lenguaje: los servicios de
lenguaje siguen sin conocer usuarios ni quedar expuestos.

## Operación
- [Deploy](deploy.md): ambientes, cómo llega un cambio a producción y dónde están los secretos.
- [Diagnóstico](diagnostico.md): alertas, cómo seguir un pedido y qué hacer ante una falla.
