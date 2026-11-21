# Devoluciones

## Funcionalidad

Permite al cliente autenticado solicitar y consultar devoluciones de productos correspondientes a compras realizadas en BuenOrigen.

Las devoluciones pueden comprender una parte o la totalidad de las unidades adquiridas en un pedido entregado.

El procesamiento de las solicitudes corresponde al administrador de la plataforma.

---

## Objetivo

Proporcionar un mecanismo de gestión de devoluciones que permita mantener la trazabilidad de las solicitudes, conservar la información histórica de las compras y garantizar la consistencia de los reembolsos, inventario, puntos verdes e indicadores ambientales.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Validar la propiedad del perfil de cliente.
3. Consultar el historial de devoluciones.
4. Consultar el detalle de una devolución.
5. Registrar nuevas solicitudes de devolución.
6. Verificar que el pedido corresponda al cliente solicitante.
7. Comprobar que el pedido se encuentre entregado.
8. Validar los productos y cantidades solicitadas.
9. Controlar las cantidades previamente solicitadas o devueltas.
10. Gestionar la aprobación o rechazo de solicitudes.
11. Calcular los reembolsos correspondientes.
12. Restituir los puntos verdes utilizados.
13. Revertir los puntos verdes obtenidos por las unidades devueltas.
14. Restituir stock cuando corresponda.
15. Actualizar el estado del pago del pedido.
16. Mantener la consistencia de las operaciones mediante transacciones.

---

## Contrato de API

### Operaciones del cliente

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/customers/:customerId/returns` | Consultar el historial de devoluciones. |
| GET | `/customers/:customerId/returns/:returnId` | Consultar el detalle de una devolución. |
| POST | `/customers/:customerId/returns` | Crear una solicitud de devolución. |

### Operaciones del administrador

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/returns` | Consultar las solicitudes de devolución. |
| GET | `/returns/:returnId` | Consultar el detalle de una devolución. |
| PATCH | `/returns/:returnId/status` | Actualizar el estado de una devolución. |

### DTOs asociados

| DTO | Responsabilidad |
| --- | --- |
| [CreateReturnDto](DTOs#createreturndto) | Validar la solicitud de devolución. |
| [CreateReturnItemDto](DTOs#createreturnitemdto) | Validar los elementos y cantidades solicitadas. |
| [UpdateReturnStatusDto](DTOs#updatereturnstatusdto) | Validar el procesamiento administrativo. |
| [ReturnQueryDto](DTOs#returnquerydto) | Validar parámetros de consulta, paginación y filtros. |
| [ReturnResponseDto](DTOs#returnresponsedto) | Representar la información de una devolución. |

Todas las operaciones requieren autenticación mediante JWT.

La definición completa de los métodos HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Solicitud de devolución

Una devolución debe encontrarse asociada a un pedido previamente registrado y entregado.

El cliente debe indicar:

- El pedido correspondiente.
- El motivo de la devolución.
- Los elementos del pedido que desea devolver.
- Las cantidades correspondientes a cada elemento.

### Ejemplo de solicitud

```json
{
    "orderId": 21,
    "reason": "El producto no cumple con lo esperado.",
    "items": [
        {
            "orderItemId": 41,
            "quantity": 1
        }
    ]
}
```

El identificador orderItemId corresponde al elemento original del pedido y no directamente al identificador del producto.

Esto permite recuperar los precios, cantidades, puntos verdes y CO₂ evitado registrados al momento de la compra.

La creación de una solicitud genera una devolución en estado REQUESTED.

En esta etapa no se realizan reembolsos, movimientos de puntos verdes ni restituciones de stock.

---

## Validación de cantidades

El Backend debe verificar que las cantidades solicitadas no superen las unidades originalmente adquiridas.

También debe considerar las cantidades comprometidas en solicitudes anteriores.

Para determinar las unidades disponibles para devolución, se consideran las devoluciones en los siguientes estados:

- REQUESTED.
- APPROVED.
- COMPLETED.

Las devoluciones rechazadas no consumen unidades disponibles para devolución.

### Ejemplo

Un cliente adquirió tres unidades de un producto.

| Concepto | Cantidad |
| --- | ---: |
| Unidades adquiridas | 3 |
| Unidades devueltas previamente | 1 |
| Unidades comprometidas en solicitudes pendientes | 1 |
| Unidades disponibles para una nueva devolución | 1 |

El cliente no podrá solicitar una devolución superior a la cantidad disponible.

Esta validación permite evitar devoluciones duplicadas o superiores a las cantidades originalmente adquiridas.

---

## Estados de devolución

| Estado | Descripción |
| --- | --- |
| `REQUESTED` | Solicitud registrada por el cliente. |
| `APPROVED` | Solicitud aprobada por el administrador. |
| `REJECTED` | Solicitud rechazada por el administrador. |
| `COMPLETED` | Devolución procesada y finalizada. |

### Transiciones permitidas

```mermaid
flowchart LR
    A[REQUESTED] --> B[APPROVED]
    A --> C[REJECTED]
    B --> D[COMPLETED]
```

Las devoluciones rechazadas y completadas corresponden a estados finales.

El cliente no puede modificar directamente el estado de una devolución.

---

## Procesamiento administrativo

### Aprobación

El administrador puede aprobar una solicitud que se encuentre en estado REQUESTED.

```json
{
    "status": "APPROVED",
    "adminNotes": "Solicitud revisada y aprobada."
}
```

La aprobación no genera inmediatamente reembolsos ni modificaciones de inventario.

### Rechazo

El administrador puede rechazar una solicitud que se encuentre en estado REQUESTED.

```json
{
    "status": "REJECTED",
    "adminNotes": "La solicitud no cumple las condiciones de devolución."
}
```

El rechazo no genera movimientos monetarios, ambientales ni de puntos verdes.

Las cantidades asociadas a una solicitud rechazada vuelven a estar disponibles para futuras solicitudes.

### Finalización

El administrador puede completar una devolución previamente aprobada.

```json
{
    "status": "COMPLETED",
    "adminNotes": "Devolución procesada correctamente.",
    "restockOrderItemIds": [41]
}
```

El atributo restockOrderItemIds permite identificar los elementos cuyas unidades devueltas pueden reincorporarse al inventario.

Al completar una devolución, el Backend ejecuta las operaciones monetarias, ambientales y de inventario correspondientes.

---

## Cálculo del reembolso

El reembolso se calcula utilizando los valores históricos almacenados en el detalle del pedido.

No se utiliza el precio vigente del catálogo.

Cuando el cliente utilizó puntos verdes durante la compra, se considera la proporción del descuento correspondiente a las unidades devueltas.

```text
Importe bruto devuelto = Precio unitario histórico × Cantidad devuelta

Reembolso monetario = Importe bruto devuelto - Descuento por puntos verdes correspondiente
```

### Ejemplo

Un cliente adquirió dos unidades de un producto.

| Concepto | Valor |
| --- | ---: |
| Precio unitario histórico | 6291 |
| Cantidad adquirida | 2 |
| Importe bruto | 12582 |
| Descuento original por puntos verdes | 241 |
| Importe neto pagado | 12341 |

Si posteriormente devuelve una unidad:

| Concepto | Valor |
| --- | ---: |
| Importe bruto devuelto | 6291 |
| Puntos verdes restituidos | 120 |
| Reembolso monetario | 6171 |

Si posteriormente devuelve la unidad restante:

| Concepto | Valor |
| --- | ---: |
| Importe bruto devuelto | 6291 |
| Puntos verdes restituidos | 121 |
| Reembolso monetario | 6170 |

El cálculo proporcional acumulado permite mantener la consistencia de los montos y evitar diferencias por redondeo.

En este ejemplo, el total reembolsado corresponde a los 12341 pesos originalmente pagados por los productos y se restituyen los 241 puntos verdes utilizados.

El costo de envío no forma parte del reembolso de productos implementado.

Los reembolsos corresponden a operaciones simuladas, sin integración con una entidad bancaria o pasarela de pago real.

---

## Gestión de puntos verdes

Las devoluciones completadas pueden generar dos tipos de movimientos.

| Movimiento | Descripción |
| --- | --- |
| `REFUND` | Restitución de puntos verdes utilizados durante la compra. |
| `RETURN` | Reversión de puntos verdes obtenidos por las unidades devueltas. |

### Restitución de puntos utilizados

Si el cliente utilizó puntos verdes para obtener un descuento, se restituyen proporcionalmente los puntos correspondientes a los productos devueltos.

### Reversión de puntos obtenidos

Los puntos verdes obtenidos al entregarse el pedido deben revertirse proporcionalmente a las unidades devueltas.

El cálculo utiliza los puntos verdes unitarios históricos registrados en el pedido.

```text
Puntos verdes revertidos = Puntos verdes unitarios históricos × Cantidad devuelta
```

### Ejemplo

| Concepto | Puntos |
| --- | ---: |
| Puntos utilizados que se restituyen | +120 |
| Puntos obtenidos que se revierten | -305 |
| Variación neta del saldo | -185 |

Los movimientos se almacenan en PostgreSQL y mantienen su trazabilidad.

El saldo del cliente se calcula a partir del conjunto de movimientos registrados.

Cuando los puntos obtenidos mediante una compra ya fueron utilizados en otras compras, una devolución puede generar un saldo negativo.

Si el saldo queda negativo, el cliente conserva ese saldo contable, pero no puede realizar nuevos canjes hasta disponer nuevamente de puntos suficientes.

Para más información, consultar [[Puntos Verdes]].

---

## Relación con la Huella Verde

Las devoluciones completadas disminuyen el CO₂ evitado acumulado asociado a las compras del cliente.

El cálculo utiliza el CO₂ evitado unitario histórico registrado en el detalle del pedido.

```text
CO₂ revertido = CO₂ evitado unitario histórico × Cantidad devuelta
```

Por ejemplo:

| Concepto | Valor |
| --- | ---: |
| CO₂ evitado por unidad | 3.0562 kg |
| Unidades devueltas | 1 |
| CO₂ revertido | 3.0562 kg |

Las devoluciones solicitadas, aprobadas o rechazadas no modifican el CO₂ evitado acumulado.

El indicador ambiental se obtiene a partir de las compras entregadas, descontando las cantidades correspondientes a devoluciones completadas.

No se almacena un saldo acumulativo independiente de CO₂ evitado en el cliente.

---

## Restitución de stock

La restitución de stock depende de las condiciones del producto devuelto.

No todos los productos devueltos pueden reincorporarse al inventario.

El administrador determina los elementos cuyas unidades pueden volver a estar disponibles para la venta.

| Situación | Comportamiento |
| --- | --- |
| Producto apto para comercialización | Se restituyen las unidades devueltas. |
| Producto no apto para comercialización | No se modifica el stock. |

La restitución se realiza únicamente al completar la devolución.

La cantidad reincorporada corresponde a las unidades efectivamente devueltas del elemento seleccionado.

---

## Relación con los estados del pedido y pago

Una devolución se encuentra asociada a un pedido en estado DELIVERED.

El procesamiento de una devolución no modifica dicho estado.

El pedido conserva su condición de entregado, mientras que su estado de pago refleja los reembolsos correspondientes.

| Estado de pago | Situación |
| --- | --- |
| `PAID` | Pedido sin reembolsos completados. |
| `PARTIALLY_REFUNDED` | Parte de las unidades adquiridas ha sido devuelta. |
| `REFUNDED` | Se ha completado la devolución de todas las unidades adquiridas. |

El estado REFUNDED representa la devolución total de los productos, sin considerar el costo de envío como parte del reembolso.

La información histórica del pedido y sus elementos permanece almacenada.

---

## Modelo de datos y persistencia

La gestión de devoluciones utiliza PostgreSQL y TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `customers` | Identificar al cliente solicitante. |
| `orders` | Identificar el pedido original. |
| `order_items` | Obtener los productos y valores históricos. |
| `returns` | Almacenar las solicitudes de devolución. |
| `return_items` | Almacenar los elementos y cantidades correspondientes. |
| `products` | Gestionar la restitución de stock. |
| `green_point_movements` | Registrar los movimientos de puntos verdes. |
| `users` | Identificar al administrador responsable del procesamiento. |

### Relaciones principales

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : realiza
    CUSTOMERS ||--o{ RETURNS : solicita
    ORDERS ||--o{ RETURNS : genera
    ORDERS ||--|{ ORDER_ITEMS : contiene
    RETURNS ||--|{ RETURN_ITEMS : contiene
    ORDER_ITEMS ||--o{ RETURN_ITEMS : referencia
    PRODUCTS ||--o{ ORDER_ITEMS : corresponde
    USERS o|--o{ RETURNS : procesa
```

Una devolución pertenece a un cliente y a un pedido específico.

Cada devolución contiene uno o más elementos relacionados con los detalles originales del pedido.

Un elemento de pedido puede encontrarse asociado a diferentes devoluciones, siempre que las cantidades acumuladas respeten las unidades originalmente adquiridas.

---

## Transacciones y consistencia

El procesamiento de las devoluciones utiliza transacciones mediante TypeORM.

Las operaciones realizadas al completar una devolución incluyen:

1. Validar el estado actual de la devolución.
2. Recuperar los valores históricos del pedido.
3. Calcular los importes que corresponde reembolsar.
4. Calcular los puntos verdes que corresponde restituir.
5. Calcular los puntos verdes que corresponde revertir.
6. Restituir stock cuando corresponda.
7. Registrar los movimientos de puntos verdes.
8. Actualizar el estado del pago.
9. Actualizar el estado de la devolución.

Estas operaciones se ejecutan dentro de una misma transacción.

Si alguna operación falla, la transacción se revierte para evitar modificaciones parciales.

El Backend utiliza bloqueos pesimistas sobre los registros correspondientes durante las operaciones críticas para mantener la consistencia ante solicitudes concurrentes.

El CO₂ evitado acumulado se ajusta posteriormente al consultar el indicador, considerando las devoluciones completadas.

---

## Autenticación y autorización

Todas las operaciones requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

### Cliente

El cliente puede:

- Consultar sus devoluciones.
- Consultar el detalle de sus devoluciones.
- Crear solicitudes asociadas a sus propios pedidos.

### Administrador

El administrador puede:

- Consultar solicitudes de devolución.
- Consultar su detalle.
- Aprobar solicitudes.
- Rechazar solicitudes.
- Completar devoluciones aprobadas.
- Determinar la restitución de stock.

El Backend utiliza JwtAuthGuard, RolesGuard y CurrentUser para identificar y autorizar las operaciones.

Las validaciones de propiedad se realizan adicionalmente en los servicios correspondientes.

Los clientes no pueden procesar administrativamente sus propias solicitudes ni acceder a devoluciones de otros clientes.

---

## Reglas de negocio

- El cliente debe estar autenticado.
- La cuenta del cliente debe encontrarse activa.
- El cliente únicamente puede solicitar y consultar sus propias devoluciones.
- Cada devolución debe estar asociada a un pedido.
- El pedido debe encontrarse en estado DELIVERED.
- Cada elemento solicitado debe pertenecer al pedido original.
- Las cantidades deben ser enteras positivas.
- No se permiten elementos duplicados dentro de una solicitud.
- Las cantidades acumuladas no pueden superar las unidades originalmente adquiridas.
- Las solicitudes rechazadas no consumen cantidades disponibles.
- Toda nueva solicitud se registra en estado REQUESTED.
- Solo los administradores pueden procesar solicitudes.
- Una solicitud debe estar aprobada antes de completarse.
- Los estados deben respetar las transiciones permitidas.
- Los reembolsos deben calcularse utilizando valores históricos.
- Los puntos verdes utilizados deben restituirse proporcionalmente.
- Los puntos verdes obtenidos deben revertirse proporcionalmente.
- El CO₂ evitado acumulado debe considerar las devoluciones completadas.
- El stock se restituye únicamente cuando corresponde.
- Las valoraciones existentes se conservan después de una devolución.
- El pedido original no se elimina ni pierde su información histórica.
- Una devolución completada no puede procesarse nuevamente.
- Las operaciones críticas deben ejecutarse mediante transacciones.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta o procesamiento exitoso. |
| `201 Created` | Solicitud de devolución registrada. |
| `400 Bad Request` | Identificadores o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Operación no autorizada. |
| `404 Not Found` | Cliente, pedido o devolución no encontrada. |
| `409 Conflict` | Cantidad superior a la permitida, estado incompatible u otro conflicto de negocio. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

---

## Relación con la página de Mi Cuenta

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Mis Compras]
    B --> C[Seleccionar pedido entregado]
    C --> D[Seleccionar productos y cantidades]
    D --> E[Ingresar motivo]
    E --> F[POST customers/customerId/returns]

    F --> G[Validar propiedad y cantidades]
    G --> H{Solicitud valida}

    H -->|No| I[Respuesta de error]
    H -->|Si| J[REQUESTED]

    J --> K[Revision administrativa]

    K --> L{Decision}

    L -->|Rechazar| M[REJECTED]
    L -->|Aprobar| N[APPROVED]

    N --> O[Procesar devolucion]

    subgraph TX[Transaccion PostgreSQL]
        O --> P[Calcular reembolso]
        P --> Q[Gestionar puntos verdes]
        Q --> R[Restituir stock cuando corresponda]
        R --> S[Actualizar estado del pago]
        S --> T[COMPLETED]
    end

    T --> U[Consultar Huella Verde actualizada]
    T --> V[Historial de devoluciones]
    M --> V
    J --> V
```

El cliente puede consultar el estado de sus solicitudes desde la página Devoluciones.

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `ReturnsModule` | Organización del dominio de devoluciones. |
| `ReturnsController` | Recepción de solicitudes HTTP. |
| `ReturnsService` | Gestión de solicitudes y procesamiento administrativo. |
| `ReturnEntity` | Representación persistente de las devoluciones. |
| `ReturnItemEntity` | Representación persistente de los elementos devueltos. |
| `OrderEntity` | Información del pedido original. |
| `OrderItemEntity` | Información histórica de los productos adquiridos. |
| `CustomersService` | Validaciones del cliente y propiedad del perfil. |
| `ProductEntity` | Gestión del inventario. |
| `GreenPointMovementEntity` | Registro de movimientos de puntos verdes. |
| `CreateReturnDto` | Validación de solicitudes. |
| `CreateReturnItemDto` | Validación de elementos y cantidades. |
| `UpdateReturnStatusDto` | Validación del procesamiento administrativo. |
| `ReturnQueryDto` | Validación de parámetros de consulta. |
| `ReturnResponseDto` | Contrato de respuesta. |
| `DataSource` | Administración de transacciones. |
| `JwtAuthGuard` | Autenticación de solicitudes. |
| `RolesGuard` | Autorización mediante roles. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta de devoluciones | Implementado |
| Consulta de detalle | Implementado |
| Paginación y filtro por estado | Implementado |
| Creación de solicitudes | Implementado |
| Devoluciones parciales | Implementado |
| Devoluciones totales | Implementado |
| Validación de pedidos entregados | Implementado |
| Validación de cantidades acumuladas | Implementado |
| Aprobación de solicitudes | Implementado |
| Rechazo de solicitudes | Implementado |
| Finalización de devoluciones | Implementado |
| Cálculo proporcional de reembolsos | Implementado |
| Restitución de puntos verdes utilizados | Implementado |
| Reversión de puntos verdes obtenidos | Implementado |
| Ajuste de CO₂ evitado acumulado | Implementado |
| Restitución selectiva de stock | Implementado |
| Actualización de estados de pago | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Procesamiento transaccional | Implementado |
| Autenticación y autorización | Implementado |
| Documentación en Swagger | Implementado |
| Integración con pasarela de pago real | No contemplado |

---

## Referencias

- [[Autenticación]]
- [[Perfil de Usuario]]
- [[Mis Compras]]
- [[Puntos Verdes]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]
