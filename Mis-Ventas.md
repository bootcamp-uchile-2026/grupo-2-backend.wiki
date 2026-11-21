# Mis Ventas

## Funcionalidad

Permite al emprendedor autenticado consultar las ventas correspondientes a sus productos y gestionar su preparación para el posterior despacho.

BuenOrigen utiliza un modelo de pedido general que puede contener productos pertenecientes a diferentes emprendedores.

Cada emprendedor puede consultar y administrar exclusivamente los elementos del pedido correspondientes a sus propios productos.

---

## Objetivo

Proporcionar al emprendedor los mecanismos necesarios para conocer sus ventas, consultar los productos adquiridos por los clientes y gestionar su preparación, manteniendo la separación de responsabilidades dentro del proceso general de compra.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Verificar que disponga del rol PRODUCER.
3. Validar la propiedad del perfil de emprendedor.
4. Consultar los pedidos que contienen productos del emprendedor.
5. Proporcionar un listado paginado de ventas.
6. Permitir consultar el detalle de una venta.
7. Filtrar los elementos del pedido según el emprendedor propietario.
8. Proporcionar las cantidades y precios históricos de los productos vendidos.
9. Informar el estado general del pedido.
10. Informar el estado de preparación de los productos.
11. Permitir registrar la preparación de los productos propios.
12. Validar las condiciones necesarias para realizar la preparación.
13. Impedir que un emprendedor administre productos pertenecientes a terceros.
14. Mantener la consistencia de las operaciones mediante PostgreSQL y TypeORM.

---

## Contrato de API

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/producers/:producerId/orders` | Consultar las ventas del emprendedor. |
| GET | `/producers/:producerId/orders/:orderId` | Consultar el detalle de una venta. |
| PATCH | `/producers/:producerId/orders/:orderId/items/:itemId/prepare` | Registrar la preparación de un elemento del pedido. |

### Parámetros de ruta

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `producerId` | number | Identificador del emprendedor. |
| `orderId` | number | Identificador del pedido general. |
| `itemId` | number | Identificador del elemento del pedido que será preparado. |

### DTOs relacionados

| DTO | Responsabilidad |
| --- | --- |
| [OrderQueryDto](DTOs#orderquerydto) | Validar parámetros de consulta, paginación y filtros de pedidos. |
| [ProducerOrderDetailDto](DTOs#producerorderdetaildto) | Representar el detalle de un pedido desde la perspectiva del emprendedor. |

Todas las operaciones requieren autenticación mediante JWT.

La definición completa de los métodos HTTP, parámetros, DTOs y respuestas se encuentra centralizada en [[Endpoints]] y [[DTOs]].

---

## Consulta de ventas

```http
GET /producers/:producerId/orders
```

Permite consultar los pedidos que contienen productos pertenecientes al emprendedor autenticado.

El Backend identifica los pedidos relacionados mediante los elementos registrados en order_items y la relación de cada producto con su emprendedor propietario.

La consulta permite utilizar mecanismos de paginación y filtros.

### Ejemplos

Consultar las ventas del emprendedor:

```http
GET /producers/12/orders
```

Consultar mediante paginación:

```http
GET /producers/12/orders?page=0&size=10
```

La consulta no entrega información comercial correspondiente a productos de otros emprendedores.

Cuando no existen ventas asociadas al emprendedor, la consulta devuelve una colección vacía dentro de la estructura de paginación correspondiente.

---

## Consulta del detalle de una venta

```http
GET /producers/:producerId/orders/:orderId
```

Permite consultar la información correspondiente a un pedido que contiene productos del emprendedor autenticado.

La respuesta representa una vista particular del pedido general.

El emprendedor puede consultar información relacionada con:

- Identificación del pedido.
- Estado general del pedido.
- Productos propios incluidos en la compra.
- Cantidades adquiridas.
- Precios unitarios históricos.
- Información de preparación.
- Indicadores asociados a sus productos.

Los atributos exactos de respuesta se encuentran documentados en [[DTOs]].

El Backend no entrega al emprendedor el detalle comercial completo de los productos pertenecientes a otros negocios.

---

## Modelo de pedido general

BuenOrigen permite que un cliente adquiera productos de diferentes emprendedores dentro de una misma compra.

Cada confirmación de compra genera un único pedido general.

No se generan pedidos independientes para cada emprendedor.

### Ejemplo

Un cliente realiza el pedido número 21.

| Producto | Emprendedor | Cantidad | Precio unitario |
| --- | --- | ---: | ---: |
| Miel artesanal | Sabores de la Tierra | 2 | 6291 |
| Vela aromática | Aromas del Bosque | 1 | 4491 |
| Taza artesanal | Arte Circular | 1 | 8991 |

Los tres productos forman parte del mismo pedido.

Sin embargo, cada emprendedor dispone de una vista particular de la venta.

### Sabores de la Tierra

| Pedido | Producto | Cantidad |
| --- | --- | ---: |
| 21 | Miel artesanal | 2 |

### Aromas del Bosque

| Pedido | Producto | Cantidad |
| --- | --- | ---: |
| 21 | Vela aromática | 1 |

### Arte Circular

| Pedido | Producto | Cantidad |
| --- | --- | ---: |
| 21 | Taza artesanal | 1 |

Los emprendedores comparten la referencia al pedido general, pero únicamente administran los elementos correspondientes a sus productos.

---

## Separación de ventas por emprendedor

La separación de las ventas se realiza mediante las relaciones existentes en el modelo de datos.

```mermaid
flowchart TD
    A[Pedido general 21] --> B[Elemento Miel artesanal]
    A --> C[Elemento Vela aromatica]
    A --> D[Elemento Taza artesanal]

    B --> E[Sabores de la Tierra]
    C --> F[Aromas del Bosque]
    D --> G[Arte Circular]

    E --> H[Mis Ventas emprendedor A]
    F --> I[Mis Ventas emprendedor B]
    G --> J[Mis Ventas emprendedor C]
```

Esta arquitectura permite mantener un único pedido, evitando duplicar información general de la compra.

La separación de ventas se realiza mediante consultas sobre los productos y sus respectivos emprendedores propietarios.

No existe una tabla independiente de ventas ni una tabla de subpedidos por emprendedor.

---

## Estados del pedido

El estado general del pedido representa la etapa en la que se encuentra la compra.

| Estado | Descripción |
| --- | --- |
| `PENDING` | Pedido pendiente de confirmación. |
| `CONFIRMED` | Pedido confirmado. |
| `PREPARING` | Pedido en proceso de preparación. |
| `SHIPPED` | Pedido despachado. |
| `DELIVERED` | Pedido entregado al cliente. |
| `CANCELLED` | Pedido cancelado. |

El emprendedor puede consultar el estado general del pedido asociado a sus ventas.

Sin embargo, no puede modificar libremente dicho estado.

La participación del emprendedor se encuentra limitada a las operaciones de preparación de sus propios productos.

---

## Preparación de productos

```http
PATCH /producers/:producerId/orders/:orderId/items/:itemId/prepare
```

Permite registrar que un elemento del pedido correspondiente al emprendedor ha sido preparado.

El identificador `itemId` corresponde a un registro de `order_items` y no al identificador general del producto.

Esta distinción permite gestionar la preparación de un producto específico dentro de un pedido determinado.

### Información de preparación

| Atributo | Descripción |
| --- | --- |
| `isPrepared` | Indica si el elemento del pedido se encuentra preparado. |
| `preparedAt` | Fecha y hora en que se registró su preparación. |

Cuando la preparación se registra correctamente, el elemento queda identificado como preparado.

Si el elemento contiene varias unidades, la preparación corresponde al conjunto de unidades registradas en dicho elemento.

No se utiliza un estado de preparación independiente para cada unidad.

---

## Validaciones de preparación

Antes de registrar la preparación, el Backend verifica:

- Que el usuario se encuentre autenticado.
- Que el usuario disponga del rol PRODUCER.
- Que el emprendedor corresponda al usuario autenticado.
- Que el pedido solicitado exista.
- Que el elemento pertenezca al pedido indicado.
- Que el producto asociado pertenezca al emprendedor.
- Que el estado actual del pedido permita realizar la preparación.

Un emprendedor no puede preparar productos pertenecientes a otro emprendedor.

Tampoco puede registrar la preparación de productos correspondientes a pedidos que se encuentran en estados incompatibles con esta operación.

---

## Ejemplo de preparación

Un pedido contiene tres elementos pertenecientes a diferentes emprendedores.

### Estado inicial

| Producto | Emprendedor | Preparado |
| --- | --- | --- |
| Miel artesanal | Emprendedor A | No |
| Vela aromática | Emprendedor B | No |
| Taza artesanal | Emprendedor C | No |

El emprendedor A registra la preparación de su producto.

### Estado posterior

| Producto | Emprendedor | Preparado |
| --- | --- | --- |
| Miel artesanal | Emprendedor A | Sí |
| Vela aromática | Emprendedor B | No |
| Taza artesanal | Emprendedor C | No |

La operación no modifica la preparación de los productos pertenecientes a los otros emprendedores.

Cada emprendedor debe gestionar independientemente los elementos que le corresponden.

---

## Preparación y despacho

BuenOrigen diferencia las responsabilidades de preparación y despacho.

| Operación | Responsable |
| --- | --- |
| Consultar ventas propias | Emprendedor |
| Preparar productos propios | Emprendedor |
| Consultar el estado general del pedido | Emprendedor |
| Gestionar el despacho general | Administrador |
| Registrar la entrega | Administrador |
| Procesar devoluciones | Administrador |

La preparación de los productos constituye una etapa previa al despacho.

Un emprendedor no puede marcar unilateralmente un pedido general como despachado o entregado.

El administrador gestiona las operaciones generales de despacho y entrega conforme a las reglas de transición de estados.

BuenOrigen contempla un modelo de despacho centralizado y simulado; estos estados describen la operación interna de la API y no acreditan una integración con una empresa de transporte.

---

## Flujo operacional de preparación

```mermaid
flowchart TD
    A[Pedido confirmado] --> B[Preparacion de productos]

    B --> C[Emprendedor A]
    B --> D[Emprendedor B]
    B --> E[Emprendedor C]

    C --> F[Preparar elementos propios]
    D --> G[Preparar elementos propios]
    E --> H[Preparar elementos propios]

    F --> I[Seguimiento de preparacion]
    G --> I
    H --> I

    I --> J[Gestion administrativa del pedido]

    J --> K[SHIPPED]
    K --> L[DELIVERED]
```

El estado de preparación se registra individualmente en los elementos del pedido.

La gestión de los estados generales permanece centralizada en el dominio Orders.

---

## Conservación de información histórica

Las ventas utilizan los valores registrados al momento de confirmar la compra.

Entre los datos históricos se encuentran:

- Cantidad adquirida.
- Precio unitario aplicado.
- Puntos Verdes unitarios.
- CO₂ equivalente evitado por unidad.
- Descuento asociado al canje de Puntos Verdes.

Los cambios posteriores en los productos no modifican estos valores.

### Ejemplo

| Información | Valor |
| --- | ---: |
| Precio histórico de venta | 6291 |
| Precio vigente del catálogo | 7500 |
| Cantidad adquirida | 2 |
| Importe bruto histórico | 12582 |

El cálculo histórico de la venta conserva el precio de 6291 pesos por unidad.

Esta información se obtiene desde order_items y no mediante el precio vigente de products.

Para más información, consultar [[Mis Compras]].

---

## Relación con el inventario

El stock de los productos se descuenta durante la confirmación de compra.

La preparación posterior del producto no genera un segundo descuento de inventario.

| Operación | Efecto sobre el stock |
| --- | --- |
| Agregar producto al carrito | No modifica el stock. |
| Confirmar compra | Descuenta las unidades correspondientes. |
| Preparar producto | No modifica nuevamente el stock. |
| Despachar pedido | No modifica nuevamente el stock. |
| Entregar pedido | No modifica nuevamente el stock. |
| Cancelar pedido | Restituye stock cuando corresponde. |
| Completar devolución | Restituye stock cuando corresponde. |

La gestión de preparación y la administración de inventario representan responsabilidades relacionadas, pero diferentes.

Para más información, consultar [[Mis Productos]] y [[Carrito de Compras]].

---

## Relación con cancelaciones

Los pedidos pueden ser cancelados conforme a las transiciones de estado permitidas.

Un pedido cancelado permanece registrado en PostgreSQL.

La cancelación puede generar la restitución de stock y de Puntos Verdes utilizados durante la compra.

Los productos correspondientes a pedidos cancelados no deben continuar su proceso de preparación o despacho.

Los pedidos cancelados tampoco se contabilizan como ventas efectivas dentro de los indicadores históricos del emprendedor.

---

## Relación con devoluciones

Una compra entregada puede generar posteriormente una devolución parcial o total.

Las devoluciones se encuentran asociadas al pedido original y a sus elementos.

El procesamiento corresponde al administrador de BuenOrigen.

Un emprendedor no puede aprobar, rechazar ni completar devoluciones mediante los endpoints de Mis Ventas.

Las devoluciones completadas se consideran al calcular:

- Unidades vendidas netas.
- Ingresos brutos de productos vendidos.
- CO₂ evitado asociado a las ventas.
- Restitución de inventario, cuando corresponda.

El procesamiento de una devolución no elimina la venta original.

La información histórica del pedido se conserva.

Para más información, consultar [[Devoluciones]].

---

## Relación con el Dashboard del Emprendedor

Mis Ventas y Dashboard del Emprendedor utilizan información relacionada, pero cumplen objetivos diferentes.

| Característica | Mis Ventas | Dashboard del Emprendedor |
| --- | --- | --- |
| Consulta de pedidos relacionados | Sí | No corresponde a su finalidad principal. |
| Detalle de productos vendidos | Sí | No |
| Preparación de productos | Sí | No |
| Total de unidades vendidas | Información operacional | Indicador agregado |
| Ingresos brutos | Información histórica | Indicador agregado |
| CO₂ evitado | Información histórica | Indicador agregado |
| Preparación pendiente | Gestión individual | Indicador agregado |
| Períodos calendario | No corresponde al indicador agregado | Día, mes, año e histórico |

El Dashboard obtiene sus indicadores mediante:

```http
GET /producers/:producerId/statistics
```

Mis Ventas permite consultar y gestionar las operaciones individuales que forman parte de la actividad comercial del emprendedor.

Para más información, consultar [[Dashboard del Emprendedor]].

---

## Modelo de datos y persistencia

La funcionalidad utiliza información persistida en PostgreSQL mediante TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `users` | Identificar la cuenta del emprendedor. |
| `producers` | Identificar el perfil comercial. |
| `products` | Establecer la propiedad de los productos. |
| `orders` | Almacenar la información general de los pedidos. |
| `order_items` | Almacenar los productos vendidos, cantidades, valores históricos y preparación. |
| `returns` | Almacenar las solicitudes de devolución. |
| `return_items` | Identificar las cantidades devueltas. |

### Relaciones principales

```mermaid
erDiagram
    USERS ||--o| PRODUCERS : posee
    PRODUCERS ||--o{ PRODUCTS : comercializa
    CUSTOMERS ||--o{ ORDERS : realiza
    ORDERS ||--|{ ORDER_ITEMS : contiene
    PRODUCTS ||--o{ ORDER_ITEMS : referencia
    ORDERS ||--o{ RETURNS : genera
    RETURNS ||--|{ RETURN_ITEMS : contiene
    ORDER_ITEMS ||--o{ RETURN_ITEMS : referencia
```

### Relación entre ventas y productos

La relación entre un emprendedor y sus ventas se establece mediante:

```text
Emprendedor
    |
    v
Productos propios
    |
    v
Elementos de pedidos
    |
    v
Pedidos generales
```

No se requiere almacenar una asociación comercial redundante en una tabla independiente de ventas.

---

## Separación de responsabilidades

La funcionalidad reutiliza los dominios existentes de BuenOrigen.

| Dominio | Responsabilidad |
| --- | --- |
| Producers | Identificación y autorización del emprendedor. |
| Products | Identificación de los productos pertenecientes al emprendedor. |
| Orders | Consulta de ventas y gestión de preparación. |
| Returns | Procesamiento de devoluciones. |
| Auth | Autenticación de usuarios. |

La lógica de negocio de las ventas y preparación se encuentra implementada dentro de OrdersService.

No se requiere crear un SalesModule o SalesService independiente.

---

## Autenticación y autorización

Todas las operaciones de Mis Ventas requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El usuario debe disponer del rol PRODUCER.

El Backend utiliza los siguientes componentes:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar el rol autorizado. |
| `CurrentUser` | Identificar al usuario autenticado. |
| `ProducersService` | Validar la propiedad del perfil de emprendedor. |
| `OrdersService` | Validar la relación entre pedidos, productos y emprendedor. |

La autorización se realiza considerando tanto la propiedad del perfil como la propiedad del producto relacionado con el elemento del pedido.

---

## Validación de propiedad

El Backend debe comprobar que el emprendedor autenticado sea propietario del producto que desea administrar.

```mermaid
flowchart TD
    A[Solicitud del emprendedor] --> B[Validar JWT]
    B --> C[Validar rol PRODUCER]
    C --> D[Identificar usuario]
    D --> E[Validar perfil de emprendedor]
    E --> F[Consultar pedido]

    F --> G[Identificar elementos y productos]
    G --> H{Producto pertenece al emprendedor}

    H -->|No| I[Rechazar operacion]
    H -->|Si| J[Validar estado del pedido]

    J --> K{Preparacion permitida}

    K -->|No| L[HTTP 409]
    K -->|Si| M[Registrar preparacion]

    M --> N[(PostgreSQL)]
    N --> O[HTTP 200]
```

La existencia de un pedido no implica que cualquier emprendedor pueda acceder a su detalle o administrar sus elementos.

---

## Reglas de negocio

- El emprendedor debe estar autenticado.
- El usuario debe disponer del rol PRODUCER.
- La cuenta debe encontrarse activa.
- El emprendedor únicamente puede consultar sus propias ventas.
- Cada compra genera un único pedido general.
- Un pedido puede contener productos de diferentes emprendedores.
- No se generan subpedidos por emprendedor.
- El detalle comercial de una venta debe considerar únicamente los productos propios.
- El emprendedor puede consultar el estado general del pedido.
- El emprendedor únicamente puede preparar elementos correspondientes a sus productos.
- El elemento solicitado debe pertenecer al pedido indicado.
- La preparación debe respetar los estados permitidos del pedido.
- La preparación se registra por elemento del pedido.
- La preparación debe conservar su fecha y hora de registro.
- Preparar un producto no debe descontar nuevamente el stock.
- El emprendedor no puede modificar unilateralmente el estado general del pedido.
- La gestión del despacho y entrega corresponde al administrador.
- Los valores históricos de las ventas deben conservarse.
- Los pedidos cancelados no deben continuar su preparación.
- Las devoluciones completadas deben considerarse en los indicadores comerciales y ambientales.
- Las devoluciones deben conservar la información histórica de la venta.
- Las consultas y cálculos deben realizarse utilizando la información persistida en PostgreSQL.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta o preparación exitosa. |
| `400 Bad Request` | Identificadores o parámetros inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a un perfil u operación no autorizada. |
| `404 Not Found` | Emprendedor, pedido o elemento no encontrado dentro del alcance autorizado. |
| `409 Conflict` | El estado actual del pedido no permite realizar la operación. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

### Excepciones relacionadas

| Excepción | Situación |
| --- | --- |
| `ProducerNotFoundError` | Emprendedor no encontrado. |
| `OrderItemNotFoundError` | Elemento del pedido no encontrado. |
| `InvalidOrderStatusError` | Estado del pedido incompatible con la operación solicitada. |

Las excepciones correspondientes se procesan mediante los mecanismos transversales de gestión de errores.

Para más información, consultar [[Componentes Transversales]].

---

## Relación con la página Mis Ventas

```mermaid
flowchart TD
    A[Emprendedor autenticado] --> B[Cuenta de Emprendedor]
    B --> C[Mis Ventas]

    C --> D[Consultar ventas]
    D --> E[GET producers/producerId/orders]
    E --> F[Listado de pedidos relacionados]

    F --> G[Seleccionar pedido]
    G --> H[GET producers/producerId/orders/orderId]

    H --> I[Mostrar productos propios]
    H --> J[Mostrar valores historicos]
    H --> K[Mostrar estado del pedido]

    I --> L{Preparacion permitida}

    L -->|No| M[Mostrar informacion]
    L -->|Si| N[Seleccionar elemento]

    N --> O[PATCH prepare]
    O --> P[Validar propiedad y estado]
    P --> Q[Registrar preparacion]

    Q --> R[(PostgreSQL)]
    R --> S[Actualizar informacion de la venta]
```

Frontend y Mobile pueden utilizar estas operaciones para construir una interfaz de consulta de ventas y seguimiento de preparación de productos.

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `OrdersModule` | Organización del dominio de pedidos. |
| `OrdersController` | Recepción de solicitudes relacionadas con pedidos. |
| `OrdersService` | Consultas de ventas y gestión de preparación. |
| `ProducersModule` | Organización del dominio de emprendedores. |
| `ProducersService` | Validación del perfil y propiedad del emprendedor. |
| `ProducerEntity` | Representación persistente del emprendedor. |
| `ProductEntity` | Identificación de los productos propios. |
| `OrderEntity` | Representación persistente del pedido general. |
| `OrderItemEntity` | Información histórica y preparación de los productos adquiridos. |
| `OrderQueryDto` | Validación de parámetros de consulta. |
| `ProducerOrderDetailDto` | Contrato de respuesta desde la perspectiva del emprendedor. |
| `OrderItemNotFoundError` | Identificación de elementos inexistentes. |
| `InvalidOrderStatusError` | Identificación de transiciones u operaciones incompatibles. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización basada en roles. |
| `CurrentUser` | Identificación del usuario autenticado. |

---

## Pruebas funcionales

Durante el desarrollo se realizaron pruebas manuales mediante solicitudes HTTP y consultas sobre PostgreSQL.

Entre los escenarios verificados se encuentra el registro de preparación de los elementos correspondientes a un emprendedor.

Se comprobó que la preparación exitosa actualiza los atributos:

```text
isPrepared = true
preparedAt = Fecha y hora de preparacion
```

También se verificó que intentar preparar un elemento de un pedido que ya se encuentra en estado SHIPPED genera un conflicto de negocio.

```json
{
    "statusCode": 409,
    "message": "El estado actual del pedido no permite preparar sus productos."
}
```

Estas validaciones permiten controlar el flujo operacional y evitar modificaciones incompatibles con el estado del pedido.

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta de ventas propias | Implementado |
| Paginación de ventas | Implementado |
| Consulta de detalle de venta | Implementado |
| Separación de productos por emprendedor | Implementado |
| Modelo de pedido general | Implementado |
| Conservación de valores históricos | Implementado |
| Consulta del estado del pedido | Implementado |
| Preparación de elementos propios | Implementado |
| Registro de fecha de preparación | Implementado |
| Validación de estados del pedido | Implementado |
| Validación de propiedad del producto | Implementado |
| Separación de preparación y despacho | Implementado |
| Integración con indicadores del Dashboard | Implementado |
| Consideración de devoluciones en estadísticas | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización mediante rol PRODUCER | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Gestión de excepciones | Implementado |
| Documentación en Swagger | Implementado |
| Subpedidos independientes por emprendedor | No contemplado |
| Liquidaciones financieras individuales | No contemplado |
| Integración con empresas de transporte | No contemplado |

---

## Referencias

- [[Autenticación]]
- [[Perfil del Emprendedor]]
- [[Dashboard del Emprendedor]]
- [[Mis Productos]]
- [[Productos del Emprendedor]]
- [[Mis Compras]]
- [[Carrito de Compras]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Huella Verde del Producto]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]
