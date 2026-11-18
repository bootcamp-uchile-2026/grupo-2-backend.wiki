# BuenOrigen Backend

Bienvenido a la Wiki de **BuenOrigen Backend**, desarrollada en el marco del Bootcamp de Desarrollo Backend de la Universidad de Chile.

BuenOrigen es una plataforma de comercio electrónico orientada a conectar emprendimientos y consumidores, promoviendo la adquisición de productos sustentables e incorporando información sobre el impacto ambiental de las compras.

El Backend está desarrollado mediante **NestJS, TypeScript, TypeORM y PostgreSQL**, utilizando una arquitectura modular y una API REST para proporcionar los servicios requeridos por las aplicaciones Frontend y Mobile.

Durante el Hito 3 se consolidaron los mecanismos de persistencia, autenticación, autorización, gestión de compras, Puntos Verdes, devoluciones y administración de imágenes.

La autenticación mediante Google y la integración con una pasarela de pago no se encuentran implementadas y no constituyen requisitos obligatorios del Hito 3.

---

## Objetivos

- Proporcionar servicios REST para las funcionalidades de BuenOrigen.
- Organizar el código mediante módulos y responsabilidades claramente definidas.
- Garantizar la persistencia e integridad de la información.
- Implementar las reglas de negocio de la plataforma.
- Proporcionar contratos de comunicación consistentes para Frontend y Mobile.
- Validar los datos recibidos y gestionar adecuadamente las respuestas HTTP.
- Incorporar mecanismos de trazabilidad, autenticación y autorización.
- Administrar el almacenamiento y acceso a las imágenes de la plataforma.
- Documentar los servicios mediante OpenAPI y Swagger.
- Mantener un flujo colaborativo de desarrollo mediante Git y GitHub.
- Facilitar la configuración, ejecución, versionamiento y despliegue de la aplicación.

---

## Tecnologías

| Tecnología | Propósito |
|---|---|
| Node.js | Entorno de ejecución. |
| TypeScript | Lenguaje de desarrollo. |
| NestJS | Framework Backend y arquitectura modular. |
| PostgreSQL | Sistema gestor de base de datos relacional. |
| TypeORM | Persistencia, entidades, consultas, transacciones y migraciones. |
| Class Validator | Validación de datos mediante DTOs. |
| Class Transformer | Transformación de datos. |
| Argon2 | Hashing de contraseñas. |
| JWT | Generación de tokens de autenticación. |
| Passport | Implementación de estrategias de autenticación. |
| Multer | Recepción de archivos mediante multipart/form-data. |
| ServeStaticModule | Configuración del acceso HTTP a archivos estáticos públicos. |
| OpenAPI y Swagger | Documentación y pruebas de la API REST. |
| Docker | Construcción de imágenes y ejecución de contenedores. |
| Docker Compose | Configuración y ejecución coordinada de Backend y PostgreSQL. |
| Git y GitHub | Control de versiones y desarrollo colaborativo. |
| DBeaver | Administración y verificación de PostgreSQL. |
| Mermaid | Documentación mediante diagramas. |

---

# Funcionalidades de BuenOrigen

Las funcionalidades se organizan de acuerdo con las principales áreas definidas para la plataforma.

Las páginas funcionales describen los requerimientos del negocio y su relación con la implementación Backend.

## Header

- [[Búsqueda de Productos]]
- [[Favoritos]]
- [[Carrito de Compras]]
- [[Perfil de Usuario]]

## Página de Inicio

- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Novedades o Nuevos Productos]]
- [[Nuestros Emprendedores]]
- [[Artículos de nuestro Blog]]

## Emprendedores

- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]

## Categorías

- [[Categorías Existentes]]
- [[Productos por Categoría]]
- [[Productos más Populares por Categoría]]

Durante el Hito 3 se simplificó la clasificación del catálogo mediante la eliminación de las subcategorías y sus correspondientes componentes Controller y Service, estableciendo una relación directa entre productos y categorías.

## Detalle de Producto

- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

## Cuenta de Usuario

- [[Autenticación]]
- [[Registro de Usuario]]
- [[Perfil de Usuario]]
- [[Direcciones]]
- [[Mis Compras]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Huella Verde del Cliente]]

## Cuenta de Emprendedor

- [[Dashboard del Emprendedor]]
- [[Perfil del Emprendedor]]
- [[Mis Productos]]
- [[Mis Ventas]]

---

# Arquitectura Backend

BuenOrigen Backend utiliza una arquitectura modular basada en NestJS, separando las responsabilidades de recepción de solicitudes, validación, autenticación, autorización, lógica de negocio, persistencia y transformación de datos.

## Componentes principales

| Componente | Responsabilidad |
|---|---|
| Module | Organiza los componentes y dependencias de una funcionalidad. |
| Controller | Define los endpoints y recibe las solicitudes HTTP. |
| Service | Implementa las operaciones y reglas de negocio. |
| Entity | Representa las tablas y relaciones de PostgreSQL mediante TypeORM. |
| Repository | Permite consultar y persistir entidades. |
| QueryBuilder | Permite construir consultas a la base de datos. |
| DTO | Define los contratos de entrada y salida de la API. |
| Mapper | Transforma entidades y datos en DTOs de respuesta. |
| Pipe | Valida o transforma los datos recibidos. |
| Middleware | Ejecuta operaciones transversales sobre solicitudes HTTP. |
| Guard | Controla el acceso a las operaciones protegidas. |
| Strategy | Define los mecanismos utilizados para autenticar solicitudes. |
| Decorator | Permite declarar metadatos u obtener información del contexto de una solicitud. |
| Interceptor | Interviene en el procesamiento de solicitudes y respuestas. |
| Exception Filter | Gestiona excepciones y respuestas de error. |
| Migration | Administra los cambios en la estructura y los datos iniciales de PostgreSQL. |

## Procesamiento de solicitudes HTTP

El siguiente diagrama representa de manera simplificada el procesamiento de una solicitud a un endpoint de la API.

```mermaid
flowchart TD
    A["Frontend / Mobile / Swagger"] --> B["Solicitud HTTP"]
    B --> C["Middleware"]
    C --> D["Guards, cuando corresponde"]
    D --> E["Pipes"]
    E --> F["Controller"]
    F --> G["Service"]
    G --> H["Repository / QueryBuilder / EntityManager"]
    H --> I[("PostgreSQL")]
    I --> H
    H --> G
    G --> J["Mapper"]
    J --> K["DTO de respuesta"]
    K --> L["Respuesta HTTP"]
    L --> A

    D -.-> M["Exception Filter"]
    E -.-> M
    F -.-> M
    G -.-> M
    H -.-> M
    M --> L
```

El diagrama representa el flujo conceptual de la aplicación. No todos los endpoints utilizan necesariamente todos los componentes representados.

El acceso directo a archivos estáticos públicos se realiza mediante la configuración de archivos estáticos de NestJS.

## Módulos y servicios

La aplicación cuenta con un módulo raíz (`AppModule`) y 13 módulos funcionales propios.

| Módulo | Responsabilidad |
|---|---|
| AppModule | Configuración general e integración de los módulos de la aplicación. |
| AuthModule | Autenticación de usuarios y generación y validación de tokens JWT. |
| AddressesModule | Administración de direcciones de los clientes. |
| ArticlesModule | Consulta y administración de artículos del blog. |
| CartsModule | Administración de carritos de compras, productos y cantidades. |
| CategoriesModule | Consulta de categorías y gestión de sus imágenes. |
| CustomersModule | Registro, consulta y administración de clientes y sus datos. |
| FavoritesModule | Consulta, incorporación y eliminación de productos favoritos. |
| FilesModule | Almacenamiento, consulta y acceso a imágenes públicas y privadas. |
| OrdersModule | Vista previa de compra, confirmación de pedidos y gestión de órdenes de compra. |
| ProducersModule | Consulta y administración de productores, productos, perfiles y ventas. |
| ProductsModule | Consulta del catálogo, ofertas, novedades, popularidad y atributos de sustentabilidad. |
| ReturnsModule | Registro, consulta y gestión de solicitudes de devolución. |
| ReviewsModule | Gestión de valoraciones de productos realizadas por clientes. |

Las funcionalidades relacionadas con Puntos Verdes y Huella Verde se integran con los módulos responsables de las operaciones correspondientes.

## Autenticación y autorización

La autenticación se implementa mediante JWT y Passport.

Los servicios protegidos reciben el token de acceso mediante el encabezado HTTP `Authorization`, utilizando el esquema Bearer.

```http
Authorization: Bearer <access_token>
```

Las contraseñas se almacenan mediante hashing con Argon2.

La autorización considera los siguientes perfiles de usuario:

- CUSTOMER.
- PRODUCER.
- ADMIN.

Los mecanismos de seguridad contemplan la validación de la firma y expiración del JWT, la verificación de usuarios activos, las restricciones por rol y la validación de propiedad de los recursos cuando corresponde.

## Documentación de arquitectura

- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Componentes Transversales]]

---

# Modelo de Datos y Persistencia

Durante el Hito 3 se incorporó PostgreSQL como sistema gestor de base de datos relacional y TypeORM como mecanismo de integración con NestJS.

Con esta implementación se reemplazan las estructuras en memoria utilizadas durante el Hito 2.

## Características del modelo

| Elemento | Cantidad |
|---|---:|
| Tablas del negocio | 28 |
| Entidades TypeORM | 28 |
| Migraciones de estructura | 7 |
| Migraciones de datos de prueba | 4 |
| Total de migraciones | 11 |
| Categorías de productos iniciales | 8 |
| Productos iniciales de prueba | 64 |
| Atributos de sustentabilidad | 7 |

Las cantidades correspondientes a los datos iniciales representan los registros definidos previamente para la inicialización del proyecto y no necesariamente la cantidad de registros existentes después de utilizar la aplicación.

El modelo contempla usuarios, productores, productos, archivos, categorías, carritos, direcciones, pedidos, devoluciones, favoritos, valoraciones, Puntos Verdes y artículos.

La persistencia incorpora claves primarias, claves foráneas, restricciones de unicidad, restricciones CHECK, índices y tipos ENUM.

## Migraciones

La estructura de la base de datos y la carga inicial de registros se administran mediante migraciones de TypeORM.

Las migraciones se encuentran en el directorio:

```text
src/database/migrations/
```

La sincronización automática del esquema se encuentra desactivada mediante `synchronize: false`.

Las modificaciones de la estructura de la base de datos deben administrarse mediante las migraciones correspondientes.

## Transacciones e integridad de datos

Las operaciones que requieren modificar de manera coordinada distintos registros utilizan transacciones de TypeORM cuando corresponde.

La confirmación de compras incorpora mecanismos de bloqueo y validaciones orientados a mantener la consistencia del stock y los saldos de Puntos Verdes ante solicitudes concurrentes.

Durante las pruebas funcionales se verificaron escenarios de compras concurrentes, solicitudes duplicadas de confirmación y restitución de stock y Puntos Verdes.

## Gestión de imágenes y archivos

Las imágenes se almacenan en el sistema de archivos, mientras que sus metadatos y asociaciones con las entidades correspondientes se registran en PostgreSQL.

El directorio base de almacenamiento se configura mediante la variable de entorno `BASE_ARCHIVOS`.

La aplicación contempla mecanismos diferenciados para el acceso a imágenes:

- Acceso directo a archivos estáticos públicos.
- Acceso mediante endpoints de consulta de archivos.
- Acceso a imágenes privadas mediante autenticación y validaciones de autorización.

El servidor de archivos estáticos se configura mediante `ServeStaticModule` dentro de `FilesModule`.

## Documentación

- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Migraciones y Datos de Prueba]]

---

# Contratos de API

Los contratos permiten establecer una comunicación consistente entre el Backend y las aplicaciones Frontend y Mobile.

## Endpoints

Los controllers definen los métodos HTTP, rutas y operaciones disponibles.

Los servicios contemplan operaciones públicas y protegidas de acuerdo con las reglas de autenticación y autorización de la plataforma.

Consultar: [[Endpoints]].

## DTOs

Los Data Transfer Objects definen las estructuras de datos utilizadas en las solicitudes y respuestas de la API.

Los DTOs de entrada incorporan mecanismos de validación y transformación de datos cuando corresponde.

Consultar: [[DTOs]].

## OpenAPI y Swagger

La documentación Swagger permite consultar y probar los servicios implementados, identificando:

- Métodos HTTP y rutas.
- Parámetros de ruta y consulta.
- Cuerpos de solicitudes.
- Estructuras y ejemplos de respuesta.
- Códigos de estado HTTP.
- Descripciones de operaciones.
- Endpoints que requieren autenticación JWT.
- Solicitudes de carga de imágenes mediante multipart/form-data.

La documentación OpenAPI se encuentra disponible en formato JSON mediante la ruta `/api-json`.

Consultar: [[OpenAPI y Swagger]].

---

# Desarrollo y Ejecución

El entorno de desarrollo requiere Node.js, npm, Git, PostgreSQL y las variables de entorno correspondientes.

Docker Compose permite ejecutar de manera coordinada la aplicación Backend y PostgreSQL mediante contenedores.

## Instalación de dependencias

```bash
npm install
```

## Consultar migraciones

```bash
npx typeorm-ts-node-commonjs migration:show -d src/typeorm.config.ts
```

## Ejecutar migraciones

Con PostgreSQL en ejecución y las variables de entorno configuradas:

```bash
npm run migration:run
```

## Ejecución en desarrollo

```bash
npm run start:dev
```

## Compilación

```bash
npm run build
```

## Ejecución mediante Docker Compose

```bash
docker compose up -d --build
```

## Consultar contenedores

```bash
docker compose ps
```

## Consultar registros del Backend

```bash
docker compose logs backend
```

## Documentación Swagger local

- Swagger UI: http://localhost:3000/api
- OpenAPI JSON: http://localhost:3000/api-json

Las instrucciones completas de preparación de PostgreSQL, variables de entorno, migraciones y ejecución del proyecto se encuentran en [[Instalación y Configuración Local]] y [[Docker]].

---

# Flujo de Git

El equipo utiliza un flujo colaborativo basado en ramas, issues y pull requests.

Las funcionalidades se desarrollan en ramas específicas, utilizando `develop` como rama de integración.

Los cambios se verifican mediante compilación y pruebas manuales antes de solicitar su revisión mediante un Pull Request.

Las versiones estables correspondientes a los hitos del proyecto se identifican mediante tags de Git.

Consultar: [[Flujo de Git]].

---

# Docker y Despliegue

BuenOrigen Backend utiliza Docker para facilitar la ejecución y distribución de sus componentes.

El Dockerfile utiliza una construcción de múltiples etapas, separando la compilación del proyecto del entorno de ejecución de la aplicación.

La configuración de Docker Compose contempla los siguientes servicios:

| Servicio | Responsabilidad |
|---|---|
| backend | Ejecución de la aplicación NestJS. |
| db-postgres | Ejecución del sistema gestor de base de datos PostgreSQL. |

## Persistencia en Docker

La configuración contempla dos mecanismos de persistencia.

| Recurso | Mecanismo | Destino en el contenedor |
|---|---|---|
| Datos de PostgreSQL | Volumen nombrado `db-postgres-data` | `/var/lib/postgresql` |
| Imágenes y archivos | Bind mount del directorio `ARCHIVOS` | `/app/ARCHIVOS` |

El Backend utiliza el nombre del servicio `db-postgres` para establecer la conexión con PostgreSQL dentro de la red de Docker Compose.

Se verificó localmente la persistencia de los registros de PostgreSQL después de eliminar y recrear los contenedores, conservando el volumen correspondiente.

## Despliegue

Para el Hito 3 se contempla la distribución de la aplicación mediante imágenes Docker versionadas y publicadas en Docker Hub, permitiendo actualizar el Backend en el servidor mediante el cambio de la versión de la imagen utilizada.

El procedimiento definitivo, las versiones publicadas y el estado del despliegue deberán reflejarse en la documentación correspondiente una vez verificados.

Consultar:

- [[Docker]]
- [[Despliegue]]

---

# Validaciones y Pruebas

Durante el desarrollo del Hito 3 se realizaron pruebas manuales utilizando Swagger, PostgreSQL, DBeaver, Docker y solicitudes HTTP desde la terminal.

Las verificaciones realizadas incluyen:

- Conexión y persistencia de PostgreSQL.
- Ejecución de migraciones y carga inicial de datos.
- Validación de solicitudes mediante DTOs.
- Autenticación mediante JWT.
- Rechazo de tokens inválidos, modificados y expirados.
- Autorización según perfil y propiedad de los recursos.
- Aplicación de las principales reglas de negocio.
- Confirmación y cancelación de pedidos.
- Solicitudes concurrentes relacionadas con stock y Puntos Verdes.
- Restitución de stock y Puntos Verdes.
- Gestión y consulta de imágenes.
- Persistencia de PostgreSQL al recrear los contenedores.
- Disponibilidad local de Swagger y OpenAPI.

Los resultados, observaciones y actividades pendientes se registran en la documentación y en el Backlog del Proyecto.

---


**Repositorio:** [BuenOrigen Backend — GitHub](https://github.com/bootcamp-uchile-2026/grupo-2-backend)