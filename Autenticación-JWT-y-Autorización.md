# Autenticación JWT y Autorización

## Funcionalidad

BuenOrigen Backend protege las operaciones privadas mediante **JSON Web Tokens (JWT)**, autorización basada en roles y validaciones de propiedad sobre los recursos solicitados.

Esta página describe los mecanismos transversales de seguridad. El inicio de sesión desde la perspectiva del usuario se documenta en [[Autenticación]].

---

## Objetivo

Garantizar que las solicitudes a recursos protegidos procedan de usuarios autenticados y que cada usuario ejecute únicamente las operaciones que correspondan a su rol y a los recursos sobre los cuales posee autorización.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Validar las credenciales recibidas en el inicio de sesión.
2. Comprobar que la cuenta esté activa.
3. Comparar las contraseñas con los hashes almacenados mediante Argon2.
4. Generar JWT firmados con vigencia de una hora.
5. Validar los tokens enviados en operaciones protegidas.
6. Verificar los roles permitidos para cada operación.
7. Identificar al usuario autenticado en los controllers y services.
8. Comprobar la propiedad de perfiles, pedidos, productos y otros recursos privados.
9. Rechazar accesos no autenticados o no autorizados.
10. Evitar la exposición de credenciales y hashes en las respuestas.

---

## Contrato de API

### Inicio de sesión

| Método | Endpoint | Acceso | DTOs |
|---|---|---|---|
| POST | `/auth/login` | Público | `LoginDto`, `LoginResponseDto` |

Ejemplo ilustrativo:

```http
POST /auth/login
Content-Type: application/json
```

```json
{
  "email": "cliente@ejemplo.cl",
  "password": "CONTRASENA_DE_EJEMPLO"
}
```

La respuesta exitosa proporciona un `access_token` y un objeto `user` con la información necesaria para identificar la cuenta y su perfil asociado. El endpoint de autenticación responde `201 Created` según el contrato documentado.

### Acceso a recursos protegidos

```http
Authorization: Bearer <access_token>
```

El token se utiliza para acceder a operaciones privadas, por ejemplo:

```http
GET /customers/6/cart
Authorization: Bearer <access_token>
```

El identificador de la URL es ilustrativo. La autorización no depende únicamente de conocer ese identificador.

Las rutas y DTOs específicos se encuentran en [[Endpoints]] y [[DTOs]].

---

## JSON Web Token

Un JWT firmado permite validar la autenticación sin reenviar correo y contraseña en cada solicitud.

| Claim | Responsabilidad |
|---|---|
| `sub` | Identificar al usuario autenticado. |
| `role` | Informar el rol asignado al usuario. |
| `iat` | Registrar el instante de emisión. |
| `exp` | Determinar el instante de expiración. |

**Vigencia configurada:** una hora.

La firma permite detectar tokens modificados. La expiración impide aceptar un token fuera de su período de validez. **La codificación del contenido del JWT no equivale a cifrado:** no deben almacenarse contraseñas ni secretos en su payload.

### Obtención del token

```mermaid
flowchart TD
    A[Usuario registrado] --> B[POST /auth/login]
    B --> C[Validar LoginDto]
    C --> D{Datos validos}
    D -->|No| E[HTTP 400]
    D -->|Si| F[Buscar usuario activo]
    F --> G[Verificar password con Argon2]
    G --> H{Credenciales validas}
    H -->|No| I[HTTP 401]
    H -->|Si| J[Emitir JWT firmado]
    J --> K[LoginResponseDto]
    K --> L[Cliente conserva access_token]
```

---

## Roles de usuario

| Rol | Alcance general |
|---|---|
| `CUSTOMER` | Datos personales propios, direcciones, carrito, pedidos, devoluciones, valoraciones y Puntos Verdes. |
| `PRODUCER` | Administración de productos propios, preparación de elementos de pedidos, ventas y estadísticas propias. |
| `ADMIN` | Operaciones administrativas asignadas por los controllers, como gestión general de pedidos y devoluciones. |

La autorización se implementa mediante `RolesGuard` y el decorador `@Roles()` en los endpoints que exigen un rol específico.

**Un rol no concede acceso indiscriminado** a todos los recursos de ese tipo. Por ejemplo, dos clientes con rol `CUSTOMER` no pueden consultar mutuamente sus carritos.

---

## Guards, estrategia y decoradores

| Componente | Responsabilidad |
|---|---|
| `AuthModule` | Organización de los servicios y dependencias de autenticación. |
| `AuthController` | Exposición de `/auth/login`. |
| `AuthService` | Verificación de credenciales y emisión del token. |
| `JwtStrategy` | Extracción y validación del token presentado por el cliente. |
| `JwtAuthGuard` | Protección de rutas que requieren autenticación. |
| `RolesGuard` | Restricción de operaciones por rol. |
| `@Roles()` | Declaración de los roles admitidos. |
| `@CurrentUser()` | Acceso a la identidad del usuario ya autenticado. |

Estos componentes se complementan con verificaciones de propiedad implementadas en los services de los dominios respectivos.

### Validación de propiedad

Para una operación privada que recibe `customerId`, `producerId`, `productId` u `orderId`, el Backend no considera suficiente que el identificador exista. Debe verificar que el recurso esté dentro del alcance autorizado para el usuario autenticado.

Ejemplos:

- Un cliente únicamente consulta o modifica su propio carrito, direcciones, perfil y pedidos.
- Un emprendedor únicamente administra sus productos y prepara sus elementos de pedido.
- El acceso a estadísticas comerciales del emprendedor requiere autorización sobre el perfil correspondiente.
- La gestión administrativa de devoluciones está reservada al rol autorizado, no al cliente que las solicitó.

### Flujo de una solicitud protegida

```mermaid
flowchart TD
    A[Solicitud HTTP con Bearer Token] --> B[JwtAuthGuard]
    B --> C{Token valido y vigente}
    C -->|No| D[HTTP 401]
    C -->|Si| E[Usuario autenticado]
    E --> F[RolesGuard]
    F --> G{Rol permitido}
    G -->|No| H[HTTP 403]
    G -->|Si| I[Controller y Service]
    I --> J{Propiedad y reglas autorizadas}
    J -->|No| K[HTTP 403 o 404 segun contrato]
    J -->|Si| L[Operacion sobre recurso]
    L --> M[Respuesta HTTP]
```

---

## Validación de solicitudes

En `main.ts` se configura un `ValidationPipe` global:

```typescript
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
  }),
);
```

El pipe permite verificar los DTOs de entrada, rechazar atributos no contemplados y transformar datos conforme a sus validadores. Las rutas con identificadores numéricos utilizan mecanismos como `ParseIntPipe`.

La validación estructural de un DTO y la comprobación de permisos son responsabilidades diferentes: **un cuerpo válido no convierte una operación en autorizada**.

---

## Contraseñas y credenciales

- Las contraseñas se almacenan mediante hashing con Argon2, no en texto plano.
- La respuesta de inicio de sesión no expone contraseñas ni hashes.
- Un usuario inactivo no puede iniciar sesión.
- Las credenciales incorrectas no generan un JWT.
- La clave utilizada para firmar JWT debe configurarse mediante variables de entorno y no publicarse en Git.
- Los archivos `.env` reales y otros secretos del despliegue no deben incorporarse al repositorio.

---

## Respuestas HTTP

| Código | Situación |
|---|---|
| `201 Created` | Inicio de sesión exitoso mediante `POST /auth/login`. |
| `400 Bad Request` | Solicitud con formato o validación inválida. |
| `401 Unauthorized` | Credenciales incorrectas; token ausente, inválido o expirado. |
| `403 Forbidden` | Usuario autenticado sin rol o autorización suficiente. |
| `404 Not Found` | Recurso no encontrado dentro del alcance definido por el endpoint, cuando corresponde. |

La respuesta concreta depende del controller y de los filtros de excepciones del dominio. Consultar [[Endpoints]] y [[Componentes Transversales]].

---

## Seguridad y trazabilidad

El `RequestTracingMiddleware` incorpora un identificador `x-request-id` y registra información operativa de solicitudes HTTP.

El middleware registra los **nombres de los atributos** del cuerpo y no sus valores, para evitar incorporar contraseñas o tokens en los logs. Deben evitarse credenciales y datos sensibles en los parámetros de URL.

Este mecanismo se describe en [[Componentes Transversales]].

---

## Pruebas de autenticación y autorización

| Escenario | Resultado esperado |
|---|---|
| Inicio de sesión con credenciales válidas | `201`, `access_token` y datos de usuario. |
| Contraseña incorrecta | `401`. |
| Cuenta inactiva | Solicitud rechazada. |
| Endpoint protegido sin token | `401`. |
| Token expirado o manipulado | `401`. |
| Usuario con rol incompatible | `403`. |
| Acceso a recurso privado de otro usuario | Rechazo según el contrato del endpoint. |

**Estado de evidencia:** en el desarrollo se registraron pruebas de login válido e inválido, cuentas desactivadas y uso de JWT. La comprobación específica de rechazo de tokens modificados o expirados figuraba como tarea aún por completar en el seguimiento anterior; no debe darse por ejecutada sin su evidencia correspondiente.

---

## Estado de implementación

| Funcionalidad | Estado |
|---|---|
| Inicio de sesión con JWT | Implementado |
| Hashing mediante Argon2 | Implementado |
| Restricción de usuarios inactivos | Implementado |
| Vigencia de JWT de una hora | Configurado |
| `JwtAuthGuard` y `JwtStrategy` | Implementado |
| Autorización mediante roles | Implementado |
| Validaciones de propiedad | Implementado en los dominios correspondientes |
| Documentación de seguridad en Swagger | Implementado |
| Prueba específica documentada de JWT modificado y expirado | Evidencia pendiente de confirmar |
| Autenticación con Google | No implementada; no requerida para el Hito 3 |

---

## Referencias

- [[Autenticación]]
- [[Registro de Usuario]]
- [[Perfil de Usuario]]
- [[Perfil del Emprendedor]]
- [[Componentes Transversales]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Pruebas del Backend]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
