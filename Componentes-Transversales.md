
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

Para evitar registrar directamente contraseñas, tokens u otros datos sensibles contenidos en el body, el middleware registra los nombres de sus atributos y no sus valores. La URL original se registra íntegramente, por lo que no deben enviarse credenciales mediante parámetros de consulta.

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

Entre ellas se encuentran:

- Existencia de clientes, productos, categorías y productores.
- Unicidad del correo electrónico.
- Existencia de productos favoritos.
- Disponibilidad de stock.
- Cantidades permitidas en el carrito.
- Estado activo de los clientes.
- Propiedad de los recursos.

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

El primer guard comprueba la autenticación del usuario y el segundo verifica los permisos requeridos.

### Guards heredados

El código también conserva componentes correspondientes al mecanismo anterior de autorización mediante API Keys.

| Guard | Variable de entorno |
| --- | --- |
| `AdminGuard` | `ADMIN_API_KEY` |
| `CustomerAccessGuard` | `CUSTOMER_API_KEY` |

Ambos comprueban el valor de la cabecera `x-api-key` y generan una respuesta HTTP 403 cuando la clave no es válida.

Estos componentes corresponden a una etapa anterior del desarrollo. Su permanencia en el código no implica que constituyan el mecanismo de autorización de los endpoints protegidos mediante JWT.

### Implementación

- `src/common/guards/jwt-auth/jwt-auth.guard.ts`
- `src/common/guards/roles/roles.guard.ts`
- `src/common/guards/admin-access/admin.guard.ts`
- `src/common/guards/customer-access/customer-access.guard.ts`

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
@CurrentUser() user: {
    id: number;
    role: UserRole;
}
```

Esta información permite identificar al usuario que ejecuta una operación y aplicar las validaciones de propiedad correspondientes.

El identificador del usuario autenticado no necesariamente coincide con el identificador de su perfil de cliente o emprendedor.

La validación de propiedad de los recursos se complementa mediante los servicios de cada dominio.

### Implementación

- `src/common/decorators/roles.decorator.ts`
- `src/common/decorators/current-user.decorator.ts`

---

## 6. Excepciones personalizadas

Las excepciones personalizadas representan situaciones específicas de los dominios de BuenOrigen.

Permiten identificar errores de negocio sin incorporar directamente la construcción de respuestas HTTP en cada operación del Service.

### Recursos no encontrados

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

Estas excepciones se procesan mediante `ResourceNotFoundFilter`.

### Conflictos de negocio

| Excepción | Situación |
| --- | --- |
| `DuplicateEmailError` | Correo electrónico previamente registrado. |
| `FavoriteAlreadyExistsError` | Producto previamente agregado a favoritos. |

Estas excepciones se procesan mediante `ConflictFilter`.

### Excepciones de NestJS

La aplicación también utiliza excepciones proporcionadas por NestJS para situaciones generales de validación, seguridad y conflicto.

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

| Código PostgreSQL | Restricción | Excepción resultante |
| --- | --- | --- |
| `23505` | `users_email_key` | `DuplicateEmailError` |
| `23505` | `favorites_pkey` | `FavoriteAlreadyExistsError` |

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
| 201 | Created | Creación exitosa de recursos. |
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
| Excepciones personalizadas | Implementado |
| ResourceNotFoundFilter | Implementado |
| ConflictFilter | Implementado |
| Guards mediante API Keys | Componentes heredados |
| Integración JWT en carrito y direcciones | Pendiente de integración mediante Pull Request |
| Ajustes de autorización de favoritos y usuarios activos | Pendiente de integración mediante Pull Request |

Los componentes transversales continuarán ampliándose de acuerdo con los requerimientos de los servicios restantes, particularmente pedidos, puntos verdes, devoluciones, valoraciones y administración.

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
