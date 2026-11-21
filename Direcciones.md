# Direcciones

## Funcionalidad

Permite al cliente autenticado consultar, agregar, actualizar y eliminar las direcciones de envío asociadas a su cuenta.

También permite establecer una dirección predeterminada para facilitar el proceso de compra.

---

## Objetivo

Proporcionar al cliente los mecanismos necesarios para administrar sus direcciones de envío, garantizando la propiedad, disponibilidad y consistencia de la información registrada.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Validar la propiedad del perfil de cliente.
3. Consultar las direcciones activas asociadas al cliente.
4. Consultar una dirección específica.
5. Validar y almacenar nuevas direcciones.
6. Actualizar la información de las direcciones existentes.
7. Permitir establecer una dirección predeterminada.
8. Gestionar la eliminación lógica de direcciones.
9. Mantener la consistencia de las direcciones predeterminadas.
10. Verificar que las operaciones correspondan exclusivamente al cliente autorizado.

---

## Contrato de API

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/customers/:customerId/addresses` | Consultar direcciones activas. |
| GET | `/customers/:customerId/addresses/:addressId` | Consultar una dirección específica. |
| POST | `/customers/:customerId/addresses` | Crear una dirección. |
| PATCH | `/customers/:customerId/addresses/:addressId` | Actualizar una dirección. |
| PATCH | `/customers/:customerId/addresses/:addressId/default` | Establecer una dirección predeterminada. |
| DELETE | `/customers/:customerId/addresses/:addressId` | Eliminar una dirección de forma lógica. |

### DTOs asociados

| DTO | Responsabilidad |
| --- | --- |
| [CreateAddressDto](DTOs#createaddressdto) | Validar los datos de creación de una dirección. |
| [UpdateAddressDto](DTOs#updateaddressdto) | Validar los datos de actualización de una dirección. |
| [AddressResponseDto](DTOs#addressresponsedto) | Representar la información de una dirección. |

Todas las operaciones requieren autenticación mediante JWT.

La definición completa de los métodos HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Datos de una dirección

Las direcciones contienen información que permite identificar al destinatario y determinar el lugar de entrega de un pedido.

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador único de la dirección. |
| `customerId` | Identificador del cliente propietario. |
| `label` | Nombre o referencia de la dirección, por ejemplo, Casa u Oficina. |
| `recipientName` | Nombre de la persona que recibirá el pedido. |
| `recipientPhone` | Teléfono de contacto del destinatario. |
| `street` | Nombre de la calle. |
| `streetNumber` | Número de la dirección. |
| `apartment` | Departamento u oficina, cuando corresponda. |
| `commune` | Comuna de entrega. |
| `region` | Región de entrega. |
| `reference` | Información complementaria para facilitar la entrega. |
| `isDefault` | Indica si corresponde a la dirección predeterminada. |
| `isActive` | Indica si la dirección se encuentra activa. |
| `createdAt` | Fecha y hora de creación. |
| `updatedAt` | Fecha y hora de última actualización. |

Las restricciones de longitud, formato y obligatoriedad se encuentran definidas en los DTOs correspondientes.

---

## Gestión de direcciones

### Consulta de direcciones

El cliente puede consultar las direcciones activas asociadas a su cuenta.

El listado prioriza la dirección predeterminada y posteriormente ordena las demás direcciones por su identificador.

Las direcciones eliminadas de forma lógica no se incluyen en las consultas habituales.

### Creación de direcciones

El cliente puede registrar nuevas direcciones proporcionando los datos requeridos mediante CreateAddressDto.

Cuando el cliente no dispone de una dirección activa predeterminada, la nueva dirección se establece automáticamente como predeterminada.

También es posible solicitar que la nueva dirección sea establecida como predeterminada durante su creación.

### Actualización de direcciones

Las direcciones existentes pueden actualizarse parcialmente mediante UpdateAddressDto.

Los atributos que no se incluyen en la solicitud conservan sus valores actuales.

### Dirección predeterminada

El cliente puede seleccionar una dirección como predeterminada.

El Backend garantiza que no exista más de una dirección activa predeterminada para un mismo cliente.

Cuando se establece una nueva dirección predeterminada, la dirección anteriormente seleccionada deja de tener dicha condición.

### Eliminación de direcciones

La eliminación de una dirección se realiza de forma lógica.

Esto significa que el registro permanece almacenado en PostgreSQL, pero deja de estar disponible para nuevas operaciones de compra.

Los atributos se actualizan de la siguiente manera:

| Atributo | Valor |
| --- | --- |
| `isActive` | false |
| `isDefault` | false |
| `updatedAt` | Fecha y hora de eliminación lógica. |

Si se elimina la dirección predeterminada y existen otras direcciones activas, el Backend establece automáticamente otra dirección como predeterminada.

---

## Autenticación y autorización

Las operaciones de gestión de direcciones requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza los mecanismos de autenticación y autorización correspondientes al rol CUSTOMER.

Adicionalmente, se verifica que el usuario autenticado sea propietario del perfil de cliente solicitado y que la dirección pertenezca a dicho cliente.

Indicar un identificador de cliente o dirección en la URL no otorga autorización para acceder a ese recurso.

---

## Persistencia de la información

Las direcciones se almacenan en PostgreSQL mediante TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `users` | Información e identidad del usuario. |
| `customers` | Perfil del cliente propietario. |
| `addresses` | Direcciones de envío registradas. |
| `orders` | Información de los pedidos asociados al proceso de compra. |

### Relación entre clientes y direcciones

```mermaid
erDiagram
    USERS ||--o| CUSTOMERS : posee
    CUSTOMERS ||--o{ ADDRESSES : registra
```

Un cliente puede registrar múltiples direcciones y cada dirección pertenece exclusivamente a un cliente.

La eliminación lógica permite conservar la información registrada sin eliminar físicamente las direcciones de la base de datos. Las compras anteriores mantienen su información histórica de entrega.

---

## Relación con el proceso de compra

Las direcciones registradas por el cliente se utilizan durante la confirmación de compra.

El Backend verifica que la dirección seleccionada:

- Exista.
- Se encuentre activa.
- Pertenezca al cliente que realiza la compra.

La dirección de entrega se conserva como información histórica del pedido, permitiendo que las modificaciones posteriores de las direcciones del cliente no alteren la información de compras anteriores.

BuenOrigen contempla exclusivamente el despacho a una dirección de entrega.

---

## Reglas de negocio

- El cliente debe estar autenticado para gestionar sus direcciones.
- La cuenta del cliente debe encontrarse activa.
- Cada dirección debe estar asociada a un único cliente.
- El cliente únicamente puede administrar sus propias direcciones.
- Los datos de las direcciones deben cumplir las validaciones establecidas.
- Las consultas habituales deben devolver únicamente direcciones activas.
- Un cliente no puede tener más de una dirección activa predeterminada.
- La primera dirección activa se establece automáticamente como predeterminada.
- Al seleccionar una nueva dirección predeterminada, se debe desmarcar la anterior.
- Las direcciones se eliminan de forma lógica.
- Las direcciones inactivas no pueden utilizarse en nuevas compras.
- Si se elimina la dirección predeterminada, se debe seleccionar otra dirección activa cuando exista.
- Las modificaciones de direcciones no deben alterar la información histórica de los pedidos.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta, actualización u operación exitosa. |
| `201 Created` | Dirección creada correctamente. |
| `400 Bad Request` | Identificadores o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a un perfil no autorizado. |
| `404 Not Found` | Cliente o dirección no encontrada. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

Los códigos específicos de cada operación se encuentran documentados en [[Endpoints]] y Swagger.

---

## Relación con la página de Mi Cuenta

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Direcciones]

    B --> C[Consultar direcciones]
    B --> D[Agregar direccion]
    B --> E[Actualizar direccion]
    B --> F[Eliminar direccion]
    B --> G[Seleccionar predeterminada]

    C --> H[GET /customers/:customerId/addresses]
    D --> I[POST /customers/:customerId/addresses]
    E --> J[PATCH /customers/:customerId/addresses/:addressId]
    F --> K[DELETE /customers/:customerId/addresses/:addressId]
    G --> L[PATCH /customers/:customerId/addresses/:addressId/default]

    H --> M[Autenticacion y autorizacion]
    I --> M
    J --> M
    K --> M
    L --> M

    M --> N[Validar propiedad]
    N --> O{Operacion autorizada}

    O -->|No| P[Respuesta de error]
    O -->|Si| Q[AddressesService]

    Q --> R[Validar reglas de negocio]
    R --> S[(PostgreSQL)]

    S --> T[Respuesta HTTP]
    T --> U[Actualizar informacion en interfaz]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `AddressesModule` | Organización de los componentes del dominio de direcciones. |
| `AddressesController` | Recepción de solicitudes HTTP. |
| `AddressesService` | Lógica de negocio y gestión de direcciones. |
| `CustomersService` | Validaciones asociadas al cliente y propiedad del perfil. |
| `AddressEntity` | Representación persistente de las direcciones. |
| `CustomerEntity` | Representación del cliente propietario. |
| `CreateAddressDto` | Validación de los datos de creación. |
| `UpdateAddressDto` | Validación de los datos de actualización. |
| `AddressResponseDto` | Contrato de respuesta. |
| `AddressNotFoundError` | Identificación de direcciones no encontradas. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización mediante roles. |
| `CurrentUser` | Identificación del usuario autenticado. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta de direcciones | Implementado |
| Consulta de una dirección específica | Implementado |
| Creación de direcciones | Implementado |
| Actualización parcial de direcciones | Implementado |
| Eliminación lógica de direcciones | Implementado |
| Selección de dirección predeterminada | Implementado |
| Asignación automática de dirección predeterminada | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización mediante roles | Implementado |
| Validación de propiedad | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Integración con el proceso de compra | Implementado |
| Documentación en Swagger | Implementado |

---

## Referencias

- [[Autenticación]]
- [[Registro de Usuario]]
- [[Perfil de Usuario]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
