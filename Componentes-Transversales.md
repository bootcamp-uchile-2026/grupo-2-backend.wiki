# Componentes Transversales

BuenOrigen Backend incorpora componentes transversales que centralizan responsabilidades comunes a los distintos módulos de la aplicación, permitiendo mantener criterios consistentes de validación, seguridad, trazabilidad, procesamiento de archivos y gestión de errores.

Estos componentes se encuentran principalmente en `src/common` y se integran mediante los mecanismos proporcionados por NestJS.

---

## 1. Organización de componentes

| Directorio | Responsabilidad |
|---|---|
| `src/common/middleware/` | Trazabilidad de solicitudes HTTP. |
| `src/common/guards/` | Autenticación y autorización. |
| `src/common/decorators/` | Decoradores personalizados. |
| `src/common/pipes/` | Validaciones personalizadas. |
| `src/common/errors/` | Excepciones personalizadas de dominio. |
| `src/common/filters/` | Gestión de excepciones y respuestas HTTP. |
| `src/auth/strategies/` | Estrategia de autenticación JWT. |

La configuración global de la aplicación se realiza principalmente en `main.ts` y `app.module.ts`.

---

## 2. Middleware y trazabilidad HTTP

### RequestTracingMiddleware

El middleware permite identificar y registrar las solicitudes HTTP procesadas por la aplicación.

Se encuentra configurado para todas las rutas mediante `MiddlewareConsumer` en `AppModule`.

```typescript
configure(consumer: MiddlewareConsumer) {
    consumer.apply(RequestTracingMiddleware).forRoutes('*');
}
```

Por cada solicitud se genera un identificador único mediante `randomUUID()`, que se incorpora a la cabecera `x-request-id` de la solicitud y de la respuesta.

### Información registrada

| Atributo | Descripción |
|---|---|
| `requestId` | Identificador único de la solicitud. |
| `method` | Método HTTP utilizado. |
| `url` | URL original de la solicitud. |
| `body` | Nombres de los atributos del cuerpo de la solicitud. |
| `statusCode` | Código HTTP de respuesta. |
| `durationMs` | Duración del procesamiento en milisegundos. |
| `timestamp` | Fecha y hora de finalización de la solicitud. |

El registro de finalización se realiza al terminar la respuesta HTTP.

Para evitar registrar directamente contraseñas, tokens u otros datos sensibles contenidos en el body, el middleware registra los nombres de sus atributos y no sus valores.

La URL original se registra íntegramente; por seguridad, las credenciales y otros datos sensibles no deben incluirse en parámetros de consulta.

### Implementación

- `src/common/middleware/request-tracing.middleware.ts`
- `src/app.module.ts`

---

## 3. Pipes y validación de solicitudes

La aplicación utiliza los mecanismos de validación y transformación proporcionados por NestJS, junto con las restricciones definidas mediante `class-validator` en los DTOs.

### ValidationPipe

El pipe de validación se configura globalmente en `main.ts`.

```typescript
app.useGlobalPipes(
    new ValidationPipe({
        whitelist: true,
        forbidNonWhitelisted: true,
        transform: true,
    }),
);
```

| Configuración | Comportamiento |
|---|---|
| `whitelist` | Restringe los atributos a aquellos contemplados por los validadores del DTO. |
| `forbidNonWhitelisted` | Rechaza solicitudes que contienen atributos no permitidos. |
| `transform` | Transforma los datos recibidos conforme al contrato y la configuración de los DTOs. |

Las solicitudes que no cumplen las restricciones de entrada normalmente generan respuestas HTTP 400, conforme al comportamiento de `ValidationPipe`.

### ParseIntPipe

Se utiliza en parámetros de ruta que deben representar identificadores numéricos.

```typescript
@Param('customerId', ParseIntPipe) customerId: number
```

Este pipe transforma el parámetro recibido en un número entero y rechaza valores inválidos.

Las restricciones adicionales, como exigir identificadores positivos, se complementan mediante validaciones en los DTOs o services.

### ParseUUIDPipe

Se utiliza en los endpoints del módulo de archivos para validar identificadores UUID.

```typescript
@Param('fileId', ParseUUIDPipe) fileId: string
```

Permite rechazar identificadores que no cumplen el formato UUID antes de ejecutar las operaciones correspondientes.

### CategoryExistsPipe

Es un pipe personalizado que implementa la interfaz `PipeTransform`.

Permite validar el identificador de categoría recibido mediante `CreateProductDto`.

```typescript
@Injectable()
export class CategoryExistsPipe implements PipeTransform {

    constructor(
        private readonly categoriesService: CategoriesService
    ) {}

    async transform(dto: CreateProductDto): Promise<CreateProductDto> {

        if (!Number.isInteger(dto.categoryId) || dto.categoryId <= 0) {
            throw new BadRequestException(
                'El identificador de la categoría debe ser un número entero positivo.',
            );
        }

        await this.categoriesService.findOne(dto.categoryId);

        return dto;
    }
}
```

El pipe realiza dos validaciones:

- Comprueba que el identificador sea un número entero positivo.
- Consulta la existencia de la categoría mediante `CategoriesService`.

Un identificador inválido genera una respuesta HTTP 400. Una categoría inexistente se gestiona mediante la excepción correspondiente al recurso no encontrado.

El pipe se encuentra registrado como provider en `ProducersModule`.

Archivo: `src/common/pipes/category-exists.pipe.ts`.

### Validaciones de negocio

Las validaciones que requieren consultar información persistida o comprobar reglas del dominio se realizan en los servicios correspondientes.

| Dominio | Validaciones principales |
|---|---|
| Usuarios | Unicidad del correo electrónico y estado activo. |
| Clientes y emprendedores | Existencia, estado y propiedad del perfil. |
| Productos | Existencia, disponibilidad, precios, ofertas y características especializadas. |
| Categorías | Existencia de categorías. |
| Favoritos | Existencia de productos y asociaciones no duplicadas. |
| Direcciones | Existencia y propiedad de las direcciones. |
| Carrito | Stock disponible y máximo de tres unidades del mismo producto. |
| Pedidos | Disponibilidad, propiedad y transiciones de estado permitidas. |
| Puntos Verdes | Saldo disponible y límite de canje del 20% del subtotal de productos. |
| Valoraciones | Compra entregada, calificación entre una y cinco estrellas y valoración única por cliente y producto. |
| Devoluciones | Propiedad del pedido, estado entregado, cantidades disponibles y transiciones permitidas. |
| Estadísticas | Propiedad de los recursos y períodos de consulta permitidos. |
| Archivos | Validación de imágenes, existencia y autorización de acceso. |

Las declaraciones de OpenAPI y Swagger documentan los contratos, pero no reemplazan las validaciones ejecutadas por la aplicación.

Consultar [[DTOs]] y [[Servicios de la API]].

---

## 4. Autenticación y autorización

BuenOrigen utiliza autenticación mediante JSON Web Tokens (JWT) y autorización basada en roles y propiedad de los recursos.

### JwtAuthGuard

Permite proteger endpoints mediante la estrategia de autenticación JWT.

```typescript
@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

Se integra con Passport y con la estrategia JWT definida en el módulo de autenticación.

Las operaciones protegidas requieren un token válido enviado mediante el encabezado HTTP:

```http
Authorization: Bearer <access_token>
```

Las solicitudes sin autenticación válida generan una respuesta HTTP 401.

### JwtStrategy

La estrategia JWT se encuentra implementada en `AuthModule` mediante Passport.

Entre sus responsabilidades se encuentran:

- Extraer el token desde el encabezado Authorization.
- Validar la firma del token utilizando `JWT_SECRET`.
- Verificar su expiración.
- Validar el identificador del usuario contenido en el payload.
- Consultar el usuario en PostgreSQL.
- Verificar que el usuario se encuentre activo.
- Proporcionar la identidad y el rol del usuario autenticado.

La configuración de la estrategia utiliza:

```typescript
super({
    jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
    ignoreExpiration: false,
    secretOrKey: secret,
});
```

La estrategia consulta el usuario en PostgreSQL y utiliza su rol vigente para construir la identidad autenticada, sin depender exclusivamente del rol que pueda figurar en el token.

Una vez validada la autenticación, Passport incorpora la información retornada por la estrategia en `request.user`.

```typescript
return {
    id: user.id,
    role: user.role,
};
```

La generación de tokens se configura mediante `JWT_SECRET` y `JWT_EXPIRES_IN`. Cuando no se especifica la duración, se utiliza una hora como valor predeterminado.

Archivo: `src/auth/strategies/jwt.strategy.ts`.

### RolesGuard

Controla el acceso a las operaciones según los roles autorizados.

| Rol | Descripción |
|---|---|
| `CUSTOMER` | Cliente de BuenOrigen. |
| `PRODUCER` | Emprendedor de la plataforma. |
| `ADMIN` | Administrador de la plataforma. |

El guard utiliza `Reflector` para recuperar los roles definidos mediante el decorador `@Roles()`.

Cuando una operación requiere un rol específico y el usuario no dispone de dicho rol, se genera una respuesta HTTP 403.

### Aplicación de Guards

Los mecanismos de autenticación y autorización pueden aplicarse conjuntamente.

```typescript
@UseGuards(JwtAuthGuard, RolesGuard)
@Roles(UserRole.CUSTOMER)
```

El primer guard comprueba la autenticación del usuario y el segundo verifica los roles requeridos.

### Control de acceso por perfil

| Perfil | Principales operaciones |
|---|---|
| Visitante | Consultas públicas del catálogo, categorías, emprendedores, artículos y valoraciones. |
| Cliente | Gestión de perfil, direcciones, carrito, favoritos, compras, devoluciones, valoraciones y Puntos Verdes. |
| Emprendedor | Gestión de perfil, catálogo propio, imágenes, ventas, preparación de productos e indicadores comerciales. |
| Administrador | Gestión de clientes, productores, pedidos, devoluciones, artículos e imágenes de categorías, además de estadísticas generales. |

La autorización basada en roles se complementa con validaciones de propiedad en los servicios.

Disponer del rol requerido no implica tener acceso a todos los recursos asociados a ese rol.

### Flujo de autenticación y autorización

```mermaid
flowchart TD
    A["Solicitud protegida"] --> B["JwtAuthGuard"]
    B --> C["JwtStrategy"]
    C --> D["Extraer y validar JWT"]
    D --> E{"¿Token válido?"}
    E -->|No| X["HTTP 401"]
    E -->|Sí| F["Consultar usuario en PostgreSQL"]
    F --> G{"¿Usuario activo?"}
    G -->|No| X
    G -->|Sí| H["Asignar request.user"]
    H --> I["RolesGuard, cuando corresponde"]
    I --> J{"¿Rol autorizado?"}
    J -->|No| Y["HTTP 403"]
    J -->|Sí| K["Validación de entrada"]
    K --> L["Controller"]
    L --> M["Service"]
    M --> N["Validar propiedad, cuando corresponde"]
    N --> O["Ejecutar operación"]
```

El diagrama representa el flujo conceptual de una operación protegida que requiere autenticación y autorización por roles.

### Implementación

- `src/common/guards/jwt-auth/jwt-auth.guard.ts`
- `src/common/guards/roles/roles.guard.ts`
- `src/auth/strategies/jwt.strategy.ts`
- `src/auth/auth.module.ts`

La autenticación mediante Google no se encuentra implementada y no constituye un requisito obligatorio del Hito 3.

Consultar [[Autenticación]].

---

## 5. Decoradores personalizados

Los decoradores personalizados permiten reutilizar mecanismos relacionados con la autorización y la identificación del usuario autenticado.

### Roles

Permite declarar los roles autorizados para acceder a una operación.

```typescript
@Roles(UserRole.ADMIN)
```

Los roles autorizados se declaran como metadatos mediante `SetMetadata()` y son recuperados posteriormente por `RolesGuard`.

Pueden definirse a nivel de controller o de método.

### CurrentUser

Permite recuperar la información del usuario autenticado disponible en `request.user`.

```typescript
@CurrentUser() user: { id: number; role: UserRole }
```

Esta información permite identificar al usuario que ejecuta una operación y aplicar las validaciones de propiedad correspondientes.

El identificador del usuario autenticado no necesariamente coincide con el identificador de su perfil de cliente o emprendedor.

### Validación de propiedad

Los servicios de clientes y emprendedores incorporan mecanismos reutilizables para comprobar que el usuario autenticado corresponde al propietario del perfil solicitado.

Por ejemplo:

```typescript
await this.validateOwnership(customerId, userId);
```

Esta validación complementa los mecanismos de autorización por roles.

### Implementación

- `src/common/decorators/roles.decorator.ts`
- `src/common/decorators/current-user.decorator.ts`

---

## 6. Interceptores y procesamiento de archivos

La aplicación utiliza los mecanismos proporcionados por NestJS y Multer para recibir imágenes mediante solicitudes `multipart/form-data`.

### FileInterceptor

`FileInterceptor` permite interceptar las solicitudes que contienen archivos y proporcionar el archivo recibido al controller.

El nombre del campo utilizado para la carga de imágenes es `file`.

El archivo procesado se obtiene mediante el decorador `@UploadedFile()`.

### Validación de archivos

Los controllers incorporan componentes de NestJS para validar los archivos recibidos.

| Componente | Responsabilidad |
|---|---|
| `FileInterceptor` | Procesar el archivo incluido en la solicitud. |
| `@UploadedFile()` | Obtener el archivo recibido. |
| `ParseFilePipe` | Ejecutar las validaciones correspondientes al archivo. |
| `MaxFileSizeValidator` | Validar el tamaño máximo permitido. |
| `FileTypeValidator` | Validar el tipo de archivo permitido. |

Las validaciones se complementan mediante las operaciones de `FilesService`.

### Operaciones de carga

| Controller | Imágenes administradas |
|---|---|
| CustomersController | Imagen de perfil del cliente. |
| ProducersController | Imagen de perfil, logo, banner e imágenes de productos. |
| CategoriesController | Imagen de categoría. |
| ArticlesController | Imagen de portada de artículo. |

El procesamiento de archivos mantiene separadas las responsabilidades de recepción, validación, almacenamiento y persistencia de metadatos.

```mermaid
flowchart TD
    A["Solicitud multipart/form-data"] --> B["Guards"]
    B --> C["FileInterceptor"]
    C --> D["UploadedFile y validaciones"]
    D --> E["Controller"]
    E --> F["Service del dominio"]
    F --> G["FilesService"]
    G --> H["ImagesStorage"]
    H --> I["Sistema de archivos"]
    G --> J[("PostgreSQL: metadatos")]
```

El diagrama representa conceptualmente el procesamiento de una solicitud de carga de imágenes.

La configuración de almacenamiento y acceso a archivos estáticos se documenta en [[Módulos y Dominios]] y [[Servicios de la API]].

---

## 7. Excepciones personalizadas

Las excepciones personalizadas representan situaciones específicas de los dominios de BuenOrigen.

Permiten identificar errores de negocio y centralizar su transformación en respuestas HTTP mediante los filtros correspondientes.

La aplicación dispone de 25 excepciones personalizadas organizadas en `src/common/errors/`.

### Recursos no encontrados

| Excepción | Recurso |
|---|---|
| `CustomerNotFoundError` | Cliente. |
| `ProducerNotFoundError` | Emprendedor. |
| `ProductNotFoundError` | Producto. |
| `ArticleNotFoundError` | Artículo. |
| `CategoryNotFoundError` | Categoría. |
| `FavoriteNotFoundError` | Favorito. |
| `CartNotFoundError` | Carrito. |
| `CartItemNotFoundError` | Producto del carrito. |
| `AddressNotFoundError` | Dirección. |
| `OrderNotFoundError` | Pedido. |
| `OrderItemNotFoundError` | Producto del pedido. |
| `ReviewNotFoundError` | Valoración. |
| `ReturnNotFoundError` | Devolución. |

Estas excepciones se procesan mediante `ResourceNotFoundFilter`, generando respuestas HTTP 404.

### Conflictos de negocio

| Excepción | Situación |
|---|---|
| `DuplicateEmailError` | Correo electrónico previamente registrado. |
| `FavoriteAlreadyExistsError` | Producto previamente agregado a favoritos. |
| `EmptyCartError` | Carrito sin productos para realizar la operación. |
| `InsufficientStockError` | Stock insuficiente. |
| `InsufficientGreenPointsError` | Puntos Verdes insuficientes. |
| `CheckoutTotalChangedError` | Cambio en los importes de la compra. |
| `InvalidOrderStatusError` | Estado del pedido incompatible con la operación. |
| `ReviewAlreadyExistsError` | Valoración previamente registrada. |
| `ReviewNotAllowedError` | Valoración no permitida según las reglas de negocio. |
| `InvalidReturnError` | Solicitud de devolución incompatible con las reglas de negocio. |
| `InvalidReturnStatusError` | Estado de devolución incompatible con la operación. |
| `InvalidProductError` | Condición del producto incompatible con la operación. |

Estas excepciones se procesan mediante `ConflictFilter`, generando respuestas HTTP 409.

### Excepciones de NestJS

La aplicación también utiliza excepciones proporcionadas por NestJS para gestionar situaciones generales de validación, autenticación, autorización y conflicto.

| Excepción | Código HTTP |
|---|---|
| `BadRequestException` | 400 |
| `UnauthorizedException` | 401 |
| `ForbiddenException` | 403 |
| `ConflictException` | 409 |

Las excepciones se incorporan según las necesidades y reglas de negocio de cada servicio.

---

## 8. Exception Filters

Los filtros de excepciones permiten transformar determinados errores de aplicación y persistencia en respuestas HTTP.

Se encuentran registrados globalmente en `main.ts`.

```typescript
app.useGlobalFilters(
    new ResourceNotFoundFilter(),
    new ConflictFilter(),
);
```

### ResourceNotFoundFilter

Captura las 13 excepciones personalizadas asociadas a recursos no encontrados y genera respuestas HTTP 404.

Estructura de respuesta:

```json
{
    "statusCode": 404,
    "message": "Mensaje de la excepción"
}
```

### ConflictFilter

Captura las 12 excepciones personalizadas de conflicto y errores de consulta de TypeORM mediante `QueryFailedError`.

El filtro identifica determinadas restricciones de unicidad de PostgreSQL mediante el código de error `23505`.

| Restricción | Excepción asociada |
|---|---|
| `users_email_key` | DuplicateEmailError |
| `favorites_pkey` | FavoriteAlreadyExistsError |
| `uq_reviews_customer_product` | ReviewAlreadyExistsError |

Cuando se identifica un conflicto contemplado por el filtro, se genera una respuesta HTTP 409.

```json
{
    "statusCode": 409,
    "message": "Mensaje de la excepción"
}
```

Los errores de base de datos capturados mediante `QueryFailedError` que no corresponden a las restricciones reconocidas generan una respuesta HTTP 500.

```json
{
    "statusCode": 500,
    "message": "Internal server error"
}
```

El código del error de PostgreSQL se registra mediante `Logger`, evitando exponer directamente los detalles internos de la base de datos en la respuesta HTTP.

### Procesamiento de excepciones

```mermaid
flowchart TD
    A["Excepción"] --> B{"Tipo de excepción"}
    B -->|Recurso no encontrado| C["ResourceNotFoundFilter"]
    C --> D["HTTP 404"]

    B -->|Conflicto de dominio| E["ConflictFilter"]
    E --> F["HTTP 409"]

    B -->|QueryFailedError| G["ConflictFilter"]
    G --> H{"¿Restricción reconocida?"}
    H -->|Sí| F
    H -->|No| I["Logger"]
    I --> J["HTTP 500"]

    B -->|Excepción estándar de NestJS| K["Gestión de excepciones de NestJS"]
    K --> L["Respuesta HTTP correspondiente"]
```

### Implementación

- `src/common/filters/resource-not-found.filter.ts`
- `src/common/filters/conflict.filter.ts`

Las excepciones estándar de NestJS pueden incorporar atributos adicionales en sus respuestas, como `error`. Por tanto, no todas las respuestas de error tienen necesariamente una estructura idéntica.

---

## 9. Códigos de respuesta HTTP

| Código | Significado | Aplicación |
|---|---|---|
| 200 | OK | Consultas y operaciones exitosas. |
| 201 | Created | Creación exitosa de recursos y otras operaciones POST. |
| 204 | No Content | Operación exitosa sin cuerpo de respuesta. |
| 400 | Bad Request | Datos o parámetros inválidos. |
| 401 | Unauthorized | Autenticación inválida o inexistente. |
| 403 | Forbidden | Operación no autorizada. |
| 404 | Not Found | Recurso no encontrado. |
| 409 | Conflict | Conflicto con el estado actual del recurso o sus restricciones. |
| 500 | Internal Server Error | Error interno de la aplicación. |

La eliminación de imágenes de productos utiliza explícitamente:

```typescript
@HttpCode(HttpStatus.NO_CONTENT)
```

Los códigos específicos de cada operación se documentan mediante OpenAPI y Swagger.

Consultar [[Endpoints]] y [[OpenAPI y Swagger]].

---

## 10. Configuración global de la aplicación

La inicialización de NestJS se realiza en `src/main.ts`.

| Configuración | Responsabilidad |
|---|---|
| `NestFactory.create(AppModule)` | Crear la aplicación a partir del módulo raíz. |
| `app.enableCors()` | Habilitar solicitudes desde otros orígenes. |
| `app.useGlobalPipes()` | Registrar el pipe global de validación. |
| `app.useGlobalFilters()` | Registrar los filtros globales de excepciones. |
| `SwaggerModule.setup()` | Publicar la documentación Swagger. |
| `app.listen()` | Iniciar el servidor HTTP. |

### CORS

La aplicación habilita Cross-Origin Resource Sharing mediante:

```typescript
app.enableCors();
```

Esta configuración facilita la comunicación con aplicaciones Frontend ejecutadas desde otros orígenes.

La configuración documentada no declara una lista explícita de orígenes autorizados. En un despliegue productivo conviene restringir los orígenes a los clientes Web permitidos.

CORS no reemplaza los mecanismos de autenticación JWT ni las restricciones de autorización de los endpoints.

### Puerto de ejecución

El puerto se configura mediante la variable de entorno `PORT`, utilizando 3000 como valor predeterminado.

```typescript
await app.listen(process.env.PORT ?? 3000);
```

---

## 11. Flujo de procesamiento de solicitudes

El siguiente diagrama representa el flujo conceptual de una solicitud HTTP dirigida a un endpoint de BuenOrigen Backend.

```mermaid
flowchart TD
    A["Frontend / Mobile / Swagger"] --> B["RequestTracingMiddleware"]

    B --> C{"¿Ruta protegida?"}

    C -->|Sí| D["JwtAuthGuard"]
    D --> E["JwtStrategy"]
    E --> F["RolesGuard, cuando corresponde"]

    C -->|No| G["Interceptores, cuando corresponde"]
    F --> G

    G --> H["Pipes y validaciones"]
    H --> I["Controller"]
    I --> J["Service"]
    J --> K["Repository / QueryBuilder / EntityManager"]
    K --> L[("PostgreSQL")]

    L --> K
    K --> J
    J --> M["Transformación a DTO de respuesta"]
    M --> N["Respuesta HTTP"]

    D -. Error .-> R["Gestión de excepciones"]
    E -. Error .-> R
    F -. Error .-> R
    G -. Error .-> R
    H -. Error .-> R
    I -. Error .-> R
    J -. Error .-> R
    K -. Error .-> R

    R --> N
    N --> S["Registro de finalización de solicitud"]
```

Los guards se ejecutan en aquellas rutas que requieren autenticación o autorización.

Los interceptores participan en las operaciones que los requieren, como las solicitudes de carga de imágenes.

Los pipes validan y transforman los datos recibidos antes de ejecutar el método del controller.

Los services incorporan las validaciones de propiedad y reglas de negocio que requieren consultar los recursos persistidos.

El diagrama representa un flujo conceptual y no implica que todos los endpoints utilicen necesariamente todos los componentes.

El acceso directo a archivos estáticos públicos dispone de una configuración diferenciada mediante `ServeStaticModule`.

---

## 12. Componentes implementados

| Componente | Estado |
|---|---|
| RequestTracingMiddleware | Implementado |
| ValidationPipe global | Implementado |
| ParseIntPipe | Implementado |
| ParseUUIDPipe | Implementado |
| CategoryExistsPipe | Implementado |
| JwtAuthGuard | Implementado |
| JwtStrategy | Implementado |
| RolesGuard | Implementado |
| Decorador Roles | Implementado |
| Decorador CurrentUser | Implementado |
| Validación de propiedad de recursos | Implementado |
| FileInterceptor y validación de archivos | Implementado |
| Excepciones personalizadas | Implementado |
| ResourceNotFoundFilter | Implementado |
| ConflictFilter | Implementado |
| Configuración CORS | Implementado |

---

## Referencias

- [[Módulos y Dominios]]
- [[Funcionalidades Backend]]
- [[Servicios de la API]]
- [[Autenticación]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]