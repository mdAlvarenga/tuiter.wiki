El desarrollo se apoyó fuertemente en **Test-Driven Development (TDD)**, especialmente en las capas de dominio y aplicación.  
Las reglas de negocio y los casos de uso fueron definidos y validados primero mediante tests, asegurando una base sólida y desacoplada.


## Tipos de tests implementados

### 1. Tests unitarios

- Validan reglas de negocio como la longitud del tuit o la validez de un seguimiento.
- Se enfocan en entidades y casos de uso, sin dependencias externas.
- Aplicados desde el inicio mediante TDD.


### 2. Tests de integración

- Usan **Testcontainers** para levantar Redis, PostgreSQL y Kafka en tiempo de test.
- Verifican el funcionamiento completo de flujos como:
  - Publicar un tuit y almacenarlo.
  - Emitir el evento de publicación a Kafka.
  - Propagar el tuit al timeline de los seguidores vía Redis.

Se emplean herramientas como:
- `WebTestClient` para simular requests reales.
- `Awaitility` para validar fan-out asincrónico.


### 3. Tests funcionales

- Prueban endpoints como `/tuits`, `/seguimientos` y `/timeline/{usuarioId}`.
- Validan tanto el estado del sistema como las respuestas HTTP.


## Enfoque

- Se priorizó la cobertura de los flujos principales y del núcleo del negocio.
- El uso de contenedores reales permitió asegurar que Redis, Kafka y PostgreSQL interactúan correctamente con la aplicación.
- Configuraciones específicas como `RedisTestConfig` y `MocksDeCasosDeUsoConfig` facilitan tests controlados y reproducibles.

⬅ [Anterior: Mensajería y eventos](07-Mensajeria-y-eventos)
➡ [Siguiente: Escalabilidad y resiliencia](09-Escalabilidad-y-resiliencia)