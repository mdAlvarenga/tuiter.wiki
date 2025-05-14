El sistema está compuesto por varios componentes funcionales que representan los distintos bloques de comportamiento de una red social de microblogging. A continuación se describen los más relevantes:

## 1. Publicación de tuits
Permite a un usuario crear y publicar un nuevo tuit. La lógica valida que el contenido no esté vacío y no supere el límite de caracteres.  
Una vez publicado, se emite un evento de dominio (`EventoDeTuitPublicado`) que se propaga mediante Kafka para actualizar los timelines de los seguidores del autor.

Casos de uso relacionados:
- `PublicadorDeTuits`

## 2. Seguimiento entre usuarios
Permite que un usuario comience a seguir a otro. El sistema valida que no pueda seguirse a sí mismo y que la relación no esté duplicada.  
Esta relación se guarda como un objeto de dominio (`Seguimiento`) y persiste en base de datos.

Casos de uso relacionados:
- `SeguidorDeUsuarios`

## 3. Exploración del timeline
Permite a un usuario consultar su timeline, es decir, una lista de tuits recientes publicados por los usuarios que sigue.  
El sistema intenta primero obtener los tuits desde Redis (cache). Si no están disponibles, puede recuperar desde PostgreSQL y rehidratar el cache.

Casos de uso relacionados:
- `ExploradorDeTimeline`

## 4. Visualización de seguidores y seguidos
Permite a un usuario consultar quiénes lo siguen y a quiénes sigue. Esta funcionalidad se apoya en la relación de seguimiento persistida, y expone vistas simples a través de la capa REST.

Casos de uso relacionados:
- Métodos adicionales en `RepositorioDeConsultaDeSeguimientos`
- Endpoints REST en `ControladorDeSeguimientos`

## 5. Gestión de eventos
El sistema emite eventos cuando se publica un tuit, utilizando Apache Kafka.  
El evento `EventoDeTuitPublicado` es escuchado por el componente `EscuchadorDeTuitsPublicadosKafka`, que se encarga de distribuir el tuit a los timelines de los seguidores del autor.

Componentes involucrados:
- `EventoDeTuitPublicado` (dominio)
- `PublicadorDeEventosKafka` (adaptador de salida)
- `EscuchadorDeTuitsPublicadosKafka` (adaptador de entrada)

Cada uno de estos componentes está encapsulado como un caso de uso o adaptador, manteniendo la separación entre lógica de negocio, entrada/salida y persistencia.

⬅ [Anterior: Arquitectura general](03-Arquitectura-general)
➡ [Siguiente: Flujos principales](05-Flujos-principales)