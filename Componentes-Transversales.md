# Componentes Transversales

BuenOrigen Backend incorpora componentes transversales que centralizan responsabilidades comunes a los distintos módulos de la aplicación, permitiendo mantener criterios consistentes de validación, seguridad, trazabilidad y gestión de errores.

Estos componentes se encuentran principalmente en `src/common` y se integran mediante la configuración de NestJS.

---

## 1. Organización de componentes

| Directorio | Responsabilidad |
| --- | --- |
| `src/common/middleware` | Trazabilidad de solicitudes HTTP. |
| `src/common/guards` | Autenticación y autorización. |
| `src/common/decorators` | Decoradores personalizados. |
| `src/common/errors` | Excepciones personalizadas de dominio. |
| `src/common/filters` | Gestión de excepciones y respuestas HTTP. |

La configuración global de la aplicación se realiza principalmente en `main.ts` y `app.module.ts`.

---

## 2. Middleware y trazabilidad HTTP

### RequestTracingMiddleware

El middleware permite identificar y registrar las solicitudes HTTP procesadas por la aplicación.

Se encuentra configurado para todas las rutas mediante `MiddlewareConsumer` en `AppModule`.

Por cada solicitud se genera un identificador único mediante `randomUUID()`, que se incorpora a la cabecera `x-request-id` de la solicitud y de la respuesta.

### Información registrada

| Atributo | Descripción |
| --- | --- |
| `requestId` | Identificador único de la solicitud. |
| `method` | Método HTTP utilizado. |
| `url` | URL original de la solicitud. |
| `body` | Nombres de los atributos del cuerpo de la solicitud. |
| `statusCode` | Código HTTP de respuesta. |
| `durationMs` | Duración del procesamiento en milisegundos. |
| `timestamp` | Fecha y hora de finalización de la solicitud. |

El registro se realiza cuando finaliza la respuesta HTTP.

Para evitar registrar directamente contraseñas, tokens u otros datos sensibles contenidos en el body, el middleware registra los nombres de sus atributos y no sus valores.

La URL original se registra íntegramente, por lo que no deben enviarse credenciales mediante parámetros de consulta.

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
| --- | --- |
| `whitelist` | Restringe los atributos a aquellos contemplados por los validadores del DTO. |
| `forbidNonWhitelisted` | Rechaza solicitudes que contienen atributos no permitidos. |
| `transform` | Permite transformar los datos recibidos conforme al contrato y la configuración de los DTOs. |

Las solicitudes que no cumplen las restricciones de entrada generan respuestas HTTP 400.

### ParseIntPipe

Se utiliza en parámetros de ruta que deben representar identificadores numéricos.

```typescript
@Param('customerId', ParseIntPipe) customerId: number
```

Este pipe transforma el parámetro recibido en un número entero y rechaza valores inválidos.

Las restricciones adicionales, como exigir identificadores positivos, se complementan mediante validaciones en los DTOs o Services.

### Validaciones de negocio

Las validaciones que requieren consultar información persistida o comprobar reglas del dominio se realizan en los servicios correspondientes.

| Dominio | Validaciones principales |
| --- | --- |
| Usuarios | Unicidad del correo electrónico y estado activo. |
| Clientes | Existencia y propiedad del perfil. |
| Emprendedores | Existencia, estado activo y propiedad del perfil. |
| Productos | Existencia, estado activo y disponibilidad. |
| Categorías | Existencia de categorías. |
| Favoritos | Existencia de productos y asociaciones no duplicadas. |
| Direcciones | Existencia y propiedad de las direcciones. |
| Carrito | Stock disponible y máximo de tres unidades del mismo producto. |
| Pedidos | Disponibilidad, propiedad y transiciones de estado permitidas. |
| Puntos verdes | Saldo disponible y límite de canje del 20% del subtotal de productos. |
| Valoraciones | Compra entregada, calificación entre una y cinco estrellas y valoración única por cliente y producto. |
| Devoluciones | Propiedad del pedido, estado entregado, cantidades disponibles para devolución y transiciones permitidas. |
| Estadísticas | Propiedad de los recursos y períodos de consulta permitidos. |

Las declaraciones de OpenAPI y Swagger documentan los contratos, pero no reemplazan las validaciones ejecutadas por la aplicación.

Para más información, consultar [[DTOs]] y [[Endpoints]].

---

## 4. Guards y control de acceso

BuenOrigen utiliza autenticación mediante JSON Web Tokens (JWT) y autorización basada en roles.

### JwtAuthGuard

Permite proteger endpoints mediante la estrategia de autenticación JWT.

```typescript
@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {}
```

Se integra con Passport y con la estrategia JWT definida en el módulo de autenticación.

Las operaciones protegidas requieren un token válido enviado mediante la cabecera:

```http
Authorization: Bearer <token>
```

Las solicitudes sin autenticación válida generan una respuesta HTTP 401.

### RolesGuard

Controla el acceso a las operaciones según los roles autorizados.

Los roles definidos en el modelo de usuarios son:

| Rol | Descripción |
| --- | --- |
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

| Perfil | Operaciones |
| --- | --- |
| Visitante | Consultas públicas del catálogo, categorías, emprendedores, artículos y valoraciones. |
| Cliente | Gestión de perfil, direcciones, carrito, favoritos, compras, devoluciones, valoraciones y puntos verdes. |
| Emprendedor | Consulta de ventas, preparación de productos asociados a pedidos e indicadores propios. |
| Administrador | Gestión de estados de pedidos, procesamiento de devoluciones y consulta de estadísticas generales. |

La autorización basada en roles se complementa con validaciones de propiedad en los servicios.

Disponer del rol requerido no implica tener acceso a todos los recursos asociados a ese rol.

### Implementación

- `src/common/guards/jwt-auth/jwt-auth.guard.ts`
- `src/common/guards/roles/roles.guard.ts`

Para más información, consultar [[Autenticación]].

---

## 5. Decoradores personalizados

Los decoradores personalizados permiten reutilizar mecanismos relacionados con la autorización y la identificación del usuario autenticado.

### Roles

Permite declarar los roles autorizados para acceder a una operación.

```typescript
@Roles(UserRole.ADMIN)
```

Los roles se almacenan como metadatos mediante `SetMetadata()` y son recuperados posteriormente por `RolesGuard`.

Pueden definirse a nivel de Controller o de método.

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

Esta validación permite restringir el acceso a los recursos propios de cada usuario.

### Implementación

- `src/common/decorators/roles.decorator.ts`
- `src/common/decorators/current-user.decorator.ts`

---

## 6. Excepciones personalizadas

Las excepciones personalizadas representan situaciones específicas de los dominios de BuenOrigen.

Permiten identificar errores de negocio sin incorporar directamente la construcción de respuestas HTTP en cada operación del Service.

### Recursos no encontrados

Entre las excepciones personalizadas utilizadas por la aplicación se encuentran:

| Excepción | Dominio |
| --- | --- |
| `CustomerNotFoundError` | Clientes |
| `ProducerNotFoundError` | Emprendedores |
| `ProductNotFoundError` | Productos |
| `ArticleNotFoundError` | Artículos |
| `CategoryNotFoundError` | Categorías |
| `FavoriteNotFoundError` | Favoritos |
| `CartNotFoundError` | Carrito |
| `CartItemNotFoundError` | Productos del carrito |
| `AddressNotFoundError` | Direcciones |

Los dominios de pedidos, valoraciones y devoluciones también incorporan mecanismos de gestión de recursos no encontrados.

Las excepciones personalizadas registradas para este propósito se procesan mediante `ResourceNotFoundFilter`.

### Conflictos de negocio

Entre las excepciones personalizadas de conflicto se encuentran:

| Excepción | Situación |
| --- | --- |
| `DuplicateEmailError` | Correo electrónico previamente registrado. |
| `FavoriteAlreadyExistsError` | Producto previamente agregado a favoritos. |

Los servicios también gestionan conflictos asociados a las siguientes situaciones:

- Stock insuficiente.
- Cantidades de productos no permitidas.
- Saldo de puntos verdes insuficiente.
- Transiciones de estado inválidas.
- Valoraciones duplicadas.
- Valoraciones de productos cuya compra no ha sido entregada.
- Solicitudes de devolución que exceden las cantidades disponibles.
- Procesamiento de devoluciones en estados no permitidos.

Las excepciones personalizadas registradas como conflictos se procesan mediante `ConflictFilter`.

### Excepciones de NestJS

La aplicación también utiliza excepciones proporcionadas por NestJS para situaciones generales de validación, autenticación, autorización y conflicto.

| Excepción | Código HTTP |
| --- | --- |
| `BadRequestException` | 400 |
| `UnauthorizedException` | 401 |
| `ForbiddenException` | 403 |
| `ConflictException` | 409 |

Las excepciones se incorporan según las necesidades y reglas de negocio de cada servicio.

---

## 7. Exception Filters

Los filtros de excepciones permiten transformar determinados errores de aplicación y persistencia en respuestas HTTP.

Se encuentran registrados globalmente en `main.ts`.

```typescript
app.useGlobalFilters(
    new ResourceNotFoundFilter(),
    new ConflictFilter(),
);
```

### ResourceNotFoundFilter

Captura las excepciones personalizadas asociadas a recursos no encontrados y genera respuestas HTTP 404.

Estructura de respuesta:

```json
{
    "statusCode": 404,
    "message": "Mensaje de la excepción"
}
```

### ConflictFilter

Captura excepciones personalizadas de conflicto y errores de consulta de TypeORM mediante `QueryFailedError`.

También permite identificar determinadas restricciones de unicidad de PostgreSQL.

| Código PostgreSQL | Restricción | Situación |
| --- | --- | --- |
| `23505` | `users_email_key` | Correo electrónico duplicado. |
| `23505` | `favorites_pkey` | Asociación de favorito duplicada. |
| `23505` | `uq_reviews_customer_product` | Valoración duplicada para un mismo cliente y producto. |

Cuando se identifica un conflicto contemplado por el filtro, se genera una respuesta HTTP 409.

```json
{
    "statusCode": 409,
    "message": "Mensaje de la excepción"
}
```

Los errores de base de datos que no son reconocidos por el filtro generan una respuesta HTTP 500.

```json
{
    "statusCode": 500,
    "message": "Internal server error"
}
```

El código del error de PostgreSQL se registra mediante `Logger`, evitando exponer directamente los detalles internos de la base de datos en la respuesta HTTP.

### Implementación

- `src/common/filters/resource-not-found.filter.ts`
- `src/common/filters/conflict.filter.ts`

Las excepciones estándar de NestJS pueden incorporar atributos adicionales en sus respuestas, como `error`. Por tanto, no todas las respuestas de error tienen necesariamente una estructura idéntica.

---

## 8. Códigos de respuesta HTTP

| Código | Significado | Aplicación |
| --- | --- | --- |
| 200 | OK | Consultas y operaciones exitosas. |
| 201 | Created | Creación exitosa de recursos y otras operaciones POST. |
| 400 | Bad Request | Datos o parámetros inválidos. |
| 401 | Unauthorized | Autenticación inválida o inexistente. |
| 403 | Forbidden | Operación no autorizada. |
| 404 | Not Found | Recurso no encontrado. |
| 409 | Conflict | Conflicto con el estado actual del recurso o sus restricciones. |
| 500 | Internal Server Error | Error interno de la aplicación. |

Los códigos específicos de cada operación se documentan mediante OpenAPI y Swagger.

---

## 9. Flujo de procesamiento de solicitudes

El siguiente diagrama representa el flujo conceptual de una solicitud HTTP en BuenOrigen Backend.

```mermaid
flowchart TD
    A[Cliente Web o Mobile] --> B[RequestTracingMiddleware]

    B --> C{Ruta protegida}

    C -->|Si| D[JwtAuthGuard]
    D --> E[RolesGuard]
    E --> F[Pipes y validaciones]

    C -->|No| F

    F --> G[Controller]
    G --> H[Service]
    H --> I[Repository o EntityManager]
    I --> J[(PostgreSQL)]

    J --> I
    I --> H
    H --> K[Transformacion a DTO de respuesta]
    K --> G
    G --> L[Respuesta HTTP]

    D -. Error .-> M[Gestion de excepciones]
    E -. Error .-> M
    F -. Error .-> M
    G -. Error .-> M
    H -. Error .-> M
    I -. Error .-> M

    M --> L
```

Los Guards se ejecutan en aquellas rutas que requieren autenticación o autorización. Las operaciones públicas pueden acceder directamente a la etapa de validación.

Los servicios incorporan las validaciones de propiedad y reglas de negocio que requieren consultar los recursos persistidos.

La lógica de negocio permanece en los Services y los mecanismos transversales permiten mantener responsabilidades comunes centralizadas.

---

## 10. Estado de implementación

| Componente | Estado |
| --- | --- |
| Middleware de trazabilidad | Implementado |
| ValidationPipe global | Implementado |
| ParseIntPipe | Implementado |
| Autenticación JWT | Implementado |
| Autorización por roles | Implementado |
| Decorador Roles | Implementado |
| Decorador CurrentUser | Implementado |
| Validación de propiedad de recursos | Implementado |
| Excepciones personalizadas | Implementado |
| ResourceNotFoundFilter | Implementado |
| ConflictFilter | Implementado |
| Autorización de carrito y direcciones | Implementado |
| Autorización de favoritos | Implementado |
| Autorización de pedidos | Implementado |
| Autorización de valoraciones | Implementado |
| Autorización de devoluciones | Implementado |
| Autorización de estadísticas privadas | Implementado |

Los componentes transversales permiten reutilizar mecanismos de autenticación, autorización, validación y gestión de errores en los distintos dominios de BuenOrigen Backend.

---

## Referencias

- [[Módulos y Dominios]]
- [[Funcionalidades Backend]]
- [[Servicios de la API]]
- [[Autenticación]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Flujo de Git]]