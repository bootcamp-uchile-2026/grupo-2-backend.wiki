
# BuenOrigen Backend

Bienvenido a la Wiki de **BuenOrigen Backend**, desarrollada en el marco del Bootcamp de Desarrollo Backend de la Universidad de Chile.

BuenOrigen es una plataforma de comercio electrónico orientada a conectar emprendimientos y consumidores, promoviendo la adquisición de productos sustentables e incorporando información sobre el impacto ambiental de las compras.

El Backend está desarrollado con **NestJS, TypeScript, TypeORM y PostgreSQL**, mediante una arquitectura modular y una API REST que proporciona servicios a las aplicaciones Frontend y Mobile.

Durante el Hito 3 se implementaron mecanismos de persistencia, autenticación, autorización, gestión de compras, pedidos, devoluciones, Puntos Verdes, valoraciones y administración de imágenes.

La versión estable entregada es **v3.0.1**.

El proceso de checkout permite simular una compra y registrar sus operaciones en PostgreSQL. No se encuentra integrada una pasarela de pagos reales.

---

# Versión estable — Hito 3

| Elemento | Referencia |
|---|---|
| Versión Backend | `3.0.1` |
| Tag Git | `v3.0.1` |
| Commit de entrega | `ff7e7ec` |
| Imagen Docker | `sebackend/ecotienda-backend:v3.0.1` |
| Node.js | 22 |
| NestJS | 11 |
| PostgreSQL | 18.6 |
| ORM | TypeORM |
| Documentación API | Swagger / OpenAPI |

La versión `v3.0.1` incorpora las funcionalidades desarrolladas durante el Hito 3 y las correcciones necesarias para ejecutar las migraciones en producción.

La versión está identificada mediante un tag de Git y una imagen Docker publicada en Docker Hub.

**Recursos de la versión:**

- [Repositorio Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
- [Código del tag v3.0.1](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1)
- [Docker Hub — BuenOrigen Backend](https://hub.docker.com/r/sebackend/ecotienda-backend/tags)
- [Backlog del proyecto](https://github.com/bootcamp-uchile-2026/grupo-2-backend/issues)

Las modificaciones documentales posteriores al tag no alteran el commit identificado como versión estable.

---

# Objetivos

- Proporcionar servicios REST para las funcionalidades de BuenOrigen.
- Organizar el código mediante módulos y responsabilidades claramente definidas.
- Garantizar la persistencia e integridad de la información.
- Implementar las reglas de negocio de la plataforma.
- Proporcionar contratos de comunicación consistentes para Frontend y Mobile.
- Validar los datos recibidos y gestionar adecuadamente las respuestas HTTP.
- Incorporar mecanismos de trazabilidad, autenticación y autorización.
- Administrar el almacenamiento y acceso a las imágenes.
- Documentar los servicios mediante OpenAPI y Swagger.
- Mantener un flujo colaborativo de desarrollo mediante Git y GitHub.
- Facilitar la configuración, ejecución, versionado y despliegue de la aplicación.

---

# Tecnologías

| Tecnología | Propósito |
|---|---|
| Node.js 22 | Entorno de ejecución. |
| TypeScript | Lenguaje de desarrollo. |
| NestJS 11 | Framework Backend y arquitectura modular. |
| PostgreSQL 18.6 | Sistema gestor de base de datos relacional. |
| TypeORM | Entidades, consultas, persistencia, transacciones y migraciones. |
| Class Validator | Validación mediante DTO. |
| Class Transformer | Transformación de datos. |
| Argon2 | Hashing de contraseñas. |
| JWT | Tokens de autenticación. |
| Passport | Estrategias de autenticación. |
| Multer | Recepción de archivos multipart/form-data. |
| ServeStaticModule | Acceso a archivos estáticos públicos. |
| OpenAPI y Swagger | Documentación y pruebas de la API REST. |
| Docker | Construcción de imágenes y ejecución de contenedores. |
| Docker Compose | Configuración de Backend y PostgreSQL. |
| Git y GitHub | Control de versiones y colaboración. |
| DBeaver | Administración y verificación de PostgreSQL. |
| Mermaid | Diagramas técnicos. |

---

# Funcionalidades de BuenOrigen

Las funcionalidades se organizan según las principales áreas de la plataforma.

Las páginas funcionales describen los requerimientos del negocio y su relación con los servicios implementados en el Backend.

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

Durante el Hito 3 se simplificó la clasificación del catálogo mediante la eliminación de las subcategorías, estableciendo una relación directa entre productos y categorías.

El modelo considera ocho categorías principales y atributos sustentables que permiten complementar las consultas y filtros del catálogo.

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

## Principales funcionalidades implementadas

El Backend contempla:

- Registro y administración de clientes.
- Administración de productores.
- Autenticación mediante JWT.
- Autorización por roles y propiedad de recursos.
- Catálogo de productos, categorías y atributos sustentables.
- Búsqueda, filtros, ofertas y consultas del catálogo.
- Gestión de favoritos.
- Administración de carritos y direcciones de despacho.
- Previsualización y confirmación de checkout.
- Generación y seguimiento de pedidos.
- Gestión de estados de preparación, despacho y entrega.
- Cancelaciones y solicitudes de devolución.
- Puntos Verdes y Huella Verde.
- Valoraciones de productos.
- Administración de artículos.
- Carga, almacenamiento y consulta de imágenes.
- Consultas estadísticas y de ventas.

### Alcance del checkout

El checkout implementa las operaciones del Backend necesarias para gestionar una compra simulada:

1. Validación de identidad del cliente.
2. Validación del carrito y dirección de despacho.
3. Comprobación de precios y stock disponible.
4. Validación del saldo y límite de canje de Puntos Verdes.
5. Generación del pedido y sus ítems.
6. Actualización de existencias.
7. Registro de movimientos de puntos cuando corresponde.
8. Actualización del carrito.

Estas operaciones utilizan PostgreSQL y mecanismos transaccionales.

**No se procesan cobros bancarios reales.** La integración de una pasarela de pagos, confirmaciones bancarias y reembolsos monetarios queda fuera del alcance implementado en `v3.0.1`.

---

# Arquitectura Backend

BuenOrigen Backend utiliza una arquitectura modular basada en NestJS, separando las responsabilidades de recepción de solicitudes, validación, autenticación, autorización, lógica de negocio y persistencia.

La solución corresponde a un **monolito modular**, no a una arquitectura de microservicios.

## Componentes principales

| Componente | Responsabilidad |
|---|---|
| Module | Organiza los componentes y dependencias. |
| Controller | Define los endpoints y recibe solicitudes HTTP. |
| Service | Implementa operaciones y reglas de negocio. |
| Entity | Representa tablas y relaciones mediante TypeORM. |
| Repository | Consulta y modifica entidades. |
| QueryBuilder | Construye consultas a la base de datos. |
| EntityManager | Permite operar sobre distintas entidades y administrar operaciones transaccionales. |
| DTO | Define contratos de entrada y salida. |
| Mapper | Transforma datos y entidades en estructuras de respuesta. |
| Pipe | Valida o transforma datos recibidos. |
| Middleware | Ejecuta operaciones transversales sobre solicitudes HTTP. |
| Guard | Controla el acceso a operaciones protegidas. |
| Strategy | Implementa mecanismos de autenticación. |
| Decorator | Define metadatos u obtiene información del contexto. |
| Interceptor | Interviene en el procesamiento de solicitudes y respuestas. |
| Exception Filter | Gestiona excepciones y respuestas de error. |
| Migration | Administra cambios del esquema y datos iniciales. |

## Procesamiento de solicitudes HTTP

El siguiente diagrama representa de manera simplificada el procesamiento de una solicitud.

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
    G --> J["Transformación de datos"]
    J --> K["DTO / Respuesta"]
    K --> L["Respuesta HTTP"]
    L --> A

    D -.-> M["Manejo de excepciones"]
    E -.-> M
    F -.-> M
    G -.-> M
    H -.-> M
    M --> L
```

El diagrama describe el flujo conceptual de la aplicación. No todos los endpoints utilizan necesariamente todos los componentes.

## Módulos y servicios

La aplicación cuenta con un módulo raíz (`AppModule`) y 13 módulos funcionales propios.

| Módulo | Responsabilidad |
|---|---|
| AppModule | Configuración general e integración de módulos. |
| AuthModule | Autenticación y JWT. |
| AddressesModule | Direcciones de los clientes. |
| ArticlesModule | Consulta y administración de artículos. |
| CartsModule | Carritos de compras. |
| CategoriesModule | Categorías e imágenes asociadas. |
| CustomersModule | Registro y administración de clientes. |
| FavoritesModule | Productos favoritos. |
| FilesModule | Almacenamiento y consulta de archivos. |
| OrdersModule | Checkout, pedidos y estados de órdenes. |
| ProducersModule | Productores, perfiles, productos y ventas. |
| ProductsModule | Catálogo, filtros, ofertas y consultas. |
| ReturnsModule | Solicitudes de devolución. |
| ReviewsModule | Valoraciones de productos. |

Las funcionalidades de Puntos Verdes y Huella Verde se integran con los módulos correspondientes.

## Autenticación y autorización

La autenticación se implementa mediante JWT y Passport.

Los servicios protegidos reciben el token de acceso mediante el encabezado HTTP `Authorization`:

```http
Authorization: Bearer <access_token>
```

Las contraseñas se almacenan mediante hashing con Argon2.

Los roles definidos son:

- `CUSTOMER`
- `PRODUCER`
- `ADMIN`

El Backend contempla controles de:

- Verificación de firma y vigencia del JWT.
- Validación del estado activo del usuario.
- Autorización según rol.
- Validación de propiedad de los recursos.

La autorización por rol no reemplaza la validación de propiedad.

Por ejemplo, un productor puede tener autorización para administrar productos, pero solamente debe poder modificar los productos que le pertenecen.

## Documentación de arquitectura

- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Componentes Transversales]]

---

# Modelo de Datos y Persistencia

Durante el Hito 3 se incorporó PostgreSQL como sistema gestor de base de datos relacional y TypeORM como mecanismo de integración con NestJS.

Con esta implementación se reemplazaron las estructuras en memoria utilizadas durante el Hito 2.

## Características del modelo

| Elemento | Cantidad |
|---|---:|
| Tablas del negocio | 28 |
| Entidades TypeORM | 28 |
| Migraciones estructurales | 7 |
| Migraciones de datos de prueba | 4 |
| Total de migraciones | 11 |
| Categorías iniciales | 8 |
| Productos iniciales de prueba | 64 |
| Atributos de sustentabilidad | 7 |

Las cantidades de datos iniciales representan los registros definidos para las pruebas y no necesariamente los existentes después de utilizar la aplicación.

El modelo contempla:

- Usuarios, clientes y productores.
- Categorías, productos y detalles especializados.
- Archivos e imágenes de productos.
- Atributos de sustentabilidad.
- Direcciones y carritos.
- Pedidos e ítems de pedidos.
- Devoluciones e ítems de devoluciones.
- Favoritos y valoraciones.
- Movimientos de Puntos Verdes.
- Artículos.

El diseño incorpora claves primarias, claves foráneas, restricciones de unicidad, índices y otros mecanismos de integridad.

## Decisiones del modelo

Entre las principales decisiones del Hito 3 se encuentran:

- Separación de `User` respecto de los perfiles `Customer` y `Producer`.
- Eliminación de subcategorías.
- Clasificación directa de productos por categoría.
- Tablas especializadas para atributos propios de distintas categorías.
- Relación muchos a muchos entre productos y atributos sustentables.
- Conservación de precios y datos históricos en los pedidos.
- Separación de archivos físicos y metadatos almacenados en PostgreSQL.
- Registro de los cambios de Puntos Verdes mediante movimientos.

## Migraciones

La estructura de la base de datos y la carga inicial de registros se administran mediante migraciones de TypeORM.

Las migraciones están organizadas en:

```text
src/database/migrations/
```

La versión `v3.0.1` contiene 11 migraciones:

- Seis migraciones para la creación inicial de tablas y relaciones.
- Cuatro migraciones para la incorporación de datos iniciales y de prueba.
- Una migración posterior para incorporar imágenes de categorías.

La sincronización automática del esquema se encuentra desactivada:

```typescript
synchronize: false
```

Por lo tanto, los cambios del esquema se gestionan mediante migraciones.

### Corrección incorporada en v3.0.1

La versión `v3.0.1` incorporó una corrección relacionada con la ejecución de migraciones y la carga de datos de prueba en producción.

Las migraciones de datos fueron ajustadas para evitar insertar registros de prueba cuando se ejecutan bajo las condiciones de producción correspondientes.

Esto permite separar la preparación estructural de PostgreSQL de la incorporación de información destinada a pruebas.

## Transacciones e integridad

Las operaciones que requieren modificar coordinadamente distintos registros utilizan transacciones TypeORM cuando corresponde.

El checkout incorpora controles de concurrencia mediante transacciones y bloqueo pesimista (`pessimistic_write`).

Estos mecanismos permiten:

- Validar nuevamente el stock.
- Comprobar precios y condiciones del pedido.
- Verificar el saldo disponible para canjes.
- Registrar pedidos e ítems.
- Actualizar existencias.
- Registrar movimientos de puntos.
- Revertir las operaciones de la transacción ante errores.

Durante las pruebas se verificaron escenarios de compras concurrentes con stock limitado.

En particular, se comprobó el comportamiento de dos clientes intentando adquirir un producto con una sola unidad disponible, evitando la sobreventa.

## Gestión de imágenes

Las imágenes se almacenan en el sistema de archivos, mientras PostgreSQL mantiene sus metadatos y asociaciones.

El directorio base se configura mediante:

```env
BASE_ARCHIVOS=/app/ARCHIVOS
```

La aplicación contempla:

- Recepción de imágenes mediante `multipart/form-data`.
- Validaciones de archivos y permisos.
- Almacenamiento utilizando identificadores.
- Registro de metadatos.
- Asociación con productos y otros recursos.
- Consulta de imágenes mediante rutas públicas o endpoints.

Los mecanismos de acceso dependen de las condiciones de publicación y autorización correspondientes.

## Documentación del modelo

- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Migraciones y Datos de Prueba]]

---

# Contratos de API

Los contratos permiten establecer una comunicación consistente entre BuenOrigen Backend y las aplicaciones Frontend y Mobile.

## Endpoints

Los controllers definen métodos HTTP, rutas, parámetros y operaciones disponibles.

La API contempla operaciones públicas y protegidas de acuerdo con las reglas de autenticación y autorización.

Consultar: [[Endpoints]].

## DTO

Los Data Transfer Objects definen las estructuras utilizadas en las solicitudes y respuestas de la API.

Los DTO de entrada incorporan validaciones y transformaciones cuando corresponde.

La aplicación utiliza una configuración global de `ValidationPipe` con mecanismos orientados a:

- Validar los datos recibidos.
- Transformar tipos cuando corresponde.
- Controlar propiedades permitidas.
- Rechazar propiedades no contempladas.

Las reglas que dependen de información persistente se comprueban mediante los servicios correspondientes.

Consultar: [[DTOs]].

## OpenAPI y Swagger

Swagger permite consultar y probar los servicios implementados.

La documentación incluye:

- Métodos HTTP y rutas.
- Parámetros de ruta y consulta.
- Cuerpos de solicitudes.
- DTO y estructuras de respuesta.
- Códigos HTTP.
- Operaciones protegidas mediante JWT.
- Solicitudes de carga de imágenes.
- Agrupación de endpoints por dominio.

### Acceso local

Swagger UI:

```text
http://localhost:3000/api
```

Especificación OpenAPI JSON:

```text
http://localhost:3000/api-json
```

La documentación local requiere que el Backend se encuentre ejecutándose.

Consultar: [[OpenAPI y Swagger]].

---

# Desarrollo y Ejecución

El entorno de desarrollo utiliza Node.js, npm, Git, PostgreSQL y las variables de entorno correspondientes.

Docker Compose permite ejecutar coordinadamente el Backend y PostgreSQL mediante contenedores.

## Instalación de dependencias

```bash
npm ci
```

## Consultar migraciones

```bash
npm run migration:show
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

## Consultar registros

```bash
docker compose logs backend
```

## Scripts disponibles

| Script | Función |
|---|---|
| `npm run build` | Compila la aplicación NestJS. |
| `npm run start` | Inicia la aplicación. |
| `npm run start:dev` | Inicia en modo desarrollo. |
| `npm run start:prod` | Ejecuta la aplicación compilada. |
| `npm run lint` | Ejecuta ESLint. |
| `npm run format` | Aplica formato con Prettier. |
| `npm run test` | Ejecuta las pruebas Jest. |
| `npm run test:e2e` | Ejecuta las pruebas end-to-end configuradas. |
| `npm run test:cov` | Genera información de cobertura. |
| `npm run migration:show` | Consulta el estado de las migraciones. |
| `npm run migration:run` | Ejecuta las migraciones pendientes. |
| `npm run migration:revert` | Revierte la última migración ejecutada, si está soportado. |
| `npm run migration:run:prod` | Ejecuta migraciones con la configuración compilada. |

La disponibilidad de scripts de prueba no implica, por sí sola, una cobertura específica de pruebas automatizadas.

## Documentación de desarrollo

- [[Instalación y Configuración Local]]
- [[Docker]]

---

# Flujo de Git

El equipo utiliza un flujo colaborativo basado en ramas, issues y Pull Requests.

Las funcionalidades se desarrollan en ramas específicas y se integran mediante `develop`.

Los cambios se revisan antes de su incorporación a las ramas principales.

Las versiones estables correspondientes a los hitos se identifican mediante tags de Git.

## Versiones del proyecto

| Tag | Referencia |
|---|---|
| `v1.0.0` | Versión del Hito 1 |
| `v2.0.0` | Versión del Hito 2 |
| `v3.0.0` | Integración inicial del Hito 3 |
| `v3.0.1` | Versión estable corregida del Hito 3 |

La versión `v3.0.1` corresponde al commit `ff7e7ec`.

Las actualizaciones posteriores de documentación se gestionan mediante commits y Pull Requests, conservando la referencia original del tag de entrega.

Consultar: [[Flujo de Git]].

---

# Docker y Despliegue

BuenOrigen Backend utiliza Docker para facilitar la ejecución y distribución de la aplicación.

El Dockerfile utiliza una construcción de múltiples etapas, separando la compilación del entorno de ejecución.

## Servicios

| Servicio | Responsabilidad |
|---|---|
| `backend` | Aplicación NestJS. |
| `db-postgres` | Base de datos PostgreSQL. |

## Persistencia

La configuración de desarrollo contempla dos mecanismos de persistencia:

| Recurso | Mecanismo | Destino |
|---|---|---|
| Datos PostgreSQL | Volumen `db-postgres-data` | `/var/lib/postgresql` |
| Imágenes y archivos | Bind mount `./ARCHIVOS` | `/app/ARCHIVOS` |

El Backend utiliza `db-postgres` como nombre del servicio de conexión a PostgreSQL dentro de Docker Compose.

Se verificó localmente la persistencia de registros después de recrear los contenedores conservando el almacenamiento correspondiente.

## Imagen Docker estable

La imagen publicada para el Hito 3 es:

```text
sebackend/ecotienda-backend:v3.0.1
```

La imagen fue publicada en Docker Hub y se verificó su descarga y ejecución local.

La versión interna de la aplicación corresponde a `3.0.1`.

## Configuración para Oracle

El repositorio incluye:

```text
docker-compose.oracle.yml
```

Este archivo permite utilizar la imagen versionada desde Docker Hub, en lugar de reconstruir el Backend directamente desde el código fuente.

La configuración contempla PostgreSQL, variables de entorno, almacenamiento y conexión entre servicios.

## Actualización por versión

El procedimiento general para actualizar el Backend consiste en:

1. Publicar una nueva imagen versionada en Docker Hub.
2. Actualizar el tag de la imagen utilizado en Docker Compose.
3. Descargar la imagen correspondiente.
4. Ejecutar las migraciones pendientes cuando sea necesario.
5. Actualizar el servicio Backend.
6. Verificar los contenedores y los servicios de la API.

Ejemplo de descarga:

```bash
docker compose -f docker-compose.oracle.yml pull backend
```

Ejemplo de actualización:

```bash
docker compose -f docker-compose.oracle.yml up -d backend
```

Estos comandos requieren que el servidor tenga el archivo Compose y las variables de entorno correctamente configuradas.

La publicación de una imagen y su ejecución en un servidor son actividades distintas. La validación de un despliegue requiere comprobar el funcionamiento de los servicios en ese entorno.

## Documentación

- [[Docker]]
- [[Despliegue]]

---

# Validaciones y Pruebas

Durante el desarrollo del Hito 3 se realizaron pruebas manuales utilizando Swagger, PostgreSQL, DBeaver, Docker y solicitudes HTTP desde la terminal.

Las verificaciones realizadas incluyen:

- Conexión y persistencia de PostgreSQL.
- Ejecución de migraciones desde una base de datos vacía.
- Carga de datos iniciales en entornos habilitados.
- Validaciones de solicitudes mediante DTO.
- Autenticación JWT.
- Rechazo de credenciales y tokens inválidos.
- Autorización según rol y propiedad de recursos.
- Restricciones de carritos y checkout.
- Confirmación y cancelación de pedidos.
- Validaciones de stock y precios.
- Compras concurrentes con stock limitado.
- Gestión de Puntos Verdes y valoraciones.
- Devoluciones y restitución de existencias.
- Carga y consulta de imágenes.
- Persistencia tras reiniciar los servicios.
- Disponibilidad local de Swagger y OpenAPI.
- Publicación y verificación de la imagen Docker `v3.0.1`.

## Pruebas de concurrencia

Se verificaron operaciones de checkout con dos clientes intentando comprar un producto cuya existencia disponible era de una unidad.

Las pruebas permitieron comprobar el control de stock y evitar la generación de una sobreventa.

El Backend utiliza transacciones y bloqueo pesimista para proteger operaciones críticas.

## Pruebas de seguridad

Se realizaron validaciones de autenticación, usuarios activos, permisos por rol y acceso a recursos.

Estas comprobaciones permiten distinguir entre solicitudes sin autenticación válida, operaciones sin autorización y recursos inexistentes.

## Alcance de las pruebas

Las pruebas realizadas permiten respaldar las principales funcionalidades del Hito 3.

La disponibilidad de Swagger y la ejecución manual de endpoints no sustituyen una estrategia completa de pruebas automatizadas, de carga y de seguridad.

Los resultados y antecedentes de desarrollo se mantienen asociados a la documentación del proyecto, las issues y los Pull Requests correspondientes.

---

# Integración con Frontend y Mobile

BuenOrigen Backend proporciona una API REST compartida para las aplicaciones Web y Mobile.

Los servicios utilizan contratos HTTP documentados mediante Swagger/OpenAPI.

La integración contempla:

- Endpoints REST.
- Respuestas JSON.
- Autenticación mediante JWT.
- Autorización por roles.
- Consulta del catálogo.
- Gestión de carritos y pedidos.
- Consulta de imágenes.
- Persistencia de operaciones en PostgreSQL.

El equipo Mobile informó que la integración con los servicios Backend funciona.

La validación integral de cada aplicación requiere comprobar los flujos efectivamente implementados y ejecutados desde sus respectivas interfaces.

El checkout mantiene un proceso de pago simulado.

---

# Alcance y Evolución

La versión estable `v3.0.1` consolida las principales funcionalidades del Backend requeridas para el Hito 3.

Entre las posibles mejoras posteriores se encuentran:

- Integración de una pasarela de pagos reales.
- Confirmación automática de pagos.
- Gestión de pagos rechazados y reembolsos bancarios.
- Ampliación de pruebas automatizadas.
- Mejoras de monitoreo y observabilidad.
- Evolución de los mecanismos de almacenamiento y respaldo.
- Nuevas funcionalidades según las necesidades del producto.

Estas mejoras no deben confundirse con las funcionalidades ya implementadas y verificadas en el Hito 3.

---

# Recursos del Proyecto

- [Repositorio BuenOrigen Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
- [Versión estable v3.0.1](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1)
- [Imagen Docker Hub](https://hub.docker.com/r/sebackend/ecotienda-backend/tags)
- [Issues del Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend/issues)
- [Pull Requests del Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend/pulls)

---

**BuenOrigen Backend — Hito 3 **
