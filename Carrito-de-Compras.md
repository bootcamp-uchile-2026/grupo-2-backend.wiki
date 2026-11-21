# Carrito de Compras

## Funcionalidad

Permite al cliente autenticado mantener y administrar una selección de productos que desea adquirir en BuenOrigen.

El carrito puede contener productos pertenecientes a diferentes emprendedores y se encuentra disponible desde distintas secciones del catálogo, con acceso directo desde el Header.

Desde la perspectiva del Backend, corresponde a un recurso persistente asociado al cliente, que permite gestionar productos, cantidades, precios e indicadores ambientales estimados.

---

## Objetivo

Permitir que Frontend y Mobile consulten y administren los productos incorporados al carrito de compras, proporcionando información actualizada sobre precios, disponibilidad, descuentos, puntos verdes y CO₂ evitado antes de confirmar una compra.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Validar la propiedad del carrito solicitado.
3. Consultar los productos incorporados al carrito.
4. Permitir agregar productos.
5. Permitir modificar las cantidades.
6. Permitir eliminar productos individualmente.
7. Permitir vaciar completamente el carrito.
8. Verificar la existencia y estado de los productos.
9. Validar las cantidades solicitadas y el stock disponible.
10. Aplicar los precios y ofertas vigentes.
11. Calcular los subtotales y descuentos.
12. Calcular los puntos verdes estimados.
13. Calcular el CO₂ evitado estimado.
14. Determinar si el carrito reúne las condiciones para iniciar la confirmación de compra.
15. Mantener la información del carrito en PostgreSQL.

---

## Contrato de API

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/customers/:customerId/cart` | Consultar el carrito. |
| POST | `/customers/:customerId/cart/items` | Agregar un producto. |
| PATCH | `/customers/:customerId/cart/items/:productId` | Actualizar la cantidad de un producto. |
| DELETE | `/customers/:customerId/cart/items/:productId` | Eliminar un producto. |
| DELETE | `/customers/:customerId/cart/items` | Vaciar completamente el carrito. |

### DTOs asociados

| DTO | Responsabilidad |
| --- | --- |
| [AddCartItemDto](DTOs#addcartitemdto) | Validar el producto y la cantidad que se desea agregar. |
| [UpdateCartItemDto](DTOs#updatecartitemdto) | Validar la nueva cantidad de un producto. |
| [CartResponseDto](DTOs#cartresponsedto) | Representar el carrito y sus indicadores calculados. |

Todas las operaciones requieren autenticación mediante JWT.

La definición completa de los métodos HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Gestión del carrito

### Consulta del carrito

```http
GET /customers/:customerId/cart
```

Permite obtener los productos incorporados al carrito y los indicadores calculados a partir de su contenido.

Cuando el carrito no contiene productos, se retorna un arreglo vacío de elementos, los indicadores correspondientes en cero y el atributo canCheckout en false.

Esta situación no se considera un error.

### Agregar producto

```http
POST /customers/:customerId/cart/items
```

El producto y la cantidad se proporcionan mediante AddCartItemDto.

```json
{
    "productId": 65,
    "quantity": 1
}
```

Antes de incorporar el producto, el Backend verifica:

- La propiedad del carrito.
- La existencia del producto.
- La disponibilidad del producto en el catálogo público.
- El stock disponible.
- La cantidad máxima permitida.

Si el producto ya existe en el carrito, la cantidad solicitada se suma a la cantidad previamente registrada.

No se crean elementos duplicados para un mismo producto dentro del carrito.

### Actualizar cantidad

```http
PATCH /customers/:customerId/cart/items/:productId
```

La nueva cantidad se proporciona mediante UpdateCartItemDto.

```json
{
    "quantity": 3
}
```

A diferencia de POST, esta operación reemplaza la cantidad existente por la cantidad informada.

La nueva cantidad debe encontrarse entre una y tres unidades y no puede superar el stock disponible.

### Eliminar producto

```http
DELETE /customers/:customerId/cart/items/:productId
```

Permite eliminar un producto específico del carrito.

La operación elimina únicamente el elemento asociado al carrito, sin modificar el producto original, su stock ni su precio.

### Vaciar carrito

```http
DELETE /customers/:customerId/cart/items
```

Permite eliminar todos los productos incorporados al carrito.

El carrito permanece asociado al cliente y puede utilizarse nuevamente.

---

## Gestión de cantidades

Cada producto puede encontrarse una única vez dentro del carrito, con una cantidad asociada.

BuenOrigen permite adquirir un máximo de tres unidades de un mismo producto.

### Diferencia entre POST y PATCH

| Operación | Cantidad inicial | Cantidad solicitada | Resultado |
| --- | ---: | ---: | ---: |
| POST | 0 | 1 | 1 |
| POST | 1 | 2 | 3 |
| PATCH | 3 | 1 | 1 |
| POST | 3 | 1 | Operación rechazada |

La cantidad resultante nunca debe superar el stock disponible ni el máximo de tres unidades por producto.

---

## Información del carrito

CartResponseDto representa la información del carrito y sus indicadores calculados.

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador único del carrito. |
| `customerId` | Identificador del cliente propietario. |
| `items` | Productos incorporados al carrito. |
| `totalProducts` | Cantidad de productos diferentes. |
| `totalItems` | Cantidad total de unidades. |
| `subtotal` | Subtotal calculado considerando los precios aplicables. |
| `totalDiscount` | Descuento total asociado a las ofertas de productos. |
| `totalCo2Avoided` | CO₂ evitado estimado para los productos incorporados. |
| `totalGreenPoints` | Puntos verdes estimados de la compra. |
| `canCheckout` | Indica si el carrito reúne las condiciones para continuar con la compra. |

Los indicadores se calculan a partir de los productos y cantidades incorporados.

No corresponde al Frontend establecer directamente estos valores.

---

## Cálculos del carrito

### Precios y ofertas

El Backend utiliza el precio vigente de cada producto.

Cuando existe una oferta válida dentro de su período de vigencia, se utiliza el precio de oferta como precio efectivo.

El subtotal de cada producto se obtiene mediante:

```text
Subtotal producto = Precio efectivo × Cantidad
```

El subtotal del carrito corresponde a la suma de los subtotales de sus productos.

### Descuentos

El descuento asociado a una oferta corresponde a la diferencia entre el precio normal y el precio efectivo.

```text
Descuento producto = (Precio normal - Precio efectivo) × Cantidad
```

El descuento total del carrito corresponde a la suma de los descuentos de sus productos.

Los descuentos por canje de puntos verdes se gestionan durante la confirmación de compra.

### CO₂ evitado estimado

Cada producto contiene un atributo que representa el CO₂ equivalente estimado que permite evitar por unidad.

```text
CO₂ producto = CO₂ evitado por unidad × Cantidad
```

El indicador total corresponde a la suma del CO₂ estimado de todos los productos incorporados.

Este valor se expresa en kilogramos de CO₂ equivalente.

### Puntos verdes estimados

BuenOrigen entrega 100 puntos verdes por cada kilogramo de CO₂ equivalente evitado, considerando el cálculo entero de puntos por unidad de producto.

```text
Puntos verdes por unidad = Parte entera de (CO₂ evitado × 100)

Puntos verdes producto = Puntos verdes por unidad × Cantidad
```

Los puntos verdes estimados del carrito corresponden a la suma de los puntos calculados para cada producto.

---

## Ejemplo de cálculo

Considerando dos productos del catálogo:

| Producto | Precio normal | Precio efectivo | Cantidad | CO₂ unitario | Puntos unitarios |
| --- | ---: | ---: | ---: | ---: | ---: |
| Miel artesanal | 6990 | 6291 | 2 | 3.0562 | 305 |
| Vela aromática | 4990 | 4491 | 1 | 2.2962 | 229 |

El carrito presenta los siguientes indicadores:

| Indicador | Resultado |
| --- | ---: |
| Productos diferentes | 2 |
| Unidades totales | 3 |
| Subtotal | 17073 |
| Descuento total | 1897 |
| CO₂ evitado estimado | 8.4086 kg |
| Puntos verdes estimados | 839 |

Los montos monetarios se expresan en pesos chilenos.

Los valores presentados corresponden a un ejemplo de cálculo.

---

## Disponibilidad y stock

Agregar productos al carrito no implica reservar ni descontar unidades del inventario.

El stock permanece disponible hasta que se realiza la confirmación de compra.

Por esta razón, un producto incorporado al carrito puede experimentar posteriormente modificaciones en:

- Precio normal.
- Precio de oferta.
- Stock.
- Estado activo o inactivo.
- Disponibilidad del emprendedor.

El Backend considera la información vigente del producto al consultar el carrito. Por eso los totales mostrados son estimaciones previas a la confirmación de compra.

La disponibilidad debe validarse nuevamente durante la confirmación de compra.

---

## Validación para confirmar compra

El atributo canCheckout permite informar al Frontend si el carrito reúne las condiciones necesarias para continuar con el proceso de compra.

| Situación | canCheckout |
| --- | --- |
| Carrito vacío | false |
| Carrito con productos disponibles y cantidades válidas | true |
| Carrito con productos no disponibles | false |
| Carrito con cantidades superiores al stock disponible | false |

Este atributo no reemplaza las validaciones realizadas durante la confirmación efectiva del pedido.

El Backend verifica nuevamente las condiciones de compra antes de registrar el pedido y modificar el inventario.

---

## Persistencia de la información

El carrito se encuentra implementado mediante PostgreSQL y TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `customers` | Identificar al cliente propietario. |
| `carts` | Representar el carrito asociado al cliente. |
| `cart_items` | Almacenar los productos y cantidades incorporadas. |
| `products` | Proporcionar información comercial y disponibilidad vigente. |

### Relaciones

```mermaid
erDiagram
    CUSTOMERS ||--|| CARTS : posee
    CARTS ||--o{ CART_ITEMS : contiene
    PRODUCTS ||--o{ CART_ITEMS : referencia

    CUSTOMERS {
        int id PK
    }

    CARTS {
        int id PK
        int customer_id FK
    }

    CART_ITEMS {
        int cart_id FK
        int product_id FK
        int quantity
    }

    PRODUCTS {
        int id PK
        int stock
        int price
    }
```

Cada cliente dispone de un carrito creado automáticamente durante su registro.

Los productos pueden incorporarse a distintos carritos pertenecientes a diferentes clientes.

La información comercial del producto no se duplica en los elementos del carrito.

---

## Transacciones y consistencia

Las operaciones de modificación del carrito utilizan mecanismos transaccionales de TypeORM para mantener la consistencia de los datos.

Las validaciones de cantidades y disponibilidad se realizan antes de completar las modificaciones correspondientes.

Las restricciones de persistencia complementan las validaciones de negocio y contribuyen a evitar registros duplicados.

---

## Autenticación y autorización

Todas las operaciones del carrito requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar los roles autorizados. |
| `CurrentUser` | Identificar al usuario autenticado. |
| `CustomersService` | Validar el cliente y la propiedad del perfil. |

Los clientes únicamente pueden consultar y modificar sus propios carritos.

No se contempla la administración de carritos para compradores invitados.

---

## Relación con puntos verdes y Huella Verde

Los puntos verdes y el CO₂ evitado presentados en el carrito corresponden únicamente a estimaciones.

Agregar productos al carrito no implica:

- Acreditar puntos verdes al cliente.
- Registrar movimientos de puntos verdes.
- Incrementar la Huella Verde acumulada.
- Descontar stock.
- Registrar una compra.
- Generar un pedido.

Los puntos verdes asociados a compras se acreditan cuando el pedido alcanza el estado DELIVERED.

El CO₂ evitado acumulado del cliente también se obtiene a partir de compras entregadas, considerando las devoluciones completadas.

---

## Relación con la confirmación de compra

Una vez que el carrito reúne las condiciones necesarias, el cliente puede continuar con el proceso de confirmación de compra.

Durante dicho proceso, el Backend realiza nuevamente las validaciones de precios, disponibilidad, cantidades y dirección de entrega.

Además, permite aplicar el canje de puntos verdes conforme a las reglas de negocio establecidas.

Cuando la confirmación de compra finaliza exitosamente, se registra el pedido, se actualiza el stock y se vacía el carrito.

---

## Reglas de negocio

- El cliente debe estar autenticado.
- La cuenta del cliente debe encontrarse activa.
- Cada cliente dispone de un carrito.
- El cliente únicamente puede administrar su propio carrito.
- Un carrito puede contener productos de distintos emprendedores.
- El producto debe existir y encontrarse activo para ser incorporado.
- La cantidad debe ser un número entero positivo.
- Se permite un máximo de tres unidades del mismo producto.
- Las cantidades solicitadas no pueden superar el stock disponible.
- Un producto no debe generar elementos duplicados dentro del carrito.
- POST incrementa la cantidad existente de un producto.
- PATCH reemplaza la cantidad existente de un producto.
- Los precios deben considerar las ofertas vigentes.
- Los subtotales e indicadores deben calcularse en el Backend.
- Eliminar elementos del carrito no modifica los productos originales.
- Agregar productos al carrito no reserva ni descuenta stock.
- Agregar productos al carrito no acredita puntos verdes.
- Agregar productos al carrito no incrementa la Huella Verde acumulada.
- La disponibilidad debe comprobarse nuevamente al confirmar la compra.
- El carrito se vacía después de una confirmación de compra exitosa.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta, actualización o eliminación exitosa. |
| `201 Created` | Producto agregado correctamente al carrito. |
| `400 Bad Request` | Identificadores o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a un carrito no autorizado. |
| `404 Not Found` | Cliente, carrito, producto o elemento no encontrado. |
| `409 Conflict` | Stock insuficiente o conflicto con las cantidades permitidas. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

Las operaciones `DELETE` no requieren un cuerpo en la solicitud. El cuerpo y el código exactos de la respuesta dependen del contrato publicado en Swagger; consultar [[Endpoints]].

---

## Relación con el Header

El cliente puede acceder al carrito desde el Header y consultar los productos incorporados durante su navegación por el catálogo.

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Carrito de Compras]

    B --> C[Consultar carrito]
    B --> D[Agregar producto]
    B --> E[Modificar cantidad]
    B --> F[Eliminar producto]
    B --> G[Vaciar carrito]

    C --> H[GET cart]
    D --> I[POST cart/items]
    E --> J[PATCH cart/items/productId]
    F --> K[DELETE cart/items/productId]
    G --> L[DELETE cart/items]

    H --> M[Autenticacion y autorizacion]
    I --> M
    J --> M
    K --> M
    L --> M

    M --> N[CartsController]
    N --> O[CartsService]

    O --> P[Validar propiedad y reglas de negocio]
    P --> Q[(PostgreSQL)]

    O --> R[ProductsService]
    R --> S[Precios y disponibilidad]

    Q --> T[Calcular indicadores]
    S --> T

    T --> U[CartResponseDto]
    U --> V[Mostrar carrito actualizado]

    V --> W{canCheckout}

    W -->|False| X[Revisar carrito]
    W -->|True| Y[Confirmacion de compra]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `CartsModule` | Organización del dominio de carrito de compras. |
| `CartsController` | Recepción de solicitudes HTTP. |
| `CartsService` | Gestión de productos, cantidades e indicadores del carrito. |
| `CartEntity` | Representación persistente del carrito. |
| `CartItemEntity` | Representación de los productos incorporados. |
| `CustomersService` | Validaciones del cliente y propiedad del perfil. |
| `ProductsService` | Consulta de productos, precios y disponibilidad. |
| `AddCartItemDto` | Validación de datos para agregar productos. |
| `UpdateCartItemDto` | Validación de cantidades. |
| `CartResponseDto` | Contrato de respuesta del carrito. |
| `CartNotFoundError` | Identificación de carritos inexistentes. |
| `CartItemNotFoundError` | Identificación de elementos inexistentes. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización mediante roles. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta del carrito | Implementado |
| Incorporación de productos | Implementado |
| Actualización de cantidades | Implementado |
| Eliminación de productos | Implementado |
| Vaciado del carrito | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Creación automática durante el registro | Implementado |
| Validación de stock | Implementado |
| Máximo de tres unidades por producto | Implementado |
| Prevención de elementos duplicados | Implementado |
| Cálculo de subtotales | Implementado |
| Cálculo de descuentos | Implementado |
| Aplicación de ofertas vigentes | Implementado |
| Cálculo de CO₂ evitado estimado | Implementado |
| Cálculo de puntos verdes estimados | Implementado |
| Validación canCheckout | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización por roles | Implementado |
| Validación de propiedad | Implementado |
| Integración con confirmación de compra | Implementado |
| Documentación en Swagger | Implementado |

---

## Referencias

- [[Autenticación]]
- [[Registro de Usuario]]
- [[Perfil de Usuario]]
- [[Búsqueda de Productos]]
- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Direcciones]]
- [[Mis Compras]]
- [[Puntos Verdes]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
