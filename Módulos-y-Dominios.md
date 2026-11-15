# Módulos y Dominios

Esta página documenta la organización de BuenOrigen Backend mediante dominios de negocio y módulos de NestJS, considerando la arquitectura desarrollada durante el Hito 3.

La arquitectura incorpora TypeORM y PostgreSQL como mecanismos de persistencia, reemplazando las estructuras de datos en memoria utilizadas durante el Hito 2.

Se distinguen los módulos integrados en develop, los módulos desarrollados pendientes de integración y los dominios pendientes de implementación.

---

# Arquitectura Modular

BuenOrigen Backend organiza sus funcionalidades mediante módulos de NestJS, permitiendo encapsular responsabilidades y reutilizar servicios entre diferentes dominios.

Cada módulo puede incorporar controllers, services, repositories, mappers y dependencias de otros módulos.

Las entidades y DTOs se encuentran organizados en directorios compartidos.

## Componentes de la arquitectura

| Componente | Responsabilidad |
|---|---|
| Module | Organizar componentes y dependencias. |
| Controller | Recibir solicitudes HTTP y definir endpoints. |
| Service | Implementar operaciones y reglas de negocio. |
| Repository | Consultar y persistir entidades mediante TypeORM. |
| Entity | Representar tablas y relaciones de PostgreSQL. |
| DTO | Definir contratos de entrada y salida. |
| Mapper | Transformar entidades y datos en DTOs de respuesta. |
| DataSource | Administrar operaciones de acceso a datos y transacciones. |
| Migration | Administrar la evolución del esquema y los datos iniciales. |

Los componentes transversales, como middleware, guards, pipes y exception filters, se documentan en [[Componentes Transversales]].

---

# Dominios y Módulos

| Dominio | Módulo | Responsabilidad | Estado |
|---|---|---|---|
| Categorías | `CategoriesModule` | Clasificación del catálogo. | Integrado |
| Productos | `ProductsModule` | Consulta y representación de productos. | Integrado |
| Emprendedores | `ProducersModule` | Información pública de productores y sus productos. | Integrado |
| Clientes | `CustomersModule` | Registro, consulta y actualización de clientes. | Integrado |
| Favoritos | `FavoritesModule` | Administración de productos favoritos. | Integrado |
| Artículos | `ArticlesModule` | Consulta pública de artículos. | Integrado |
| Carrito | `CartsModule` | Administración del carrito de compras. | Desarrollado; PR pendiente de integración |

El módulo raíz de la aplicación corresponde a `AppModule`.

---

# AppModule

`AppModule` constituye el módulo principal de BuenOrigen Backend.

Entre sus responsabilidades se encuentran:

- Integrar los módulos funcionales.
- Configurar las variables de entorno mediante ConfigModule.
- Configurar la conexión con PostgreSQL mediante TypeOrmModule.
- Registrar entidades requeridas por la aplicación.
- Configurar el middleware de trazabilidad HTTP.

La conexión a PostgreSQL utiliza variables de entorno para definir el servidor, puerto, usuario, contraseña y nombre de la base de datos.

La sincronización automática del esquema se encuentra desactivada mediante `synchronize: false`.

La estructura de la base de datos se administra mediante migraciones.

Archivo: [`src/app.module.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/app.module.ts).

---

# Categorías

## CategoriesModule

Responsable de consultar las categorías existentes en el catálogo.

### Componentes

| Componente | Clase |
|---|---|
| Module | CategoriesModule |
| Controller | CategoriesController |
| Service | CategoriesService |
| Entity | CategoryEntity |

### Entidades registradas

- CategoryEntity

### Servicios exportados

- CategoriesService

### Responsabilidades

- Consultar categorías paginadas.
- Consultar el detalle de una categoría.
- Validar parámetros de consulta.
- Proporcionar información para organizar el catálogo.

Durante el Hito 3 se eliminó el dominio de subcategorías, estableciendo una relación directa entre productos y categorías.

Directorio: [`src/categories/`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/categories).

Funcionalidad relacionada: [[Categorías Existentes]].

---

# Productos

## ProductsModule

Responsable de las consultas y operaciones relacionadas con el catálogo de productos.

### Componentes

| Componente | Clase |
|---|---|
| Module | ProductsModule |
| Controller | ProductsController |
| Service | ProductsService |
| Mapper | ProductMapper |

### Entidades registradas

| Agrupación | Entidades |
|---|---|
| Catálogo | ProductEntity |
| Imágenes | ProductImageEntity |
| Valoraciones | ReviewEntity |
| Ventas | OrderItemEntity |
| Devoluciones | ReturnItemEntity |
| Sustentabilidad | ProductSustainabilityAttributeEntity |
| Alimentos | FoodDetailEntity |
| Cuidado personal | PersonalCareDetailEntity |
| Huerto y jardín | GardenDetailEntity |
| Limpieza del hogar | HomeCleaningDetailEntity |
| Aromas y bienestar | WellnessDetailEntity |
| Ropa y accesorios | ClothingDetailEntity |
| Mascotas | PetDetailEntity |
| Decoración y artesanía | CraftDetailEntity |

### Servicios exportados

- ProductsService

### Responsabilidades

- Consultar el catálogo de productos.
- Aplicar filtros, paginación y ordenamiento.
- Consultar ofertas vigentes.
- Consultar productos más vendidos.
- Consultar productos nuevos.
- Obtener información detallada de productos.
- Consultar Huella Verde y atributos de sustentabilidad.
- Consultar valoraciones.
- Consultar productos relacionados.
- Proporcionar consultas reutilizables para otros módulos.

ProductsService centraliza las consultas del catálogo y utiliza ProductMapper para construir los DTOs de respuesta.

Directorio: [`src/products/`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/products).

---

# Emprendedores

## ProducersModule

Responsable de proporcionar información pública de los emprendimientos registrados en BuenOrigen.

### Componentes

| Componente | Clase |
|---|---|
| Module | ProducersModule |
| Controller | ProducersController |
| Service | ProducersService |
| Mapper | ProducerMapper |
| Entity | ProducerEntity |

### Entidades registradas

- ProducerEntity

### Módulos importados

- ProductsModule

### Servicios exportados

- ProducersService

### Responsabilidades

- Consultar el listado público de productores.
- Consultar el perfil público de un productor.
- Consultar los productos asociados a un productor.
- Aplicar las condiciones de visibilidad correspondientes.

ProducersService reutiliza ProductsService para consultar los productos del emprendimiento.

La gestión privada del catálogo y las operaciones administrativas del productor se incorporarán conforme al desarrollo de las funcionalidades pendientes.

Directorio: [`src/producers/`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/producers).

---

# Clientes

## CustomersModule

Responsable del registro y administración de información asociada a los clientes de BuenOrigen.

### Componentes

| Componente | Clase |
|---|---|
| Module | CustomersModule |
| Controller | CustomersController |
| Service | CustomersService |
| Mapper | CustomerMapper |

### Entidades registradas

- UserEntity
- CustomerEntity
- CartEntity
- GreenPointMovementEntity

### Servicios exportados

- CustomersService

### Responsabilidades

- Registrar clientes.
- Consultar clientes.
- Consultar información individual de un cliente.
- Actualizar información de clientes.
- Validar la existencia de clientes.
- Registrar las contraseñas mediante hashing.
- Crear automáticamente el carrito del cliente.
- Registrar los puntos verdes de bienvenida.
- Consultar el saldo de puntos verdes asociado al cliente.

La creación del usuario, cliente, carrito y movimiento de bienvenida se realiza mediante una transacción de base de datos.

La autenticación JWT y la autorización por propietario constituyen funcionalidades adicionales que deben integrarse con este dominio.

Directorio: [`src/customers/`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/customers).

---

# Favoritos

## FavoritesModule

Responsable de administrar la relación entre los clientes y sus productos favoritos.

### Componentes

| Componente | Clase |
|---|---|
| Module | FavoritesModule |
| Controller | FavoritesController |
| Service | FavoritesService |
| Entity | FavoriteEntity |

### Entidades registradas

- FavoriteEntity

### Módulos importados

- CustomersModule
- ProductsModule

### Responsabilidades

- Consultar los productos favoritos de un cliente.
- Incorporar productos a favoritos.
- Eliminar productos de favoritos.
- Validar la existencia del cliente y del producto.
- Evitar registros duplicados.

FavoritesService reutiliza CustomersService y ProductsService para validar los recursos y consultar la información del catálogo.

Directorio: [`src/favorites/`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/favorites).

Funcionalidad relacionada: [[Favoritos]].

---

# Artículos

## ArticlesModule

Responsable de proporcionar acceso público a los artículos del blog de BuenOrigen.

### Componentes

| Componente | Clase |
|---|---|
| Module | ArticlesModule |
| Controller | ArticlesController |
| Service | ArticlesService |
| Mapper | ArticleMapper |
| Entity | ArticleEntity |

### Entidades registradas

- ArticleEntity

### Responsabilidades

- Consultar artículos publicados.
- Consultar el detalle de un artículo.
- Aplicar las condiciones de publicación y visibilidad.
- Transformar los datos mediante DTOs de respuesta.

Las operaciones administrativas de creación, actualización y publicación de artículos se encuentran pendientes de implementación.

Directorio: [`src/articles/`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/articles).

---

# Carrito de Compras

## CartsModule

Responsable de administrar el carrito de compras de los clientes.

**Estado:** desarrollado en feature/cart, pendiente de integración mediante Pull Request.

### Componentes

| Componente | Clase |
|---|---|
| Module | CartsModule |
| Controller | CartsController |
| Service | CartsService |
| Mapper | CartMapper |

### Entidades registradas

- CartEntity
- CartItemEntity
- ProductImageEntity

### Módulos importados

- CustomersModule
- ProductsModule

### Servicios exportados

- CartsService

### Responsabilidades

- Consultar el carrito.
- Incorporar productos.
- Actualizar cantidades.
- Eliminar productos.
- Vaciar el carrito.
- Validar disponibilidad, cantidades y stock.
- Calcular precios efectivos y descuentos.
- Calcular puntos verdes y CO2 evitado asociados a los productos incorporados.

Las operaciones de modificación utilizan transacciones de TypeORM.

Los beneficios ambientales calculados en el carrito no se acreditan al cliente hasta que se cumplan las condiciones definidas para la compra.

El carrito no descuenta stock ni crea pedidos.

Funcionalidad relacionada: [[Carrito de Compras]].

---

# Dependencias entre Módulos

Los módulos de NestJS permiten reutilizar servicios mediante las propiedades imports y exports.

## Dependencias implementadas

| Módulo consumidor | Módulo importado | Servicio reutilizado |
|---|---|---|
| ProducersModule | ProductsModule | ProductsService |
| FavoritesModule | ProductsModule | ProductsService |
| FavoritesModule | CustomersModule | CustomersService |
| CartsModule | ProductsModule | ProductsService |
| CartsModule | CustomersModule | CustomersService |

Las dependencias correspondientes a CartsModule permanecen pendientes de integración en develop.

## Diagrama de módulos

```mermaid
flowchart TD
    APP["AppModule"]

    APP --> CA["CategoriesModule"]
    APP --> PR["ProductsModule"]
    APP --> PE["ProducersModule"]
    APP --> CU["CustomersModule"]
    APP --> FA["FavoritesModule"]
    APP --> AR["ArticlesModule"]

    APP -. "PR pendiente" .-> CT["CartsModule"]

    PE -->|imports| PR
    FA -->|imports| PR
    FA -->|imports| CU

    CT -->|imports| PR
    CT -->|imports| CU
```

Las conexiones entre módulos representan dependencias definidas mediante imports.

## Integración con PostgreSQL

```mermaid
flowchart TD
    A["AppModule"] --> B["TypeOrmModule.forRoot"]
    B --> DB[("PostgreSQL")]

    C["Módulo funcional"] --> D["TypeOrmModule.forFeature"]
    D --> E["Repository"]
    C --> F["Service"]
    F --> E
    E --> DB
    E --> G["Entity"]
    F --> H["Mapper"]
    H --> I["DTO de respuesta"]
```

TypeOrmModule.forRoot configura la conexión general a la base de datos.

TypeOrmModule.forFeature registra las entidades para proporcionar los repositorios correspondientes dentro de cada módulo.

---

# Organización del Código Fuente

La siguiente estructura representa los principales directorios de BuenOrigen Backend.

```text
src/
├── articles/
├── categories/
├── customers/
├── favorites/
├── producers/
├── products/
├── common/
│   ├── errors/
│   ├── filters/
│   ├── guards/
│   └── middleware/
├── database/
│   └── migrations/
├── dto/
├── models/
├── app.module.ts
├── main.ts
└── typeorm.config.ts
```

El directorio carts/ se incorporará a develop cuando se complete la integración del Pull Request correspondiente.

## Entidades

Las entidades TypeORM se encuentran en src/models/ y utilizan el sufijo .entity.ts.

Ejemplos:

- product.entity.ts
- category.entity.ts
- producer.entity.ts
- customer.entity.ts
- user.entity.ts
- cart.entity.ts
- order.entity.ts

Consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

## DTOs

Los DTOs se encuentran en src/dto/ y utilizan el sufijo .dto.ts.

Ejemplos:

- pagination.dto.ts
- product-query.dto.ts
- product-summary.dto.ts
- product-detail.dto.ts
- category.dto.ts

Consultar [[DTOs]].

## Migraciones

Las migraciones se encuentran en src/database/migrations/.

La configuración de TypeORM para ejecutar migraciones se encuentra en src/typeorm.config.ts.

Consultar [[Migraciones y Datos de Prueba]].

---

# Dominios Pendientes de Implementación

| Dominio | Responsabilidades previstas |
|---|---|
| Autenticación y autorización | Inicio de sesión, JWT, roles y protección de recursos. |
| Direcciones | Administración de direcciones de despacho. |
| Pedidos | Checkout, creación, consulta y administración de pedidos. |
| Pagos | Registro y simulación de pagos conforme a las reglas de negocio. |
| Envíos | Información de despacho y estados de entrega. |
| Devoluciones | Solicitud, evaluación y procesamiento de devoluciones. |
| Puntos Verdes | Movimientos, beneficios, canje y ajustes derivados de compras y devoluciones. |
| Valoraciones | Registro de valoraciones de clientes que hayan realizado compras. |
| Gestión de productores | Administración de productos, perfil y ventas. |
| Administración | Gestión de usuarios, productores, pedidos y artículos. |
| Archivos | Carga, almacenamiento y consulta de archivos e imágenes. |
| Dashboards | Indicadores asociados a clientes y productores. |

La existencia de entidades para estos dominios no significa que sus servicios o endpoints se encuentren implementados.

La incorporación de módulos independientes dependerá de las responsabilidades y reglas de negocio correspondientes.

---

# Criterios para Crear Módulos

La creación de nuevos módulos debe considerar:

- Responsabilidad de negocio propia.
- Entidades y datos administrados.
- Reglas de negocio específicas.
- Operaciones expuestas mediante la API.
- Reutilización de servicios existentes.
- Separación de responsabilidades.

Una pantalla o componente visual de Frontend no requiere necesariamente un módulo Backend independiente.

---

# Documentación Relacionada

- [[Funcionalidades Backend]]
- [[Servicios de la API]]
- [[Componentes Transversales]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Migraciones y Datos de Prueba]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

**Actualización:** Hito 3 — 15 de noviembre de 2026.
