# Huella Verde del Cliente

## Funcionalidad

Permite al cliente autenticado consultar la cantidad acumulada de CO₂ equivalente que estima haber evitado mediante la adquisición de productos sustentables en BuenOrigen.

El indicador considera las compras entregadas y descuenta el CO₂ evitado correspondiente a los productos incluidos en devoluciones completadas.

Esta información puede presentarse como parte del Dashboard del Cliente o dentro de la sección Mi Cuenta.

---

## Objetivo

Proporcionar al cliente información sobre el impacto ambiental estimado de sus decisiones de compra, incentivando el consumo sustentable y permitiendo visualizar su contribución acumulada a través de BuenOrigen.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Validar la propiedad del perfil de cliente.
3. Consultar los pedidos entregados asociados al cliente.
4. Recuperar las cantidades adquiridas y los valores históricos de CO₂ evitado.
5. Identificar las devoluciones completadas.
6. Calcular el CO₂ evitado correspondiente a las compras entregadas.
7. Descontar el CO₂ correspondiente a las unidades devueltas.
8. Proporcionar el indicador ambiental acumulado.
9. Evitar que un cliente consulte información privada perteneciente a otras cuentas.
10. Mantener la consistencia del indicador mediante información persistida en PostgreSQL.

---

## Contrato de API

**Endpoint asociado:**

[GET /customers/:customerId/green-footprint](Endpoints#get-customerscustomeridgreen-footprint)

### Parámetros de ruta

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `customerId` | number | Identificador del cliente. |

La operación requiere autenticación mediante JWT.

La solicitud no requiere cuerpo.

La definición completa del método HTTP, parámetros, DTO de respuesta y códigos HTTP se encuentra centralizada en [[Endpoints]] y [[DTOs]].

---

## Concepto de Huella Verde

En BuenOrigen, la Huella Verde del Cliente representa la cantidad estimada de CO₂ equivalente evitado mediante la adquisición de productos sustentables.

Cada producto dispone de un valor unitario denominado co2Avoided.

Este valor permite calcular el beneficio ambiental estimado asociado a las cantidades adquiridas por el cliente.

La Huella Verde del Cliente constituye un indicador acumulativo de las compras entregadas, ajustado por las devoluciones completadas.

No corresponde a una medición integral de la huella de carbono personal del cliente ni a una certificación oficial de reducción de emisiones.

---

## Origen de la información

El indicador ambiental se obtiene utilizando información almacenada en los siguientes dominios.

| Dominio | Información utilizada |
| --- | --- |
| Products | CO₂ evitado estimado por unidad de producto. |
| Orders | Pedidos realizados y sus estados. |
| Order Items | Cantidades adquiridas y valores ambientales históricos. |
| Returns | Solicitudes de devolución y sus estados. |
| Return Items | Cantidades efectivamente devueltas. |
| Customers | Identificación del cliente propietario de las compras. |

El cálculo utiliza los datos históricos registrados en los pedidos y no los valores actuales de los productos del catálogo.

---

## Cálculo de CO₂ evitado por compra

El CO₂ evitado correspondiente a cada producto adquirido se calcula mediante:

```text
CO₂ evitado del producto = CO₂ evitado unitario histórico × Cantidad adquirida
```

El CO₂ evitado correspondiente a un pedido se obtiene sumando los valores de todos sus productos.

```text
CO₂ evitado del pedido = Suma del CO₂ evitado de sus productos
```

### Ejemplo de compra

| Producto | CO₂ unitario | Cantidad | CO₂ evitado |
| --- | ---: | ---: | ---: |
| Miel artesanal | 3.0562 kg | 2 | 6.1124 kg |
| Vela aromática | 2.2962 kg | 1 | 2.2962 kg |
| Taza artesanal | 4.1962 kg | 1 | 4.1962 kg |
| Total | | 4 | 12.6048 kg |

Cuando el pedido alcanza el estado DELIVERED, los 12.6048 kg de CO₂ equivalente pasan a formar parte del indicador ambiental acumulado del cliente.

---

## Momento de incorporación al indicador

El CO₂ evitado se considera únicamente cuando el pedido alcanza el estado DELIVERED.

| Estado del pedido | Considerado en la Huella Verde |
| --- | --- |
| `PENDING` | No |
| `CONFIRMED` | No |
| `PREPARING` | No |
| `SHIPPED` | No |
| `DELIVERED` | Sí |
| `CANCELLED` | No |

Agregar productos al carrito o confirmar una compra no incrementa inmediatamente el indicador ambiental acumulado.

Los valores presentados durante estas etapas corresponden únicamente a estimaciones de la compra.

---

## Conservación de valores históricos

Durante la confirmación de compra, el Backend registra el CO₂ evitado unitario correspondiente a cada producto en el detalle del pedido.

Esto permite mantener el valor ambiental asociado al momento de la compra.

### Ejemplo

| Información | CO₂ evitado |
| --- | ---: |
| Valor unitario al momento de confirmar la compra | 3.0562 kg |
| Valor vigente después de modificar el producto | 3.2500 kg |

El cálculo de la Huella Verde del Cliente utiliza los 3.0562 kg históricos por cada unidad adquirida en el pedido original.

Las modificaciones posteriores del catálogo no alteran retroactivamente los indicadores ambientales de las compras realizadas.

---

## Relación con devoluciones

Las devoluciones completadas disminuyen el CO₂ evitado acumulado del cliente.

El ajuste ambiental se calcula utilizando los valores históricos correspondientes al elemento original del pedido.

```text
CO₂ correspondiente a devolución = CO₂ evitado unitario histórico × Cantidad devuelta
```

### Ejemplo

Considerando el pedido que generó 12.6048 kg de CO₂ evitado, el cliente devuelve una unidad de miel artesanal.

| Concepto | CO₂ equivalente |
| --- | ---: |
| CO₂ evitado original del pedido | 12.6048 kg |
| CO₂ correspondiente a la unidad devuelta | -3.0562 kg |
| CO₂ evitado neto | 9.5486 kg |

El indicador ambiental considera únicamente las devoluciones que han sido completadas.

| Estado de devolución | Disminuye la Huella Verde |
| --- | --- |
| `REQUESTED` | No |
| `APPROVED` | No |
| `REJECTED` | No |
| `COMPLETED` | Sí |

La restitución de stock no determina el ajuste ambiental.

Una unidad devuelta disminuye el CO₂ evitado acumulado del cliente, independientemente de si puede reincorporarse al inventario.

Para más información, consultar [[Devoluciones]].

---

## Cálculo del CO₂ evitado acumulado

La Huella Verde del Cliente se obtiene mediante la siguiente expresión:

```text
CO₂ evitado acumulado =
    CO₂ evitado de compras entregadas
    - CO₂ correspondiente a devoluciones completadas
```

El cálculo se realiza utilizando consultas sobre PostgreSQL.

No se almacena un atributo acumulativo independiente en la tabla customers.

### Ejemplo de cálculo acumulado

| Operación | CO₂ equivalente |
| --- | ---: |
| Primera compra entregada | +5.5424 kg |
| Segunda compra entregada | +12.6048 kg |
| Tercera compra entregada | +4.7662 kg |
| Primera devolución completada | -3.0562 kg |
| Segunda devolución completada | -12.6048 kg |
| CO₂ evitado acumulado | 7.2524 kg |

El resultado corresponde al impacto ambiental estimado neto asociado a las compras entregadas y no devueltas por el cliente.

---

## Cliente sin compras entregadas

Cuando un cliente no dispone de compras entregadas, su indicador ambiental acumulado corresponde a cero.

Esta situación no representa un error.

El mismo comportamiento se aplica cuando todas las unidades consideradas en el indicador han sido devueltas.

Los clientes nuevos pueden disponer de Puntos Verdes de bienvenida sin haber generado CO₂ evitado.

---

## Diferencia entre Huella Verde y Puntos Verdes

La Huella Verde y los Puntos Verdes son indicadores relacionados, pero cumplen objetivos diferentes.

| Característica | Huella Verde | Puntos Verdes |
| --- | --- | --- |
| Unidad | Kilogramos de CO₂ equivalente. | Puntos enteros. |
| Objetivo | Representar beneficios ambientales estimados. | Incentivar la participación y las compras. |
| Compras entregadas | Incrementan el indicador. | Generan puntos. |
| Registro de cliente | No modifica el indicador. | Genera 80 puntos. |
| Valoraciones | No modifican el indicador. | Generan 5 puntos. |
| Canje de puntos | No modifica el indicador. | Disminuye el saldo disponible. |
| Cancelaciones | No incrementan el indicador. | Pueden restituir puntos utilizados. |
| Devoluciones | Disminuyen el indicador acumulado. | Restituyen y revierten puntos. |
| Persistencia | Cálculo sobre pedidos y devoluciones. | Cálculo sobre movimientos registrados. |

El saldo de Puntos Verdes no puede utilizarse directamente para determinar la Huella Verde del Cliente.

Esto se debe a que existen operaciones que modifican los puntos sin afectar el CO₂ evitado.

Para más información, consultar [[Puntos Verdes]].

---

## Diferencia entre Huella Verde del Producto y del Cliente

| Característica | Huella Verde del Producto | Huella Verde del Cliente |
| --- | --- | --- |
| Alcance | Producto individual. | Compras acumuladas del cliente. |
| Información utilizada | Datos vigentes del catálogo. | Valores históricos de pedidos. |
| CO₂ evitado | Estimación por unidad. | Estimación acumulada neta. |
| Atributos de sustentabilidad | Sí. | No forman parte del cálculo acumulado. |
| Autenticación | No requerida. | Requerida. |
| Devoluciones | No modifican el valor del producto. | Disminuyen el indicador acumulado. |

### Endpoints asociados

| Endpoint | Funcionalidad |
| --- | --- |
| `GET /products/:productId/green-footprint` | Consultar información ambiental de un producto. |
| `GET /customers/:customerId/green-footprint` | Consultar información ambiental acumulada de un cliente. |

Para más información, consultar [[Huella Verde del Producto]].

---

## Modelo de datos y persistencia

El cálculo de la Huella Verde del Cliente utiliza información persistida en PostgreSQL.

| Tabla | Responsabilidad |
| --- | --- |
| `customers` | Identificar al cliente. |
| `orders` | Identificar sus pedidos y estados. |
| `order_items` | Obtener cantidades y CO₂ evitado unitario histórico. |
| `returns` | Identificar devoluciones completadas. |
| `return_items` | Obtener las cantidades devueltas. |
| `products` | Proporcionar el CO₂ evitado vigente por unidad durante la compra. |

### Relaciones principales

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : realiza
    ORDERS ||--|{ ORDER_ITEMS : contiene
    PRODUCTS ||--o{ ORDER_ITEMS : referencia
    ORDERS ||--o{ RETURNS : genera
    RETURNS ||--|{ RETURN_ITEMS : contiene
    ORDER_ITEMS ||--o{ RETURN_ITEMS : referencia
```

No existe una tabla independiente para almacenar la Huella Verde del Cliente.

El indicador se obtiene mediante la agregación de información histórica de los pedidos y sus devoluciones.

Esto evita almacenar información derivada de manera redundante.

---

## Consulta y agregación mediante PostgreSQL

CustomersService realiza las consultas necesarias para obtener el indicador ambiental acumulado.

Conceptualmente, el cálculo considera:

1. Seleccionar los pedidos pertenecientes al cliente.
2. Considerar únicamente los pedidos entregados.
3. Multiplicar el CO₂ evitado unitario histórico por las cantidades adquiridas.
4. Obtener las cantidades correspondientes a devoluciones completadas.
5. Calcular el CO₂ correspondiente a las unidades devueltas.
6. Obtener la diferencia entre ambos resultados.

Las consultas utilizan mecanismos de agregación SQL para realizar los cálculos sobre la información persistida.

### Ventajas

- Evitar almacenar atributos acumulativos redundantes.
- Mantener la trazabilidad de los valores históricos.
- Considerar automáticamente las devoluciones completadas.
- Centralizar los cálculos en el Backend.
- Mantener la consistencia con la información de compras.

---

## Autenticación y autorización

La consulta requiere un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza los siguientes componentes:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar los roles autorizados. |
| `CurrentUser` | Obtener la información del usuario autenticado. |
| `CustomersService` | Validar la propiedad del perfil y calcular el indicador. |

El cliente únicamente puede consultar su propia Huella Verde.

El identificador customerId proporcionado en la URL no reemplaza las validaciones de autenticación y propiedad.

---

## Relación con Mi Cuenta y el Dashboard del Cliente

Frontend y Mobile pueden utilizar diferentes endpoints para construir una vista consolidada de los indicadores de la cuenta.

| Indicador | Endpoint |
| --- | --- |
| Información personal y saldo de Puntos Verdes | `GET /customers/:customerId` |
| CO₂ evitado acumulado | `GET /customers/:customerId/green-footprint` |
| Historial de Puntos Verdes | `GET /customers/:customerId/green-points/movements` |

La construcción de esta vista no requiere un DashboardModule independiente.

Frontend y Mobile pueden reutilizar las consultas existentes del dominio Customers.

```mermaid
flowchart TD
    A[Dashboard del Cliente] --> B[Informacion del perfil]
    A --> C[Puntos Verdes]
    A --> D[Huella Verde]
    A --> E[Historial de movimientos]

    B --> F[GET customers/customerId]
    C --> F
    D --> G[GET customers/customerId/green-footprint]
    E --> H[GET customers/customerId/green-points/movements]

    F --> I[CustomersService]
    G --> I
    H --> I

    I --> J[(PostgreSQL)]
```

---

## Reglas de negocio

- El cliente debe estar autenticado.
- La cuenta del cliente debe encontrarse activa.
- El cliente únicamente puede consultar su propia Huella Verde.
- El CO₂ evitado se expresa en kilogramos de CO₂ equivalente.
- El cálculo utiliza los valores históricos de los productos adquiridos.
- Solo deben considerarse pedidos entregados.
- Los pedidos cancelados no incrementan el indicador.
- Los productos incorporados al carrito no incrementan el indicador.
- Las devoluciones completadas disminuyen el CO₂ evitado acumulado.
- Las devoluciones solicitadas, aprobadas o rechazadas no modifican el indicador.
- El ajuste ambiental debe considerar las cantidades efectivamente devueltas.
- La restitución de stock no afecta el cálculo ambiental del cliente.
- Los puntos de bienvenida no generan CO₂ evitado.
- Las valoraciones no generan CO₂ evitado.
- El canje de Puntos Verdes no modifica la Huella Verde.
- Las modificaciones posteriores del catálogo no alteran los valores ambientales históricos.
- El indicador debe calcularse a partir de la información persistida.
- No debe almacenarse un atributo acumulativo redundante.
- La ausencia de compras entregadas debe generar un indicador igual a cero.
- La consulta de Huella Verde no modifica la información almacenada.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Indicador ambiental obtenido correctamente. |
| `400 Bad Request` | Identificador o parámetros inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a un perfil no autorizado. |
| `404 Not Found` | Cliente no encontrado. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

---

## Flujo de consulta

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Mi Cuenta]
    B --> C[Huella Verde del Cliente]

    C --> D[GET customers/customerId/green-footprint]

    D --> E[JwtAuthGuard]
    E --> F[RolesGuard]
    F --> G[Validar propiedad del perfil]

    G --> H{Acceso autorizado}

    H -->|No| I[Respuesta de error]
    H -->|Si| J[CustomersService]

    J --> K[(PostgreSQL)]

    K --> L[Consultar pedidos entregados]
    K --> M[Consultar devoluciones completadas]

    L --> N[Calcular CO2 historico adquirido]
    M --> O[Calcular CO2 correspondiente a devoluciones]

    N --> P[Calcular CO2 evitado neto]
    O --> P

    P --> Q[Respuesta HTTP 200]
    Q --> R[Mostrar indicador ambiental acumulado]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `CustomersModule` | Organización del dominio de clientes. |
| `CustomersController` | Recepción de solicitudes de consulta ambiental. |
| `CustomersService` | Validación del cliente y cálculo de CO₂ evitado acumulado. |
| `CustomerEntity` | Identificación del cliente. |
| `ProductEntity` | Representación del CO₂ evitado vigente del producto. |
| `OrderEntity` | Identificación de pedidos y estados. |
| `OrderItemEntity` | Conservación de valores ambientales históricos. |
| `ReturnEntity` | Identificación de devoluciones completadas. |
| `ReturnItemEntity` | Identificación de las cantidades devueltas. |
| `DataSource` | Ejecución de consultas sobre PostgreSQL. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización basada en roles. |

---

## Pruebas funcionales

Durante el desarrollo del indicador ambiental se realizaron consultas mediante la API y verificaciones directas en PostgreSQL.

Se comprobó la consistencia del cálculo utilizando información de compras entregadas y devoluciones completadas.

### Resultado de verificación documentado

| Concepto | CO₂ equivalente |
| --- | ---: |
| CO₂ correspondiente a compras entregadas | 22.9134 kg |
| CO₂ correspondiente a devoluciones completadas | 15.6610 kg |
| CO₂ evitado acumulado | 7.2524 kg |

El resultado obtenido mediante la API coincidió con el cálculo realizado sobre la información persistida en PostgreSQL.

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta de Huella Verde del Cliente | Implementado |
| Cálculo de CO₂ evitado acumulado | Implementado |
| Consideración de pedidos entregados | Implementado |
| Exclusión de pedidos cancelados | Implementado |
| Utilización de valores ambientales históricos | Implementado |
| Descuento de devoluciones completadas | Implementado |
| Cálculo mediante consultas SQL | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización basada en roles | Implementado |
| Validación de propiedad | Implementado |
| Integración con PostgreSQL | Implementado |
| Documentación en Swagger | Implementado |
| Verificación mediante consultas SQL | Realizado |

---

## Referencias

- [[Autenticación]]
- [[Perfil de Usuario]]
- [[Huella Verde del Producto]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Valoraciones de Producto]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]
