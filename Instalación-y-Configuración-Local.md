# Instalación y Configuración Local

## Introducción

Esta página describe el procedimiento para preparar un entorno de desarrollo local de BuenOrigen Backend, utilizando NestJS, TypeScript, TypeORM y PostgreSQL.

La configuración permite ejecutar NestJS directamente en el equipo y utilizar Docker Compose para administrar PostgreSQL. También se indican las verificaciones necesarias para comprobar que la API funciona.

---

## 1. Requisitos

Para preparar el entorno de desarrollo se requiere:

- Git.
- Node.js y npm.
- Docker.
- Docker Compose.
- Acceso autorizado al repositorio Backend.
- Editor de código y terminal.

Se utiliza adicionalmente DBeaver para consultar y administrar PostgreSQL.

### Versiones utilizadas durante el desarrollo

| Herramienta | Versión |
|---|---|
| Node.js | 24.15.0 |
| npm | 11.12.1 |
| Git | 2.54.0 |
| Docker | 29.8.0 |
| Docker Compose | 5.5.1 |
| PostgreSQL | 18.6 |

Las versiones indicadas corresponden a un entorno utilizado durante el desarrollo y no representan requisitos mínimos definidos por el proyecto. Para reproducir la instalación, conviene respetar las versiones declaradas en `package.json` y `package-lock.json`.

La imagen Docker del Backend utiliza Node.js 22-alpine.

---

## 2. Obtener el repositorio

Clonar el repositorio Backend:

```bash
git clone https://github.com/bootcamp-uchile-2026/grupo-2-backend.git
```

Ingresar al directorio del proyecto:

```bash
cd grupo-2-backend
```

Para trabajar con los cambios más recientes de desarrollo, cambiar a la rama `develop`:

```bash
git switch develop
```

Actualizar la rama:

```bash
git pull --ff-only origin develop
```

Si el repositorio requiere autenticación, se debe utilizar una cuenta con los permisos correspondientes.

Si ya existe una copia local del repositorio, no es necesario volver a clonarlo.

Consultar [[Flujo de Git]].

---

## 3. Instalar dependencias

Desde el directorio raíz del proyecto, ejecutar:

```bash
npm ci
```

Este comando instala las dependencias utilizando las versiones registradas en `package-lock.json`.

### Principales dependencias

| Dependencia | Propósito |
|---|---|
| `@nestjs/core` | Arquitectura principal de NestJS. |
| `@nestjs/config` | Administración de variables de entorno. |
| `@nestjs/typeorm` | Integración de TypeORM con NestJS. |
| `typeorm` | Persistencia y administración del modelo relacional. |
| `pg` | Conexión con PostgreSQL. |
| `@nestjs/swagger` | Documentación OpenAPI y Swagger. |
| `@nestjs/jwt` | Generación y validación de JWT. |
| `@nestjs/passport` | Integración de estrategias de autenticación. |
| `passport-jwt` | Estrategia de autenticación JWT. |
| `argon2` | Generación y verificación de hashes de contraseñas. |
| `class-validator` | Validación de DTOs. |
| `class-transformer` | Transformación de datos. |
| `multer` | Procesamiento de archivos recibidos mediante solicitudes HTTP. |
| `@nestjs/serve-static` | Publicación de archivos estáticos. |

Las dependencias completas se encuentran definidas en `package.json`.

---

## 4. Configurar variables de entorno

El proyecto dispone de un archivo `.env.example` que contiene las variables necesarias para configurar la aplicación.

Crear una copia del archivo de ejemplo:

```bash
cp .env.example .env
```

### Configuración de ejemplo

```dotenv
# Application
PORT=3000

# Database
DB_HOST=localhost
DB_PORT=5432
DB_USERNAME=postgres
DB_PASSWORD=your_password
DB_DATABASE=buenorigen

# JWT - Autenticación
JWT_SECRET=una_clave_secreta_larga_y_aleatoria
JWT_EXPIRES_IN=1h

# File storage
BASE_ARCHIVOS=ARCHIVOS
```

Los valores de `DB_PASSWORD` y `JWT_SECRET` deben reemplazarse por valores propios del entorno.

### Descripción de variables

| Variable | Propósito |
|---|---|
| `PORT` | Puerto HTTP de la aplicación Backend. |
| `DB_HOST` | Servidor de PostgreSQL. |
| `DB_PORT` | Puerto de conexión con PostgreSQL. |
| `DB_USERNAME` | Usuario de la base de datos. |
| `DB_PASSWORD` | Contraseña de la base de datos. |
| `DB_DATABASE` | Nombre de la base de datos. |
| `JWT_SECRET` | Clave utilizada para firmar y validar tokens JWT. |
| `JWT_EXPIRES_IN` | Período de vigencia de los tokens JWT. |
| `BASE_ARCHIVOS` | Directorio base de almacenamiento de archivos. |

### Protección de credenciales

El archivo `.env` se encuentra excluido del control de versiones mediante `.gitignore`.

El archivo `.env.example` se mantiene en el repositorio como referencia de configuración y no contiene las credenciales reales del entorno.

---

## 5. Iniciar PostgreSQL

El proyecto utiliza PostgreSQL mediante Docker Compose.

Para iniciar únicamente el servicio de base de datos, ejecutar:

```bash
docker compose up -d db-postgres
```

Este comando descarga la imagen de PostgreSQL cuando corresponde, crea el contenedor e inicia el servicio.

### Verificar el estado del contenedor

```bash
docker compose ps
```

Para consultar los registros de ejecución de PostgreSQL:

```bash
docker compose logs db-postgres
```

La configuración de Docker Compose utiliza las variables de entorno definidas en `.env` para establecer el nombre de la base de datos, usuario, contraseña y puerto publicado.

PostgreSQL utiliza un volumen nombrado que permite conservar la información almacenada fuera del ciclo de vida del contenedor.

**Importante:** cuando NestJS se ejecuta en el equipo anfitrión, normalmente se utiliza `DB_HOST=localhost` con el puerto publicado. Si NestJS se ejecuta dentro del Compose, el host de PostgreSQL es el nombre del servicio, `db-postgres`. No confundir ambas modalidades.

Consultar [[Docker]].

---

## 6. Ejecutar las migraciones

Una vez que PostgreSQL se encuentre disponible, ejecutar las migraciones desde el directorio raíz del proyecto.

```bash
npm run migration:run
```

Este comando utiliza la configuración definida en `src/typeorm.config.ts`.

Las migraciones permiten:

- Crear las tablas del modelo relacional.
- Incorporar claves primarias y foráneas.
- Crear restricciones e índices.
- Definir los tipos ENUM.
- Incorporar los datos iniciales de prueba **cuando corresponda al entorno**.
- Aplicar las modificaciones posteriores del esquema.

### Consultar el estado de las migraciones

```bash
npm run typeorm -- migration:show
```

Las migraciones ejecutadas se identifican mediante la tabla `migrations` administrada por TypeORM.

Para preparar un entorno local de pruebas, ejecutar las migraciones con la configuración y las variables de entorno de desarrollo. **No utilizar migraciones de datos de demostración para inicializar una base de datos real sin revisar antes su contenido.** La ejecución de estas migraciones no debe considerarse automáticamente bloqueada por `NODE_ENV=production`: esa protección debe comprobarse en cada migración. Para la ejecución sobre código compilado existen comandos específicos de producción, documentados en [[Migraciones y Datos de Prueba]].

Consultar [[Migraciones y Datos de Prueba]] y [[Modelo de Datos]].

---

## 7. Configurar el almacenamiento de archivos

La aplicación utiliza un directorio del sistema de archivos para almacenar las imágenes recibidas mediante los servicios Backend.

En el entorno local, la configuración de ejemplo establece:

```dotenv
BASE_ARCHIVOS=ARCHIVOS
```

El directorio puede prepararse desde la raíz del proyecto mediante:

```bash
mkdir -p ARCHIVOS
```

La aplicación utiliza este almacenamiento para administrar:

- Imágenes de productos.
- Imágenes de perfil.
- Logos de emprendimientos.
- Banners de emprendimientos.
- Imágenes de categorías.
- Portadas de artículos.

PostgreSQL almacena los metadatos y relaciones de los archivos, mientras que su contenido físico se conserva en el directorio correspondiente.

El directorio `ARCHIVOS` se encuentra excluido del control de versiones mediante `.gitignore`.

Por lo tanto, las imágenes cargadas durante las pruebas no forman parte del código fuente del repositorio.

Consultar [[Servicios de la API]] y [[Docker]].

---

## 8. Iniciar BuenOrigen Backend

Para ejecutar la aplicación en modo desarrollo:

```bash
npm run start:dev
```

Este comando inicia NestJS y permite detectar modificaciones en el código fuente mediante el modo watch.

La aplicación utiliza el puerto definido en la variable `PORT`, con el valor 3000 como predeterminado.

### Arquitectura del entorno local

```mermaid
flowchart LR
    A["Frontend / Mobile / Swagger"] -->|HTTP puerto 3000| B["NestJS local"]
    B -->|TypeORM| C["PostgreSQL en Docker"]
    C --> D[("Volumen PostgreSQL")]
    B --> E["Directorio ARCHIVOS"]
    F["DBeaver"] -->|Puerto publicado 5432| C
```

En esta modalidad, NestJS se ejecuta directamente desde el entorno local de Node.js, mientras que PostgreSQL se ejecuta dentro de un contenedor Docker.

La ejecución completa del Backend y PostgreSQL mediante Docker Compose se documenta en [[Docker]].

---

## 9. Swagger y OpenAPI

Una vez iniciada la aplicación, la documentación se encuentra disponible en:

| Recurso | URL local |
|---|---|
| Swagger UI | http://localhost:3000/api |
| OpenAPI JSON | http://localhost:3000/api-json |

Swagger permite consultar los contratos de la API y ejecutar manualmente las operaciones implementadas.

Las operaciones protegidas requieren autenticación mediante JWT.

Consultar [[OpenAPI y Swagger]].

---

## 10. Conexión a PostgreSQL mediante DBeaver

Para administrar y consultar PostgreSQL desde DBeaver, utilizar los valores correspondientes al archivo `.env`.

Con la configuración de ejemplo:

| Parámetro | Valor |
|---|---|
| Motor | PostgreSQL |
| Host | localhost |
| Puerto | 5432 |
| Base de datos | buenorigen |
| Usuario | postgres |
| Contraseña | Valor definido en `DB_PASSWORD` |
| Esquema | public |

DBeaver permite consultar las tablas, relaciones, restricciones, índices y registros almacenados en PostgreSQL.

También permite complementar las pruebas funcionales realizadas mediante Swagger y curl.

---

## 11. Scripts disponibles

El archivo `package.json` incorpora los siguientes scripts de desarrollo y administración.

| Comando | Propósito |
|---|---|
| `npm run start` | Iniciar la aplicación NestJS. |
| `npm run start:dev` | Iniciar la aplicación en modo desarrollo. |
| `npm run start:debug` | Iniciar la aplicación en modo depuración. |
| `npm run build` | Compilar el proyecto. |
| `npm run start:prod` | Ejecutar el código compilado. |
| `npm run migration:generate` | Generar una migración a partir de cambios del modelo. |
| `npm run migration:run` | Ejecutar las migraciones pendientes. |
| `npm run migration:revert` | Revertir la última migración ejecutada. |
| `npm run migration:show:prod` | Consultar migraciones con la configuración compilada, cuando se utilice un entorno de producción. |
| `npm run migration:run:prod` | Ejecutar migraciones mediante la configuración compilada, cuando corresponda. |
| `npm run typeorm -- migration:show` | Consultar el estado de las migraciones. |
| `npm run lint` | Ejecutar ESLint y aplicar correcciones automáticas. |
| `npm run format` | Aplicar el formato definido mediante Prettier. |

El proyecto también dispone de scripts de pruebas mediante Jest, definidos en `package.json`.

### Compilar la aplicación

```bash
npm run build
```

### Ejecutar la aplicación compilada

```bash
npm run start:prod
```

El código compilado se genera en el directorio `dist`.

La compilación y la ejecución requieren mantener correctamente configuradas las variables de entorno y los servicios utilizados por la aplicación.

---

## 12. Verificación funcional

Una vez preparado el entorno, se pueden realizar las siguientes comprobaciones.

### Consultar categorías

```bash
curl -i http://localhost:3000/categories
```

Resultado esperado: HTTP 200.

### Consultar productos

```bash
curl -i "http://localhost:3000/products?page=0&size=5"
```

Resultado esperado: HTTP 200.

### Consultar la especificación OpenAPI

```bash
curl -i http://localhost:3000/api-json
```

Resultado esperado: HTTP 200.

### Verificar autenticación

Mediante Swagger, ejecutar:

```http
POST /auth/login
```

Ejemplo de estructura del cuerpo de la solicitud:

```json
{
    "email": "usuario@correo.com",
    "password": "MiPassword123!"
}
```

Los valores deben reemplazarse por las credenciales de un usuario registrado en la base de datos.

El token JWT obtenido permite ejecutar las operaciones protegidas de acuerdo con el rol del usuario.

Consultar [[Autenticación]] y [[Endpoints]].

---

## 13. Detener el entorno local

Para detener NestJS, utilizar `Ctrl + C` en la terminal correspondiente.

Para detener el servicio de PostgreSQL:

```bash
docker compose stop db-postgres
```

El contenedor puede iniciarse nuevamente mediante:

```bash
docker compose up -d db-postgres
```

La información almacenada en PostgreSQL se conserva mientras se mantenga el volumen correspondiente.

Consultar [[Docker]].

---

## 14. Diagnóstico habitual

| Situación | Comprobación |
|---|---|
| Error al instalar dependencias | Revisar Node.js, npm y package-lock.json. |
| PostgreSQL no se encuentra disponible | Consultar el estado y los logs del servicio db-postgres. |
| Error de conexión con PostgreSQL | Revisar host, puerto, usuario, contraseña y base de datos. |
| Las tablas no existen | Consultar el estado de las migraciones. |
| Las migraciones de datos fallan o cargan registros inesperados | Revisar los logs, `NODE_ENV`, el estado previo de la base y el contenido de cada migración. |
| Puerto HTTP ocupado | Revisar el valor de PORT y los procesos en ejecución. |
| Swagger no se encuentra disponible | Verificar el inicio de NestJS y el puerto utilizado. |
| Error HTTP 401 | Revisar credenciales, token JWT y expiración. |
| Error HTTP 403 | Revisar el rol y los permisos sobre el recurso. |
| Error HTTP 400 | Revisar los DTOs y parámetros de la solicitud. |
| Error al cargar imágenes | Revisar BASE_ARCHIVOS, permisos de escritura y validaciones del archivo. |

---

## Documentación relacionada

- [[Flujo de Git]]
- [[Modelo de Datos]]
- [[Migraciones y Datos de Prueba]]
- [[OpenAPI y Swagger]]
- [[Endpoints]]
- [[Docker]]
- [[Despliegue]]

## Código fuente

- [BuenOrigen Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
- [package.json](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/package.json)
- [.env.example](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/.env.example)
- [Configuración de TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/typeorm.config.ts)
- [Configuración de NestJS](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/main.ts)