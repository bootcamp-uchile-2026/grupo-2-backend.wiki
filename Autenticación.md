# Autenticación

## Funcionalidad

Permite a los usuarios registrados ingresar a BuenOrigen mediante la validación de credenciales y obtener un token para acceder a recursos protegidos. La autenticación utiliza **JSON Web Tokens (JWT)**.

## Objetivo

Validar la identidad del usuario y permitir el acceso a los recursos protegidos de acuerdo con su rol y la propiedad de los recursos solicitados.

## Responsabilidad del Backend

1. Recibir y validar las credenciales.
2. Consultar el usuario asociado al correo electrónico.
3. Comprobar que la cuenta se encuentre activa.
4. Validar la contraseña utilizando **Argon2**.
5. Identificar el rol y, cuando corresponda, el perfil asociado.
6. Generar un JWT firmado al autenticar correctamente al usuario.
7. Entregar la información de identificación prevista en el contrato de respuesta.
8. Rechazar credenciales inválidas y validar los tokens al acceder a recursos protegidos.

## Contrato de API

| Elemento | Contrato |
| --- | --- |
| Endpoint | `POST /auth/login` |
| DTO de entrada | `LoginDto` |
| DTO de salida | `LoginResponseDto` |
| Autenticación para iniciar sesión | No requiere JWT previo |

Consultar [[Endpoints]] y [[DTOs]] para la definición detallada de la operación.

### Ejemplo de solicitud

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

Los valores anteriores son ilustrativos; no corresponden a credenciales reales del proyecto.

## Mecanismo de autenticación

### JSON Web Token

Una vez comprobadas las credenciales, el Backend genera un JWT firmado con información que permite identificar al usuario. Entre sus *claims* se encuentran:

| Atributo | Descripción |
| --- | --- |
| `sub` | Identificador del usuario. |
| `role` | Rol del usuario. |
| `iat` | Instante de emisión del token. |
| `exp` | Instante de expiración. |

**La vigencia configurada es de una hora.** La validez del JWT no sustituye las comprobaciones de autorización propias de cada endpoint.

### Respuesta de autenticación

| Atributo | Descripción |
| --- | --- |
| `access_token` | JWT utilizado para las operaciones protegidas. |
| `user` | Información del usuario autenticado y de su perfil asociado, cuando corresponda. |

El objeto `user` permite identificar el rol y los identificadores de los perfiles pertinentes. Ni la contraseña ni su hash deben devolverse al cliente.

### Uso del token

```http
Authorization: Bearer <access_token>
```

La autenticación de las solicitudes posteriores se gestiona mediante `JwtAuthGuard` y `JwtStrategy`.

## Roles de usuario

| Rol | Perfil | Acceso general |
| --- | --- | --- |
| `CUSTOMER` | Cliente | Perfil, direcciones, carrito, compras, devoluciones, valoraciones y Puntos Verdes, según los permisos establecidos. |
| `PRODUCER` | Emprendedor | Administración de productos propios, consultas de ventas y operaciones de preparación de pedidos autorizadas. |
| `ADMIN` | Administrador | Operaciones administrativas, despacho o entrega de pedidos, devoluciones y consultas globales autorizadas. |

La autorización se realiza mediante `RolesGuard` y `@Roles()`, junto con validaciones específicas de **propiedad del recurso** en los servicios correspondientes. Un rol autorizado no concede acceso indiscriminado a los datos de otros usuarios.

## Reglas de negocio

- El correo electrónico identifica a un usuario registrado.
- La cuenta debe estar activa para iniciar sesión.
- Las contraseñas se almacenan como hashes de **Argon2**, nunca en texto plano.
- Las credenciales válidas permiten emitir un JWT firmado.
- Los tokens inexistentes, inválidos o expirados no autorizan el acceso a operaciones protegidas.
- Los roles y las comprobaciones de propiedad restringen el acceso a los recursos.
- Los visitantes pueden consultar las operaciones públicas del catálogo.
- **No existe compra como invitado:** las operaciones de carrito y compra requieren autenticación de un cliente registrado.
- Las variables sensibles utilizadas para firmar los JWT deben mantenerse fuera del repositorio y de las imágenes Docker.

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `201 Created` | Respuesta exitosa de `POST /auth/login`, de acuerdo con el contrato documentado. |
| `400 Bad Request` | DTO de entrada inválido. |
| `401 Unauthorized` | Credenciales inválidas, cuenta no autorizada para autenticarse o token inválido/expirado al acceder a un recurso protegido. |
| `403 Forbidden` | Token válido, pero sin permisos para una operación protegida. |

**Nota:** `403 Forbidden` corresponde a la autorización sobre recursos protegidos, no a la comprobación inicial de contraseña. Los códigos indicados deben contrastarse con el Swagger generado por la versión desplegada al ejecutar pruebas.

## Flujo de autenticación

```mermaid
flowchart TD
    A[Cuenta de Usuario] --> B[Ingresar credenciales]
    B --> C[POST /auth/login]
    C --> D[Validar LoginDto]
    D --> E{Datos validos}
    E -->|No| F[HTTP 400]
    E -->|Si| G[Consultar usuario]
    G --> H{Cuenta activa y credenciales validas}
    H -->|No| I[HTTP 401]
    H -->|Si| J[Generar JWT]
    J --> K[LoginResponseDto]
    K --> L[Usuario autenticado]
    L --> M{Rol}
    M -->|CUSTOMER| N[Cuenta de Cliente]
    M -->|PRODUCER| O[Cuenta de Emprendedor]
    M -->|ADMIN| P[Administracion]
    N --> Q[Solicitudes con Bearer Token]
    O --> Q
    P --> Q
    Q --> R[JwtAuthGuard]
    R --> S[RolesGuard]
    S --> T[Validaciones de propiedad]
    T --> U[Recurso autorizado]
```

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `AuthModule` | Organización del dominio de autenticación. |
| `AuthController` | Recepción de solicitudes de inicio de sesión. |
| `AuthService` | Comprobación de credenciales y emisión de JWT. |
| `JwtStrategy` | Validación de tokens. |
| `JwtAuthGuard` | Protección de endpoints autenticados. |
| `RolesGuard` | Control de roles permitidos. |
| `@Roles()` | Declaración de roles admitidos. |
| `CurrentUser` | Obtención de la identidad del usuario autenticado. |
| `LoginDto` | Validación de credenciales de entrada. |
| `LoginResponseDto` | Contrato de respuesta. |
| `UserEntity` | Persistencia de usuarios en PostgreSQL. |

## Estado de implementación

| Funcionalidad | Estado documentado |
| --- | --- |
| Inicio de sesión y validación de credenciales | Implementado |
| Hashing con Argon2 | Implementado |
| Restricción de cuentas inactivas | Implementado |
| Emisión de JWT y expiración configurada | Implementado |
| Autenticación mediante Bearer Token | Implementado |
| Autorización por roles y validación de propiedad | Implementado |
| Documentación en Swagger | Implementado |

Los estados reflejan la implementación documentada del Hito 3; no representan una nueva ejecución de pruebas en esta revisión de la Wiki.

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
