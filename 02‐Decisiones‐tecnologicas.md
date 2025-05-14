A continuación se detallan las principales decisiones tecnológicas adoptadas, junto con su justificación:

## Lenguaje y framework

- **Java 17**: Elegido por experiencia previa, tipado fuerte y robustez.
- **Spring Boot**: Framework de desarrollo rápido y flexible para aplicaciones Java. Permite desacoplar capas, definir beans de infraestructura, manejar inyección de dependencias y exponer APIs REST de forma ágil. Además, su integración con módulos como Spring Data y Spring Kafka facilita la implementación de casos de uso complejos.

## Arquitectura y diseño

- **Arquitectura Hexagonal (Ports and Adapters)**: Elegida para mantener bajo acoplamiento entre la lógica de negocio y la infraestructura. Permite testear la aplicación desde el núcleo sin depender de tecnologías externas.
- **Domain-Driven Design (DDD)**: Adoptado para modelar el dominio con claridad, separando responsabilidades y favoreciendo un diseño expresivo.
- **TDD (Test-Driven Development)**: Aplicado especialmente en las capas de dominio, aplicación y algunos adaptadores, para garantizar calidad desde el inicio y permitir refactorización segura.

## Bases de datos y almacenamiento

- **PostgreSQL**: Usado como base de datos relacional persistente. Permite manejar consultas complejas, relaciones y transacciones ACID, siendo la fuente de verdad del sistema.
- **Redis**: Utilizado como sistema de cache para acelerar el acceso a timelines. Se elige por su velocidad, soporte para estructuras como listas ordenadas (ZSet) y facilidad de integración con Spring.

## Mensajería y eventos

- **Apache Kafka**: Se usa como message broker para implementar fan-out de eventos al momento de publicar tuits. Esto permite distribuir eficientemente la información a múltiples timelines de seguidores sin generar acoplamientos directos entre componentes.

## Infraestructura y ejecución

- **Docker Compose**: Herramienta elegida para levantar entornos reproducibles de desarrollo y testing, incluyendo la aplicación, PostgreSQL, Redis y Kafka.
- **Testcontainers**: Utilizado en los tests de integración para levantar instancias reales de PostgreSQL y Kafka durante la ejecución de pruebas automáticas.

Estas decisiones fueron tomadas buscando equilibrio entre familiaridad, escalabilidad, capacidad de prueba y alineamiento con buenas prácticas de arquitectura moderna.

⬅ [Anterior: Resumen general](01-Resumen-general)
➡ [Siguiente: Arquitectura general](03-Arquitectura-general)
