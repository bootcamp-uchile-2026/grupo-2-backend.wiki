
# BuenOrigen Backend

Bienvenido a la Wiki de **BuenOrigen Backend**, desarrollada en el marco del Bootcamp de Desarrollo Backend de la Universidad de Chile.

BuenOrigen es una plataforma de comercio electrónico orientada a conectar emprendimientos y consumidores, promoviendo la adquisición de productos sustentables e incorporando información sobre el impacto ambiental de las compras.

El Backend está desarrollado mediante **NestJS, TypeScript, TypeORM y PostgreSQL**, utilizando una arquitectura modular y una API REST para proporcionar los servicios requeridos por las aplicaciones Frontend y Mobile.

Esta Wiki centraliza la documentación funcional y técnica del proyecto.

---

## Objetivos

- Proporcionar servicios REST para las funcionalidades de BuenOrigen.
- Organizar el código mediante módulos y responsabilidades claramente definidas.
- Garantizar la persistencia e integridad de la información.
- Implementar las reglas de negocio de la plataforma.
- Proporcionar contratos de comunicación consistentes para Frontend y Mobile.
- Validar los datos recibidos y gestionar adecuadamente las respuestas HTTP.
- Incorporar mecanismos de trazabilidad, autenticación y autorización.
- Documentar los servicios mediante OpenAPI y Swagger.
- Mantener un flujo colaborativo de desarrollo mediante Git y GitHub.
- Facilitar la configuración, ejecución y despliegue de la aplicación.

---

## Tecnologías

| Tecnología | Propósito |
|---|---|
| Node.js | Entorno de ejecución. |
| TypeScript | Lenguaje de desarrollo. |
| NestJS | Framework Backend y arquitectura modular. |
| PostgreSQL | Sistema gestor de base de datos relacional. |
| TypeORM | Persistencia, entidades, consultas y migraciones. |
| Class Validator | Validación de datos mediante DTOs. |
| Class Transformer | Transformación de datos. |
| Argon2 | Hashing de contraseñas. |
| OpenAPI y Swagger | Documentación y pruebas de la API REST. |
| Docker | Contenedores y ejecución de componentes. |
| Git y GitHub | Control de versiones y desarrollo colaborativo. |
| DBeaver | Administración y verificación de PostgreSQL. |
| Mermaid | Documentación mediante diagramas. |

---

# Funcionalidades de BuenOrigen

Las funcionalidades se organizan de acuerdo con las principales áreas definidas para la plataforma.

Las páginas funcionales describen los requerimientos del negocio y su relación con la implementación Backend.

La existencia de una funcionalidad documentada no implica necesariamente que todos sus servicios se encuentren implementados.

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

Durante el Hito 3 se simplificó la clasificación del catálogo, eliminando las subcategorías y estableciendo una relación directa entre productos y categorías.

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

## Cuenta de Emprendedor

- [[Dashboard del Emprendedor]]
- [[Perfil del Emprendedor]]
- [[Mis Productos]]
- [[Mis Ventas]]

---

# Arquitectura Backend

BuenOrigen Backend utiliza una arquitectura modular basada en NestJS, separando las responsabilidades de recepción de solicitudes, validación, lógica de negocio, persistencia y transformación de datos.

## Componentes principales

| Componente | Responsabilidad |
|---|---|
| Module | Organiza los componentes y dependencias de una funcionalidad. |
| Controller | Define los endpoints y recibe las solicitudes HTTP. |
| Service | Implementa las operaciones y reglas de negocio. |
| Entity | Representa las tablas y relaciones de PostgreSQL mediante TypeORM. |
| Repository | Permite consultar y persistir entidades. |
| DTO | Define los contratos de entrada y salida de la API. |
| Mapper | Transforma entidades y datos en DTOs de respuesta. |
| Pipe | Valida o transforma los datos recibidos. |
| Middleware | Ejecuta operaciones transversales sobre solicitudes HTTP. |
| Guard | Controla el acceso a las operaciones protegidas. |
| Exception Filter | Gestiona excepciones y respuestas de error. |
| Migration | Administra los cambios en la estructura y los datos iniciales de PostgreSQL. |

## Procesamiento de solicitudes HTTP

El siguiente diagrama representa de manera simplificada el procesamiento de una solicitud.

```mermaid
flowchart TD
    A["Frontend / Mobile"] --> B["Solicitud HTTP"]
    B --> C["Middleware"]
    C --> D["Guard, cuando corresponde"]
    D --> E["Pipes"]
    E --> F["Controller"]
    F --> G["Service"]
    G --> H["Repository / QueryBuilder"]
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

El diagrama representa el flujo conceptual de la aplicación. No todos los endpoints utilizan necesariamente todos los componentes.

## Módulos y servicios

Los principales módulos funcionales incorporados en el Backend incluyen:

| Módulo | Responsabilidad |
|---|---|
| CategoriesModule | Consulta de categorías del catálogo. |
| ProductsModule | Consulta de productos, ofertas, novedades, popularidad, valoraciones y Huella Verde. |
| ProducersModule | Consulta pública de productores y sus productos. |
| ArticlesModule | Consulta de artículos del blog. |
| CustomersModule | Registro, consulta y actualización de clientes. |
| FavoritesModule | Consulta, incorporación y eliminación de productos favoritos. |

La arquitectura evoluciona mediante la incorporación de nuevos módulos y servicios para completar las funcionalidades del Hito 3.

## Documentación de arquitectura

- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Componentes Transversales]]

---

# Modelo de Datos y Persistencia

Durante el Hito 3 se incorporó PostgreSQL como sistema gestor de base de datos relacional y TypeORM como mecanismo de integración con NestJS.

Esta implementación reemplaza las estructuras en memoria utilizadas durante el Hito 2.

## Características del modelo

| Elemento | Cantidad |
|---|---:|
| Tablas del negocio | 28 |
| Entidades TypeORM | 28 |
| Migraciones de estructura | 6 |
| Migraciones de datos de prueba | 4 |
| Categorías de productos | 8 |
| Productos iniciales de prueba | 64 |
| Atributos de sustentabilidad | 7 |

El modelo contempla usuarios, productores, productos, archivos, categorías, carritos, direcciones, pedidos, devoluciones, favoritos, valoraciones, puntos verdes y artículos.

La persistencia incorpora claves primarias, claves foráneas, restricciones de unicidad, restricciones CHECK, índices y tipos ENUM.

## Migraciones

La estructura de la base de datos y la carga inicial de registros se administran mediante migraciones de TypeORM.

La sincronización automática del esquema se encuentra desactivada mediante `synchronize: false`.

## Documentación

- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Migraciones y Datos de Prueba]]

---

# Contratos de API

Los contratos permiten establecer una comunicación consistente entre el Backend y las aplicaciones Frontend y Mobile.

## Endpoints

Los controllers definen los métodos HTTP, rutas y operaciones disponibles.

Consultar: [[Endpoints]].

## DTOs

Los Data Transfer Objects definen las estructuras de datos utilizadas en las solicitudes y respuestas de la API.

Consultar: [[DTOs]].

## OpenAPI y Swagger

La documentación Swagger permite consultar y probar los servicios implementados, identificando:

- Métodos HTTP y rutas.
- Parámetros de ruta y consulta.
- Cuerpos de solicitudes.
- Estructuras de respuesta.
- Códigos de estado HTTP.
- Descripciones de operaciones.

Consultar: [[OpenAPI y Swagger]].

---

# Desarrollo y Ejecución

El entorno local requiere Node.js, npm, Git, Docker, PostgreSQL y las variables de entorno correspondientes.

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
npx typeorm-ts-node-commonjs migration:run -d src/typeorm.config.ts
```

## Ejecución en desarrollo

```bash
npm run start:dev
```

## Compilación

```bash
npm run build
```

## Documentación Swagger local

http://localhost:3000/api

Las instrucciones completas de preparación de PostgreSQL, variables de entorno y ejecución del proyecto se encuentran en [[Instalación y Configuración Local]].

---

# Flujo de Git

El equipo utiliza un flujo colaborativo basado en ramas, issues y pull requests.

Las funcionalidades se desarrollan en ramas específicas, utilizando `develop` como rama de integración.

Los cambios se verifican mediante compilación y pruebas manuales antes de solicitar su revisión mediante un Pull Request.

Consultar: [[Flujo de Git]].

---

# Docker y Despliegue

BuenOrigen Backend utiliza Docker para facilitar la ejecución y distribución de sus componentes.

La infraestructura del proyecto contempla la ejecución de la aplicación Backend y PostgreSQL mediante contenedores.

Durante el Hito 2 se verificó la ejecución de un contenedor de QA en Oracle Cloud.

La configuración y el procedimiento definitivo de despliegue del Hito 3 serán actualizados conforme a la implementación de la infraestructura correspondiente.

Consultar:

- [[Docker]]
- [[Despliegue]]

---

# Mantenimiento de la Documentación

La documentación debe mantenerse coherente con el código fuente y las funcionalidades efectivamente implementadas.

Los cambios que afecten entidades, migraciones, servicios, endpoints, DTOs, reglas de negocio o infraestructura deberán reflejarse en las páginas correspondientes.

Swagger constituye la referencia técnica para consultar los contratos de los endpoints disponibles.

---

**Repositorio:** [BuenOrigen Backend — GitHub](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
