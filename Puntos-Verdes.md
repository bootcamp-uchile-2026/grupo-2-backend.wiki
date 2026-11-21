# Puntos Verdes

## Funcionalidad

Permite al cliente autenticado consultar, acumular y utilizar Puntos Verdes dentro de BuenOrigen.

Los Puntos Verdes constituyen un mecanismo de incentivo asociado a la participación del cliente en la plataforma y a la adquisición de productos sustentables.

Los puntos pueden obtenerse mediante el registro de una cuenta, la realización de compras entregadas y la creación de valoraciones de productos.

También pueden utilizarse para obtener descuentos durante la confirmación de compra.

---

## Objetivo

Proporcionar un sistema de acumulación y canje de Puntos Verdes que incentive las compras sustentables, mantenga la trazabilidad de cada operación y garantice la consistencia del saldo disponible del cliente.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Validar la propiedad del perfil de cliente.
3. Calcular los Puntos Verdes asociados a cada producto.
4. Asignar los puntos de bienvenida.
5. Acreditar los puntos correspondientes a compras entregadas.
6. Acreditar los puntos correspondientes a nuevas valoraciones.
7. Calcular el saldo de Puntos Verdes del cliente.
8. Consultar el historial de movimientos.
9. Validar el saldo disponible para realizar canjes.
10. Controlar el límite máximo de canje por compra.
11. Registrar los puntos utilizados durante una compra.
12. Restituir puntos en cancelaciones y devoluciones.
13. Revertir los puntos obtenidos por productos devueltos.
14. Evitar la acreditación duplicada de puntos.
15. Mantener la consistencia de las operaciones mediante transacciones.

---

## Contrato de API

### Consulta del saldo

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/customers/:customerId` | Consultar el perfil del cliente y su saldo de Puntos Verdes. |

### Consulta de movimientos

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/customers/:customerId/green-points/movements` | Consultar el historial paginado de movimientos. |

### Consulta de puntos asociados a productos

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/products/:productId` | Consultar los Puntos Verdes asociados a un producto. |
| GET | `/products/:productId/green-footprint` | Consultar los indicadores ambientales y puntos asociados al producto. |

Las consultas privadas del cliente requieren autenticación mediante JWT.

Las consultas públicas de productos no requieren autenticación.

La acumulación y utilización de Puntos Verdes se encuentra integrada en los procesos de registro, compras, valoraciones, cancelaciones y devoluciones.

No existe un endpoint independiente que permita modificar directamente el saldo del cliente.

La definición completa de los métodos HTTP, parámetros, DTOs y respuestas se encuentra centralizada en [[Endpoints]] y [[DTOs]].

---

## Obtención de Puntos Verdes

BuenOrigen contempla tres mecanismos de obtención de Puntos Verdes.

| Origen | Puntos obtenidos |
| --- | --- |
| Registro de cliente | 80 puntos. |
| Compra entregada | 100 puntos por kilogramo de CO₂ equivalente evitado. |
| Nueva valoración de producto | 5 puntos. |

Cada acreditación se registra mediante un movimiento asociado al cliente.

---

## Puntos Verdes de bienvenida

Al completar exitosamente el registro de una cuenta, el cliente recibe automáticamente 80 Puntos Verdes.

La acreditación se realiza dentro de la misma transacción utilizada para crear el usuario, el perfil de cliente y el carrito de compras.

| Atributo | Valor |
| --- | --- |
| Tipo de movimiento | WELCOME |
| Puntos acreditados | 80 |
| Frecuencia | Una vez por cuenta registrada. |

Los puntos de bienvenida no representan emisiones de CO₂ evitadas.

Para más información, consultar [[Registro de Usuario]].

---

## Puntos Verdes asociados a productos

Cada producto contiene un atributo denominado co2Avoided, que representa los kilogramos de CO₂ equivalente estimados que permite evitar por unidad.

Los Puntos Verdes asociados al producto se calculan utilizando dicho valor.

```text
Puntos Verdes por unidad = Parte entera de (CO₂ evitado × 100)
```

El resultado corresponde a un número entero de puntos.

### Ejemplos

| CO₂ evitado por unidad | Puntos Verdes |
| ---: | ---: |
| 0.5000 kg | 50 |
| 1.0000 kg | 100 |
| 2.2962 kg | 229 |
| 3.0562 kg | 305 |
| 4.1962 kg | 419 |
| 5.0000 kg | 500 |

El cálculo se realiza en el Backend mediante el método calculateGreenPoints() de ProductsService.

Los Puntos Verdes asociados a un producto no se almacenan como un atributo independiente en la tabla products, puesto que pueden obtenerse a partir del CO₂ evitado.

---

## Puntos Verdes asociados a compras

Los clientes pueden obtener Puntos Verdes mediante la adquisición de productos sustentables.

Los puntos correspondientes a cada producto se calculan considerando la cantidad adquirida.

```text
Puntos Verdes del producto = Puntos Verdes unitarios × Cantidad
```

El total asociado a una compra corresponde a la suma de los puntos de todos los productos adquiridos.

### Ejemplo

| Producto | CO₂ unitario | Puntos unitarios | Cantidad | Puntos totales |
| --- | ---: | ---: | ---: | ---: |
| Miel artesanal | 3.0562 | 305 | 2 | 610 |
| Vela aromática | 2.2962 | 229 | 1 | 229 |
| Taza artesanal | 4.1962 | 419 | 1 | 419 |
| Total | | | 4 | 1258 |

El cliente puede obtener 1258 Puntos Verdes por esta compra.

### Momento de acreditación

Los puntos correspondientes a compras se acreditan cuando el pedido alcanza el estado DELIVERED.

| Estado del pedido | Acreditación de puntos |
| --- | --- |
| PENDING | No |
| CONFIRMED | No |
| PREPARING | No |
| SHIPPED | No |
| DELIVERED | Sí |
| CANCELLED | No |

Agregar productos al carrito o confirmar una compra no implica la acreditación inmediata de los puntos correspondientes.

Los puntos estimados que se muestran durante estas etapas tienen carácter informativo.

---

## Conservación de información histórica

Durante la confirmación de compra, el Backend registra los Puntos Verdes unitarios correspondientes a cada producto en el detalle del pedido.

Esto permite mantener los valores históricos de las compras realizadas.

Por ejemplo:

| Información | Puntos Verdes |
| --- | ---: |
| Puntos unitarios al momento de la compra | 305 |
| Puntos unitarios vigentes después de modificar el producto | 325 |

La acreditación correspondiente a la compra original utiliza los 305 puntos históricos por unidad.

Las modificaciones posteriores de los atributos ambientales del producto no alteran los puntos asociados a compras anteriores.

---

## Puntos Verdes por valoraciones

El cliente recibe cinco Puntos Verdes cuando registra una nueva valoración válida de un producto.

Para realizar una valoración, el cliente debe haber adquirido el producto mediante un pedido entregado.

| Operación | Puntos acreditados |
| --- | ---: |
| Crear una nueva valoración válida | 5 |
| Actualizar una valoración existente | 0 |
| Intentar crear una valoración duplicada | 0 |
| Valorar un producto sin una compra entregada | 0 |

La acreditación se registra mediante un movimiento de tipo REVIEW.

Cada cliente puede mantener una única valoración por producto.

Modificar la calificación o el comentario de una valoración existente no genera nuevos Puntos Verdes.

Una devolución posterior del producto no elimina la valoración ni revierte los cinco puntos obtenidos por realizarla.

Para más información, consultar [[Valoraciones de Producto]].

---

## Canje de Puntos Verdes

Los Puntos Verdes pueden utilizarse para obtener descuentos durante la confirmación de compra.

### Equivalencia

```text
1 Punto Verde = 1 peso chileno
```

Los puntos constituyen un mecanismo de descuento dentro de BuenOrigen y no pueden convertirse directamente en dinero.

### Límite de canje

El cliente puede utilizar Puntos Verdes por un valor máximo equivalente al 20% del subtotal de los productos de la compra.

El costo de envío no forma parte de la base utilizada para calcular el límite de canje.

```text
Canje máximo teórico = Parte entera de (Subtotal de productos × 0.20)
```

El máximo efectivo también depende del saldo disponible del cliente.

```text
Canje máximo efectivo = Menor valor entre el saldo utilizable y el canje máximo teórico
```

### Ejemplo

| Concepto | Valor |
| --- | ---: |
| Subtotal de productos | 20000 |
| Costo de envío | 3000 |
| Saldo disponible de Puntos Verdes | 5000 |
| Límite máximo de canje | 4000 |
| Puntos utilizados | 4000 |
| Total final de la compra | 19000 |

El cliente utiliza 4000 Puntos Verdes y conserva los 1000 puntos restantes.

Si su saldo disponible fuera de 1500 puntos, podría utilizar como máximo esos 1500 puntos.

El cliente puede utilizar una cantidad inferior al máximo permitido.

---

## Validaciones del canje

Antes de aplicar un descuento mediante Puntos Verdes, el Backend verifica:

- Que el cliente se encuentre autenticado.
- Que la cuenta se encuentre activa.
- Que la cantidad de puntos sea un número entero no negativo.
- Que el saldo disponible sea suficiente.
- Que la cantidad solicitada no supere el límite del 20%.
- Que el carrito reúna las condiciones necesarias para confirmar la compra.

Las compras que no utilizan Puntos Verdes pueden continuar sin aplicar este descuento.

El canje se registra dentro de la misma transacción utilizada para confirmar la compra.

Esto evita que se descuenten puntos sin registrar correctamente el pedido correspondiente.

---

## Tipos de movimientos

El sistema de Puntos Verdes se basa en movimientos asociados al cliente.

| Tipo | Descripción | Efecto sobre el saldo |
| --- | --- | --- |
| `WELCOME` | Puntos obtenidos al registrar una cuenta. | Positivo |
| `PURCHASE` | Puntos obtenidos mediante compras entregadas. | Positivo |
| `REVIEW` | Puntos obtenidos por registrar una valoración. | Positivo |
| `REDEEM` | Puntos utilizados para obtener descuentos. | Negativo |
| `REFUND` | Restitución de puntos previamente utilizados. | Positivo |
| `RETURN` | Reversión de puntos obtenidos por productos devueltos. | Negativo |

Los movimientos permiten identificar las operaciones que originaron las variaciones en el saldo.

La información histórica de los movimientos se conserva en PostgreSQL.

---

## Cálculo del saldo

El saldo de Puntos Verdes no se almacena como un atributo acumulativo independiente en el cliente.

El Backend obtiene el saldo mediante la suma de los movimientos registrados.

```text
Saldo = Suma de todos los movimientos de Puntos Verdes
```

Los movimientos de acreditación incrementan el saldo, mientras que los movimientos de canje y reversión lo disminuyen.

Conceptualmente, el cálculo se realiza mediante una agregación SQL sobre la tabla green_point_movements.

Esto permite mantener la trazabilidad del saldo y evitar inconsistencias entre los puntos disponibles y las operaciones que los originaron.

### Ejemplo de historial

| Movimiento | Puntos | Saldo resultante |
| --- | ---: | ---: |
| WELCOME | +80 | 80 |
| PURCHASE | +1258 | 1338 |
| REVIEW | +5 | 1343 |
| REDEEM | -500 | 843 |
| REFUND | +120 | 963 |
| RETURN | -305 | 658 |

El saldo final corresponde a 658 Puntos Verdes.

---

## Historial de movimientos

El cliente puede consultar el historial de movimientos registrados en su cuenta.

```http
GET /customers/:customerId/green-points/movements
```

La consulta admite paginación.

El historial permite identificar:

- El movimiento registrado.
- El tipo de movimiento.
- La cantidad de puntos.
- La fecha de registro.
- La operación relacionada, cuando corresponda.

Los movimientos corresponden a operaciones efectivamente registradas y no a estimaciones del carrito de compras.

El cliente no puede modificar ni eliminar directamente los movimientos de su historial.

La estructura exacta de los atributos y parámetros de consulta se encuentra centralizada en [[DTOs]] y [[Endpoints]].

---

## Cancelaciones de pedidos

Cuando un pedido es cancelado y el cliente había utilizado Puntos Verdes durante la compra, los puntos correspondientes deben restituirse.

La restitución se registra mediante un movimiento de tipo REFUND.

### Ejemplo

| Operación | Puntos |
| --- | ---: |
| Canje durante la compra | -400 |
| Restitución por cancelación | +400 |
| Variación neta | 0 |

Los pedidos cancelados antes de su entrega no generan Puntos Verdes por compra.

La restitución se realiza dentro de la transacción correspondiente a la cancelación del pedido.

---

## Devoluciones de productos

Las devoluciones completadas pueden generar dos operaciones diferentes sobre los Puntos Verdes.

### Restitución de puntos utilizados

Cuando el cliente utilizó puntos para obtener un descuento, se restituyen proporcionalmente los puntos correspondientes a las unidades devueltas.

Esta operación genera un movimiento REFUND.

### Reversión de puntos obtenidos

Los puntos obtenidos por las unidades devueltas deben descontarse del saldo del cliente.

Esta operación genera un movimiento RETURN.

El cálculo utiliza los valores históricos almacenados en el detalle del pedido.

```text
Puntos revertidos = Puntos unitarios históricos × Cantidad devuelta
```

### Ejemplo

| Concepto | Puntos |
| --- | ---: |
| Puntos utilizados que se restituyen | +120 |
| Puntos obtenidos que se revierten | -305 |
| Variación neta del saldo | -185 |

Las devoluciones solicitadas, aprobadas o rechazadas no generan modificaciones del saldo.

Las operaciones correspondientes se ejecutan únicamente cuando la devolución alcanza el estado COMPLETED.

Para más información, consultar [[Devoluciones]].

---

## Saldo negativo

Una devolución puede provocar que el saldo de Puntos Verdes del cliente sea negativo.

Esto puede ocurrir cuando el cliente ya utilizó los puntos obtenidos por una compra que posteriormente es devuelta.

### Ejemplo

| Operación | Saldo |
| --- | ---: |
| Saldo disponible antes de la devolución | 100 |
| Reversión de puntos por devolución | -305 |
| Saldo resultante | -205 |

El saldo negativo permite mantener la consistencia entre los movimientos realizados y los puntos efectivamente obtenidos.

Mientras el saldo sea negativo o igual a cero, el cliente no podrá utilizar Puntos Verdes para obtener nuevos descuentos.

Las futuras acreditaciones contribuirán a recuperar un saldo positivo.

Por ejemplo:

| Operación | Saldo |
| --- | ---: |
| Saldo negativo inicial | -205 |
| Nueva compra entregada | +300 |
| Saldo disponible resultante | 95 |

---

## Diferencia entre Puntos Verdes y Huella Verde

Aunque ambos indicadores se relacionan con las compras sustentables, representan conceptos diferentes.

| Característica | Puntos Verdes | Huella Verde |
| --- | --- | --- |
| Unidad de medida | Puntos enteros. | Kilogramos de CO₂ equivalente. |
| Origen | Registro, compras y valoraciones. | Compras entregadas. |
| Canje | Permite obtener descuentos. | No se utiliza como descuento. |
| Bienvenida | Genera 80 puntos. | No genera CO₂ evitado. |
| Valoraciones | Generan 5 puntos. | No generan CO₂ evitado. |
| Devoluciones | Restitución y reversión de puntos. | Disminución del CO₂ evitado acumulado. |
| Persistencia | Historial de movimientos. | Cálculo sobre pedidos y devoluciones. |

El canje de Puntos Verdes no disminuye la Huella Verde del cliente.

Por el contrario, las devoluciones completadas sí afectan ambos indicadores, según las reglas correspondientes.

La Huella Verde representa una estimación del impacto ambiental asociado a los productos adquiridos y conservados por el cliente.

---

## Modelo de datos y persistencia

Los movimientos de Puntos Verdes se almacenan en PostgreSQL mediante TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `customers` | Identificar al cliente propietario de los movimientos. |
| `green_point_movements` | Registrar las acreditaciones, canjes, restituciones y reversiones. |
| `products` | Obtener el CO₂ evitado estimado por unidad. |
| `orders` | Identificar las operaciones de compra. |
| `order_items` | Conservar los puntos unitarios históricos. |
| `reviews` | Identificar las valoraciones realizadas. |
| `returns` | Identificar las devoluciones procesadas. |
| `return_items` | Identificar las cantidades devueltas. |

### Relaciones principales

```mermaid
erDiagram
    CUSTOMERS ||--o{ GREEN_POINT_MOVEMENTS : registra
    CUSTOMERS ||--o{ ORDERS : realiza
    CUSTOMERS ||--o{ REVIEWS : publica
    CUSTOMERS ||--o{ RETURNS : solicita
    ORDERS ||--|{ ORDER_ITEMS : contiene
    PRODUCTS ||--o{ ORDER_ITEMS : referencia
    ORDERS ||--o{ RETURNS : genera
    RETURNS ||--|{ RETURN_ITEMS : contiene
    ORDER_ITEMS ||--o{ RETURN_ITEMS : referencia
```

El diagrama representa los dominios relacionados con la generación y utilización de Puntos Verdes.

Las relaciones físicas, claves primarias y claves foráneas se encuentran detalladas en [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## Transacciones y consistencia

Las operaciones que modifican los Puntos Verdes forman parte de las transacciones correspondientes a cada dominio.

| Operación | Transacción asociada |
| --- | --- |
| Puntos de bienvenida | Registro del cliente. |
| Canje de puntos | Confirmación de compra. |
| Puntos por compra | Entrega del pedido. |
| Puntos por valoración | Registro de la valoración. |
| Restitución por cancelación | Cancelación del pedido. |
| Restitución y reversión por devolución | Finalización de la devolución. |

El Backend utiliza mecanismos transaccionales y bloqueos sobre los registros correspondientes durante las operaciones críticas.

Esto permite reducir el riesgo de:

- Canjear más puntos que los disponibles.
- Acreditar puntos duplicados.
- Registrar compras sin descontar los puntos utilizados.
- Completar devoluciones sin registrar los movimientos correspondientes.
- Generar modificaciones parciales ante errores de persistencia.

---

## Autenticación y autorización

Las operaciones privadas de consulta y utilización de Puntos Verdes requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza JwtAuthGuard, RolesGuard y CurrentUser para identificar y autorizar las solicitudes.

CustomersService permite validar que el usuario autenticado corresponde al perfil de cliente solicitado.

El cliente únicamente puede consultar sus propios movimientos y utilizar su propio saldo.

Ningún cliente puede modificar directamente los puntos asociados a otra cuenta.

---

## Reglas de negocio

- Los Puntos Verdes se representan mediante números enteros.
- Cada movimiento debe estar asociado a un cliente.
- Los clientes reciben 80 puntos de bienvenida al registrarse.
- Se generan 100 puntos por kilogramo de CO₂ equivalente evitado.
- Los puntos unitarios se calculan tomando la parte entera del valor correspondiente.
- Los puntos asociados a compras se acreditan cuando el pedido alcanza el estado DELIVERED.
- Los pedidos cancelados no generan puntos por compra.
- Agregar productos al carrito no acredita Puntos Verdes.
- Cada nueva valoración válida genera cinco puntos.
- Actualizar una valoración no genera puntos adicionales.
- Una devolución no elimina los puntos obtenidos por realizar una valoración.
- Un Punto Verde equivale a un peso chileno para efectos del canje.
- El cliente puede utilizar una parte de su saldo.
- El canje no puede superar el saldo disponible.
- El canje no puede superar el 20% del subtotal de productos.
- Los puntos utilizados deben quedar registrados mediante movimientos.
- Las cancelaciones deben restituir los puntos utilizados cuando corresponda.
- Las devoluciones completadas deben restituir proporcionalmente los puntos utilizados.
- Las devoluciones completadas deben revertir los puntos obtenidos por las unidades devueltas.
- El saldo puede ser negativo como consecuencia de devoluciones.
- Un saldo negativo no puede utilizarse para realizar nuevos canjes.
- El saldo debe calcularse a partir de los movimientos registrados.
- Los movimientos no pueden ser modificados directamente por el cliente.
- Los puntos no pueden acreditarse más de una vez por la misma operación.
- Los puntos no pueden convertirse directamente en dinero.
- El canje de puntos no modifica el CO₂ evitado acumulado.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta de saldo o movimientos exitosa. |
| `400 Bad Request` | Identificadores, parámetros o datos inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a información de puntos no autorizada. |
| `404 Not Found` | Cliente o recurso no encontrado. |
| `409 Conflict` | Saldo insuficiente, canje superior al límite permitido u otro conflicto de negocio. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

Los códigos asociados al canje y acreditación de puntos se documentan en los endpoints de las funcionalidades correspondientes.

---

## Relación con la página de Mi Cuenta

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Mi Cuenta]
    B --> C[Puntos Verdes]

    C --> D[Consultar perfil]
    C --> E[Consultar historial]

    D --> F[CustomersService]
    E --> F

    F --> G[(Green Point Movements)]

    G --> H[Calcular saldo]
    G --> I[Consultar movimientos]

    H --> J[Mostrar saldo disponible]
    I --> K[Mostrar historial]

    L[Registro de cliente] --> M[WELCOME]
    N[Compra entregada] --> O[PURCHASE]
    P[Nueva valoracion] --> Q[REVIEW]
    R[Confirmacion de compra] --> S[REDEEM]
    T[Cancelacion] --> U[REFUND]
    V[Devolucion completada] --> U
    V --> W[RETURN]

    M --> G
    O --> G
    Q --> G
    S --> G
    U --> G
    W --> G
```

El saldo mostrado en Mi Cuenta se obtiene a partir de los movimientos generados por las distintas funcionalidades de BuenOrigen.

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `CustomersModule` | Organización del dominio de clientes. |
| `CustomersController` | Recepción de solicitudes de consulta de saldo y movimientos. |
| `CustomersService` | Cálculo del saldo, registro de bienvenida y consulta de movimientos. |
| `ProductsService` | Cálculo de puntos asociados a productos. |
| `CartsService` | Cálculo de puntos estimados del carrito. |
| `OrdersService` | Gestión del canje, acreditación por compras y restitución por cancelaciones. |
| `ReviewsService` | Acreditación de puntos por nuevas valoraciones. |
| `ReturnsService` | Restitución y reversión de puntos por devoluciones. |
| `GreenPointMovementEntity` | Representación persistente de los movimientos. |
| `OrderItemEntity` | Conservación de puntos históricos asociados a compras. |
| `DataSource` | Administración de transacciones. |
| `JwtAuthGuard` | Autenticación de solicitudes. |
| `RolesGuard` | Autorización basada en roles. |

La gestión de Puntos Verdes se encuentra integrada en los dominios que generan las operaciones correspondientes.

No se requiere un módulo independiente para calcular o almacenar el saldo del cliente.

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta del saldo | Implementado |
| Historial paginado de movimientos | Implementado |
| Puntos de bienvenida | Implementado |
| Cálculo de puntos por producto | Implementado |
| Cálculo de puntos estimados del carrito | Implementado |
| Acreditación por compras entregadas | Implementado |
| Acreditación por valoraciones | Implementado |
| Conservación de puntos históricos | Implementado |
| Canje de Puntos Verdes | Implementado |
| Validación de saldo disponible | Implementado |
| Límite de canje del 20% | Implementado |
| Restitución por cancelaciones | Implementado |
| Restitución proporcional por devoluciones | Implementado |
| Reversión de puntos por devoluciones | Implementado |
| Gestión de saldo negativo | Implementado |
| Cálculo de saldo mediante movimientos | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Autenticación y autorización | Implementado |
| Procesamiento transaccional | Implementado |
| Documentación en Swagger | Implementado |

---

## Referencias

- [[Autenticación]]
- [[Registro de Usuario]]
- [[Perfil de Usuario]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Devoluciones]]
- [[Valoraciones de Producto]]
- [[Huella Verde del Producto]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]
