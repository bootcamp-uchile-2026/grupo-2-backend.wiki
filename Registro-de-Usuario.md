# Registro de Usuario

## Funcionalidad

Permite crear una cuenta de cliente en **BuenOrigen**, registrando los datos personales, las credenciales y la aceptación de la política de privacidad. El registro público crea exclusivamente una cuenta con rol `CUSTOMER`.

## Objetivo

Validar la información de ingreso y crear, de forma consistente, el usuario, su perfil de cliente, el carrito de compras y el movimiento inicial de Puntos Verdes.

## Responsabilidad del Backend

1. Recibir y validar el `CreateCustomerDto`.
2. Verificar la unicidad del correo electrónico normalizado.
3. Exigir la aceptación de la política de privacidad.
4. Aplicar hashing a la contraseña mediante Argon2.
5. Crear el usuario activo con rol `CUSTOMER` y el perfil asociado.
6. Crear el carrito de compras del cliente.
7. Registrar una acreditación de bienvenida de **80 Puntos Verdes** mediante un movimiento `WELCOME`.
8. Ejecutar las operaciones relacionadas dentro de una transacción.
9. Retornar un `CustomerResponseDto` sin contraseña ni hash.

## Contrato de API

| Elemento | Contrato |
| --- | --- |
| Método y ruta | `POST /customers` |
| Autenticación | Pública; no requiere JWT |
| Entrada | `CreateCustomerDto` |
| Salida | `CustomerResponseDto` |
| Respuesta satisfactoria | `201 Created` |

Consultar [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]]. El registro no genera automáticamente una sesión: después de crear su cuenta, el usuario puede autenticarse mediante `POST /auth/login`.

### Campos de registro

| Campo | Obligatorio | Descripción |
| --- | --- | --- |
| `email` | Sí | Correo electrónico único |
| `password` | Sí | Contraseña; se almacena únicamente su hash |
| `firstName` | Sí | Nombre |
| `lastName` | No | Apellido |
| `phone` | No | Teléfono |
| `privacyAccepted` | Sí | Aceptación de la política de privacidad |

Los nombres de campos y reglas precisas de validación se detallan en `CreateCustomerDto`.

### Ejemplo ilustrativo de solicitud

```http
POST /customers
Content-Type: application/json
```

```json
{
  "email": "cliente@example.com",
  "password": "EjemploSeguro123!",
  "firstName": "Camila",
  "lastName": "Pérez",
  "phone": "+56912345678",
  "privacyAccepted": true
}
```

Los datos son ilustrativos; su aceptación depende de las validaciones efectivas del DTO.

## Modelo de datos y persistencia

| Tabla | Información registrada |
| --- | --- |
| `users` | Datos personales, correo, hash de contraseña, rol y estado |
| `customers` | Perfil de cliente y relación con su usuario |
| `carts` | Carrito de compras inicial |
| `green_point_movements` | Movimiento de bienvenida de 80 puntos |

El saldo de Puntos Verdes **se calcula a partir de movimientos**; no debe confundirse con un campo acumulativo editable en el perfil del cliente.

### Consistencia transaccional

Las operaciones de creación se ejecutan dentro de una misma transacción TypeORM. Si falla un paso, la transacción se revierte para evitar que existan cuentas sin perfil, carritos o movimientos iniciales.

```mermaid
flowchart TD
    A[POST /customers] --> B[Validar CreateCustomerDto]
    B --> C{Datos validos y privacidad aceptada}
    C -->|No| D[HTTP 400]
    C -->|Si| E{Correo disponible}
    E -->|No| F[HTTP 409]
    E -->|Si| G[Hash Argon2]
    G --> H[Iniciar transaccion]
    subgraph TX[Transaccion PostgreSQL]
        H --> I[Crear usuario CUSTOMER]
        I --> J[Crear perfil Customer]
        J --> K[Crear carrito]
        K --> L[Registrar 80 puntos WELCOME]
    end
    L --> M{Operacion exitosa}
    M -->|No| N[Rollback]
    M -->|Si| O[Commit]
    O --> P[CustomerResponseDto]
    P --> Q[HTTP 201]
    Q --> R[POST /auth/login]
```

## Puntos Verdes de bienvenida

| Elemento | Regla |
| --- | --- |
| Tipo de movimiento | `WELCOME` |
| Puntos | `80` |
| Frecuencia | Una vez por cuenta creada |
| Relación con el CO₂ evitado | Ninguna: no representan emisiones evitadas |

Consultar [[Puntos Verdes]].

## Reglas de negocio

- El correo debe ser único y se normaliza antes de persistirlo.
- La política de privacidad debe aceptarse expresamente.
- El registro público crea usuarios activos con rol `CUSTOMER`, no cuentas `PRODUCER` ni `ADMIN`.
- Las contraseñas no se conservan ni retornan en texto plano.
- Cada cliente debe asociarse a un usuario y disponer de un carrito.
- La acreditación `WELCOME` se registra junto con la creación de la cuenta.
- La respuesta excluye credenciales y datos sensibles.
- Registrarse **no** equivale a iniciar sesión.

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `201 Created` | Cliente creado correctamente |
| `400 Bad Request` | Campos inválidos o requisitos incumplidos |
| `409 Conflict` | Correo ya registrado |
| `500 Internal Server Error` | Error interno inesperado |

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `CustomersModule` | Organización del dominio |
| `CustomersController` | Recepción de `POST /customers` |
| `CustomersService` | Reglas y proceso transaccional |
| `CreateCustomerDto` | Entrada y validación |
| `CustomerResponseDto` | Contrato de respuesta |
| `UserEntity`, `CustomerEntity` | Usuario y perfil persistentes |
| `CartEntity` | Carrito inicial |
| `GreenPointMovementEntity` | Movimientos de puntos |
| `DataSource` | Transacción TypeORM |
| `DuplicateEmailError`, `ConflictFilter` | Tratamiento de correos duplicados |

## Estado de implementación

| Capacidad | Estado documentado |
| --- | --- |
| Registro público y validaciones de entrada | Implementado |
| Hashing Argon2 y correo único | Implementado |
| Política de privacidad, rol y estado de usuario | Implementado |
| Creación transaccional de usuario, cliente y carrito | Implementado |
| 80 puntos de bienvenida con movimiento `WELCOME` | Implementado |
| Documentación Swagger | Implementado |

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
