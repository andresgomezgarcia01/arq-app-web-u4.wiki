# Backend GraphQL y gRPC: Entrega Actividad Sumativa U4

**Módulo:** Arquitectura de Aplicaciones Web
**Actividad:** Backend con servicios GraphQL y gRPC para CRUD sobre base
de datos usando un framework.

## Video de entrega

[Ver el video](https://github.com/andresgomezgarcia01/arq-app-web-u4/releases/tag/entrega-u4): explica la arquitectura, el manejo de errores, el empaquetado y despliegue, y demuestra en vivo el CRUD completo de los dos servicios (GraphQL y gRPC) con Postman, incluida
la verificación de que ambos operan sobre la misma base de datos.

## Resumen de la solución

| Aspecto | Decisión |
|---|---|
| Lenguaje | Python 3.12 |
| Framework GraphQL | FastAPI + Strawberry |
| Framework gRPC | `grpc.aio` (servidor asíncrono) sobre contrato `.proto` |
| Base de datos | PostgreSQL, vía Docker Compose |
| ORM | SQLAlchemy 2.x (async) + Alembic para migraciones |
| Arquitectura | Hexagonal: dominio -> aplicación -> persistencia -> composición -> adaptadores (GraphQL / gRPC) |
| Manejo de errores | Excepciones de dominio con código estable, traducidas por cada adaptador a su propio vocabulario (unión de resultado en GraphQL, código de estado en gRPC) |
| Empaquetado | Una sola imagen Docker multi-etapa; `compose.yaml` levanta los dos servicios a partir de la misma imagen de runtime |
| Gestor de dependencias | `uv` |

## Documentación

- [README](https://github.com/andresgomezgarcia01/arq-app-web-u4/blob/main/README.md): puesta en marcha, comandos y variables de entorno.
- [Arquitectura actual (as-built)](https://github.com/andresgomezgarcia01/arq-app-web-u4/blob/main/docs/arquitectura-actual.md)
- [Guía de consumo GraphQL](https://github.com/andresgomezgarcia01/arq-app-web-u4/blob/main/docs/guia-consumo-graphql.md)
- [Guía de consumo gRPC](https://github.com/andresgomezgarcia01/arq-app-web-u4/blob/main/docs/guia-consumo-grpc.md)
- [ADRs](https://github.com/andresgomezgarcia01/arq-app-web-u4/tree/main/docs/adr)

## Estructura del repositorio

A diferencia de la entrega de la Unidad 2, aquí el repositorio tiene una única rama (`main`) con el código curado: el proyecto, sus tests y su documentación técnica, sin el andamiaje del proceso de desarrollo. El proceso de diseño y desarrollo, apoyado en inteligencia artificial, se explica directamente en los últimos minutos del video de entrega, en vez de vivir en una segunda rama o un segundo video.
