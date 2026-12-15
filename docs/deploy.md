# Deploy

## Ambientes

| Ambiente | Dirección | Rama | Para qué |
|---|---|---|---|
| Local | `http://localhost:8080` | la que esté en cada carpeta | Desarrollar ([README](../README.md)) |
| Dev | https://snippets-grupo10-dev.duckdns.org | `dev` | Probar lo mergeado |
| Prod | https://snippets-grupo10-prod.duckdns.org | `prod` | Lo que usan los usuarios |

Dev y prod son dos máquinas virtuales de Azure iguales e independientes: cada una con sus bases, sus secretos y su
certificado. Lo que se rompe en dev no llega a prod.

## Qué hay en cada máquina
Docker Swarm, con todo definido en [docker-stack.yml](../docker-stack.yml). Solo nginx publica puertos (80 y 443); los
demás servicios se hablan por una red interna. Las máquinas aceptan además SSH, solo con clave.

| Decisión | Por qué |
|---|---|
| Swarm y no Compose | Reemplaza las copias sin cortar el servicio, vuelve atrás si la nueva falla y maneja secretos |
| 2 réplicas de Snippet y PrintScript Service | Si una se cae, atiende la otra. Los trabajos de la cola se reparten |
| 1 réplica de cada base | Dos copias escribirían los mismos archivos |
| `start-first` y `rollback` | La copia nueva arranca antes de apagar la vieja. Si no llega a estar sana, queda la anterior |
| `start_period` de 5 minutos | Con varios servicios arrancando a la vez en 2 núcleos, 1 minuto no alcanzaba y Docker los mataba |
| Límites de memoria | Un servicio que se descontrola no deja sin memoria a los demás |

## De un merge a producción

1. **PR a `dev`:** corren los tests y los controles de calidad.
2. **Merge a `dev`:** GitHub Actions construye la imagen, la sube con el commit como etiqueta y la despliega en dev.
3. **PR de `dev` a `prod`:** con *merge commit*, nunca *squash*: el commit de dev es el que identifica la imagen.
4. **Merge a `prod`:** no se compila de nuevo. Se usa **la misma imagen que se probó en dev**; si el código no es
   idéntico, el deploy falla.

Se despliega por commit y no por las etiquetas `dev` o `prod`: Swarm solo reemplaza las copias si cambia el nombre de
la imagen. Conviene mergear de a un servicio, porque cada deploy prende una copia de más.

Para volver a la versión anterior de un servicio, en la máquina:

```sh
docker service rollback snippet_snippet-service
```

## Secretos
Nunca están en el repositorio ni en las variables de entorno de los contenedores.

| Secreto | Dónde está |
|---|---|
| Contraseñas de las bases, clave de Auth0 y clave de New Relic | Docker Secrets, en cada máquina. Cada contenedor recibe solo los suyos, como archivos |
| Clave SSH y token para bajar imágenes | Secrets de la organización en GitHub |

| Docker Secret | Quién lo usa |
|---|---|
| `snippet_db_password` | Snippet DB y Snippet Service |
| `permission_db_password` | Permission DB y Permission Service |
| `auth0_mgmt_client_secret` | Permission Service |
| `newrelic_config` | Los servicios Java |

## Preparar una máquina nueva
1. Crear la máquina con Ubuntu y abrir los puertos 22, 80 y 443.
2. Instalar Docker, sumar 2 GB de swap y ejecutar `docker swarm init`.
3. Apuntar el dominio de DuckDNS a su IP.
4. Clonar este repositorio en `~/infra`, en la rama del ambiente.
5. Crear el `.env` a partir de `.env.example`, sin contraseñas y con `IMAGE_TAG` en `dev` o `prod`.
6. Crear los cuatro Docker Secrets.
7. Obtener el certificado de Let's Encrypt. Certbot lo renueva solo.
8. Desplegar:

```sh
set -a; . ./.env; set +a
docker stack deploy --with-registry-auth --prune -c docker-stack.yml snippet
```
