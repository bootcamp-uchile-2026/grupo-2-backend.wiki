# Autenticación

## Funcionalidad

Permite a los usuarios registrados ingresar a la plataforma mediante la validación de sus credenciales y obtener un token de autenticación para acceder a los recursos protegidos de BuenOrigen.

La autenticación se realiza mediante JSON Web Tokens (JWT).

---

## Objetivo

Validar la identidad del usuario y proporcionar un mecanismo de autenticación que permita acceder a los recursos protegidos de acuerdo con su rol y la propiedad de los recursos solicitados.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Recibir las credenciales ingresadas por el usuario.
2. Validar la estructura de los datos recibidos.
3. Consultar el usuario correspondiente al correo electrónico proporcionado.
4. Verificar que el usuario se encuentre activo.
5. Validar la contraseña mediante Argon2.
6. Identificar el rol y el perfil asociado al usuario.
7. Generar un token JWT cuando las credenciales sean válidas.
8. Entregar la información necesaria para identificar al usuario autenticado.
9. Rechazar las solicitudes de autenticación inválidas.
10. Verificar el token en las solicitudes posteriores a recursos protegidos.

---

## Contrato de API

**Endpoint asociado:**

[POST /auth/login](Endpoints#post-authlogin)

**DTO de entrada:**

[LoginDto](DTOs#logindto)

**DTO de salida:**

[LoginResponseDto](DTOs#loginresponsedto)

La definición completa del método HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Mecanismo de autenticación

### JSON Web Token (JWT)

Cuando las credenciales son válidas, el Backend genera un token JWT firmado.

El token contiene información que permite identificar al usuario autenticado.

| Atributo | Descripción |
| --- | --- |
| `sub` | Identificador del usuario. |
| `role` | Rol del usuario. |
| `iat` | Fecha y hora de emisión del token. |
| `exp` | Fecha y hora de expiración del token. |

El token tiene una vigencia de una hora.

### Respuesta de autenticación

La respuesta de inicio de sesión contiene dos componentes principales:

| Atributo | Descripción |
| --- | --- |
| `access_token` | Token JWT utilizado para acceder a recursos protegidos. |
| `user` | Información del usuario autenticado y de su perfil asociado. |

El objeto `user` permite identificar al usuario, su rol y los identificadores correspondientes a su perfil de cliente o emprendedor, cuando corresponda.

Las contraseñas y sus hashes no se incluyen en la respuesta.

### Uso del token

Para acceder a un endpoint protegido, el cliente debe incorporar el token en la cabecera HTTP `Authorization`.

```http
Authorization: Bearer <access_token>
```

El Backend valida el token mediante `JwtAuthGuard` y la estrategia de autenticación JWT.

---

## Roles de usuario

BuenOrigen contempla tres roles de usuario.

| Rol | Perfil | Acceso general |
| --- | --- | --- |
| `CUSTOMER` | Cliente | Perfil, direcciones, carrito, favoritos, compras, devoluciones, valoraciones y puntos verdes. |
| `PRODUCER` | Emprendedor | Consultas de ventas, preparación de productos e indicadores propios. |
| `ADMIN` | Administrador | Operaciones administrativas, gestión de pedidos, devoluciones y estadísticas generales. |

La autorización basada en roles se realiza mediante `RolesGuard` y el decorador `@Roles()`.

Las operaciones que requieren acceder a información privada incorporan validaciones adicionales de propiedad en los servicios correspondientes.

Por lo tanto, disponer de un rol determinado no implica tener acceso a todos los recursos asociados a dicho rol.

---

## Reglas de negocio

- El correo electrónico debe identificar a un único usuario registrado.
- Las credenciales deben corresponder a un usuario válido.
- Los usuarios inactivos no podrán autenticarse.
- Las contraseñas se almacenan mediante hashing con Argon2.
- Las contraseñas no se almacenan en texto plano.
- Las credenciales válidas permiten generar un token JWT.
- Los recursos protegidos requieren un token válido.
- Los tokens expirados o inválidos son rechazados.
- Las operaciones protegidas requieren los roles correspondientes.
- Cada usuario podrá acceder únicamente a los recursos autorizados.
- Los visitantes podrán consultar los recursos públicos del catálogo.
- Las compras requieren autenticación de un cliente registrado.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `201 Created` | Autenticación exitosa y generación del token JWT. |
| `400 Bad Request` | Datos de entrada inválidos. |
| `401 Unauthorized` | Credenciales inválidas o autenticación no válida. |
| `403 Forbidden` | Acceso a una operación para la cual el usuario no dispone de autorización. |

El código HTTP 403 corresponde a las validaciones de autorización realizadas al acceder a recursos protegidos.

---

## Relación con la página de Cuenta de Usuario

```mermaid
flowchart TD
    A[Cuenta de Usuario] --> B[Ingresar credenciales]
    B --> C[POST /auth/login]
    C --> D[Validacion LoginDto]

    D --> E{Datos validos}

    E -->|No| F[HTTP 400]
    E -->|Si| G[Consultar usuario]

    G --> H{Usuario activo y credenciales validas}

    H -->|No| I[HTTP 401]
    H -->|Si| J[Generar JWT]

    J --> K[LoginResponseDto]
    K --> L[Usuario autenticado]

    L --> M{Rol del usuario}

    M -->|CUSTOMER| N[Cuenta de Cliente]
    M -->|PRODUCER| O[Cuenta de Emprendedor]
    M -->|ADMIN| P[Administracion de la Plataforma]

    N --> Q[Solicitudes con Bearer Token]
    O --> Q
    P --> Q

    Q --> R[JwtAuthGuard]
    R --> S[RolesGuard]
    S --> T[Validaciones de propiedad]
    T --> U[Recurso autorizado]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `AuthModule` | Organización de los componentes de autenticación. |
| `AuthController` | Recepción de solicitudes de inicio de sesión. |
| `AuthService` | Validación de credenciales y generación del token JWT. |
| `JwtStrategy` | Validación de tokens JWT en solicitudes protegidas. |
| `JwtAuthGuard` | Control de autenticación. |
| `RolesGuard` | Control de acceso mediante roles. |
| `Roles` | Declaración de roles autorizados. |
| `CurrentUser` | Obtención de la información del usuario autenticado. |
| `LoginDto` | Validación de credenciales de entrada. |
| `LoginResponseDto` | Contrato de respuesta de autenticación. |
| `UserEntity` | Representación persistente de los usuarios. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Inicio de sesión | Implementado |
| Validación de credenciales | Implementado |
| Hashing mediante Argon2 | Implementado |
| Validación de usuarios activos | Implementado |
| Generación de JWT | Implementado |
| Expiración de JWT | Implementado |
| Autenticación mediante Bearer Token | Implementado |
| Autorización mediante roles | Implementado |
| Validación de propiedad de recursos | Implementado |
| Documentación en Swagger | Implementado |

---

## Referencias

- [[Registro de Usuario]]
- [[Perfil de Usuario]]
- [[Perfil del Emprendedor]]
- [[Componentes Transversales]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]