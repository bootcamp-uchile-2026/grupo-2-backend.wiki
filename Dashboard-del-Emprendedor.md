# Dashboard del Emprendedor

## Funcionalidad

Permite al emprendedor autenticado consultar indicadores comerciales, operacionales y ambientales asociados a su actividad dentro de BuenOrigen.

El Dashboard proporciona una visión resumida de sus productos, ventas, disponibilidad de inventario, preparación de pedidos y CO₂ equivalente evitado mediante la comercialización de sus productos.

---

## Objetivo

Proporcionar al emprendedor información que facilite el seguimiento de su actividad comercial y ambiental, permitiendo conocer el desempeño de sus productos y las operaciones que requieren su atención.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Verificar que el usuario disponga del rol PRODUCER.
3. Validar la propiedad del perfil de emprendedor.
4. Consultar los productos asociados al emprendedor.
5. Obtener indicadores de disponibilidad e inventario.
6. Consultar las ventas correspondientes a sus productos.
7. Calcular los ingresos brutos por productos vendidos.
8. Considerar las devoluciones completadas.
9. Identificar los elementos de pedidos pendientes de preparación.
10. Calcular el CO₂ evitado asociado a las ventas.
11. Permitir consultas por períodos de tiempo.
12. Evitar la exposición de información perteneciente a otros emprendedores.

---

## Contrato de API

**Endpoint asociado:**

[GET /producers/:producerId/statistics](Endpoints#get-producersproduceridstatistics)

### Parámetros de ruta

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `producerId` | number | Identificador del emprendedor. |

### Parámetros de consulta

| Parámetro | Valores permitidos | Obligatorio |
| --- | --- | --- |
| `period` | day, month, year | No |

Cuando no se proporciona el parámetro period, los indicadores históricos consideran todos los períodos registrados.

La consulta requiere autenticación mediante JWT.

La solicitud no requiere cuerpo.

La definición completa del método HTTP, parámetros, DTO de respuesta y códigos HTTP se encuentra centralizada en [[Endpoints]] y [[DTOs]].

---

## Indicadores del Dashboard

El Dashboard del Emprendedor contempla tres grupos principales de indicadores.

### Indicadores de productos

| Indicador | Descripción |
| --- | --- |
| Total de productos | Cantidad de productos asociados al emprendedor. |
| Productos activos | Cantidad de productos que se encuentran activos. |
| Productos inactivos | Cantidad de productos desactivados. |
| Productos sin stock | Cantidad de productos activos que no disponen de unidades en inventario. |

Estos indicadores permiten conocer el estado actual del catálogo del emprendedor.

### Indicadores comerciales y operacionales

| Indicador | Descripción |
| --- | --- |
| Unidades vendidas | Cantidad neta de unidades correspondientes a pedidos entregados. |
| Ingresos brutos por ventas | Valor comercial histórico de las unidades vendidas, descontando las unidades devueltas. |
| Elementos pendientes de preparación | Elementos de pedidos asociados al emprendedor que requieren preparación. |

### Indicadores ambientales

| Indicador | Descripción |
| --- | --- |
| CO₂ evitado | Kilogramos de CO₂ equivalente asociados a las unidades vendidas y no devueltas. |

Todos los indicadores corresponden exclusivamente a los productos pertenecientes al emprendedor solicitado.

Los nombres exactos de los atributos de respuesta se encuentran centralizados en [[DTOs]].

---

## Propuesta de presentación del Dashboard

Frontend y Mobile pueden utilizar la información proporcionada por el Backend para construir una vista organizada de los indicadores.

```text
DASHBOARD DEL EMPRENDEDOR

Periodo: Historico | Dia | Mes | Ano

+----------------------+----------------------+
| Total de productos   | Productos activos    |
+----------------------+----------------------+
| Productos inactivos  | Productos sin stock  |
+----------------------+----------------------+

+----------------------+----------------------+
| Unidades vendidas    | Ingresos brutos      |
+----------------------+----------------------+

+----------------------+----------------------+
| CO2 evitado          | Pendientes de prep.  |
+----------------------+----------------------+

Accesos relacionados:

- Mis Productos
- Mis Ventas
- Perfil del Emprendedor
```

Esta representación es una propuesta de organización funcional.

El diseño visual definitivo corresponde a Frontend, Mobile y UX/UI.

---

## Períodos de consulta

El Backend permite consultar los indicadores históricos utilizando el parámetro period.

| Valor | Comportamiento |
| --- | --- |
| `day` | Considera el día calendario actual. |
| `month` | Considera el mes calendario actual. |
| `year` | Considera el año calendario actual. |
| Sin parámetro | Considera todo el historial disponible. |

Los períodos se determinan considerando la zona horaria America/Santiago.

El período se aplica a los indicadores históricos de ventas y CO₂ evitado.

Los indicadores de productos, inventario y preparación pendiente representan el estado actual, independientemente del período seleccionado.

### Ejemplos de consulta

**Histórico:**

```http
GET /producers/12/statistics
```

**Día actual:**

```http
GET /producers/12/statistics?period=day
```

**Mes actual:**

```http
GET /producers/12/statistics?period=month
```

**Año actual:**

```http
GET /producers/12/statistics?period=year
```

---

## Indicadores de productos

Los indicadores de productos se obtienen utilizando la información registrada en la tabla products.

El Backend diferencia los productos según su estado y disponibilidad de inventario.

| Situación | Total | Activos | Inactivos | Sin stock |
| --- | ---: | ---: | ---: | ---: |
| Producto activo con stock | Sí | Sí | No | No |
| Producto activo sin stock | Sí | Sí | No | Sí |
| Producto inactivo | Sí | No | Sí | No |

Los productos sin stock constituyen un subconjunto de los productos activos.

Estos indicadores permiten identificar productos que podrían requerir reposición de inventario o actualización de su estado comercial.

Para más información, consultar [[Mis Productos]].

---

## Unidades vendidas

El indicador de unidades vendidas considera los productos pertenecientes al emprendedor que forman parte de pedidos entregados.

No se considera la totalidad de los productos de un pedido cuando estos pertenecen a diferentes emprendedores.

### Ejemplo

Un pedido contiene:

| Producto | Emprendedor | Cantidad |
| --- | --- | ---: |
| Miel artesanal | Sabores de la Tierra | 2 |
| Vela aromática | Aromas del Bosque | 1 |
| Taza artesanal | Arte Circular | 1 |

Cuando el pedido es entregado:

| Emprendedor | Unidades vendidas |
| --- | ---: |
| Sabores de la Tierra | 2 |
| Aromas del Bosque | 1 |
| Arte Circular | 1 |

Cada emprendedor visualiza únicamente las unidades correspondientes a sus productos.

---

## Consideración de devoluciones

Las devoluciones completadas disminuyen las unidades vendidas netas del emprendedor.

```text
Unidades vendidas netas =
    Unidades de pedidos entregados
    - Unidades correspondientes a devoluciones completadas
```

### Ejemplo

| Concepto | Unidades |
| --- | ---: |
| Unidades correspondientes a pedidos entregados | 15 |
| Unidades devueltas | 3 |
| Unidades vendidas netas | 12 |

Las solicitudes de devolución pendientes, aprobadas o rechazadas no modifican el indicador.

Solo se consideran las devoluciones en estado COMPLETED.

---

## Ingresos brutos por ventas

El indicador comercial se calcula utilizando el precio unitario histórico registrado en los elementos de los pedidos. Corresponde a ventas brutas de productos netas de unidades devueltas, no a utilidades ni liquidaciones al emprendedor.

```text
Ingresos brutos por producto =
    Precio unitario historico × Unidades vendidas netas
```

Los ingresos brutos del emprendedor corresponden a la suma de los valores comerciales de sus productos vendidos.

### Ejemplo

| Producto | Precio unitario histórico | Unidades netas | Ingresos brutos |
| --- | ---: | ---: | ---: |
| Miel artesanal | 6291 | 2 | 12582 |
| Mermelada artesanal | 3990 | 3 | 11970 |
| Total | | 5 | 24552 |

Los valores monetarios se expresan en pesos chilenos.

### Alcance del indicador

Los ingresos brutos representan el valor comercial de los productos vendidos, considerando las devoluciones completadas.

El indicador:

- Utiliza precios históricos.
- Considera las ofertas aplicadas al confirmar la compra.
- Descuenta el valor bruto correspondiente a las unidades devueltas.
- No incorpora costos de envío.
- No descuenta el canje de Puntos Verdes.
- No representa liquidaciones o transferencias bancarias.
- No representa utilidades netas del emprendedor.

BuenOrigen no implementa actualmente un sistema de liquidación financiera individual para los emprendedores.

---

## Conservación de información histórica

El Backend utiliza los precios registrados en order_items y no los precios vigentes del catálogo.

Esto evita que las modificaciones posteriores de los productos alteren los indicadores históricos.

### Ejemplo

| Información | Valor |
| --- | ---: |
| Precio unitario registrado en la venta | 6291 |
| Precio vigente después de una actualización | 7500 |

El cálculo histórico utiliza el precio de 6291 pesos.

El mismo criterio se aplica a los valores históricos de CO₂ evitado.

---

## CO₂ evitado asociado a ventas

El Dashboard permite conocer el impacto ambiental estimado asociado a los productos comercializados por el emprendedor.

El cálculo utiliza el CO₂ evitado unitario histórico registrado en los elementos de pedidos entregados.

```text
CO₂ evitado =
    Suma de CO₂ evitado unitario historico × Unidades vendidas netas
```

### Ejemplo

| Producto | CO₂ unitario | Unidades netas | CO₂ evitado |
| --- | ---: | ---: | ---: |
| Producto A | 2.5000 kg | 2 | 5.0000 kg |
| Producto B | 1.2500 kg | 3 | 3.7500 kg |
| Total | | 5 | 8.7500 kg |

El indicador considera las devoluciones completadas.

Si posteriormente se devuelve una unidad del Producto A, el CO₂ evitado disminuye en 2.5000 kg.

El nuevo indicador corresponde a 6.2500 kg.

El resultado representa una estimación ambiental asociada a las ventas netas y no una certificación independiente de reducción de emisiones.

Para más información, consultar [[Huella Verde del Producto]].

---

## Pedidos pendientes de preparación

El Dashboard proporciona un indicador operacional relacionado con los elementos de pedidos que requieren preparación por parte del emprendedor.

BuenOrigen utiliza un único pedido general que puede contener productos de diferentes emprendedores.

Cada emprendedor administra únicamente la preparación de los productos que le pertenecen.

```mermaid
flowchart TD
    A[Pedido general] --> B[Producto emprendedor A]
    A --> C[Producto emprendedor B]
    A --> D[Producto emprendedor C]

    B --> E[Preparacion emprendedor A]
    C --> F[Preparacion emprendedor B]
    D --> G[Preparacion emprendedor C]

    E --> H[Seguimiento general del pedido]
    F --> H
    G --> H
```

El indicador permite identificar operaciones que requieren atención, sin atribuir al emprendedor la administración de productos pertenecientes a terceros.

El emprendedor no controla unilateralmente el estado general del pedido.

Para más información, consultar [[Mis Ventas]].

---

## Modelo de datos y persistencia

El Dashboard utiliza información previamente almacenada en PostgreSQL.

| Tabla | Responsabilidad |
| --- | --- |
| `users` | Identificar al usuario autenticado. |
| `producers` | Identificar al emprendedor. |
| `products` | Obtener los productos, estado e inventario. |
| `orders` | Consultar los pedidos y sus estados. |
| `order_items` | Obtener cantidades, precios históricos, preparación y CO₂ evitado. |
| `returns` | Identificar las devoluciones completadas. |
| `return_items` | Obtener las cantidades devueltas. |

### Relaciones principales

```mermaid
erDiagram
    USERS ||--o| PRODUCERS : posee
    PRODUCERS ||--o{ PRODUCTS : comercializa
    PRODUCTS ||--o{ ORDER_ITEMS : referencia
    ORDERS ||--|{ ORDER_ITEMS : contiene
    ORDERS ||--o{ RETURNS : genera
    RETURNS ||--|{ RETURN_ITEMS : contiene
    ORDER_ITEMS ||--o{ RETURN_ITEMS : referencia
```

No existe una tabla independiente para almacenar el Dashboard del Emprendedor.

Los indicadores se calculan a partir de la información persistida en los dominios correspondientes.

---

## Consultas y agregaciones en PostgreSQL

ProducersService ejecuta las consultas necesarias para obtener los indicadores del emprendedor.

Se utilizan mecanismos SQL como:

| Mecanismo | Responsabilidad |
| --- | --- |
| `COUNT` | Contabilizar productos y registros. |
| `SUM` | Obtener totales de unidades, ventas y CO₂ evitado. |
| `COALESCE` | Proporcionar valores cuando no existen resultados asociados. |
| `LEFT JOIN` | Relacionar información de productos, pedidos y devoluciones. |
| `FILTER` | Calcular agregaciones condicionadas. |
| `DATE_TRUNC` | Determinar períodos calendario. |

Los cálculos se realizan utilizando PostgreSQL y los mecanismos de acceso a datos proporcionados por TypeORM.

Esto permite obtener indicadores directamente desde la base de datos, sin almacenar resultados derivados de manera redundante.

---

## Autenticación y autorización

La consulta de estadísticas requiere un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El usuario debe disponer del rol PRODUCER.

El Backend utiliza:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación. |
| `RolesGuard` | Verificar los roles autorizados. |
| `CurrentUser` | Identificar al usuario autenticado. |
| `ProducersService` | Validar la propiedad del perfil y obtener los indicadores. |

Un emprendedor únicamente puede consultar las estadísticas correspondientes a su propio perfil.

Las consultas de estadísticas generales de BuenOrigen corresponden a operaciones administrativas independientes.

---

## Emprendedor sin ventas

La ausencia de ventas no representa un error.

Un emprendedor puede disponer de productos registrados sin haber generado compras entregadas.

En este caso, los indicadores históricos de unidades vendidas, ingresos brutos y CO₂ evitado corresponden a cero.

Los indicadores actuales de productos e inventario se mantienen según la información registrada.

---

## Relación con otros dominios

| Dominio | Información proporcionada |
| --- | --- |
| Producers | Identificación y validación del emprendedor. |
| Products | Catálogo, estado y disponibilidad de inventario. |
| Orders | Información de pedidos y ventas. |
| Returns | Información de devoluciones completadas. |
| Auth | Autenticación del usuario. |

El Dashboard reutiliza los dominios existentes.

No se requiere un `DashboardModule`, `DashboardController` o `DashboardService` independiente.

La consulta de estadísticas se encuentra integrada en ProducersController y ProducersService.

---

## Reglas de negocio

- El emprendedor debe estar autenticado.
- El usuario debe disponer del rol PRODUCER.
- La cuenta debe encontrarse activa.
- El emprendedor únicamente puede consultar sus propios indicadores.
- Los indicadores de productos deben considerar la información vigente.
- Los productos sin stock deben identificarse dentro de los productos activos.
- Las ventas deben considerar únicamente los productos pertenecientes al emprendedor.
- Los indicadores históricos deben considerar pedidos entregados.
- Los pedidos cancelados no deben contabilizarse como ventas.
- Las devoluciones completadas deben descontarse de las ventas.
- Las devoluciones pendientes, aprobadas o rechazadas no deben modificar los indicadores históricos.
- Los ingresos brutos deben calcularse utilizando precios históricos.
- El costo de envío no debe incluirse en los ingresos brutos del emprendedor.
- Los ingresos brutos no deben confundirse con utilidades o liquidaciones financieras.
- El CO₂ evitado debe calcularse utilizando valores históricos.
- Los indicadores de ventas deben admitir consultas por día, mes y año.
- Los indicadores actuales de productos e inventario no dependen del período solicitado.
- Los resultados derivados no deben almacenarse de manera redundante.
- Los cálculos deben realizarse en el Backend mediante consultas sobre PostgreSQL.
- La consulta del Dashboard no modifica la información almacenada.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Estadísticas obtenidas correctamente. |
| `400 Bad Request` | Identificador o período inválido. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso no autorizado al perfil solicitado. |
| `404 Not Found` | Emprendedor no encontrado. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

---

## Flujo de consulta del Dashboard

```mermaid
flowchart TD
    A[Emprendedor autenticado] --> B[Dashboard del Emprendedor]

    B --> C[Seleccionar periodo]
    C --> D[GET producers/producerId/statistics]

    D --> E[JwtAuthGuard]
    E --> F[RolesGuard]
    F --> G[Validar propiedad del perfil]

    G --> H{Acceso autorizado}

    H -->|No| I[Respuesta de error]
    H -->|Si| J[ProducersService]

    J --> K[(PostgreSQL)]

    K --> L[Indicadores de productos]
    K --> M[Indicadores de ventas]
    K --> N[Devoluciones completadas]
    K --> O[Preparacion pendiente]
    K --> P[Indicadores ambientales]

    L --> Q[Construir respuesta]
    M --> Q
    N --> Q
    O --> Q
    P --> Q

    Q --> R[HTTP 200]
    R --> S[Mostrar Dashboard]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `ProducersModule` | Organización del dominio de emprendedores. |
| `ProducersController` | Recepción de solicitudes de estadísticas. |
| `ProducersService` | Validaciones y cálculo de indicadores. |
| `ProducerEntity` | Representación persistente del emprendedor. |
| `ProductEntity` | Información de productos e inventario. |
| `OrderEntity` | Información de pedidos y estados. |
| `OrderItemEntity` | Información histórica de ventas y preparación. |
| `ReturnEntity` | Información de devoluciones. |
| `ReturnItemEntity` | Información de cantidades devueltas. |
| `DataSource` | Ejecución de consultas mediante TypeORM. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización basada en roles. |
| `CurrentUser` | Identificación del usuario autenticado. |

---

## Pruebas funcionales

Durante el desarrollo se realizaron consultas mediante la API y verificaciones sobre la información persistida en PostgreSQL.

### Ejemplo de resultado obtenido

Emprendedor: Sabores de la Tierra.

| Indicador | Resultado |
| --- | ---: |
| Total de productos | 8 |
| Productos activos | 8 |
| Productos inactivos | 0 |
| Productos sin stock | 1 |
| Unidades vendidas netas | 2 |
| Ingresos brutos por ventas | 11382 |
| CO₂ evitado | 5.5424 kg |
| Elementos pendientes de preparación | 0 |

Los valores corresponden a los datos de prueba disponibles durante la verificación de la funcionalidad.

Estos resultados pueden variar conforme se registren nuevas compras, productos, modificaciones de inventario y devoluciones.

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Endpoint de estadísticas del emprendedor | Implementado |
| Total de productos | Implementado |
| Productos activos | Implementado |
| Productos inactivos | Implementado |
| Productos sin stock | Implementado |
| Unidades vendidas netas | Implementado |
| Ingresos brutos por ventas | Implementado |
| CO₂ evitado asociado a ventas | Implementado |
| Indicador de preparación pendiente | Implementado |
| Consulta histórica | Implementado |
| Consulta por día | Implementado |
| Consulta por mes | Implementado |
| Consulta por año | Implementado |
| Consideración de devoluciones completadas | Implementado |
| Utilización de valores históricos | Implementado |
| Agregaciones mediante PostgreSQL | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización por roles | Implementado |
| Validación de propiedad | Implementado |
| Documentación en Swagger | Implementado |
| Liquidaciones financieras de emprendedores | No contemplado |

---

## Referencias

- [[Autenticación]]
- [[Perfil del Emprendedor]]
- [[Mis Productos]]
- [[Mis Ventas]]
- [[Nuestros Emprendedores]]
- [[Productos del Emprendedor]]
- [[Huella Verde del Producto]]
- [[Mis Compras]]
- [[Devoluciones]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]
