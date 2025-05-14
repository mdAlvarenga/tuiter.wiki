El sistema utiliza dos mecanismos principales de almacenamiento, con roles claramente diferenciados:

## 1. PostgreSQL – Base de datos transaccional

Se eligió PostgreSQL como base de datos relacional para persistir los datos estructurados y duraderos del sistema. Es la fuente de verdad para:

- Tuits publicados
- Relaciones de seguimiento
- Consultas por ID
- Validaciones de negocio basadas en persistencia

Ventajas:
- Soporte completo de transacciones ACID
- Relaciones entre entidades (tuits ↔ autores)
- Compatibilidad con herramientas de análisis y migración
- Soporte de búsquedas complejas y consultas por lote (`IN (...)`)

---

## Modelado de identificadores

Los usuarios no utilizan UUID como identificador persistido, sino un `String` simple. Esta decisión fue tomada para facilitar la lectura de datos durante el desarrollo, las pruebas manuales y la interpretación en logs, sin afectar la coherencia del sistema.

Ejemplo:
- Usuario `"ana"` o `"luis"` en lugar de `uuid-aleatorio-123`

Por otro lado, los tuits y relaciones de seguimiento sí utilizan UUID como identificador.  
Estos UUIDs **son generados dentro del dominio**, y no por la base de datos ni por frameworks externos. Esta decisión asegura que:
- El dominio está en control de la identidad de sus entidades.
- Es posible construir y testear objetos de negocio antes de persistirlos.
- No hay dependencia de mecanismos de autogeneración externos, como `@GeneratedValue`.

Esto refuerza la independencia del núcleo del sistema respecto a las tecnologías de infraestructura.

---

## 2. Redis – Cache para lectura rápida

Redis se utiliza como mecanismo de cache para acelerar las lecturas del timeline de cada usuario.

Se usan dos estructuras principales:
- **ZSet (Sorted Set)** para mantener el orden cronológico de los IDs de tuits por usuario (`timeline:{usuarioId}`).
- **String** (clave-valor) para almacenar los tuits serializados en formato JSON (`tuit:{tuitId}`).

El acceso al timeline se realiza primero sobre Redis. Si hay IDs que no están en cache (cache miss), se recuperan desde PostgreSQL y se cachean automáticamente.

---

## Consideraciones y mejoras futuras

Actualmente no se configuraron TTL (time-to-live) ni políticas de expiración para los objetos cacheados.  
Esto fue una decisión deliberada para priorizar la funcionalidad y simplicidad durante el challenge.

Mejoras previstas:
- Asignar TTL por tuit cacheado para evitar almacenamiento innecesario.
- Podar timelines antiguos en Redis usando `ZREMRANGEBYRANK` u otros métodos.
- Establecer límites dinámicos en función del uso real o comportamiento del usuario.

Estas optimizaciones no afectan la lógica central del sistema y pueden agregarse progresivamente sin cambiar el diseño actual.

⬅ [Anterior: Flujos principales](05-Flujos-principales)
➡ [Siguiente: Mensajería y eventos](07-Mensajeria-y-eventos)