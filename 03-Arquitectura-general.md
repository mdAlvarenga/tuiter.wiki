La aplicación está estructurada siguiendo los principios de arquitectura hexagonal (Ports and Adapters) combinada con Domain-Driven Design (DDD).

Esta elección permite desacoplar la lógica de negocio de los detalles de infraestructura y facilita el testeo, mantenimiento y evolución del sistema.

## Capas principales

### 1. Dominio
Contiene el núcleo del sistema: las entidades, objetos de valor, reglas de negocio y eventos de dominio. No depende de frameworks ni librerías externas en tiempo de ejecución.

Ejemplos:
- `Tuit`, `Usuario`, `Seguimiento`
- `RepositorioDeConsultaDeTimeline`, `RepositorioDeRegistroDeSeguimientos`
- `EventoDeTuitPublicado`

### 2. Aplicación
Define los casos de uso del sistema, orquestando la lógica del dominio y coordinando repositorios. Tampoco depende de frameworks.

Ejemplos:
- `PublicadorDeTuits`, `ExploradorDeTimeline`, `SeguidorDeUsuarios`
- Validaciones de negocio antes de delegar a entidades

### 3. Adaptadores de entrada (Input)
Exponen la aplicación al exterior. Pueden ser controladores REST, listeners de eventos o cualquier interfaz que reciba datos del mundo externo.

Ejemplos:
- `ControladorDeTuits`, `ControladorDeTimeline`, `EscuchadorDeTuitsPublicadosKafka`

### 4. Adaptadores de salida (Output)
Conectan la aplicación con infraestructura externa, como bases de datos o brokers de eventos. Implementan interfaces definidas en el dominio.

Ejemplos:
- `RepositorioDeTuitsPostgresAdapter`
- `RepositorioDeConsultaDeTimelineRedisPostgres`
- `PublicadorDeEventosKafka`

Las entidades utilizadas para persistencia en base de datos (`@Entity`) están definidas exclusivamente en los adaptadores de salida, y no forman parte del dominio. Esto evita acoplar la lógica de negocio a JPA y mantiene la arquitectura hexagonal limpia.

## Flujo de control

El flujo típico va desde los adaptadores de entrada hacia la capa de aplicación, luego hacia el dominio, y por último hacia los adaptadores de salida.

Esto permite:
- Testear dominio y aplicación sin necesidad de levantar servidores o bases.
- Reemplazar Redis, Kafka o PostgreSQL sin afectar la lógica central.
- Escalar o extender adaptadores sin modificar el corazón del sistema.

## Empaquetado

El proyecto está organizado por capas funcionales y responsabilidades, respetando una separación clara entre:
- Dominio (`dominio`)
- Aplicación (`aplicacion`)
- Infraestructura (`infraestructura`)
- Controladores REST y listeners (`infraestructura.controlador`, `infraestructura.kafka`)

## Configuración de dependencias

La configuración de dependencias se realiza explícitamente en una carpeta `configuracion`, donde se definen los beans de los casos de uso (como `PublicadorDeTuits`) mediante métodos `@Bean`. Se evita el uso de anotaciones automáticas como `@Component`, `@Service` o `@Repository` en clases del dominio o de aplicación, lo que permite mantener una arquitectura declarativa, predecible y desacoplada.

## Nota sobre Lombok

Aunque se utiliza Lombok en algunas clases del dominio para evitar código repetitivo (como constructores o getters), esta librería actúa como generador en tiempo de compilación. No introduce dependencias en tiempo de ejecución, por lo que no compromete el aislamiento del dominio ni la pureza del modelo.

⬅ [Anterior: Decisiones tecnológicas](02-Decisiones-tecnologicas)
➡ [Siguiente: Componentes principales](04-Componentes-principales)