# Docker

## 1. Propósito

Esta página documenta la configuración y el uso de Docker en **BuenOrigen Backend**, incluyendo la construcción de imágenes, la ejecución de contenedores, la configuración de PostgreSQL y los mecanismos de almacenamiento persistente.

Docker permite empaquetar la aplicación y sus dependencias de ejecución en una imagen, facilitando su ejecución en diferentes entornos.

Durante el Hito 3 se incorporó Docker Compose para administrar conjuntamente el Backend y PostgreSQL, manteniendo configuraciones diferenciadas para el ambiente local y el ambiente de producción.

La configuración de la infraestructura y el procedimiento completo de publicación en Oracle Cloud se documentan en [[Despliegue]].

## 2. Archivos de configuración

| Archivo | Propósito | Ubicación |
| --- | --- | --- |
| `Dockerfile` | Define la construcción de la imagen y la configuración de ejecución de la aplicación. | Repositorio |
| `.dockerignore` | Excluye archivos y directorios innecesarios o sensibles del contexto de construcción. | Repositorio |
| `docker-compose.yml` | Define los servicios necesarios para la ejecución local. | Repositorio |
| `docker-compose.oracle.yml` | Define la configuración de los servicios para Oracle Cloud, utilizando una imagen publicada. | Repositorio y servidor |
| `.env.example` | Proporciona una plantilla de las variables de entorno. | Repositorio |
| `.env` | Contiene la configuración específica de cada ambiente. | Ambiente correspondiente |

### 2.1. Dockerfile

El `Dockerfile` utiliza una construcción multietapa (*multi-stage build*) basada en `node:22-alpine`.

```dockerfile
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .
RUN npm run build

FROM node:22-alpine AS production

WORKDIR /app

ENV NODE_ENV=production

COPY package*.json ./
RUN npm ci --omit=dev && npm cache clean --force

COPY --from=builder /app/dist ./dist

EXPOSE 3000

CMD ["node", "dist/main.js"]
```

La etapa de construcción:

1. Define el directorio de trabajo `/app`.
2. Copia los archivos de dependencias.
3. Instala las dependencias mediante `npm ci`.
4. Copia el código fuente.
5. Compila la aplicación mediante `npm run build`.

La etapa de producción:

1. Utiliza una nueva imagen `node:22-alpine`.
2. Define `NODE_ENV=production`.
3. Instala únicamente las dependencias de producción mediante `npm ci --omit=dev`.
4. Limpia la caché de npm.
5. Copia el directorio compilado `dist` desde la etapa de construcción.
6. Declara el puerto `3000`.
7. Inicia la aplicación con `node dist/main.js`.

Esta separación evita incluir el código fuente completo del proyecto y las dependencias de desarrollo en la imagen final.

### 2.2. .dockerignore

El archivo `.dockerignore` excluye del contexto de construcción los siguientes elementos:

- `node_modules`
- `dist`
- `.git`
- `.env`
- Archivos `.env.*`
- Directorio `coverage`
- Archivos de registro `*.log`
- Directorio `ARCHIVOS`

También permite explícitamente `.env.example`.

La exclusión de archivos de entorno reduce el riesgo de incorporar configuraciones locales o secretos a la imagen.

La exclusión del directorio `ARCHIVOS` permite mantener las imágenes administradas por la aplicación fuera de la imagen Docker.

### 2.3. Docker Compose local

El archivo `docker-compose.yml` define la ejecución conjunta del Backend y PostgreSQL en el ambiente local.

```yaml
services:
  db-postgres:
    image: postgres:18.6
    ports:
      - "127.0.0.1:${DB_PORT}:5432"
    environment:
      POSTGRES_DB: ${DB_DATABASE}
      POSTGRES_USER: ${DB_USERNAME}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - db-postgres-data:/var/lib/postgresql

  backend:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env
    environment:
      DB_HOST: db-postgres
      DB_PORT: 5432
      BASE_ARCHIVOS: /app/ARCHIVOS
    volumes:
      - ./ARCHIVOS:/app/ARCHIVOS
    depends_on:
      - db-postgres

volumes:
  db-postgres-data:
```

| Servicio | Responsabilidad |
| --- | --- |
| `db-postgres` | Ejecuta PostgreSQL 18.6 y proporciona persistencia a la aplicación. |
| `backend` | Construye y ejecuta la API REST desarrollada mediante NestJS. |

El Backend se comunica con PostgreSQL mediante el nombre del servicio `db-postgres`, utilizando la red interna creada por Docker Compose.

El puerto de PostgreSQL publicado en el equipo anfitrión se encuentra restringido a localhost.

### 2.4. Docker Compose de producción

El archivo `docker-compose.oracle.yml` define la configuración utilizada en la máquina virtual de Oracle Cloud.

| Elemento | Configuración |
| --- | --- |
| Servicio Backend | `backend` |
| Servicio PostgreSQL | `db-postgres` |
| Contenedor Backend | `ecotienda-api` |
| Contenedor PostgreSQL | `ecotienda-db` |
| Imagen PostgreSQL | `postgres:18.6` |
| Puerto público Backend | `3004` |
| Puerto interno Backend | `3000` |
| Puerto interno PostgreSQL | `5432` |
| Red Docker | `ecotienda-net` |
| Volumen PostgreSQL | `ecotienda-postgres-data` |
| Ambiente de ejecución | `production` |
| Política de reinicio | `unless-stopped` |

A diferencia de la configuración local, el ambiente de producción utiliza una imagen previamente construida mediante la propiedad `image`, en lugar de construir la aplicación mediante `build`.

PostgreSQL se comunica con el Backend a través de la red interna y no publica directamente su puerto hacia el exterior.

La configuración de producción también incorpora un healthcheck para comprobar la disponibilidad de PostgreSQL:

```yaml
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U ${DB_USERNAME} -d ${DB_DATABASE}"]
  interval: 10s
  timeout: 5s
  retries: 5
```

El Backend espera que PostgreSQL se encuentre disponible antes de iniciar:

```yaml
depends_on:
  db-postgres:
    condition: service_healthy
```

## 3. Construcción de la imagen

La imagen del Backend se construye utilizando el `Dockerfile` ubicado en la raíz del repositorio.

Para construir la imagen localmente mediante Docker Compose:

```bash
docker compose build backend
```

También es posible construir una imagen directamente mediante Docker:

```bash
docker build -t buenorigen-backend:local .
```

Para comprobar las imágenes disponibles:

```bash
docker images
```

La aplicación utiliza versionado semántico, cuya versión se define en `package.json`.

### Imagen publicada en Docker Hub

La imagen publicada para la entrega del Hito 3 es:

```text
sebackend/ecotienda-backend:v3.0.1
```

La imagen se construyó para la plataforma `linux/amd64`, se publicó en Docker Hub y se verificó su descarga y ejecución local. Su número de versión interno es `3.0.1`.

Para descargarla directamente:

```bash
docker pull sebackend/ecotienda-backend:v3.0.1
```

La correspondencia entre el código fuente, el tag de Git y la imagen de Docker se documenta en [[Flujo de Git]]. El procedimiento de actualización en el servidor se documenta en [[Despliegue]].

## 4. Ejecución de los contenedores

### 4.1. Ambiente local

Para iniciar PostgreSQL:

```bash
docker compose up -d db-postgres
```

Una vez disponible PostgreSQL, se debe verificar que las migraciones correspondientes hayan sido ejecutadas.

El procedimiento de inicialización de la base de datos se documenta en [[Instalación y Configuración Local]] y [[Migraciones y Datos de Prueba]].

Para construir e iniciar el Backend y PostgreSQL:

```bash
docker compose up -d --build
```

Significado de los parámetros:

| Parámetro | Descripción |
| --- | --- |
| `up` | Crea e inicia los servicios definidos en Docker Compose. |
| `-d` | Ejecuta los contenedores en segundo plano. |
| `--build` | Construye las imágenes antes de iniciar los servicios que lo requieren. |

### 4.2. Ambiente de producción

El ambiente de producción utiliza la configuración específica de Oracle Cloud. Antes de iniciar los servicios, es necesario disponer del archivo Compose, las variables de entorno y los volúmenes requeridos. La imagen indicada en el archivo debe corresponder a la versión que se desea desplegar.

```bash
docker compose -f docker-compose.oracle.yml up -d
```

El parámetro `-f` permite seleccionar el archivo de configuración utilizado por Docker Compose.

La ejecución de estos comandos en producción requiere un usuario autorizado para administrar Docker.

El procedimiento de publicación y actualización de versiones se documenta en [[Despliegue]].

## 5. Verificación de los contenedores

### 5.1. Ambiente local

Para comprobar el estado de los servicios:

```bash
docker compose ps
```

Para consultar los registros de ejecución del Backend:

```bash
docker compose logs backend
```

Para consultar los registros de PostgreSQL:

```bash
docker compose logs db-postgres
```

Para consultar todos los contenedores disponibles en el equipo:

```bash
docker ps -a
```

### 5.2. Ambiente de producción

Para comprobar el estado de los servicios:

```bash
docker compose -f docker-compose.oracle.yml ps
```

Para consultar los registros del Backend:

```bash
docker compose -f docker-compose.oracle.yml logs backend
```

Para consultar los registros de PostgreSQL:

```bash
docker compose -f docker-compose.oracle.yml logs db-postgres
```

## 6. Verificación de Swagger

Una vez iniciada la aplicación, Swagger permite comprobar la disponibilidad del Backend y consultar las operaciones documentadas.

### Ambiente local

- Swagger: http://localhost:3000/api
- OpenAPI JSON: http://localhost:3000/api-json

Para comprobar la respuesta HTTP:

```bash
curl -i http://localhost:3000/api
```

### Ambiente de producción

Direcciones documentadas para el servidor Oracle, sujetas a que la máquina virtual y el puerto publicado estén disponibles:

- Swagger: http://159.112.150.143:3004/api
- OpenAPI JSON: http://159.112.150.143:3004/api-json

Para comprobar la respuesta HTTP de Swagger desde la máquina virtual:

```bash
curl -i http://localhost:3004/api
```

Según las verificaciones registradas para el Hito 3, se comprobó el acceso externo a Swagger y se realizaron operaciones de registro, autenticación, consulta de clientes y recuperación de imágenes privadas. Esta comprobación no determina por sí sola qué tag de imagen estaba ejecutando la máquina virtual.

La disponibilidad de Swagger no demuestra por sí sola el correcto funcionamiento de todos los endpoints y reglas de negocio.

Consultar: [[OpenAPI y Swagger]].

## 7. Variables de entorno

La configuración de los contenedores utiliza variables de entorno para administrar la ejecución de la aplicación, la conexión con PostgreSQL, la autenticación JWT y el almacenamiento de archivos.

| Variable | Propósito |
| --- | --- |
| `PORT` | Puerto de ejecución del Backend. |
| `DB_HOST` | Host de PostgreSQL. |
| `DB_PORT` | Puerto de PostgreSQL. |
| `DB_USERNAME` | Usuario de conexión a PostgreSQL. |
| `DB_PASSWORD` | Contraseña de conexión a PostgreSQL. |
| `DB_DATABASE` | Nombre de la base de datos. |
| `JWT_SECRET` | Secreto utilizado para la firma y validación de JWT. |
| `JWT_EXPIRES_IN` | Tiempo de expiración de los JWT. |
| `BASE_ARCHIVOS` | Directorio base de almacenamiento de archivos. |
| `NODE_ENV` | Ambiente de ejecución de la aplicación. |

El archivo `.env.example` documenta las principales variables requeridas por la aplicación.

Docker Compose permite proporcionar estas variables mediante `env_file` y establecer configuraciones específicas mediante `environment`.

En los ambientes ejecutados mediante Docker Compose, el Backend utiliza:

```text
DB_HOST=db-postgres
DB_PORT=5432
BASE_ARCHIVOS=/app/ARCHIVOS
```

Las credenciales y secretos utilizados en cada ambiente no deben incorporarse al repositorio ni a las imágenes Docker.

## 8. Persistencia

### 8.1. Base de datos PostgreSQL

PostgreSQL utiliza volúmenes Docker para conservar los datos independientemente del ciclo de vida de los contenedores.

| Ambiente | Volumen definido en Docker Compose |
| --- | --- |
| Local | `db-postgres-data` |
| Producción | `ecotienda-postgres-data` |

En ambos ambientes, el volumen se monta en:

```text
/var/lib/postgresql
```

Esta configuración permite conservar la información al detener o recrear los contenedores, siempre que se mantenga el volumen correspondiente.

La estructura de la base de datos se administra mediante migraciones de TypeORM.

Consultar: [[Migraciones y Datos de Prueba]].

### 8.2. Almacenamiento de imágenes

Las imágenes administradas por BuenOrigen se almacenan físicamente en el sistema de archivos, mientras que sus metadatos y relaciones se registran en PostgreSQL.

Para conservar las imágenes independientemente del contenedor, se utiliza un bind mount.

**Ambiente local:**

```yaml
volumes:
  - ./ARCHIVOS:/app/ARCHIVOS
```

**Ambiente de producción:**

```yaml
volumes:
  - /home/bootcamp/storage/ecotienda:/app/ARCHIVOS
```

En ambos ambientes, la aplicación accede a los archivos mediante el directorio `/app/ARCHIVOS`.

Durante las pruebas realizadas en producción se comprobó la existencia de archivos físicos en el directorio de almacenamiento de la máquina virtual y la recuperación de imágenes privadas mediante la API.

### 8.3. Arquitectura de contenedores

```mermaid
flowchart TD
    CLIENTE["Frontend / Mobile / Swagger"]

    subgraph VM["Oracle Cloud - Máquina Virtual"]
        subgraph RED["Red Docker: ecotienda-net"]
            API["ecotienda-api<br/>NestJS + TypeORM<br/>Puerto 3000"]
            DB["ecotienda-db<br/>PostgreSQL 18.6<br/>Puerto 5432"]

            API --> DB
        end

        ARCHIVOS["Almacenamiento de imágenes<br/>Bind mount"]
        VOLUMEN["Volumen persistente<br/>PostgreSQL"]

        API --> ARCHIVOS
        DB --> VOLUMEN
    end

    CLIENTE -->|"HTTP - Puerto 3004"| API
```

## 9. Buenas prácticas de seguridad

- No incorporar credenciales, claves privadas ni secretos a las imágenes Docker.
- Mantener excluidos del contexto de construcción los archivos locales que no sean necesarios.
- Configurar credenciales y secretos diferentes para cada ambiente.
- Evitar publicar puertos innecesarios.
- Mantener PostgreSQL disponible mediante la red interna de Docker en producción.
- Verificar los controles de autenticación y autorización de la API.
- Restringir los permisos de administración de Docker.
- Revisar los logs cuando un contenedor no inicia o presenta errores.
- Mantener los datos y archivos fuera del ciclo de vida de los contenedores.
- Evitar eliminar los volúmenes que contienen los datos de PostgreSQL.

## 10. Verificaciones realizadas

Las siguientes observaciones distinguen las pruebas locales de las comprobaciones documentadas para la máquina virtual. La publicación de una imagen en Docker Hub no equivale a demostrar que esa misma etiqueta está desplegada en Oracle.

| Comprobación | Ambiente local | Oracle Cloud |
| --- | --- | --- |
| Construcción de imagen Backend | Verificada | Se utiliza imagen preconstruida; no requiere compilación en servidor |
| Publicación y descarga de la imagen `v3.0.1` | Verificada | Uso del tag específico en VM no acreditado en esta página |
| Ejecución mediante Docker Compose | Verificada | API operativa según pruebas registradas |
| Conexión con PostgreSQL | Verificada | Comprobada funcionalmente mediante la API |
| Configuración de volumen PostgreSQL | Verificada | Configuración documentada |
| Persistencia al recrear contenedores | Verificada | Sin evidencia de prueba equivalente en esta página |
| Disponibilidad de Swagger | Verificada | Verificada en pruebas registradas |
| Autenticación JWT | Verificada | Verificada en pruebas registradas |
| Registro y consulta de clientes | Verificada | Verificada en pruebas registradas |
| Almacenamiento de imágenes | Verificado | Verificado en pruebas registradas |
| Recuperación de imágenes privadas | Verificada | Verificada en pruebas registradas |
| Actualización del servicio mediante nueva imagen | Procedimiento disponible | Sin evidencia específica de actualización en esta página |

Para comprobar qué imagen utiliza efectivamente el servidor, ejecutar en la máquina virtual:

```bash
docker compose -f docker-compose.oracle.yml images
```

Para identificar las imágenes de los contenedores en ejecución:

```bash
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
```

Estas verificaciones deben efectuarse sobre el servidor correspondiente; no se infiere el tag desplegado a partir de la disponibilidad de Swagger.

## 11. Referencias

- [[Instalación y Configuración Local]]
- [[Migraciones y Datos de Prueba]]
- [[Despliegue]]
- [[Flujo de Git]]
- [[OpenAPI y Swagger]]

### Recursos externos

- [Repositorio Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
- [Docker Hub — imágenes publicadas](https://hub.docker.com/r/sebackend/ecotienda-backend/tags)
- [Dockerfile](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/Dockerfile)
- [Docker Compose local](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/docker-compose.yml)
- [Docker Compose Oracle](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/docker-compose.oracle.yml)
