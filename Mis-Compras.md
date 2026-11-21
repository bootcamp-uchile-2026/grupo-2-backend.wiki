# Mis Compras

## Funcionalidad

Permite al cliente autenticado consultar el historial de pedidos realizados en BuenOrigen, visualizar el detalle de sus compras, conocer el estado de cada pedido y gestionar su cancelación cuando corresponda.

Cada compra puede incluir productos pertenecientes a diferentes emprendedores, manteniendo un único pedido general.

---

## Objetivo

Proporcionar al cliente la información histórica de sus compras, permitiendo consultar los productos adquiridos, montos pagados, estados de los pedidos, descuentos aplicados e indicadores ambientales asociados.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado mediante JWT.
2. Validar la propiedad del perfil de cliente.
3. Consultar los pedidos asociados al cliente.
4. Entregar el historial de pedidos de forma paginada.
5. Consultar el detalle de un pedido específico.
6. Proporcionar los estados del pedido y del pago.
7. Conservar los precios y cantidades registrados al momento de la compra.
8. Proporcionar información sobre los puntos verdes y CO₂ evitado asociados a los productos adquiridos.
9. Validar las condiciones necesarias para cancelar un pedido.
10. Gestionar la restitución de stock y puntos verdes cuando corresponda.
11. Impedir el acceso a pedidos pertenecientes a otros clientes.

---

## Contrato de API

El dominio Orders proporciona operaciones para:

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| `GET` | `/customers/:customerId/orders` | Obtener el historial paginado de compras del cliente. |
| `GET` | `/customers/:customerId/orders/:orderId` | Consultar el detalle de un pedido propio. |
| `PATCH` | `/customers/:customerId/orders/:orderId/cancel` | Cancelar un pedido cuando su estado lo permite. |

Los ejemplos corresponden al contrato documentado para el dominio de clientes; Swagger y [[Endpoints]] son la referencia para parámetros y respuestas exactas.

Las operaciones privadas requieren autenticación mediante JWT, autorización por roles y validación de propiedad.

La definición completa de las rutas, métodos HTTP, parámetros, DTOs y respuestas se encuentra centralizada en [[Endpoints]] y [[DTOs]].

La creación de pedidos corresponde al proceso de confirmación de compra iniciado desde el [[Carrito de Compras]].

---

## Información de una compra

Cada pedido contiene información general de la compra y el detalle de los productos adquiridos.

### Información general

| Información | Descripción |
| --- | --- |
| Identificador | Identificador único del pedido. |
| Cliente | Cliente asociado a la compra. |
| Estado del pedido | Etapa actual del proceso de compra y entrega. |
| Estado del pago | Situación del pago asociado al pedido. |
| Fecha de creación | Fecha y hora de registro del pedido. |
| Dirección de entrega | Información de despacho registrada al confirmar la compra. |
| Subtotal | Valor de los productos adquiridos. |
| Puntos verdes utilizados | Puntos canjeados durante la compra. |
| Descuento por puntos verdes | Descuento monetario correspondiente al canje. |
| Costo de envío | Monto asociado al despacho. |
| Total | Monto final de la compra. |

### Detalle de productos

Cada pedido puede contener múltiples productos.

| Información | Descripción |
| --- | --- |
| Producto | Identificación del producto adquirido. |
| Emprendedor | Productor asociado al producto. |
| Cantidad | Unidades adquiridas. |
| Precio unitario | Precio aplicado al momento de confirmar la compra. |
| Subtotal | Valor correspondiente a las unidades adquiridas. |
| Puntos verdes unitarios | Puntos asociados al producto al momento de la compra. |
| CO₂ evitado unitario | CO₂ equivalente estimado al momento de la compra. |
| Preparación | Información asociada a la preparación del producto por parte del emprendedor. |

Los nombres, tipos y restricciones exactas de los atributos se encuentran documentados en [[DTOs]].

---

## Modelo de pedido general

BuenOrigen utiliza un único pedido general por cada confirmación de compra.

Un pedido puede incluir productos pertenecientes a distintos emprendedores.

Por ejemplo:

| Producto | Emprendedor | Cantidad |
| --- | --- | ---: |
| Miel artesanal | Sabores de la Tierra | 2 |
| Vela aromática | Aromas del Bosque | 1 |
| Taza artesanal | Arte Circular | 1 |

Los tres productos forman parte del mismo pedido.

No se generan pedidos independientes para cada emprendedor.

Cada emprendedor administra únicamente la preparación de los productos que le pertenecen, mientras que el pedido mantiene un estado general.

---

## Estados del pedido

El pedido utiliza estados que representan las diferentes etapas del proceso de compra.

| Estado | Descripción |
| --- | --- |
| `PENDING` | Pedido registrado y pendiente de confirmación. |
| `CONFIRMED` | Pedido confirmado. |
| `PREPARING` | Pedido en proceso de preparación. |
| `SHIPPED` | Pedido despachado. |
| `DELIVERED` | Pedido entregado al cliente. |
| `CANCELLED` | Pedido cancelado. |

### Flujo de estados

```mermaid
flowchart LR
    A[PENDING] --> B[CONFIRMED]
    B --> C[PREPARING]
    C --> D[SHIPPED]
    D --> E[DELIVERED]

    A -. Cancelacion permitida .-> F[CANCELLED]
    B -. Cancelacion permitida .-> F
    C -. Cancelacion permitida .-> F
```

El diagrama representa el ciclo general del pedido.

Las transiciones se encuentran controladas mediante reglas de negocio implementadas en OrdersService.

El cliente no puede modificar directamente el estado general del pedido mediante los endpoints de consulta.

---

## Estados del pago

El estado del pago permite representar una situación financiera diferente del estado general del pedido.

Entre los estados utilizados durante el procesamiento de compras y devoluciones se encuentran:

| Estado | Descripción |
| --- | --- |
| `PAID` | Pago registrado como realizado. |
| `PARTIALLY_REFUNDED` | Pago reembolsado parcialmente. |
| `REFUNDED` | Pago reembolsado en su totalidad conforme a las reglas de devolución. |

Un pedido entregado puede presentar posteriormente un reembolso parcial o total como consecuencia de una devolución.

Por lo tanto, una devolución no implica necesariamente modificar el estado DELIVERED del pedido.

El procesamiento de pagos y reembolsos corresponde a una simulación gestionada por el Backend, sin integración con una pasarela bancaria real.

---

## Conservación de información histórica

La información comercial de los productos puede modificarse posteriormente en el catálogo.

Por este motivo, el detalle del pedido conserva los valores correspondientes al momento de confirmar la compra.

Entre los valores históricos se encuentran:

- Precio unitario aplicado.
- Cantidad adquirida.
- Puntos verdes asociados a cada unidad.
- CO₂ evitado asociado a cada unidad.
- Descuento correspondiente al canje de puntos verdes.

### Ejemplo

Un cliente adquiere un producto por 6990 pesos.

Posteriormente, el emprendedor modifica el precio del producto a 7990 pesos.

| Información | Valor |
| --- | ---: |
| Precio histórico del pedido | 6990 |
| Precio vigente del catálogo | 7990 |

El historial de compras conserva el precio de 6990 pesos.

Las modificaciones posteriores del catálogo no alteran los valores monetarios ni los indicadores ambientales registrados en compras anteriores.

---

## Dirección de entrega

BuenOrigen contempla el despacho de productos a una dirección registrada por el cliente.

Durante la confirmación de compra, el Backend verifica que la dirección seleccionada exista, se encuentre activa y pertenezca al cliente.

La información de entrega se conserva como parte del pedido.

Esto permite que las modificaciones posteriores de las direcciones personales no alteren la información histórica de despacho de las compras realizadas.

Para más información, consultar [[Direcciones]].

---

## Cancelación de pedidos

El cliente puede solicitar la cancelación de un pedido cuando su estado permite realizar esta operación.

La cancelación se encuentra restringida a las etapas anteriores al despacho.

El Backend verifica:

- La existencia del pedido.
- La propiedad del pedido.
- El estado actual del pedido.
- Las condiciones necesarias para cancelar la compra.

Cuando la cancelación es válida, el Backend gestiona las operaciones correspondientes:

1. Actualizar el estado del pedido a CANCELLED.
2. Restituir las unidades de stock descontadas, cuando corresponda.
3. Restituir los puntos verdes utilizados durante la compra.
4. Actualizar la información relacionada con el pago.

Estas operaciones se ejecutan mediante una transacción para mantener la consistencia de los datos.

Un pedido cancelado no se elimina físicamente del historial de compras.

Los pedidos cancelados no generan puntos verdes por compra ni incrementan el CO₂ evitado acumulado del cliente.

---

## Relación con las devoluciones

Las devoluciones corresponden a una funcionalidad independiente de la cancelación de pedidos.

| Operación | Momento de aplicación |
| --- | --- |
| Cancelación | Antes del despacho, según las transiciones permitidas. |
| Devolución | Después de la entrega del pedido. |

Una devolución puede incluir una parte o la totalidad de las unidades adquiridas.

El procesamiento de una devolución puede generar:

- Reembolso monetario simulado.
- Restitución proporcional de puntos verdes utilizados.
- Reversión de puntos verdes obtenidos.
- Disminución del CO₂ evitado acumulado.
- Restitución de stock, cuando corresponda.

La información original del pedido se conserva.

Las devoluciones se gestionan mediante el dominio Returns.

Para más información, consultar [[Devoluciones]].

---

## Relación con puntos verdes

Los pedidos se relacionan con el sistema de puntos verdes de BuenOrigen.

Durante la confirmación de compra, el cliente puede utilizar parte de su saldo disponible para obtener un descuento.

Las reglas principales de canje son:

| Regla | Valor |
| --- | --- |
| Equivalencia de canje | 1 punto verde = 1 peso chileno. |
| Canje máximo | 20% del subtotal de productos. |
| Saldo requerido | Suficiente para cubrir los puntos utilizados. |
| Acreditación por compra | Cuando el pedido alcanza el estado DELIVERED. |

Los puntos verdes obtenidos por los productos adquiridos se acreditan cuando la compra es entregada.

Las cancelaciones y devoluciones generan los movimientos correspondientes cuando resulta necesario restituir o revertir puntos.

Para más información, consultar [[Puntos Verdes]].

---

## Relación con la Huella Verde

Cada producto contiene un valor estimado de CO₂ equivalente que permite evitar por unidad.

El detalle del pedido conserva dicho valor junto con la cantidad adquirida.

```text
CO₂ evitado del producto = CO₂ evitado unitario × Cantidad
```

El CO₂ evitado acumulado del cliente se obtiene considerando las compras entregadas y descontando las unidades correspondientes a devoluciones completadas.

Los pedidos pendientes, confirmados, en preparación, despachados o cancelados no incrementan la Huella Verde acumulada.

El canje de puntos verdes no modifica el CO₂ evitado asociado a los productos adquiridos.

---

## Autenticación y autorización

Las operaciones privadas de consulta y cancelación requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza los siguientes componentes:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar los roles autorizados. |
| `CurrentUser` | Identificar al usuario autenticado. |
| `CustomersService` | Validar la propiedad del perfil de cliente. |
| `OrdersService` | Verificar la relación entre el cliente y el pedido solicitado. |

Un cliente no puede consultar ni cancelar pedidos pertenecientes a otro cliente.

Las operaciones de preparación, despacho, entrega y procesamiento administrativo se encuentran restringidas a los roles correspondientes.

---

## Modelo de datos y persistencia

Los pedidos y sus detalles se almacenan en PostgreSQL mediante TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `customers` | Identificar al cliente propietario. |
| `orders` | Almacenar la información general del pedido. |
| `order_items` | Almacenar los productos adquiridos y sus valores históricos. |
| `products` | Identificar los productos del catálogo. |
| `producers` | Identificar a los emprendedores asociados. |
| `addresses` | Administrar las direcciones registradas por el cliente. |
| `green_point_movements` | Registrar los movimientos de puntos verdes. |
| `returns` | Registrar las solicitudes de devolución. |
| `return_items` | Registrar los productos y cantidades devueltas. |

### Relaciones principales

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : realiza
    ORDERS ||--|{ ORDER_ITEMS : contiene
    PRODUCTS ||--o{ ORDER_ITEMS : referencia
    PRODUCERS ||--o{ PRODUCTS : comercializa
    ORDERS ||--o{ RETURNS : genera
    RETURNS ||--|{ RETURN_ITEMS : contiene
    ORDER_ITEMS ||--o{ RETURN_ITEMS : referencia
```

Cada pedido pertenece a un único cliente y contiene uno o más elementos asociados a productos del catálogo.

Las devoluciones conservan su relación con el pedido y los elementos originales de la compra.

---

## Reglas de negocio

- El cliente debe estar autenticado para consultar sus compras.
- La cuenta del cliente debe encontrarse activa.
- El cliente únicamente puede consultar sus propios pedidos.
- Cada pedido debe contar con un identificador único.
- Cada pedido debe pertenecer a un único cliente.
- Un pedido puede contener productos de distintos emprendedores.
- Cada compra genera un único pedido general.
- Los precios y cantidades históricas deben conservarse.
- Las modificaciones posteriores de productos no deben alterar los valores históricos de los pedidos.
- Los estados del pedido deben respetar las transiciones permitidas.
- El cliente no puede modificar directamente el estado general del pedido.
- La cancelación se encuentra condicionada al estado del pedido.
- Los pedidos cancelados deben permanecer en el historial.
- Los puntos verdes obtenidos por compras se acreditan al entregar el pedido.
- Los pedidos cancelados no generan puntos verdes por compra.
- Las devoluciones deben conservar su relación con la compra original.
- Las devoluciones completadas deben considerarse en el cálculo de puntos verdes y CO₂ evitado.
- Los montos e indicadores históricos deben obtenerse a partir de la información registrada por el Backend.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta u operación exitosa. |
| `400 Bad Request` | Identificadores, filtros o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a un perfil no autorizado. |
| `404 Not Found` | Cliente o pedido no encontrado. |
| `409 Conflict` | Operación incompatible con el estado actual del pedido. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

Los códigos específicos de cada endpoint se encuentran documentados en [[Endpoints]] y Swagger.

---

## Relación con la página de Mi Cuenta

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Mi Cuenta]
    B --> C[Mis Compras]

    C --> D[Consultar historial]
    D --> E[Autenticacion y autorizacion]
    E --> F[Validar propiedad del perfil]

    F --> G[OrdersService]
    G --> H[(PostgreSQL)]
    H --> I[Listado de pedidos]

    I --> J[Seleccionar pedido]
    J --> K[Consultar detalle]

    K --> L[Mostrar productos y valores historicos]
    K --> M[Mostrar estado del pedido]
    K --> N[Mostrar informacion del pago]

    K --> O{Operacion solicitada}

    O -->|Cancelar pedido| P[Validar estado]
    P --> Q{Cancelacion permitida}

    Q -->|No| R[Respuesta de error]
    Q -->|Si| S[Procesar cancelacion]

    S --> T[Actualizar stock y puntos cuando corresponda]
    T --> U[Pedido CANCELLED]

    O -->|Solicitar devolucion| V[Dominio Returns]
    O -->|Consultar informacion| K
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `OrdersModule` | Organización del dominio de pedidos. |
| `OrdersController` | Gestión de solicitudes relacionadas con pedidos. |
| `OrdersService` | Lógica de negocio, consultas y operaciones sobre pedidos. |
| `OrderEntity` | Representación persistente de los pedidos. |
| `OrderItemEntity` | Representación del detalle de los productos adquiridos. |
| `CustomersService` | Validación del cliente y propiedad del perfil. |
| `ProductsService` | Consulta de información comercial y disponibilidad de productos. |
| `CartsService` | Gestión del carrito asociado al proceso de compra. |
| `AddressesService` | Validación de direcciones de entrega. |
| `ReturnsService` | Gestión de devoluciones. |
| `GreenPointMovementEntity` | Registro de movimientos de puntos verdes. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización mediante roles. |
| `CurrentUser` | Identificación del usuario autenticado. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta de historial de compras | Implementado |
| Paginación de pedidos | Implementado |
| Consulta de detalle de pedidos | Implementado |
| Pedido general con múltiples emprendedores | Implementado |
| Conservación de precios históricos | Implementado |
| Conservación de cantidades históricas | Implementado |
| Conservación de indicadores ambientales | Implementado |
| Estados del pedido | Implementado |
| Estados de pago | Implementado |
| Cancelación de pedidos | Implementado |
| Restitución de stock según corresponda | Implementado |
| Gestión de puntos verdes asociados a compras | Implementado |
| Integración con devoluciones | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización y validación de propiedad | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Documentación en Swagger | Implementado |

---

## Referencias

- [[Autenticación]]
- [[Perfil de Usuario]]
- [[Carrito de Compras]]
- [[Direcciones]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Mis Ventas]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
