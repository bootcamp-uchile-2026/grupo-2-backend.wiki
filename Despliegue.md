# Despliegue

## 1. Propósito

Esta página documenta el despliegue de **BuenOrigen Backend** en una máquina virtual de Oracle Cloud, incluyendo el acceso al servidor, la ejecución de la aplicación, la configuración de PostgreSQL, el almacenamiento persistente, la configuración de red y el procedimiento de actualización de versiones.

La construcción de imágenes y la configuración de los contenedores se describen en [[Docker]].

## 2. Estado del despliegue

**Despliegue operativo en Oracle Cloud y disponibilidad de la API verificada.**

BuenOrigen Backend se encuentra desplegado en una máquina virtual Ubuntu mediante Docker Compose, utilizando PostgreSQL como motor de base de datos y almacenamiento persistente para las imágenes administradas por la aplicación.

Durante las pruebas del Hito 3 se verificó:

- Acceso a la máquina virtual mediante SSH.
- Acceso al directorio del proyecto.
- Disponibilidad de la configuración Docker Compose de producción.
- Acceso externo a Swagger.
- Registro de clientes.
- Autenticación mediante JWT.
- Consulta de información de clientes autenticados.
- Carga de imágenes de perfil.
- Almacenamiento físico de imágenes en el servidor.
- Recuperación de imágenes privadas mediante autenticación JWT.

Estas comprobaciones permiten verificar la disponibilidad del Backend y el funcionamiento de operaciones que requieren comunicación con PostgreSQL, autenticación y almacenamiento de archivos.

La publicación definitiva de la versión estable se encuentra asociada al proceso de cierre del Hito 3.

## 3. Infraestructura

| Elemento | Configuración |
| --- | --- |
| Proveedor | Oracle Cloud Infrastructure (OCI) |
| Sistema operativo | Ubuntu |
| Acceso al servidor | SSH |
| Runtime de la aplicación | Docker |
| Administración de servicios | Docker Compose |
| Backend | NestJS |
| Motor de base de datos | PostgreSQL 18.6 |
| ORM | TypeORM |
| Repositorio | `bootcamp-uchile-2026/grupo-2-backend` |
| Directorio del proyecto | `/home/bootcamp/proyectos/grupo-2-backend` |
| Directorio de almacenamiento | `/home/bootcamp/storage/ecotienda` |
| Configuración de producción | `docker-compose.oracle.yml` |

La infraestructura permite ejecutar el Backend y PostgreSQL mediante contenedores independientes, conectados a través de una red interna de Docker.

## 4. Arquitectura del despliegue

```mermaid
flowchart TD
    WEB["Frontend Web"]
    MOBILE["Aplicación Mobile"]
    SWAGGER["Swagger UI"]

    subgraph OCI["Oracle Cloud Infrastructure"]
        subgraph VM["Máquina Virtual Ubuntu"]
            subgraph RED["Red Docker: ecotienda-net"]
                BACKEND["ecotienda-api<br/>NestJS + TypeORM"]
                POSTGRES["ecotienda-db<br/>PostgreSQL 18.6"]

                BACKEND -->|"Puerto 5432"| POSTGRES
            end

            ARCHIVOS["Directorio persistente<br/>Almacenamiento de imágenes"]
            VOLUMEN["Volumen Docker<br/>Datos PostgreSQL"]

            BACKEND --> ARCHIVOS
            POSTGRES --> VOLUMEN
        end
    end

    WEB -->|"HTTP 3004"| BACKEND
    MOBILE -->|"HTTP 3004"| BACKEND
    SWAGGER -->|"HTTP 3004"| BACKEND
```

El Backend constituye el punto de acceso a los servicios de la aplicación.

Los consumidores de la API no establecen conexiones directas con PostgreSQL ni con el sistema de archivos del servidor.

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
| MAJOR | Cambios mayores o incompatibles. |
| MINOR | Incorporación de funcionalidades compatibles. |
| PATCH | Correcciones compatibles de errores. |

Las versiones del proyecto se organizan de la siguiente manera:

| Entrega | Versión |
| --- | --- |
| Hito 1 | `1.0.0` |
| Hito 2 | `2.0.0` |
| Hito 3 | `3.0.0` |

La versión del Hito 3 se encuentra registrada en el archivo `package.json`:

```json
{
  "name": "grupo-2-backend",
  "version": "3.0.0"
}
```

Para la publicación de una versión estable, se debe mantener la correspondencia entre:

| Elemento | Identificador previsto para el Hito 3 |
| --- | --- |
| Versión de `package.json` | `3.0.0` |
| Tag Git | `v3.0.0` |
| Etiqueta de imagen Docker | `3.0.0` |
| Versión documentada en Swagger | `3.0` |

La versión de `package.json` se encuentra confirmada. La creación del tag Git y la publicación definitiva de la imagen Docker deben verificarse como parte del cierre de la entrega.

El flujo de preparación y publicación de versiones se documenta en [[Flujo de Git]].

## 6. Acceso al servidor

### 6.1. Conexión mediante SSH

El acceso a la máquina virtual se realiza mediante SSH utilizando una llave privada autorizada.

La estructura general del comando de conexión es:

```bash
ssh -i ~/.ssh/NOMBRE_LLAVE -p 22 USUARIO@IP_SERVIDOR
```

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

El commit del repositorio presente en el servidor no necesariamente corresponde al código ejecutado por el contenedor. La versión desplegada debe identificarse también mediante la imagen utilizada.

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
| `JWT_SECRET` | Secreto utilizado para la autenticación JWT. |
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

Los valores sensibles se mantienen fuera del repositorio y de las imágenes Docker.

### 7.3. Persistencia de PostgreSQL

El servicio PostgreSQL utiliza un volumen persistente:

```yaml
volumes:
  - ecotienda-postgres-data:/var/lib/postgresql
```

Este volumen permite conservar la información de la base de datos independientemente del ciclo de vida del contenedor.

La estructura de la base de datos se administra mediante migraciones de TypeORM, con la sincronización automática deshabilitada.

El procedimiento utilizado para ejecutar las migraciones en producción debe registrarse de forma separada, considerando que las migraciones con datos de prueba no deben ejecutarse indiscriminadamente en este ambiente.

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

## 8. Publicación de imágenes en Docker Hub

BuenOrigen Backend dispone de un repositorio público en Docker Hub destinado a la distribución de las imágenes utilizadas para el despliegue de la plicación.

Repositorio:

https://hub.docker.com/r/zavaletedocker/ecotienda-backend

Nombre de la imagen:

`zavaletedocker/ecotienda-backend`

Durante el Hito 3 se verificó la publicación de imágenes identificadas mediante el SHA abreviado del commit.

.

### 8.1. Preparación de una versión estable

La imagen debe construirse desde el código correspondiente a la versión aprobada por el equipo, identificada mediante su tag Git.

Para consultar las etiquetas disponibles:

```bash
git fetch origin --tags
git tag -l
```

Para identificar el commit asociado a una versión:

```bash
git rev-list -n 1 v3.0.0
```

La versión del código utilizado para construir la imagen debe coincidir con la versión registrada en `package.json`.

### 8.2. Construcción de la imagen

Una vez publicada la versión estable y seleccionado el código correspondiente, construir la imagen desde la raíz del repositorio:

```bash
docker build -t USUARIO_DOCKERHUB/buenorigen-backend:3.0.0 .
```

El nombre `USUARIO_DOCKERHUB` debe reemplazarse por el usuario u organización correspondiente.

Para comprobar la imagen construida:

```bash
docker images
```

### 8.3. Autenticación en Docker Hub

```bash
docker login
```

Las credenciales de Docker Hub no deben incorporarse al código fuente, archivos de configuración compartidos o documentación.

### 8.4. Publicación de la imagen

```bash
docker push USUARIO_DOCKERHUB/buenorigen-backend:3.0.0
```

La publicación permite distribuir la imagen sin requerir una nueva compilación del proyecto en el servidor de producción.

La imagen definitiva debe identificarse mediante una etiqueta de versión explícita.

### 8.5. Trazabilidad de la versión

Para cada versión publicada se recomienda registrar:

- Versión de `package.json`.
- Tag Git.
- SHA del commit utilizado.
- Nombre y etiqueta de la imagen Docker.
- Digest de la imagen publicada.
- Fecha de publicación.
- Resultado de las pruebas realizadas.

La publicación de la imagen definitiva del Hito 3 se encuentra pendiente de confirmación.

## 9. Actualización del despliegue

El archivo Docker Compose de producción permite actualizar el Backend modificando la referencia de la imagen.

El procedimiento siguiente corresponde a la estrategia prevista de actualización mediante imágenes versionadas.

### 9.1. Verificación previa

Antes de actualizar el servicio, comprobar su estado:

```bash
docker compose -f docker-compose.oracle.yml ps
```

Se debe identificar la imagen actualmente utilizada, verificar la disponibilidad de la nueva versión y revisar si existen cambios en la estructura de PostgreSQL.

Cuando la nueva versión incorpore migraciones, se debe comprobar su compatibilidad y realizar los respaldos correspondientes antes de aplicarlas.

### 9.2. Actualización de la referencia

Modificar la propiedad `image` del servicio `backend` en el archivo `docker-compose.oracle.yml`.

Ejemplo:

```yaml
backend:
  image: USUARIO_DOCKERHUB/buenorigen-backend:3.0.0
```

No es necesario modificar los volúmenes de PostgreSQL ni el directorio persistente de imágenes para actualizar únicamente la versión del Backend.

### 9.3. Descarga de la nueva imagen

```bash
docker compose -f docker-compose.oracle.yml pull backend
```

Este comando descarga la imagen referenciada en la configuración de producción.

### 9.4. Actualización del contenedor

```bash
docker compose -f docker-compose.oracle.yml up -d --no-deps backend
```

El comando permite actualizar el contenedor del Backend sin recrear innecesariamente el servicio de PostgreSQL.

Si existen migraciones pendientes, estas deben ejecutarse conforme al procedimiento definido antes de iniciar una versión que dependa de los cambios en la base de datos.

### 9.5. Verificación posterior

Una vez actualizado el contenedor:

```bash
docker compose -f docker-compose.oracle.yml ps
```

Consultar los registros del Backend:

```bash
docker compose -f docker-compose.oracle.yml logs --tail=100 backend
```

Comprobar la disponibilidad de Swagger:

```bash
curl -i http://localhost:3004/api
```

Adicionalmente, verificar las operaciones funcionales relevantes de la aplicación.

Este procedimiento debe validarse mediante una actualización efectiva de la imagen desplegada.

## 10. Verificación del servicio

### 10.1. Estado de los contenedores

Para consultar los servicios ejecutados:

```bash
docker compose -f docker-compose.oracle.yml ps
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

Estos comandos requieren permisos de administración de Docker.

### 10.2. Comprobación desde la VM

Para comprobar la disponibilidad de Swagger desde el servidor:

```bash
curl -i http://localhost:3004/api
```

Para consultar la especificación OpenAPI:

```bash
curl -i http://localhost:3004/api-json
```

Una respuesta HTTP `200 OK` permite comprobar la disponibilidad del recurso consultado.

### 10.3. Acceso externo

| Recurso | Dirección |
| --- | --- |
| URL base de la API | `http://159.112.150.143:3004` |
| Swagger UI | `http://159.112.150.143:3004/api` |
| OpenAPI JSON | `http://159.112.150.143:3004/api-json` |

El acceso externo a Swagger fue verificado durante las pruebas del Hito 3.

La disponibilidad externa de OpenAPI JSON debe confirmarse.

Estas direcciones corresponden al ambiente utilizado durante las pruebas y se encuentran sujetas a modificaciones de infraestructura.

### 10.4. Pruebas funcionales en producción

| Operación | Resultado |
| --- | --- |
| Acceso a Swagger | Verificado |
| Registro de clientes | Verificado |
| Inicio de sesión | Verificado |
| Generación de token JWT | Verificado |
| Consulta de cliente autenticado | Verificado |
| Carga de imagen de perfil | Verificada |
| Existencia de imagen en el almacenamiento del servidor | Verificada |
| Acceso a imagen privada mediante endpoint público | Rechazado |
| Recuperación de imagen privada mediante JWT | Verificada |

Estas pruebas permiten verificar la comunicación entre la API, PostgreSQL y el sistema de almacenamiento de archivos.

Las pruebas completas de las funcionalidades y reglas de negocio se documentan por separado.

## 11. Red y seguridad

La máquina virtual utiliza reglas de ingreso de Oracle Cloud para controlar las conexiones externas.

| Puerto | Función | Alcance |
| --- | --- | --- |
| `22` | Acceso SSH | Usuarios autorizados |
| `3004` | Servicio Backend | Consumidores de la API |
| `3000` | Puerto Backend dentro del contenedor | Interno al contenedor |
| `5432` | PostgreSQL | Red interna Docker |

PostgreSQL no dispone de un puerto publicado hacia el exterior en la configuración de producción revisada.

El acceso a los servicios y recursos protegidos del Backend se administra mediante autenticación JWT y autorización según los roles correspondientes.

Se deben considerar las siguientes medidas:

- Restringir los permisos SSH y Docker a usuarios autorizados.
- Evitar la exposición pública de PostgreSQL.
- Mantener las credenciales fuera del repositorio.
- Utilizar configuraciones y secretos independientes para producción.
- Restringir los puertos habilitados a aquellos necesarios.
- Mantener respaldos de PostgreSQL y de los archivos almacenados.
- Utilizar HTTPS antes de operar con información real de usuarios.

Actualmente, el acceso externo verificado utiliza HTTP. La implementación de HTTPS se mantiene como una mejora de seguridad pendiente.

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

### 12.2. Reversión de una versión

Si una actualización presenta errores, la estrategia de recuperación consiste en volver a referenciar una imagen estable anterior.

Para ello:

1. Identificar la última versión estable disponible.
2. Comprobar su compatibilidad con la estructura actual de PostgreSQL.
3. Modificar la referencia de la imagen en `docker-compose.oracle.yml`.
4. Descargar la imagen correspondiente, si no se encuentra disponible localmente.
5. Recrear el contenedor del Backend.
6. Verificar la disponibilidad y funcionamiento de la aplicación.

Ejemplo de comandos:

```bash
docker compose -f docker-compose.oracle.yml pull backend
docker compose -f docker-compose.oracle.yml up -d --no-deps backend
```

La reversión de una imagen no revierte automáticamente las migraciones ni los datos de PostgreSQL.

Si existen cambios incompatibles en la base de datos, se debe contar con una estrategia específica de recuperación.

El procedimiento de reversión se encuentra definido como estrategia de recuperación, pero permanece pendiente de validación práctica.

## 13. Estado de las verificaciones

| Comprobación | Estado |
| --- | --- |
| Máquina virtual Oracle Cloud disponible | Verificada |
| Acceso SSH | Verificado |
| Docker Compose de producción | Revisado |
| Backend operativo | Verificado |
| Conexión con PostgreSQL mediante operaciones de la API | Verificada |
| Configuración de volumen PostgreSQL | Revisada |
| Configuración de almacenamiento de imágenes | Verificada |
| Acceso externo a Swagger | Verificado |
| Autenticación JWT | Verificada |
| Recuperación de imágenes privadas | Verificada |
| Versión `3.0.0` en `package.json` | Confirmada |
| Tag Git `v3.0.0` | Pendiente |
| Publicación de imagen versionada en Docker Hub | Pendiente de confirmar |
| Actualización del despliegue mediante cambio de imagen | Pendiente de verificar |
| Procedimiento de migraciones en producción | Pendiente de confirmar |
| Persistencia tras recrear los contenedores | Pendiente de verificar |
| Acceso mediante HTTPS | Pendiente |
| Reversión de una versión | Pendiente de validar |

## 14. Criterio de cierre

El despliegue correspondiente al Hito 3 debe contar con:

- Backend operativo en Oracle Cloud.
- PostgreSQL disponible y correctamente configurado.
- Almacenamiento persistente de datos e imágenes.
- Versión estable identificada en `package.json`.
- Tag Git asociado a la versión estable.
- Imagen versionada publicada en Docker Hub.
- Procedimiento reproducible de actualización del despliegue.
- Evidencia de actualización mediante una nueva imagen.
- Documentación de instalación, configuración y despliegue.

El seguimiento de estas actividades se realiza mediante las issues del proyecto y el flujo de trabajo descrito en [[Flujo de Git]].

## 15. Referencias

- [[Instalación y Configuración Local]]
- [[Docker]]
- [[Flujo de Git]]
- [[Migraciones y Datos de Prueba]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[OpenAPI y Swagger]]