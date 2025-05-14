Aunque esta implementación fue desarrollada como un challenge técnico, su arquitectura modular permite evolucionar hacia un sistema que soporte millones de usuarios y tuits por día.

Gracias a la separación entre dominio, infraestructura y adaptadores, y al uso de eventos asincrónicos, el sistema puede escalar horizontalmente sin romper su modelo actual.



## Estrategias previstas para escalar

Para acompañar un crecimiento significativo, se contemplan las siguientes estrategias:

- **Sharding horizontal**: particionar timelines y tuits por usuario para distribuir la carga entre nodos o regiones.
- **Persistencia eventual y trimming de timelines**: mantener solo los N tuits más recientes en Redis y archivar el resto.
- **Fan-out distribuido**: procesar eventos de publicación con múltiples consumidores Kafka balanceados por partición.
- **Uso de colas por segmentos**: aplicar segmentación lógica (por geografía, idioma o carga) en la distribución de eventos.
- **Separación de lectura y escritura (CQRS)**: usar proyecciones optimizadas para timelines o búsquedas públicas.
- **Bases especializadas para consultas analíticas**: migrar métricas o búsquedas hacia ElasticSearch o Cassandra si el caso lo requiere.


Estas estrategias pueden incorporarse progresivamente, sin modificar el núcleo de negocio, gracias a la arquitectura hexagonal, el control del dominio sobre sus datos y la independencia respecto a la infraestructura concreta.

⬅ [Anterior: Despliegue y ejecución](10-Despliegue)
➡ [Siguiente: Diagramas de arquitectura](12-Diagramas)