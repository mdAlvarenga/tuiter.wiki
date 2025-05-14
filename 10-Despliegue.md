# 10. Despliegue y ejecución

El sistema puede ejecutarse localmente o empaquetarse en Docker, utilizando un archivo `.env` para configurar las variables necesarias.

## Ejecución local

- Usa el perfil `local` y requiere Java 17+.
- Redis, PostgreSQL y Kafka deben estar levantados, idealmente con `docker compose`.

## Ejecución con Docker

- El script `levantar-app.sh` compila el proyecto, crea la imagen `tuiter-app` y la ejecuta conectada a la red `tuiter-red`.
- Se requiere un archivo `.env` con configuraciones como:

`POSTGRES_DB=tuiter`
`POSTGRES_USER=admin`
`POSTGRES_PASSWORD=admin123`
`POSTGRES_PORT=5432`
`SPRING_PROFILES_ACTIVE=local`

## Perfiles disponibles

| Perfil    | Uso                            | Servicios externos       |
|-----------|--------------------------------|--------------------------|
| `test`    | Tests con Testcontainers       | PostgreSQL, Redis, Kafka |
| `local`   | Ejecución real en entorno local| PostgreSQL, Redis, Kafka |

## Scripts útiles

- `levantar-app.sh`: levanta servicios, compila y ejecuta la app.
- `limpiar.sh`: elimina contenedores y recursos Docker.

⬅ [Anterior: Escalabilidad y resiliencia](09-Escalabilidad-y-resiliencia)
➡ [Siguiente: Escalabilidad a gran escala](11-Escalabilidad-gran-escala)