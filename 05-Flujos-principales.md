A continuación se describen los flujos más importantes del sistema, destacando cómo interactúan las capas de entrada, aplicación, dominio e infraestructura.

## 1. Publicar un tuit

1. El usuario realiza un POST al endpoint `/tuits`.
2. `ControladorDeTuits` recibe la solicitud y construye un DTO con el contenido y el ID del autor.
3. Se invoca el caso de uso `PublicadorDeTuits`.
4. El caso de uso crea una instancia de `Tuit` desde el dominio, validando contenido y longitud.
5. El `RepositorioDeGuardadoDeTuits` persiste el tuit en PostgreSQL mediante un adaptador.
6. El evento `EventoDeTuitPublicado` se agrega al tuit y se emite a Kafka mediante `PublicadorDeEventosKafka`.

Resultado: el tuit queda almacenado y se inicia el fan-out asincrónico para los seguidores.

## 2. Recepción del evento y actualización de timelines

1. `EscuchadorDeTuitsPublicadosKafka` recibe el evento desde Kafka.
2. Se identifica al autor y se recupera la lista de seguidores desde `RepositorioDeConsultaDeSeguimientos`.
3. Para cada seguidor, se llama a `RepositorioDeEscrituraDeTimeline` para agregar el tuit a su timeline.
4. Este paso se realiza directamente sobre Redis como cache de acceso rápido.

Resultado: el tuit aparece inmediatamente en los timelines de los seguidores, sin bloquear la publicación original.

## 3. Ver el timeline de un usuario

1. El usuario hace un GET a `/timeline/{usuarioId}`.
2. `ControladorDeTimeline` invoca el caso de uso `ExploradorDeTimeline`.
3. El caso de uso llama a `RepositorioDeConsultaDeTimeline`, implementado por `RepositorioDeConsultaDeTimelineRedisCacheado`.
4. Se recuperan los IDs de tuits desde Redis (estructura ZSet).
5. Por cada ID, se intenta obtener el tuit serializado desde Redis (`multiGet`).
6. Si faltan algunos tuits (cache miss), se consultan por lote en PostgreSQL mediante `RepositorioDeBusquedaTuits`.
7. Los tuits recuperados se cachean automáticamente para futuras consultas.
8. Finalmente, se ordenan y devuelven todos los tuits disponibles en el orden definido por el ZSet original.

Resultado: el usuario ve un timeline completo y ordenado, con alta performance en cache hits y fallback automático en misses.

## 4. Seguir a un usuario

1. El usuario realiza un POST a `/seguimientos` indicando a quién quiere seguir.
2. `ControladorDeSeguimientos` recibe la solicitud y llama al caso de uso `SeguidorDeUsuarios`.
3. Se valida que no sea un seguimiento a sí mismo.
4. Se construye un objeto `Seguimiento` y se persiste en PostgreSQL.

Resultado: se crea la relación de seguimiento y se habilita el fan-out para futuros tuits del seguido.

Estos flujos respetan el diseño hexagonal: los adaptadores de entrada capturan la interacción externa, los casos de uso aplican las reglas de negocio, y los adaptadores de salida interactúan con la infraestructura necesaria.

⬅ [Anterior: Componentes principales](04-Componentes-principales)
➡ [Siguiente: Almacenamiento de datos](06-Almacenamiento)