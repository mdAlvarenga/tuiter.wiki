El sistema utiliza **Apache Kafka** como broker de eventos para manejar comunicación asincrónica entre componentes, especialmente para distribuir tuits a los timelines de los seguidores de un usuario. Esta estrategia permite desacoplar la publicación del tuit del procesamiento de los timelines, mejorando la escalabilidad y la resiliencia del sistema.

## Publicación de eventos

Cuando un usuario publica un tuit, el sistema genera un `EventoDeTuitPublicado`, que encapsula:
- El ID del tuit
- El contenido
- El autor
- El timestamp de publicación

Este evento se emite a un topic de Kafka (`tuits-publicados`) mediante el componente `PublicadorDeEventosKafka`.

El dominio agrega el evento al tuit como parte de su estado (`tuit.getEventos()`), y la aplicación lo publica usando un adaptador de salida especializado.

## Procesamiento de eventos

El componente `EscuchadorDeTuitsPublicadosKafka` escucha el topic `tuits-publicados`.  
Cuando recibe un evento:

1. Identifica al autor del tuit.
2. Consulta los seguidores del autor mediante `RepositorioDeConsultaDeSeguimientos`.
3. Para cada seguidor, invoca `RepositorioDeEscrituraDeTimeline` para agregar el tuit a su timeline.
4. Esta operación se realiza escribiendo en Redis, agregando el ID del tuit al ZSet correspondiente.

Este fan-out se realiza de forma asincrónica y desacoplada del flujo principal de publicación, permitiendo escalar el procesamiento en paralelo y distribuir la carga.

## Ventajas de esta estrategia

- **Desacoplamiento**: el publicador no necesita saber cómo se procesan los timelines.
- **Escalabilidad**: se puede aumentar la cantidad de consumidores sin tocar la lógica de publicación.
- **Tolerancia a fallos**: si Redis o el consumidor falla, el tuit igualmente queda publicado y el evento se puede reprocesar.
- **Extensibilidad**: se pueden agregar nuevos consumidores (por ejemplo, para enviar notificaciones) sin modificar el flujo original.

## Consideraciones

- El sistema actual no implementa mecanismos avanzados de reintento, particionado o control de offsets. Estas capacidades pueden integrarse fácilmente si se requiere una solución más robusta a gran escala.
- El uso de eventos está alineado con una arquitectura orientada a mensajes, sin llegar a una arquitectura de microservicios.

⬅ [Anterior: Almacenamiento de datos](06-Almacenamiento)
➡ [Siguiente: Testing](08-Testing)