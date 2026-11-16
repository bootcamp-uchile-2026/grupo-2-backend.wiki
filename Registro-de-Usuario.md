# Registro de Usuario

## Funcionalidad

Permite al usuario registrarse en BuenOrigen mediante el ingreso de sus datos personales, credenciales y aceptación de la política de privacidad.

El registro genera una cuenta con el rol CUSTOMER, permitiendo posteriormente acceder a las funcionalidades disponibles para los clientes de la plataforma.

---

## Objetivo

Crear y almacenar una nueva cuenta de cliente, validando que la información proporcionada cumpla con las reglas de negocio y garantizando la creación de los recursos asociados a su cuenta.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Recibir la información proporcionada por el usuario.
2. Validar los datos mediante el DTO de entrada.
3. Verificar que el correo electrónico no se encuentre registrado.
4. Comprobar la aceptación de la política de privacidad.
5. Aplicar hashing a la contraseña mediante Argon2.
6. Crear el usuario con el rol CUSTOMER.
7. Crear el perfil de cliente asociado al usuario.
8. Crear automáticamente el carrito de compras del cliente.
9. Asignar 80 puntos verdes de bienvenida.
10. Registrar el movimiento de puntos verdes correspondiente.
11. Entregar la información del cliente registrado sin exponer sus credenciales.

---

## Contrato de API

**Endpoint asociado:**

[POST /customers](Endpoints#post-customers)

**DTO de entrada:**

[CreateCustomerDto](DTOs#createcustomerdto)

**DTO de salida:**

[CustomerResponseDto](DTOs#customerresponsedto)

El endpoint de registro es público y no requiere autenticación previa.

La definición completa del método HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Información de registro

| Atributo | Descripción | Obligatorio |
| --- | --- | --- |
| `email` | Correo electrónico del usuario. | Sí |
| `password` | Contraseña de acceso. | Sí |
| `firstName` | Nombre del usuario. | Sí |
| `lastName` | Apellido del usuario. | No |
| `phone` | Número telefónico. | No |
| `privacyAccepted` | Aceptación de la política de privacidad. | Sí |

Los siguientes atributos son administrados directamente por el Backend:

| Atributo | Valor o comportamiento |
| --- | --- |
| `id` | Identificador único del cliente. |
| `userId` | Identificador único del usuario asociado. |
| `role` | CUSTOMER. |
| `isActive` | true. |
| `privacyAcceptedAt` | Fecha y hora de aceptación de la política de privacidad. |
| `createdAt` | Fecha y hora de creación. |
| `greenPoints` | Saldo inicial de 80 puntos verdes. |

El saldo de puntos verdes se obtiene a partir de los movimientos registrados y no corresponde a un atributo acumulativo almacenado directamente en el cliente.

---

## Persistencia de la información

El registro de un cliente involucra la creación de información relacionada en diferentes tablas de PostgreSQL.

| Tabla | Información registrada |
| --- | --- |
| `users` | Datos personales, correo electrónico, hash de contraseña, rol y estado de la cuenta. |
| `customers` | Perfil de cliente asociado al usuario. |
| `carts` | Carrito de compras del nuevo cliente. |
| `green_point_movements` | Movimiento de bienvenida correspondiente a 80 puntos verdes. |

### Transacción de base de datos

Las operaciones de registro se ejecutan dentro de una misma transacción mediante TypeORM.

Esto garantiza que la creación de la cuenta, el perfil de cliente, el carrito y los puntos verdes de bienvenida se realicen de manera consistente.

Si alguna de estas operaciones falla, la transacción se revierte, evitando la creación de registros parciales.

---

## Puntos verdes de bienvenida

Al completar exitosamente el registro, el nuevo cliente recibe automáticamente 80 puntos verdes.

La asignación se registra mediante un movimiento de tipo `WELCOME`.

| Atributo | Valor |
| --- | --- |
| Tipo de movimiento | WELCOME |
| Puntos asignados | 80 |
| Origen | Registro de cliente |
| Frecuencia | Una vez por cuenta registrada |

Los puntos verdes de bienvenida no corresponden a una compra ni representan emisiones de CO₂ evitadas.

Para más información, consultar [[Puntos Verdes]].

---

## Reglas de negocio

- El correo electrónico debe ser único.
- El correo electrónico se normaliza antes de su almacenamiento.
- Los campos obligatorios deben ser informados y cumplir con las validaciones establecidas.
- El usuario debe aceptar la política de privacidad.
- La contraseña debe almacenarse mediante hashing con Argon2 y nunca en texto plano.
- El registro público genera exclusivamente usuarios con el rol CUSTOMER.
- El nuevo usuario se crea en estado activo.
- Cada cliente se encuentra asociado a un usuario.
- Cada cliente dispone de un carrito de compras.
- Cada cliente recibe 80 puntos verdes de bienvenida al registrarse.
- Los puntos verdes de bienvenida deben quedar respaldados mediante un movimiento.
- Las operaciones de creación deben ejecutarse dentro de una misma transacción.
- La respuesta no debe incluir la contraseña ni su hash.
- La creación de la cuenta no implica la autenticación automática del usuario.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `201 Created` | Cliente registrado correctamente. |
| `400 Bad Request` | Datos de entrada inválidos o incumplimiento de los requisitos de registro. |
| `409 Conflict` | Correo electrónico previamente registrado. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

---

## Relación con la página de Mi Cuenta

```mermaid
flowchart TD
    A[Cuenta de Usuario] --> B[Crear cuenta]
    B --> C[POST /customers]
    C --> D[Validacion CreateCustomerDto]

    D --> E{Datos validos}

    E -->|No| F[HTTP 400]
    E -->|Si| G{Correo disponible}

    G -->|No| H[HTTP 409]
    G -->|Si| I[Hash de contrasena con Argon2]

    I --> J[Iniciar transaccion]

    subgraph TX[Transaccion PostgreSQL]
        J --> K[Crear usuario CUSTOMER]
        K --> L[Crear perfil de cliente]
        L --> M[Crear carrito de compras]
        M --> N[Registrar 80 puntos verdes WELCOME]
    end

    N --> O{Operacion exitosa}

    O -->|No| P[Rollback]
    P --> Q[Respuesta de error]

    O -->|Si| R[Commit]
    R --> S[CustomerResponseDto]
    S --> T[HTTP 201]
    T --> U[Usuario registrado]
    U --> V[Autenticacion]
    V --> W[POST /auth/login]
    W --> X[Perfil de Usuario]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `CustomersModule` | Organización de los componentes del dominio de clientes. |
| `CustomersController` | Recepción de solicitudes de registro. |
| `CustomersService` | Validación y ejecución de la lógica de registro. |
| `CreateCustomerDto` | Validación de los datos de entrada. |
| `CustomerResponseDto` | Contrato de respuesta del cliente registrado. |
| `UserEntity` | Persistencia de los datos del usuario. |
| `CustomerEntity` | Persistencia del perfil de cliente. |
| `CartEntity` | Persistencia del carrito de compras. |
| `GreenPointMovementEntity` | Registro de movimientos de puntos verdes. |
| `DuplicateEmailError` | Identificación de correos electrónicos duplicados. |
| `ConflictFilter` | Gestión de respuestas HTTP asociadas a conflictos. |
| `DataSource` | Administración de la transacción de base de datos. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Registro público de clientes | Implementado |
| Validación mediante DTO | Implementado |
| Unicidad del correo electrónico | Implementado |
| Aceptación de política de privacidad | Implementado |
| Hashing de contraseñas | Implementado |
| Asignación del rol CUSTOMER | Implementado |
| Creación del usuario | Implementado |
| Creación del perfil de cliente | Implementado |
| Creación automática del carrito | Implementado |
| Asignación de 80 puntos verdes | Implementado |
| Registro del movimiento de bienvenida | Implementado |
| Persistencia transaccional | Implementado |
| Documentación en Swagger | Implementado |

---

## Referencias

- [[Autenticación]]
- [[Perfil de Usuario]]
- [[Carrito de Compras]]
- [[Puntos Verdes]]
- [[Modelo de Datos]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]