# Perfil de Usuario

## Funcionalidad

Permite al cliente autenticado consultar y actualizar la información personal asociada a su cuenta en BuenOrigen.

El perfil permite visualizar los datos personales del cliente, su información de cuenta y su saldo de puntos verdes.

---

## Objetivo

Permitir que Frontend y Mobile consulten y actualicen la información del cliente autenticado, garantizando que las operaciones se realicen exclusivamente sobre los recursos autorizados.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario mediante su token JWT.
2. Verificar que el usuario disponga del rol CUSTOMER.
3. Validar que el perfil solicitado corresponda al usuario autenticado.
4. Obtener la información persistida del cliente y su usuario asociado.
5. Consultar el saldo disponible de puntos verdes.
6. Validar la información recibida para actualizar el perfil.
7. Verificar la unicidad del correo electrónico cuando sea modificado.
8. Aplicar hashing mediante Argon2 cuando se actualice la contraseña.
9. Persistir las modificaciones realizadas.
10. Retornar la información del cliente sin exponer datos sensibles.

---

## Contrato de API

### Consulta del perfil

**Endpoint asociado:**

[GET /customers/:customerId](Endpoints#get-customerscustomerid)

**DTO de salida:**

[CustomerResponseDto](DTOs#customerresponsedto)

### Actualización del perfil

**Endpoint asociado:**

[PATCH /customers/:customerId](Endpoints#patch-customerscustomerid)

**DTO de entrada:**

[UpdateCustomerDto](DTOs#updatecustomerdto)

**DTO de salida:**

[CustomerResponseDto](DTOs#customerresponsedto)

Ambas operaciones requieren autenticación mediante JWT.

La definición completa del método HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Datos del perfil

El perfil del cliente se construye a partir de la información almacenada en las entidades User y Customer, junto con el saldo obtenido de los movimientos de puntos verdes.

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador único del cliente. |
| `userId` | Identificador del usuario asociado. |
| `firstName` | Nombre del cliente. |
| `lastName` | Apellido del cliente. |
| `email` | Correo electrónico. |
| `phone` | Número telefónico. |
| `role` | Rol del usuario. |
| `isActive` | Estado de la cuenta. |
| `profileFileId` | Identificador del archivo asociado a la imagen de perfil, cuando corresponda. |
| `greenPoints` | Saldo disponible de puntos verdes. |

La contraseña y su hash no forman parte de la información devuelta al cliente.

---

## Actualización de información personal

El cliente puede modificar los siguientes atributos de su perfil:

| Atributo | Descripción |
| --- | --- |
| `firstName` | Actualizar nombre. |
| `lastName` | Actualizar apellido. |
| `email` | Actualizar correo electrónico. |
| `phone` | Actualizar número telefónico. |
| `password` | Actualizar contraseña. |

La actualización se realiza mediante el método HTTP PATCH, permitiendo modificar únicamente los atributos informados en la solicitud.

Los atributos que no se incluyen en la solicitud conservan sus valores actuales.

El cliente no puede modificar directamente su identificador, rol, estado de cuenta ni saldo de puntos verdes mediante este endpoint.

---

## Autenticación y autorización

Las solicitudes deben incorporar un token JWT válido mediante la cabecera HTTP Authorization.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza los siguientes componentes:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar los roles autorizados para la operación. |
| `@Roles()` | Declarar los roles permitidos. |
| `@CurrentUser()` | Recuperar la información del usuario autenticado. |
| `validateOwnership()` | Verificar la propiedad del perfil solicitado. |

El identificador del usuario autenticado y el identificador del cliente corresponden a entidades diferentes.

Por este motivo, el Backend verifica que el usuario identificado mediante el token JWT se encuentre asociado al perfil de cliente solicitado.

---

## Persistencia de la información

| Tabla | Responsabilidad |
| --- | --- |
| `users` | Almacenar los datos personales, credenciales, rol y estado del usuario. |
| `customers` | Representar el perfil de cliente asociado al usuario. |
| `green_point_movements` | Registrar los movimientos utilizados para calcular el saldo de puntos verdes. |

El saldo de puntos verdes se calcula a partir de los movimientos registrados en PostgreSQL.

Las direcciones, favoritos, pedidos, devoluciones y valoraciones se administran mediante sus respectivos dominios y endpoints.

---

## Reglas de negocio

- El cliente debe estar autenticado para consultar o actualizar su perfil.
- La cuenta debe encontrarse activa.
- El cliente únicamente puede acceder a su propio perfil.
- Los datos personales deben cumplir las validaciones establecidas en los DTOs.
- El correo electrónico debe ser único.
- Las contraseñas deben almacenarse mediante hashing con Argon2.
- La contraseña y su hash no deben incluirse en las respuestas de la API.
- Las actualizaciones parciales deben conservar los atributos no modificados.
- El cliente no puede modificar directamente su rol ni el estado de su cuenta.
- El saldo de puntos verdes debe obtenerse a partir de los movimientos registrados.
- El cliente no puede modificar directamente su saldo de puntos verdes.
- La administración de otros recursos asociados a la cuenta se realiza mediante sus respectivos endpoints.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta o actualización exitosa. |
| `400 Bad Request` | Identificadores o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a un perfil no autorizado. |
| `404 Not Found` | Perfil de cliente no encontrado. |
| `409 Conflict` | Correo electrónico previamente registrado. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

---

## Relación con la página de Mi Cuenta

```mermaid
flowchart TD
    A[Usuario autenticado] --> B[Perfil de Usuario]

    B --> C[GET /customers/:customerId]
    C --> D[JwtAuthGuard]
    D --> E[RolesGuard]
    E --> F[Validar propiedad del perfil]

    F --> G{Acceso autorizado}

    G -->|No| H[Respuesta de error]
    G -->|Si| I[Consultar informacion del cliente]

    I --> J[Consultar saldo de puntos verdes]
    J --> K[CustomerResponseDto]
    K --> L[Mostrar perfil]

    L --> M{Modificar informacion}

    M -->|No| L
    M -->|Si| N[Editar datos personales]

    N --> O[PATCH /customers/:customerId]
    O --> P[Autenticacion y autorizacion]
    P --> Q[Validacion UpdateCustomerDto]
    Q --> R[Validar propiedad del perfil]

    R --> S{Actualizacion permitida}

    S -->|No| T[Respuesta de error]
    S -->|Si| U[Actualizar informacion]

    U --> V[(PostgreSQL)]
    V --> W[CustomerResponseDto]
    W --> L
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `CustomersModule` | Organización de los componentes del dominio de clientes. |
| `CustomersController` | Recepción de solicitudes de consulta y actualización. |
| `CustomersService` | Lógica de negocio y validaciones de propiedad. |
| `UpdateCustomerDto` | Validación de datos de actualización. |
| `CustomerResponseDto` | Contrato de respuesta del perfil del cliente. |
| `CustomerEntity` | Representación persistente del cliente. |
| `UserEntity` | Representación persistente del usuario asociado. |
| `GreenPointMovementEntity` | Registro de movimientos de puntos verdes. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización basada en roles. |
| `CurrentUser` | Identificación del usuario autenticado. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta del perfil | Implementado |
| Actualización parcial del perfil | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización por roles | Implementado |
| Validación de propiedad | Implementado |
| Validación de correo electrónico único | Implementado |
| Actualización de contraseña | Implementado |
| Hashing mediante Argon2 | Implementado |
| Consulta del saldo de puntos verdes | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Documentación en Swagger | Implementado |
| Carga de imagen de perfil | Pendiente de implementación |

---

## Referencias

- [[Autenticación]]
- [[Registro de Usuario]]
- [[Direcciones]]
- [[Favoritos]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Modelo de Datos]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]