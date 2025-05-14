# 9. Escalabilidad y resiliencia

El sistema fue diseñado para escalar y tolerar fallos mediante decisiones arquitectónicas simples y efectivas.

## Escalabilidad

- **Fan-out asincrónico con Kafka**: los tuits se distribuyen a los seguidores mediante eventos, desacoplando publicación y propagación.
- **Redis como cache de lectura**: los timelines se almacenan como ZSets, permitiendo lecturas rápidas sin recomputar resultados.
- **Separación de capas**: dominio y aplicación no dependen de infraestructura, lo que facilita escalar Redis, PostgreSQL o Kafka de forma independiente.
- **Ejecución por contenedores**: cada servicio (DB, cache, broker) puede escalar o desplegarse por separado.

## Resiliencia

- Redis no es crítico: ante errores, se puede recuperar desde PostgreSQL.
- Kafka desacoplado: si falla, los tuits igual se publican; el fan-out se podrá reprocesar.
- Se favorece la consistencia eventual: el sistema sigue operativo aunque haya fallos temporales en los servicios externos.

## Mejoras previstas

- TTL para tuits cacheados en Redis.
- Trimming de timelines con `ZREMRANGEBYRANK`.
- Particionado horizontal de timelines por usuario.
- Retry y backoff en consumidores Kafka.
- Métricas y monitoreo de eventos.

Estas mejoras no afectan el diseño actual y pueden incorporarse gradualmente si el sistema crece.

⬅ [Anterior: Testing](08-Testing)
➡ [Siguiente: Despliegue y ejecución](10-Despliegue)