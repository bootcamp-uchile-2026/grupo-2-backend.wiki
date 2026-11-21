# Despliegue

## 1. Propósito

Esta página documenta el despliegue de **BuenOrigen Backend** en una máquina virtual de Oracle Cloud, incluyendo el acceso al servidor, la ejecución de la aplicación, la configuración de PostgreSQL, el almacenamiento persistente, la publicación de imágenes en Docker Hub y el procedimiento de actualización de versiones.

La construcción de imágenes y la configuración de los contenedores se describen en [[Docker]].

## 2. Estado del despliegue

**Despliegue operativo en Oracle Cloud y disponibilidad de la API verificada.**

BuenOrigen Backend se encuentra desplegado en una máquina virtual Ubuntu mediante Docker Compose, utilizando PostgreSQL como motor de base de datos y almacenamiento persistente para las imágenes administradas por la aplicación.

Durante las pruebas del Hito 3 se verificó:

- Acceso a la máquina virtual mediante SSH.
- Acceso al directorio del proyecto.
- Disponibilidad de la configuración Docker Compose de producción.
- Publicación de imágenes del Backend en Docker Hub.
- Acceso externo a Swagger.
- Registro de clientes.
- Autenticación mediante JWT.
- Consulta de información de clientes autenticados.
- Carga de imágenes de perfil.
- Almacenamiento físico de imágenes en el servidor.
- Recuperación de imágenes privadas mediante autenticación JWT.

Estas comprobaciones permiten verificar la disponibilidad del Backend y el funcionamiento de operaciones que requieren comunicación con PostgreSQL, autenticación y almacenamiento de archivos.

La entrega del Backend está identificada mediante el tag Git `v3.0.1` y la imagen publicada `sebackend/ecotienda-backend:v3.0.1`. La publicación de estos artefactos no demuestra, por sí sola, que esa misma imagen esté ejecutándose actualmente en Oracle Cloud; esa correspondencia debe verificarse en el contenedor de la máquina virtual.

## 3. Infraestructura

| Elemento | Configuración |
| --- | --- |
| Proveedor | Oracle Cloud Infrastructure (OCI) |
| Sistema operativo | Ubuntu |
| Acceso al servidor | SSH |
| Runtime de la aplicación | Docker |
| Administración de servicios | Docker Compose |
| Registro de imágenes | Docker Hub |
| Backend | NestJS |
| Motor de base de datos | PostgreSQL 18.6 |
| ORM | TypeORM |
| Repositorio GitHub | `bootcamp-uchile-2026/grupo-2-backend` |
| Repositorio Docker Hub | `sebackend/ecotienda-backend` |
| Directorio del proyecto | `/home/bootcamp/proyectos/grupo-2-backend` |
| Directorio de almacenamiento | `/home/bootcamp/storage/ecotienda` |
| Configuración de producción | `docker-compose.oracle.yml` |

La infraestructura permite ejecutar el Backend y PostgreSQL mediante contenedores independientes, conectados a través de una red interna de Docker.

## 4. Arquitectura del despliegue

```mermaid
flowchart TD
    DEV["Equipo Backend"]
    GITHUB["GitHub<br/>Repositorio y tags Git"]
    HUB["Docker Hub<br/>Imágenes versionadas"]

    WEB["Frontend Web"]
    MOBILE["Aplicación Mobile"]
    SWAGGER["Swagger UI"]

    DEV --> GITHUB
    GITHUB -->|"Construcción desde versión estable"| HUB

    subgraph OCI["Oracle Cloud Infrastructure"]
        subgraph VM["Máquina Virtual Ubuntu"]
            COMPOSE["Docker Compose"]

            subgraph RED["Red Docker: ecotienda-net"]
                BACKEND["ecotienda-api<br/>NestJS + TypeORM"]
                POSTGRES["ecotienda-db<br/>PostgreSQL 18.6"]

                BACKEND -->|"Puerto 5432"| POSTGRES
            end

            ARCHIVOS["Directorio persistente<br/>Almacenamiento de imágenes"]
            VOLUMEN["Volumen Docker<br/>Datos PostgreSQL"]

            COMPOSE --> BACKEND
            COMPOSE --> POSTGRES
            BACKEND --> ARCHIVOS
            POSTGRES --> VOLUMEN
        end
    end

    HUB -->|"Descarga de imagen versionada"| COMPOSE

    WEB -->|"HTTP 3004"| BACKEND
    MOBILE -->|"HTTP 3004"| BACKEND
    SWAGGER -->|"HTTP 3004"| BACKEND
```

El diagrama representa la arquitectura del ambiente de producción y el flujo previsto para la publicación y actualización de versiones estables.

El Backend constituye el punto de acceso a los servicios de la aplicación.

Los consumidores de la API no establecen conexiones directas con PostgreSQL ni con el sistema de archivos del servidor.

Docker Hub actúa como registro centralizado para distribuir las imágenes construidas a partir del código fuente versionado en GitHub.

## 5. Versiones y contenedores

### 5.1. Contenedores de producción

| Contenedor | Servicio | Puerto publicado | Función |
| --- | --- | --- | --- |
| `ecotienda-api` | Backend | `3004:3000` | Ejecutar la API REST. |
| `ecotienda-db` | PostgreSQL | No publicado | Administrar los datos persistentes de la aplicación. |

La configuración de producción utiliza la propiedad `image` de Docker Compose para referenciar una imagen previamente construida del Backend.

Esto permite actualizar la aplicación mediante el reemplazo de la referencia de la imagen, sin necesidad de compilar el código fuente nuevamente en el servidor.

### 5.2. Versionado de la aplicación

BuenOrigen Backend utiliza versionado semántico (*Semantic Versioning*).

| Componente | Significado |
| --- | --- |
| MAJOR | Cambios incompatibles en la aplicación. |
| MINOR | Incorporación de funcionalidades compatibles. |
| PATCH | Correcciones compatibles de errores. |

Las versiones del proyecto se organizan de la siguiente manera:

| Entrega | Versión |
| --- | --- |
| Hito 1 | `1.0.0` |
| Hito 2 | `2.0.0` |
| Hito 3 | `3.0.1` |

La versión de la aplicación correspondiente a la entrega se encuentra registrada en `package.json`:

```json
{
  "name": "grupo-2-backend",
  "version": "3.0.1"
}
```

Para la entrega del Backend se estableció la siguiente correspondencia entre los artefactos versionados:

| Elemento | Identificador de la entrega |
| --- | --- |
| Versión de `package.json` | `3.0.1` |
| Tag Git | `v3.0.1` |
| Etiqueta de imagen Docker | `v3.0.1` |
| Imagen Docker | `sebackend/ecotienda-backend:v3.0.1` |

La documentación OpenAPI/Swagger identifica la versión de la API como `3.0`.

La versión de `package.json` se encuentra confirmada y se dispone de imágenes publicadas en Docker Hub.

La creación del tag Git y la publicación de la imagen correspondiente a la versión semántica definitiva deben verificarse como parte del cierre de la entrega.

El flujo de preparación y publicación de versiones se documenta en [[Flujo de Git]].

## 6. Acceso al servidor

### 6.1. Conexión mediante SSH

El acceso a la máquina virtual se realiza mediante SSH utilizando una llave privada autorizada.

La estructura general del comando de conexión es:

```bash
ssh -i ~/.ssh/NOMBRE_LLAVE -p 22 USUARIO@IP_SERVIDOR
```

| Parámetro | Descripción |
| --- | --- |
| `ssh` | Inicia una conexión remota mediante Secure Shell. |
| `-i` | Identifica el archivo que contiene la llave privada. |
| `-p 22` | Especifica el puerto utilizado para la conexión SSH. |
| `USUARIO` | Usuario autorizado en el servidor. |
| `IP_SERVIDOR` | Dirección IP de la máquina virtual. |

Las llaves privadas y sus contraseñas no deben compartirse ni incorporarse al repositorio o a la documentación.

### 6.2. Permisos de acceso

El acceso al servidor distingue entre usuarios autorizados para consultar archivos y usuarios autorizados para administrar los contenedores.

Los permisos de lectura sobre los archivos del proyecto no implican automáticamente permisos para ejecutar comandos Docker.

Las operaciones de construcción, actualización y administración de contenedores deben realizarse mediante un usuario autorizado.

### 6.3. Directorio del proyecto

Una vez establecida la conexión SSH:

```bash
cd /home/bootcamp/proyectos/grupo-2-backend
```

Para consultar los archivos disponibles:

```bash
ls -la
```

Para revisar la configuración Docker Compose de producción:

```bash
cat docker-compose.oracle.yml
```

Para revisar la rama activa del repositorio:

```bash
git branch --show-current
```

Para comprobar el estado del repositorio:

```bash
git status
```

Para identificar el commit actual:

```bash
git rev-parse --short HEAD
```

El commit del repositorio presente en el servidor no necesariamente corresponde al código ejecutado por el contenedor.

La versión desplegada debe identificarse también mediante la imagen utilizada.

## 7. Configuración de producción

### 7.1. Docker Compose

El archivo `docker-compose.oracle.yml` contiene la configuración de los servicios ejecutados en producción.

Sus principales características son:

- Imagen PostgreSQL `postgres:18.6`.
- Imagen Backend previamente construida.
- Red interna `ecotienda-net`.
- Política de reinicio `unless-stopped`.
- Healthcheck de PostgreSQL.
- Dependencia del Backend respecto de la disponibilidad de PostgreSQL.
- Volumen persistente para la base de datos.
- Bind mount para el almacenamiento de imágenes.
- Configuración mediante variables de entorno.
- Publicación del puerto `3004` para el Backend.

La configuración de los servicios se describe en [[Docker]].

### 7.2. Variables de entorno

El ambiente de producción utiliza un archivo `.env` con la configuración correspondiente al servidor.

| Variable | Propósito |
| --- | --- |
| `PORT` | Puerto interno de ejecución del Backend. |
| `DB_HOST` | Host utilizado para conectar con PostgreSQL. |
| `DB_PORT` | Puerto de conexión a PostgreSQL. |
| `DB_USERNAME` | Usuario de conexión a la base de datos. |
| `DB_PASSWORD` | Contraseña de conexión a la base de datos. |
| `DB_DATABASE` | Nombre de la base de datos. |
| `JWT_SECRET` | Secreto utilizado para la firma y validación de JWT. |
| `JWT_EXPIRES_IN` | Tiempo de expiración del token. |
| `BASE_ARCHIVOS` | Directorio base de almacenamiento. |
| `NODE_ENV` | Ambiente de ejecución. |

Docker Compose establece las siguientes configuraciones específicas para el Backend:

```text
NODE_ENV=production
PORT=3000
DB_HOST=db-postgres
DB_PORT=5432
BASE_ARCHIVOS=/app/ARCHIVOS
```

La configuración de conexión permite que el Backend acceda a PostgreSQL mediante la red interna de Docker.

Los valores sensibles se mantienen fuera del repositorio y de las imágenes Docker.

El archivo `.env.example` proporciona una referencia para configurar las variables requeridas por la aplicación.

### 7.3. Persistencia de PostgreSQL

El servicio PostgreSQL utiliza un volumen persistente:

```yaml
volumes:
  - ecotienda-postgres-data:/var/lib/postgresql
```

Este volumen permite conservar la información de la base de datos independientemente del ciclo de vida del contenedor, siempre que no se elimine el volumen correspondiente.

La estructura de la base de datos se administra mediante migraciones de TypeORM, con la sincronización automática deshabilitada:

```typescript
synchronize: false
```

La imagen de ejecución contiene código compilado en `dist/`. Las migraciones de producción deben utilizar la configuración de TypeORM y los scripts compatibles con los archivos compilados. Las migraciones que incorporan datos de prueba requieren revisión explícita antes de ejecutarse en producción; no debe suponerse que todas contienen una validación automática de `NODE_ENV`.

Consultar: [[Migraciones y Datos de Prueba]].

### 7.4. Persistencia de imágenes

El Backend utiliza el siguiente directorio de almacenamiento en la máquina virtual:

```text
/home/bootcamp/storage/ecotienda
```

Este directorio se encuentra asociado al contenedor mediante un bind mount:

```yaml
volumes:
  - /home/bootcamp/storage/ecotienda:/app/ARCHIVOS
```

Las imágenes permanecen almacenadas en el servidor independientemente del contenedor que ejecuta el Backend, siempre que se conserve el directorio anfitrión.

Durante las pruebas se verificó la existencia de archivos de perfil almacenados físicamente en el servidor.

Por ejemplo, se comprobó la existencia del directorio:

```text
/home/bootcamp/storage/ecotienda/perfiles/2026/11/
```

La aplicación administra el acceso a los archivos mediante los endpoints correspondientes, distinguiendo entre archivos públicos y privados.

Los metadatos y las relaciones de los archivos con las entidades del negocio se almacenan en PostgreSQL.

## 8. Publicación de imágenes en Docker Hub

BuenOrigen Backend utiliza Docker Hub como registro de imágenes de contenedor, facilitando la distribución y actualización de la aplicación en diferentes ambientes.

La publicación de imágenes permite desplegar nuevas versiones del Backend sin necesidad de reconstruir el código fuente directamente en el servidor de producción.

### 8.1. Repositorio de imágenes

El proyecto dispone de un repositorio público en Docker Hub destinado a la publicación de las imágenes del Backend.

| Elemento | Configuración |
| --- | --- |
| Registro de imágenes | Docker Hub |
| Usuario | `sebackend` |
| Repositorio | `ecotienda-backend` |
| Nombre de la imagen | `sebackend/ecotienda-backend` |
| Visibilidad | Pública |
| Enlace | [Repositorio Docker Hub](https://hub.docker.com/r/sebackend/ecotienda-backend) |
| Versiones disponibles | [Tags de imágenes](https://hub.docker.com/r/sebackend/ecotienda-backend/tags) |

Para la entrega del Hito 3 se publicó la imagen con el tag `v3.0.1`, correspondiente al tag Git del mismo nombre.

### 8.2. Versionado de imágenes

Para las versiones estables de BuenOrigen Backend se considera una estrategia de versionado semántico, manteniendo la correspondencia entre la versión de la aplicación, los tags de Git y las etiquetas de las imágenes Docker.

La configuración efectivamente publicada para la entrega es:

| Componente | Identificador |
| --- | --- |
| Versión en `package.json` | `3.0.1` |
| Tag Git | `v3.0.1` |
| Etiqueta de imagen Docker | `v3.0.1` |
| Imagen Docker | `sebackend/ecotienda-backend:v3.0.1` |

Esta estrategia permite identificar el código fuente correspondiente a cada versión estable y mantener la trazabilidad entre el repositorio GitHub, Docker Hub y el ambiente de producción.

El tag `v3.0.1` corresponde al commit `ff7e7ec`; la imagen con la misma etiqueta se publicó en Docker Hub y se probó localmente. Para comprobar el artefacto ejecutado en Oracle es necesario inspeccionar el contenedor activo.

### 8.3. Preparación de la versión estable

Antes de construir una imagen destinada a producción, se debe identificar la versión estable del código fuente aprobada por el equipo.

Para actualizar las referencias y etiquetas del repositorio:

```bash
git fetch origin --tags
```

Para consultar los tags disponibles:

```bash
git tag -l
```

Para identificar el commit asociado al tag del Hito 3:

```bash
git rev-list -n 1 v3.0.1
```

Para seleccionar el código correspondiente a la versión estable:

```bash
git switch --detach v3.0.1
```

La construcción debe realizarse desde un árbol de trabajo limpio y utilizando el código correspondiente a la versión aprobada.

```bash
git status --short
```

El procedimiento de creación y aprobación de versiones estables se documenta en [[Flujo de Git]].

### 8.4. Construcción de la imagen

La imagen del Backend se construye utilizando el `Dockerfile` ubicado en la raíz del repositorio.

Ejemplo de construcción de la imagen asociada a la entrega (desde el código del tag):

```bash
docker build --platform linux/amd64 -t sebackend/ecotienda-backend:v3.0.1 .
```

| Parámetro | Descripción |
| --- | --- |
| `docker build` | Construye una imagen a partir del Dockerfile. |
| `--platform linux/amd64` | Selecciona la arquitectura utilizada para la imagen de entrega. |
| `-t` | Asigna un nombre y una etiqueta a la imagen. |
| `sebackend/ecotienda-backend` | Identifica el repositorio de imágenes en Docker Hub. |
| `v3.0.1` | Identifica la etiqueta de la imagen. |
| `.` | Establece el directorio actual como contexto de construcción. |

Para comprobar las imágenes disponibles localmente:

```bash
docker images
```

La construcción multietapa de la imagen se describe en [[Docker]].

### 8.5. Autenticación en Docker Hub

Para publicar imágenes en el repositorio, se requiere autenticación mediante una cuenta autorizada.

```bash
docker login
```

Las credenciales y los tokens de acceso a Docker Hub no deben incorporarse al código fuente, archivos de configuración compartidos ni documentación del proyecto.

### 8.6. Publicación de la imagen

La publicación de una imagen versionada se realiza mediante:

```bash
docker push sebackend/ecotienda-backend:v3.0.1
```

La imagen publicada puede consultarse en:

https://hub.docker.com/r/sebackend/ecotienda-backend/tags

Docker Hub permite consultar las etiquetas disponibles, el tamaño de las imágenes, su fecha de actualización y su identificador digest.

### 8.7. Descarga de la imagen

Las imágenes publicadas pueden descargarse desde cualquier ambiente que disponga de Docker, una arquitectura compatible y acceso al registro.

Para descargar la imagen publicada:

```bash
docker pull sebackend/ecotienda-backend:v3.0.1
```

La descarga permite disponer de la aplicación compilada y sus dependencias sin compilar el código en el ambiente de destino. La imagen de la entrega fue comprobada localmente en `linux/amd64`; otras arquitecturas requieren una imagen compatible.

### 8.8. Integración con Docker Compose

El ambiente de producción utiliza el archivo `docker-compose.oracle.yml` para administrar los servicios del Backend y PostgreSQL.

Para utilizar esta imagen en Oracle Cloud, el servicio `backend` debe referenciarla mediante la propiedad `image`:

```yaml
backend:
  image: sebackend/ecotienda-backend:v3.0.1
```

Esta configuración forma parte del servicio Backend y no reemplaza las demás propiedades definidas en Docker Compose.

La actualización de la aplicación se realiza modificando la referencia de imagen, descargando la versión correspondiente y recreando el contenedor del Backend. No se debe asumir que esta actualización ya fue ejecutada en Oracle sin inspeccionar el contenedor activo.

Este mecanismo permite mantener la configuración de PostgreSQL, la red interna y los mecanismos de almacenamiento persistente, sin necesidad de reconstruir la aplicación en el servidor.

El procedimiento completo se describe en la sección 9, Actualización del despliegue.

### 8.9. Trazabilidad de las versiones

Para mantener la trazabilidad de las versiones publicadas, se consideran los siguientes elementos:

| Elemento | Propósito |
| --- | --- |
| Versión de `package.json` | Identificar la versión de la aplicación. |
| Tag Git | Identificar una versión estable del código fuente. |
| SHA del commit | Identificar la revisión exacta del código fuente. |
| Etiqueta Docker | Identificar la versión de la imagen publicada. |
| Digest Docker | Identificar de manera inequívoca el contenido referenciado por la imagen. |
| Fecha de publicación | Registrar la disponibilidad de la versión. |
| Resultado de las pruebas | Registrar las verificaciones realizadas sobre la versión. |

La utilización conjunta de estos elementos permite mantener la correspondencia entre el código desarrollado, las imágenes publicadas y las versiones ejecutadas en producción.

### 8.10. Estado de las verificaciones

| Comprobación | Estado |
| --- | --- |
| Tag Git `v3.0.1` | Creado y asociado a `ff7e7ec` |
| Versión `3.0.1` de la aplicación | Confirmada en la entrega |
| Imagen `sebackend/ecotienda-backend:v3.0.1` | Publicada en Docker Hub |
| Descarga y ejecución de imagen `linux/amd64` | Verificada localmente |
| Correspondencia Git, imagen Docker y versión interna | Verificada para los artefactos publicados |
| Contenedor Oracle actualizado a la imagen `v3.0.1` | No acreditado en los antecedentes disponibles |
| Actualización del servicio Oracle mediante cambio de imagen | Procedimiento documentado; ejecución no acreditada |

La prueba de la imagen publicada y la verificación de una VM remota son evidencias diferentes. El estado real del servidor se consulta con `docker inspect` y las verificaciones funcionales posteriores.

## 9. Actualización del despliegue

El archivo Docker Compose de producción permite actualizar el Backend modificando la referencia de la imagen.

El siguiente procedimiento corresponde a la estrategia prevista de actualización mediante imágenes versionadas publicadas en Docker Hub.

Las operaciones deben realizarse mediante un usuario autorizado para administrar los contenedores del servidor.

### 9.1. Verificación previa

Antes de actualizar el servicio, comprobar su estado:

```bash
docker compose -f docker-compose.oracle.yml ps
```

Para identificar la imagen utilizada actualmente:

```bash
docker inspect --format='{{.Config.Image}}' ecotienda-api
```

Antes de realizar la actualización, se debe:

1. Identificar la versión actualmente desplegada.
2. Confirmar la disponibilidad de la nueva imagen en Docker Hub.
3. Verificar la correspondencia entre el tag Git y la imagen publicada.
4. Revisar si existen cambios en la estructura de PostgreSQL.
5. Comprobar la compatibilidad de la nueva versión.
6. Realizar los respaldos correspondientes.
7. Conservar la referencia de la imagen anterior para una eventual reversión.

Cuando la nueva versión incorpore migraciones, se debe comprobar su compatibilidad antes de aplicarlas.

### 9.2. Actualización de la referencia

Modificar la propiedad `image` del servicio `backend` en el archivo `docker-compose.oracle.yml`.

Ejemplo:

```yaml
backend:
  image: sebackend/ecotienda-backend:v3.0.1
```

En este procedimiento se modifica únicamente la referencia de imagen del servicio Backend.

No es necesario modificar los volúmenes de PostgreSQL, la red interna ni el directorio persistente de imágenes para actualizar únicamente la versión del Backend.

### 9.3. Descarga de la nueva imagen

```bash
docker compose -f docker-compose.oracle.yml pull backend
```

Este comando descarga desde Docker Hub la imagen referenciada en la configuración de producción.

Para consultar las imágenes disponibles:

```bash
docker images
```

### 9.4. Actualización del contenedor

```bash
docker compose -f docker-compose.oracle.yml up -d --no-deps backend
```

| Parámetro | Descripción |
| --- | --- |
| `-f docker-compose.oracle.yml` | Selecciona la configuración de producción. |
| `up` | Crea o actualiza el servicio correspondiente. |
| `-d` | Ejecuta el contenedor en segundo plano. |
| `--no-deps` | Evita iniciar o recrear innecesariamente los servicios dependientes. |
| `backend` | Identifica el servicio que se desea actualizar. |

El comando permite actualizar el contenedor del Backend sin recrear innecesariamente el servicio de PostgreSQL.

Si existen migraciones pendientes, estas deben ejecutarse según el procedimiento definido antes de iniciar una versión que dependa de los cambios en la base de datos.

### 9.5. Verificación posterior

Una vez actualizado el contenedor, comprobar el estado de los servicios:

```bash
docker compose -f docker-compose.oracle.yml ps
```

Confirmar la imagen utilizada por el contenedor:

```bash
docker inspect --format='{{.Config.Image}}' ecotienda-api
```

Consultar los registros del Backend:

```bash
docker compose -f docker-compose.oracle.yml logs --tail=100 backend
```

Comprobar la disponibilidad de Swagger:

```bash
curl -i http://localhost:3004/api
```

Comprobar la disponibilidad de la especificación OpenAPI:

```bash
curl -i http://localhost:3004/api-json
```

Adicionalmente, verificar las operaciones funcionales relevantes de la aplicación:

- Autenticación mediante JWT.
- Consulta del catálogo.
- Consulta de clientes autenticados.
- Comunicación con PostgreSQL.
- Recuperación de archivos previamente almacenados.
- Disponibilidad de los servicios utilizados por Frontend y Mobile.

La actualización debe conservar la información registrada previamente en PostgreSQL y los archivos almacenados en el directorio persistente.

### 9.6. Flujo de actualización

```mermaid
flowchart TD
    A["Versión estable en GitHub"]
    B["Construir imagen Docker"]
    C["Publicar imagen en Docker Hub"]
    D["Verificar estado del servidor y respaldos"]
    E["Modificar referencia en Docker Compose"]
    F["Descargar nueva imagen"]
    G["Verificar y aplicar migraciones si corresponde"]
    H["Actualizar contenedor Backend"]
    I["Verificar funcionamiento de la API"]
    J{"¿Funcionamiento correcto?"}
    K["Confirmar despliegue"]
    L["Evaluar recuperación o reversión"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    I --> J
    J -->|"Sí"| K
    J -->|"No"| L
```

El diagrama representa el procedimiento de actualización. Su realización en el servidor debe documentarse con la referencia de la imagen desplegada, los logs y pruebas funcionales.

## 10. Verificación del servicio

### 10.1. Estado de los contenedores

Para consultar los servicios ejecutados:

```bash
docker compose -f docker-compose.oracle.yml ps
```

Para consultar los contenedores en ejecución:

```bash
docker ps
```

Para incluir los contenedores detenidos:

```bash
docker ps -a
```

Para consultar los registros del Backend:

```bash
docker logs ecotienda-api
```

Para consultar los registros de PostgreSQL:

```bash
docker logs ecotienda-db
```

Para identificar la imagen utilizada por el contenedor Backend:

```bash
docker inspect --format='{{.Config.Image}}' ecotienda-api
```

Para identificar la imagen efectivamente asociada al contenedor:

```bash
docker inspect --format='{{.Image}}' ecotienda-api
```

Estos comandos requieren permisos de administración de Docker.

### 10.2. Disponibilidad de PostgreSQL

Para comprobar que PostgreSQL se encuentra disponible para aceptar conexiones:

```bash
docker exec ecotienda-db pg_isready -U ecotienda -d ecotienda
```

Para acceder a PostgreSQL desde un usuario autorizado para administrar el contenedor:

```bash
docker exec -it ecotienda-db psql -U ecotienda -d ecotienda
```

Una vez iniciada la sesión de PostgreSQL, es posible consultar las tablas disponibles:

```sql
\dt
```

Para finalizar la sesión:

```sql
\q
```

La disponibilidad de PostgreSQL no acredita por sí sola que todas las migraciones se hayan ejecutado correctamente.

Estas comprobaciones directas deben realizarse mediante un usuario autorizado y sin ejecutar operaciones que modifiquen innecesariamente los datos de producción.

### 10.3. Comprobación desde la VM

Para comprobar la disponibilidad de Swagger desde el servidor:

```bash
curl -i http://localhost:3004/api
```

Para consultar la especificación OpenAPI:

```bash
curl -i http://localhost:3004/api-json
```

Una respuesta HTTP `200 OK` permite comprobar la disponibilidad del recurso consultado.

### 10.4. Acceso externo

| Recurso | Dirección |
| --- | --- |
| URL base de la API | http://159.112.150.143:3004 |
| Swagger UI | http://159.112.150.143:3004/api |
| OpenAPI JSON | http://159.112.150.143:3004/api-json |
| Docker Hub | https://hub.docker.com/r/sebackend/ecotienda-backend |

El acceso externo a Swagger fue verificado durante las pruebas del Hito 3.

La disponibilidad externa de OpenAPI JSON debe confirmarse.

Estas direcciones corresponden al ambiente utilizado durante las pruebas y se encuentran sujetas a modificaciones de infraestructura.

### 10.5. Pruebas funcionales en producción

| Operación | Resultado |
| --- | --- |
| Acceso externo a Swagger | Verificado |
| Registro de clientes | Verificado |
| Inicio de sesión | Verificado |
| Generación de token JWT | Verificado |
| Consulta de cliente autenticado | Verificado |
| Carga de imagen de perfil | Verificada |
| Existencia de imagen en el almacenamiento del servidor | Verificada |
| Acceso a imagen privada mediante endpoint público | Recurso no disponible (`404 Not Found`) |
| Recuperación de imagen privada mediante JWT | Verificada (`200 OK`) |

Estas pruebas permiten verificar la comunicación entre la API, PostgreSQL y el sistema de almacenamiento de archivos.

Las pruebas completas de las funcionalidades y reglas de negocio se documentan por separado.

La disponibilidad de Swagger no demuestra por sí sola que todos los endpoints y operaciones de negocio funcionen correctamente.

## 11. Red y seguridad

### 11.1. Configuración de red

La máquina virtual utiliza reglas de ingreso de Oracle Cloud para controlar las conexiones externas.

| Puerto | Función | Alcance |
| --- | --- | --- |
| `22` | Acceso SSH | Usuarios autorizados |
| `3004` | Servicio Backend | Consumidores de la API |
| `3000` | Puerto Backend dentro del contenedor | Interno al contenedor |
| `5432` | PostgreSQL | Red interna Docker |

Docker Compose utiliza la siguiente publicación de puertos para el Backend:

```yaml
ports:
  - "3004:3000"
```

Esto permite que los consumidores de la API utilicen el puerto `3004` de la máquina virtual, mientras que la aplicación NestJS se ejecuta en el puerto `3000` dentro del contenedor.

### 11.2. Acceso a PostgreSQL

PostgreSQL no dispone de un puerto publicado hacia el exterior en la configuración de producción revisada.

El Backend establece la conexión utilizando la red interna de Docker y el nombre del servicio:

```text
DB_HOST=db-postgres
DB_PORT=5432
```

Esta configuración evita la exposición directa de PostgreSQL a Internet.

El acceso administrativo a la base de datos debe realizarse mediante mecanismos autorizados y sin publicar innecesariamente el puerto de PostgreSQL.

### 11.3. Autenticación y autorización

El acceso a los servicios y recursos protegidos del Backend se administra mediante autenticación JWT y autorización según los roles correspondientes.

Los mecanismos de autenticación permiten diferenciar las operaciones realizadas por clientes, emprendedores y administradores.

Consultar: [[Componentes Transversales]].

### 11.4. Buenas prácticas de seguridad

- Restringir los permisos SSH y Docker a usuarios autorizados.
- Evitar la exposición pública de PostgreSQL.
- Mantener las credenciales fuera del repositorio.
- No incorporar archivos `.env` a las imágenes Docker.
- Utilizar configuraciones y secretos independientes para producción.
- Restringir los puertos habilitados a aquellos necesarios.
- Mantener respaldos de PostgreSQL y de los archivos almacenados.
- Evitar la publicación de tokens JWT en documentos, registros o capturas de pantalla.
- Mantener actualizadas las imágenes base y las dependencias.
- Utilizar HTTPS antes de operar con información real de usuarios.

Actualmente, el acceso externo verificado utiliza HTTP.

La autenticación JWT no cifra la comunicación entre el cliente y el servidor. La implementación de HTTPS se mantiene como una mejora de seguridad pendiente.

## 12. Recuperación y diagnóstico

### 12.1. Diagnóstico del servicio

Si la aplicación no responde, se recomienda comprobar en el siguiente orden:

1. Estado de los contenedores.
2. Registros de PostgreSQL.
3. Registros del Backend.
4. Disponibilidad de PostgreSQL.
5. Configuración de las variables de entorno.
6. Estado de las migraciones.
7. Respuesta HTTP desde la máquina virtual.
8. Publicación del puerto del Backend.
9. Reglas de ingreso de Oracle Cloud.

Si Swagger responde desde la máquina virtual, pero no desde el navegador externo, se debe revisar la configuración de red antes de reconstruir o reiniciar los contenedores.

### 12.2. Reinicio del Backend

Cuando sea necesario reiniciar únicamente el servicio Backend:

```bash
docker compose -f docker-compose.oracle.yml restart backend
```

El reinicio no implica la descarga de una nueva imagen ni la actualización de la versión de la aplicación.

### 12.3. Reversión de una versión

Si una actualización presenta errores, la estrategia de recuperación consiste en volver a referenciar una imagen estable anterior.

Para ello:

1. Identificar la última versión estable disponible.
2. Comprobar su compatibilidad con la estructura actual de PostgreSQL.
3. Modificar la referencia de la imagen en `docker-compose.oracle.yml`.
4. Descargar la imagen correspondiente, si no se encuentra disponible localmente.
5. Recrear el contenedor del Backend.
6. Verificar la disponibilidad y funcionamiento de la aplicación.

La referencia de la imagen anterior debe obtenerse desde las versiones disponibles en:

https://hub.docker.com/r/sebackend/ecotienda-backend/tags

Después de modificar la referencia:

```bash
docker compose -f docker-compose.oracle.yml pull backend
```

```bash
docker compose -f docker-compose.oracle.yml up -d --no-deps backend
```

Finalmente, comprobar el estado del servicio:

```bash
docker compose -f docker-compose.oracle.yml ps
```

```bash
curl -i http://localhost:3004/api
```

La reversión de una imagen no revierte automáticamente las migraciones ni los datos de PostgreSQL.

Si existen cambios incompatibles en la base de datos, se debe contar con una estrategia específica de recuperación.

El procedimiento de reversión se encuentra definido como estrategia de recuperación, pero permanece pendiente de validación práctica.

### 12.4. Protección de los datos persistentes

La actualización, reinicio o reversión del Backend no debe eliminar los mecanismos de almacenamiento persistente.

Se deben conservar:

- El volumen `ecotienda-postgres-data`.
- El directorio `/home/bootcamp/storage/ecotienda`.
- Los archivos de configuración correspondientes al ambiente.
- Los respaldos de la base de datos y de las imágenes almacenadas.

No se debe ejecutar indiscriminadamente el comando:

```bash
docker compose down -v
```

El parámetro `-v` elimina los volúmenes administrados por Docker Compose y puede provocar la pérdida de los datos almacenados en PostgreSQL.

## 13. Estado de las verificaciones

Las verificaciones siguientes distinguen entre las pruebas documentadas del entorno Oracle y los artefactos de entrega publicados fuera del servidor.

| Comprobación | Estado documentado |
| --- | --- |
| Máquina virtual Oracle Cloud disponible y acceso SSH | Verificado |
| Docker Compose de producción | Revisado |
| Backend accesible en Oracle | Verificado durante las pruebas descritas |
| Comunicación de la API con PostgreSQL | Verificada mediante operaciones de la API |
| Configuración de almacenamiento de imágenes | Verificada |
| Acceso externo a Swagger | Verificado durante las pruebas |
| Registro y consulta de clientes | Verificado |
| Autenticación JWT | Verificada |
| Recuperación de imágenes privadas | Verificada |
| Tag Git `v3.0.1` | Confirmado |
| Imagen Docker `sebackend/ecotienda-backend:v3.0.1` | Publicada y verificada localmente |
| Imagen `v3.0.1` efectivamente ejecutada en la VM | No confirmada mediante `docker inspect` en los antecedentes revisados |
| Actualización de Oracle mediante cambio de imagen | Procedimiento documentado, sin evidencia directa de ejecución |
| Migraciones ejecutadas en producción | Estado específico de la VM no acreditado |
| Persistencia en Oracle después de recrear contenedores | No acreditada |
| HTTPS | No implementado en el acceso HTTP documentado |
| Reversión práctica de una versión en Oracle | No acreditada |

Estas distinciones no implican que las operaciones no se hayan realizado: indican cuáles cuentan con evidencia en la documentación revisada.

## 14. Criterios de verificación del despliegue

Para respaldar la instalación y una actualización reproducible en Oracle Cloud, conviene conservar evidencia de:

- Backend operativo en Oracle Cloud.
- PostgreSQL disponible y correctamente configurado.
- Almacenamiento persistente de datos e imágenes.
- Versión estable identificada en `package.json`.
- Tag Git asociado a la versión estable.
- Imagen versionada publicada en Docker Hub.
- Correspondencia entre las versiones de la aplicación, Git y Docker.
- Procedimiento reproducible de actualización del despliegue.
- Imagen efectivamente ejecutada en la VM, identificada mediante `docker inspect`.
- Verificación del funcionamiento del Backend después de la actualización.
- Documentación de instalación, configuración, versionado y despliegue.

El seguimiento de estas actividades se realiza mediante las issues del proyecto y el flujo de trabajo descrito en [[Flujo de Git]]. La evidencia de una imagen publicada no reemplaza la comprobación de su ejecución en Oracle.

## 15. Referencias

### Documentación interna

- [[Instalación y Configuración Local]]
- [[Docker]]
- [[Flujo de Git]]
- [[Migraciones y Datos de Prueba]]
- [[Modelo de Datos]]
- [[Componentes Transversales]]
- [[Endpoints]]
- [[OpenAPI y Swagger]]

### Recursos del proyecto

| Recurso | Enlace |
| --- | --- |
| Repositorio Backend | [GitHub](https://github.com/bootcamp-uchile-2026/grupo-2-backend) |
| Versiones Git | [Tags de GitHub](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tags) |
| Registro de imágenes | [Docker Hub](https://hub.docker.com/r/sebackend/ecotienda-backend) |
| Versiones de imágenes | [Tags de Docker Hub](https://hub.docker.com/r/sebackend/ecotienda-backend/tags) |
| Swagger de producción | [Swagger UI](http://159.112.150.143:3004/api) |
| Especificación OpenAPI | [OpenAPI JSON](http://159.112.150.143:3004/api-json) |