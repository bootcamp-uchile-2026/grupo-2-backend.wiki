# Perfil de Usuario

## Funcionalidad

Permite al cliente autenticado consultar y actualizar su información personal en **BuenOrigen**, incluida la identificación del perfil y el saldo de Puntos Verdes. La información procede de los registros de `User`, `Customer` y los movimientos de puntos.

## Objetivo

Ofrecer a Frontend y Mobile un contrato seguro para consultar y actualizar el perfil del cliente, comprobando autenticación, rol y propiedad del recurso.

## Responsabilidad del Backend

1. Validar el JWT y el rol `CUSTOMER`.
2. Verificar que el usuario autenticado sea propietario del perfil solicitado.
3. Obtener la información del usuario y cliente desde PostgreSQL.
4. Calcular el saldo de Puntos Verdes desde sus movimientos.
5. Validar los cambios de datos personales y, cuando corresponda, la unicidad del correo.
6. Aplicar Argon2 al cambiar la contraseña.
7. Actualizar únicamente los atributos permitidos.
8. Entregar un DTO que excluya credenciales y hashes.

## Contrato de API

| Método | Endpoint | DTO |
| --- | --- | --- |
| `GET` | `/customers/:customerId` | Respuesta `CustomerResponseDto` |
| `PATCH` | `/customers/:customerId` | Entrada `UpdateCustomerDto`; salida `CustomerResponseDto` |

Ambas operaciones requieren un JWT válido. Consultar [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]].

### Encabezado de autenticación

```http
Authorization: Bearer <access_token>
```

`customerId` identifica un perfil de cliente; **no necesariamente coincide** con el identificador de `User` incluido en el JWT. La validación de propiedad relaciona ambas entidades.

## Datos de perfil

| Campo | Descripción |
| --- | --- |
| `id` | Identificador del cliente |
| `userId` | Identificador del usuario asociado |
| `firstName`, `lastName` | Nombre y apellido |
| `email` | Correo electrónico |
| `phone` | Teléfono |
| `role` | Rol de usuario |
| `isActive` | Estado de la cuenta |
| `profileFileId` | Referencia opcional al archivo de imagen de perfil |
| `greenPoints` | Saldo calculado desde movimientos |

La forma y opcionalidad exacta de cada atributo se establecen en `CustomerResponseDto`. No se expone la contraseña ni su hash.

## Actualización parcial

Mediante `PATCH /customers/:customerId` pueden modificarse, de acuerdo con `UpdateCustomerDto`, los campos `firstName`, `lastName`, `email`, `phone` y `password`.

```http
PATCH /customers/6
Authorization: Bearer <access_token>
Content-Type: application/json
```

```json
{
  "firstName": "Camila",
  "phone": "+56912345678"
}
```

El JSON es ilustrativo; el endpoint debe comprobar que el cliente `6` pertenece al usuario autenticado. Los campos omitidos conservan su valor. El cliente no puede cambiar mediante este endpoint su identificador, rol, estado de cuenta ni saldo de puntos.

## Imagen de perfil

La **carga de imagen de perfil está implementada** en el Backend del Hito 3; no debe seguir apareciendo como pendiente. La administración del archivo se realiza mediante las operaciones de archivos y asociaciones que correspondan en el contrato vigente, **no como un campo binario arbitrario del PATCH de datos personales**.

Las pruebas del despliegue documentaron carga física en el almacenamiento persistente, asociación al perfil y recuperación de recursos privados con JWT. Consultar [[Endpoints]], [[DTOs]] y [[Despliegue]] para identificar las rutas vigentes de archivos.

## Autenticación y autorización

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Autenticación de la solicitud |
| `RolesGuard`, `@Roles()` | Comprobación de rol |
| `@CurrentUser()` | Identificación de usuario autenticado |
| `CustomersService` | Relación entre usuario y perfil, validaciones y actualización |

El rol `CUSTOMER` no basta por sí solo para acceder a la información de otro cliente: también se valida la **propiedad del perfil**.

## Modelo de datos y persistencia

| Tabla | Responsabilidad |
| --- | --- |
| `users` | Datos personales, credenciales, rol y actividad |
| `customers` | Perfil vinculado al usuario |
| `green_point_movements` | Movimientos que permiten obtener el saldo |
| Tablas de archivos y sus asociaciones | Referencias de imagen de perfil, cuando corresponda |

Direcciones, carrito, compras, valoraciones, devoluciones y favoritos poseen operaciones propias, sin confundirse con la actualización del perfil.

## Reglas de negocio

- Se requiere JWT válido, usuario activo y rol autorizado.
- El cliente solo puede consultar y modificar su propio perfil.
- La contraseña se guarda mediante Argon2, nunca en texto plano.
- El correo debe continuar siendo único.
- Las actualizaciones parciales preservan los campos no enviados.
- La respuesta no incluye hash ni contraseña.
- El saldo de Puntos Verdes proviene de los movimientos registrados y no puede editarse directamente.
- La imagen de perfil se administra mediante la funcionalidad de archivos ya implementada.

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta o actualización satisfactoria |
| `400 Bad Request` | Identificador o información inválida |
| `401 Unauthorized` | JWT ausente o inválido |
| `403 Forbidden` | Acceso a perfil ajeno o rol no autorizado |
| `404 Not Found` | Perfil inexistente |
| `409 Conflict` | Correo electrónico duplicado |
| `500 Internal Server Error` | Error interno inesperado |

## Flujo funcional

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[GET /customers/:customerId]
    B --> C[JwtAuthGuard y RolesGuard]
    C --> D[Validar propiedad]
    D --> E{Autorizado}
    E -->|No| F[Error de acceso]
    E -->|Si| G[Consultar User y Customer]
    G --> H[Calcular saldo de puntos]
    H --> I[CustomerResponseDto]
    I --> J{Actualizar datos}
    J -->|No| K[Mostrar perfil]
    J -->|Si| L[PATCH /customers/:customerId]
    L --> M[Validar UpdateCustomerDto y propiedad]
    M --> N[Persistir cambios]
    N --> I
```

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `CustomersModule`, `CustomersController` | Organización y rutas del cliente |
| `CustomersService` | Consulta, actualización y validación de propiedad |
| `UpdateCustomerDto`, `CustomerResponseDto` | Contratos |
| `CustomerEntity`, `UserEntity` | Persistencia del perfil y usuario |
| `GreenPointMovementEntity` | Movimientos de puntos |
| `JwtAuthGuard`, `RolesGuard`, `CurrentUser` | Seguridad |

## Estado de implementación

| Funcionalidad | Estado documentado |
| --- | --- |
| Consulta y actualización parcial del perfil | Implementado |
| JWT, roles y validación de propiedad | Implementado |
| Correo único y actualización segura de contraseña | Implementado |
| Consulta de saldo de Puntos Verdes | Implementado |
| PostgreSQL y Swagger | Implementado |
| **Carga y recuperación de imagen de perfil** | **Implementado** |

## Referencias

- [[Autenticación]]
- [[Registro de Usuario]]
- [[Direcciones]]
- [[Favoritos]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Despliegue]]
- [[Modelo de Datos]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
