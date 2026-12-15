# infra

Diseño e infraestructura de Snippet Searcher.

## Arquitectura

![Diagrama de componentes](docs/components/components.png)

Se genera a partir de [components.puml](docs/components/components.puml).

## Documentación

- [Arquitectura](docs/report.md)
- [User stories](docs/user-stories.md)
- [Diagrama de componentes](docs/components/components.puml)
- [Diagramas de secuencia](docs/sequence/)
- [Modelo de datos](docs/data-model.puml)
- [Contratos](docs/contracts.md)
- [Deploy](docs/deploy.md)
- [Diagnóstico de problemas](docs/diagnostico.md)

## Repositorios

| Repositorio | Contenido |
|---|---|
| [snippet-service](https://github.com/ing-sis-grupo10/snippet-service) | Snippets, tests y reglas |
| [permission-service](https://github.com/ing-sis-grupo10/permission-service) | Permisos y búsqueda de usuarios |
| [printscript-service](https://github.com/ing-sis-grupo10/printscript-service) | Validación, lint, formato y ejecución de PrintScript |
| [printscript](https://github.com/ing-sis-grupo10/printscript) | Librería del lenguaje PrintScript |
| [language-core](https://github.com/ing-sis-grupo10/language-core) | Base común de los servicios de lenguaje |
| [printscript-ui](https://github.com/ing-sis-grupo10/printscript-ui) | La UI de la cátedra, conectada a nuestros servicios |

## Correr todo en local

Levanta el sistema completo en una máquina, como en las VMs pero sin HTTPS. Hace falta Docker y tener clonados,
al lado de este repositorio, `snippet-service`, `permission-service`, `printscript-service` y `printscript-ui`.

1. Copiar `.env.example` como `.env` y completar lo que está entre `<>`. El token de GitHub necesita el permiso
   `read:packages`, para bajar nuestras librerías al compilar `printscript-service`. El `.env` nunca se sube.
2. Levantarlo. La primera vez tarda varios minutos, porque compila todo:

```sh
docker compose -f docker-compose.dev.yml up -d --build
```

3. Entrar a `http://localhost:8080`, que está entre las direcciones permitidas de la aplicación en Auth0.

| Puerto | Qué es |
|---|---|
| 8080 | La entrada: nginx. La UI en `/` y la API en `/api` |
| 8081, 8082, 8083 | `permission-service`, `snippet-service` y `printscript-service`, para probarlos por separado |
| 8084 | `asset-service` |
| 5440, 5441 | Las bases de snippets y de permisos |
| 6379 | Redis |

`docker compose -f docker-compose.dev.yml ps` muestra el estado de cada uno: los servicios Java llegan a `healthy`
cuando ya responden. Para apagarlo, `docker compose -f docker-compose.dev.yml down`; los datos quedan guardados, y
con `-v` se borran.
