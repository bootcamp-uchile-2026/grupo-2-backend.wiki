# Módulos y Dominios

Esta página documenta la organización de BuenOrigen Backend mediante dominios de negocio y módulos de NestJS, considerando la arquitectura desarrollada durante el Hito 3.

La arquitectura incorpora TypeORM y PostgreSQL como mecanismos de persistencia, reemplazando las estructuras de datos en memoria utilizadas durante el Hito 2.

La aplicación cuenta con un módulo raíz (`AppModule`) y 13 módulos funcionales implementados.

---

# Arquitectura Modular

BuenOrigen Backend organiza sus funcionalidades mediante módulos de NestJS, permitiendo encapsular responsabilidades, administrar dependencias y reutilizar servicios entre diferentes dominios.

Cada módulo registra los componentes necesarios para ejecutar sus operaciones mediante el decorador `@Module()`.

## Configuración de módulos

| Propiedad | Responsabilidad |
|---|---|
| imports | Incorporar módulos y dependencias requeridas. |
| controllers | Registrar los controladores responsables de recibir solicitudes HTTP. |
| providers | Registrar servicios y otros proveedores administrados mediante inyección de dependencias. |
| exports | Exponer proveedores para su utilización desde otros módulos. |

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
| QueryBuilder | Construir consultas a la base de datos. |
| DataSource | Administrar la conexión y las operaciones transaccionales. |
| EntityManager | Ejecutar operaciones sobre entidades, incluyendo operaciones dentro de transacciones. |
| Migration | Administrar la evolución del esquema y los datos iniciales. |

Las entidades y DTOs se encuentran organizados en directorios compartidos.

Los componentes transversales, como middleware, guards, pipes, strategies y exception filters, se documentan en [[Componentes Transversales]].

---

# Dominios y Módulos

| Dominio | Módulo | Responsabilidad |
|---|---|---|
| Configuración general | `AppModule` | Integrar los módulos y configurar la aplicación. |
| Autenticación | `AuthModule` | Autenticar usuarios y administrar tokens JWT. |
| Categorías | `CategoriesModule` | Consultar categorías y administrar sus imágenes. |
| Productos | `ProductsModule` | Administrar las consultas y operaciones relacionadas con el catálogo. |
| Emprendedores | `ProducersModule` | Gestionar productores, perfiles, productos e indicadores comerciales. |
| Clientes | `CustomersModule` | Gestionar clientes, perfiles, estados de cuenta, Puntos Verdes y Huella Verde. |
| Favoritos | `FavoritesModule` | Administrar productos favoritos. |
| Artículos | `ArticlesModule` | Consultar y administrar artículos del blog. |
| Carrito | `CartsModule` | Administrar productos y cantidades del carrito de compras. |
| Direcciones | `AddressesModule` | Administrar direcciones de despacho. |
| Pedidos | `OrdersModule` | Gestionar checkout, pedidos, pagos simulados, preparación, despacho y cancelaciones. |
| Devoluciones | `ReturnsModule` | Registrar, consultar y gestionar devoluciones. |
| Valoraciones | `ReviewsModule` | Administrar las valoraciones realizadas por clientes. |
| Archivos | `FilesModule` | Gestionar el almacenamiento y acceso a imágenes y archivos. |

Los módulos señalados forman parte de la arquitectura implementada del Backend.

---

# AppModule

`AppModule` constituye el módulo raíz de BuenOrigen Backend.

Entre sus responsabilidades se encuentran:

- Integrar los 13 módulos funcionales.
- Configurar las variables de entorno mediante `ConfigModule`.
- Configurar la conexión con PostgreSQL mediante `TypeOrmModule`.
- Habilitar la carga automática de entidades registradas en los módulos.
- Registrar entidades adicionales requeridas por la aplicación.
- Configurar el middleware de trazabilidad HTTP.

## Configuración general

| Configuración | Propósito |
|---|---|
| `ConfigModule.forRoot()` | Cargar las variables de entorno. |
| `isGlobal: true` | Permitir el acceso a la configuración desde los módulos de la aplicación. |
| `TypeOrmModule.forRoot()` | Configurar la conexión general con PostgreSQL. |
| `autoLoadEntities: true` | Incorporar automáticamente las entidades registradas mediante TypeORM. |
| `synchronize: false` | Desactivar la sincronización automática del esquema. |
| `TypeOrmModule.forFeature()` | Registrar entidades adicionales en el módulo raíz. |

La conexión a PostgreSQL utiliza las siguientes variables de entorno:

- `DB_HOST`
- `DB_PORT`
- `DB_USERNAME`
- `DB_PASSWORD`
- `DB_DATABASE`

Según la configuración documentada, el módulo raíz registra también `SustainabilityAttributeEntity` y `ReturnEntity` mediante `TypeOrmModule.forFeature()`.

`AppModule` no declara controllers ni providers propios.

## Middleware

El middleware `RequestTracingMiddleware` se configura mediante `MiddlewareConsumer` y se aplica a todas las rutas de la aplicación.

Archivo: [`src/app.module.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/app.module.ts).

---

# Componentes Registrados

La siguiente tabla resume los controllers y providers documentados para los módulos funcionales.

| Módulo | Controllers | Providers |
|---|---|---|
| `AuthModule` | AuthController | AuthService, JwtStrategy |
| `CategoriesModule` | CategoriesController | CategoriesService |
| `ProductsModule` | ProductsController | ProductsService |
| `ProducersModule` | ProducersController | ProducersService, CategoryExistsPipe |
| `CustomersModule` | CustomersController | CustomersService |
| `FavoritesModule` | FavoritesController | FavoritesService |
| `ArticlesModule` | ArticlesController | ArticlesService |
| `CartsModule` | CartsController | CartsService |
| `AddressesModule` | AddressesController | AddressesService |
| `OrdersModule` | CheckoutController, CustomerOrdersController, ProducerOrdersController, AdminOrdersController | OrdersService |
| `ReturnsModule` | CustomerReturnsController, AdminReturnsController | ReturnsService |
| `ReviewsModule` | ReviewsController | ReviewsService |
| `FilesModule` | FilesController | FilesService, ImagesStorage |

En esta organización se identifican 17 controllers y 13 servicios principales.

Adicionalmente, se registran `JwtStrategy`, `CategoryExistsPipe` e `ImagesStorage` como providers especializados.

## Separación de controllers por responsabilidad

Los dominios de pedidos y devoluciones incorporan múltiples controllers para separar las operaciones según su contexto funcional y los perfiles de usuario correspondientes.

### Pedidos

| Controller | Responsabilidad |
|---|---|
| CheckoutController | Vista previa y confirmación de compras. |
| CustomerOrdersController | Consulta y cancelación de pedidos del cliente. |
| ProducerOrdersController | Consulta de ventas y preparación de productos del emprendedor. |
| AdminOrdersController | Consulta administrativa, estadísticas y gestión de estados de pedidos. |

Los cuatro controllers se encuentran registrados en `OrdersModule` y utilizan `OrdersService` como servicio del dominio.

### Devoluciones

| Controller | Responsabilidad |
|---|---|
| CustomerReturnsController | Registro y consulta de devoluciones del cliente. |
| AdminReturnsController | Consulta y gestión administrativa de devoluciones. |

Ambos controllers se encuentran registrados en `ReturnsModule` y utilizan `ReturnsService`.

Consultar [[Servicios de la API]] y [[Endpoints]].

---

# Entidades Registradas por Módulo

Los módulos utilizan `TypeOrmModule.forFeature()` para registrar las entidades y disponer de los repositorios correspondientes.

Una entidad puede registrarse en más de un módulo cuando es requerida por distintos dominios.

| Módulo | Entidades registradas |
|---|---|
| AppModule | SustainabilityAttributeEntity, ReturnEntity |
| AuthModule | UserEntity, CustomerEntity, ProducerEntity |
| CategoriesModule | CategoryEntity |
| ProductsModule | ProductEntity, ProductImageEntity, ReviewEntity, OrderItemEntity, ReturnItemEntity, ProductSustainabilityAttributeEntity y las ocho entidades de características especializadas. |
| ProducersModule | ProducerEntity |
| CustomersModule | UserEntity, CustomerEntity, CartEntity, GreenPointMovementEntity |
| FavoritesModule | FavoriteEntity |
| ArticlesModule | ArticleEntity |
| CartsModule | CartEntity, CartItemEntity, ProductImageEntity |
| AddressesModule | AddressEntity |
| OrdersModule | OrderEntity, OrderItemEntity |
| ReturnsModule | ReturnEntity, ReturnItemEntity |
| ReviewsModule | ReviewEntity |
| FilesModule | FileEntity, UserEntity, ArticleEntity |

## Entidades especializadas de ProductsModule

El dominio de productos registra entidades adicionales para representar las características específicas de cada categoría.

| Categoría | Entidad |
|---|---|
| Alimentos | FoodDetailEntity |
| Cuidado personal | PersonalCareDetailEntity |
| Huerto y jardín | GardenDetailEntity |
| Limpieza del hogar | HomeCleaningDetailEntity |
| Aromas y bienestar | WellnessDetailEntity |
| Ropa y accesorios | ClothingDetailEntity |
| Mascotas | PetDetailEntity |
| Decoración y artesanía | CraftDetailEntity |

Durante el Hito 3 se simplificó la clasificación del catálogo mediante la eliminación de las subcategorías y sus correspondientes componentes Controller y Service, estableciendo una relación directa entre productos y categorías.

La aplicación dispone de 28 entidades TypeORM organizadas en el directorio `src/models/`.

El registro de una entidad en un módulo permite disponer de su repositorio. No implica que la entidad sea exclusiva de dicho módulo ni que se genere una tabla adicional por cada registro.

Consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

# Dependencias entre Módulos

Los módulos reutilizan componentes de otros dominios mediante las propiedades `imports` y `exports` de NestJS.

## Dependencias internas

La siguiente tabla representa las dependencias directas declaradas entre los módulos propios de la aplicación, sin considerar las dependencias externas de NestJS y TypeORM.

| Módulo consumidor | Módulos importados |
|---|---|
| AppModule | Los 13 módulos funcionales. |
| AuthModule | Sin dependencias directas de otros módulos propios. |
| CategoriesModule | FilesModule |
| ProductsModule | FilesModule |
| ProducersModule | ProductsModule, CategoriesModule, FilesModule |
| CustomersModule | FilesModule |
| FavoritesModule | CustomersModule, ProductsModule |
| ArticlesModule | FilesModule |
| CartsModule | CustomersModule, ProductsModule |
| AddressesModule | CustomersModule |
| OrdersModule | CustomersModule, ProductsModule, CartsModule, ProducersModule |
| ReturnsModule | CustomersModule |
| ReviewsModule | CustomersModule |
| FilesModule | Sin dependencias directas de otros módulos propios. |

## Servicios exportados

| Módulo | Servicio exportado |
|---|---|
| AuthModule | AuthService |
| CategoriesModule | CategoriesService |
| ProductsModule | ProductsService |
| ProducersModule | ProducersService |
| CustomersModule | CustomersService |
| CartsModule | CartsService |
| AddressesModule | AddressesService |
| OrdersModule | OrdersService |
| FilesModule | FilesService |

Los módulos `FavoritesModule`, `ArticlesModule`, `ReturnsModule` y `ReviewsModule` no declaran proveedores exportados.

La exportación de un servicio permite su utilización desde otros módulos que importen el módulo correspondiente.

## Ejemplo de reutilización

`AddressesModule` importa `CustomersModule`, permitiendo disponer de `CustomersService` para las operaciones relacionadas con los clientes.

```typescript
@Module({
    imports: [
        TypeOrmModule.forFeature([
            AddressEntity,
        ]),
        CustomersModule,
    ],
    controllers: [AddressesController],
    providers: [AddressesService],
    exports: [AddressesService],
})
export class AddressesModule {}
```

Archivo: [`src/addresses/addresses.module.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/addresses/addresses.module.ts).

---

# Diagramas de Arquitectura Modular

## Integración de módulos en AppModule

```mermaid
flowchart TD
    APP["AppModule"]

    APP --> AU["AuthModule"]
    APP --> CA["CategoriesModule"]
    APP --> PR["ProductsModule"]
    APP --> PE["ProducersModule"]
    APP --> CU["CustomersModule"]
    APP --> FA["FavoritesModule"]
    APP --> AR["ArticlesModule"]
    APP --> CT["CartsModule"]
    APP --> AD["AddressesModule"]
    APP --> OR["OrdersModule"]
    APP --> RE["ReturnsModule"]
    APP --> RV["ReviewsModule"]
    APP --> FI["FilesModule"]
```

El diagrama representa los 13 módulos funcionales importados directamente por el módulo raíz.

## Dependencias entre módulos funcionales

```mermaid
flowchart TD
    CA["CategoriesModule"]
    PR["ProductsModule"]
    PE["ProducersModule"]
    CU["CustomersModule"]
    FA["FavoritesModule"]
    AR["ArticlesModule"]
    CT["CartsModule"]
    AD["AddressesModule"]
    OR["OrdersModule"]
    RE["ReturnsModule"]
    RV["ReviewsModule"]
    FI["FilesModule"]

    CA --> FI
    PR --> FI

    PE --> PR
    PE --> CA
    PE --> FI

    CU --> FI

    FA --> CU
    FA --> PR

    AR --> FI

    CT --> CU
    CT --> PR

    AD --> CU

    OR --> CU
    OR --> PR
    OR --> CT
    OR --> PE

    RE --> CU
    RV --> CU
```

Las flechas representan dependencias directas declaradas mediante `imports`.

`AuthModule` no se incluye en este diagrama debido a que no declara dependencias directas de otros módulos propios y tampoco figura como importación directa de los demás módulos funcionales.

Su integración se realiza mediante `AppModule` y los mecanismos de autenticación correspondientes.

---

# Integración con PostgreSQL

La conexión general con PostgreSQL se configura en `AppModule` mediante `TypeOrmModule.forRoot()`.

Los módulos registran las entidades requeridas mediante `TypeOrmModule.forFeature()`, permitiendo disponer de los repositorios correspondientes mediante inyección de dependencias.

```mermaid
flowchart TD
    A["AppModule"] --> B["TypeOrmModule.forRoot"]
    B --> DB[("PostgreSQL")]

    C["Módulo funcional"] --> D["TypeOrmModule.forFeature"]
    D --> E["Repository"]

    C --> F["Service"]
    F --> E

    E --> G["Entity"]
    E --> DB

    F --> H["Mapper"]
    H --> I["DTO de respuesta"]
```

El diagrama representa el mecanismo general de integración entre los módulos funcionales, TypeORM y PostgreSQL.

Las operaciones pueden utilizar repositorios, QueryBuilder y mecanismos transaccionales según las necesidades de cada dominio.

No todos los servicios utilizan necesariamente todos los componentes representados.

---

# Configuraciones Especializadas

## AuthModule

El módulo de autenticación incorpora:

- `PassportModule.register()`, configurando JWT como estrategia predeterminada.
- `JwtModule.registerAsync()`, configurando la generación de tokens mediante ConfigService.
- `JwtStrategy`, responsable de la validación de tokens y usuarios.
- `AuthService`, responsable de las operaciones de autenticación.

La configuración utiliza las variables de entorno `JWT_SECRET` y `JWT_EXPIRES_IN`.

Cuando no se especifica `JWT_EXPIRES_IN`, se utiliza una duración predeterminada de una hora.

La autenticación mediante Google no se encuentra implementada; el inicio de sesión utiliza credenciales propias y JWT.

Consultar [[Autenticación]] y [[Componentes Transversales]].

## FilesModule

El módulo de archivos incorpora los siguientes componentes:

| Componente | Responsabilidad |
|---|---|
| FilesController | Exponer las operaciones de consulta de archivos. |
| FilesService | Gestionar archivos, metadatos y mecanismos de acceso. |
| ImagesStorage | Administrar el almacenamiento de imágenes en el sistema de archivos. |
| ServeStaticModule | Proporcionar acceso HTTP directo a imágenes públicas. |

El directorio base de almacenamiento se configura mediante la variable de entorno `BASE_ARCHIVOS`.

`ServeStaticModule.forRootAsync()` configura los siguientes directorios y rutas públicas:

| Directorio | Ruta HTTP |
|---|---|
| productos | `/public/productos/` |
| logos | `/public/logos/` |
| banners | `/public/banners/` |
| categorias | `/public/categorias/` |

`FilesService` se exporta para su utilización desde los módulos que requieren funcionalidades de gestión de imágenes.

---

# Organización del Código Fuente

La siguiente estructura representa los principales directorios y archivos de BuenOrigen Backend.

```text
src/
├── addresses/
├── articles/
├── auth/
│   └── strategies/
├── carts/
├── categories/
├── customers/
├── favorites/
├── files/
├── orders/
├── producers/
├── products/
├── returns/
├── reviews/
├── common/
├── database/
│   └── migrations/
├── dto/
├── models/
├── app.module.ts
├── main.ts
└── typeorm.config.ts
```

## Directorios compartidos

| Directorio | Contenido |
|---|---|
| `src/common/` | Componentes transversales reutilizados por distintos dominios. |
| `src/database/migrations/` | Migraciones de estructura y datos iniciales. |
| `src/dto/` | Contratos de entrada y salida de la API. |
| `src/models/` | Entidades TypeORM. |

## Archivos principales

| Archivo | Responsabilidad |
|---|---|
| `src/main.ts` | Inicialización y configuración de la aplicación NestJS. |
| `src/app.module.ts` | Configuración e integración de los módulos. |
| `src/typeorm.config.ts` | Configuración de TypeORM para la ejecución de migraciones. |

---

# Dominios Integrados

No todas las funcionalidades de BuenOrigen requieren un módulo independiente.

Determinadas responsabilidades se integran dentro de los módulos existentes debido a su relación con las reglas de negocio correspondientes.

| Funcionalidad | Módulos asociados |
|---|---|
| Puntos Verdes | CustomersModule, OrdersModule, ReviewsModule, ReturnsModule |
| Huella Verde | ProductsModule, CustomersModule, OrdersModule, ReturnsModule |
| Pago simulado | OrdersModule |
| Preparación y despacho | OrdersModule |
| Dashboard del cliente | CustomersModule, OrdersModule |
| Dashboard del emprendedor | ProducersModule, OrdersModule |
| Administración de la plataforma | CustomersModule, ProducersModule, OrdersModule, ReturnsModule, ArticlesModule, CategoriesModule |
| Gestión de imágenes | FilesModule y los módulos responsables de los recursos correspondientes. |

Esta organización permite mantener las operaciones dentro de los dominios responsables de administrar sus datos y reglas de negocio.

El pago del checkout es simulado: la aplicación registra las operaciones del pedido en PostgreSQL, pero no realiza cobros mediante una pasarela externa.

Consultar [[Funcionalidades Backend]].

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
