# Valoraciones de Producto

## Funcionalidad

Permite consultar las valoraciones públicas asociadas a los productos disponibles en BuenOrigen.

Los clientes autenticados pueden registrar valoraciones de productos que hayan adquirido mediante pedidos entregados, consultar sus valoraciones y actualizar las evaluaciones realizadas previamente.

Cada nueva valoración válida genera **cinco Puntos Verdes** para el cliente. La actualización de una valoración existente no genera puntos adicionales.

---

## Objetivo

Proporcionar a Frontend y Mobile información sobre las experiencias de compra de los clientes, permitiendo consultar puntuaciones y comentarios relacionados con los productos del catálogo.

Además, incentivar la participación de los clientes mediante la asignación de Puntos Verdes y garantizar que las valoraciones correspondan a compras efectivamente realizadas y entregadas.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Consultar las valoraciones públicas asociadas a un producto.
2. Verificar la existencia del producto solicitado.
3. Proporcionar la información pública del autor de una valoración.
4. Identificar al cliente autenticado.
5. Validar la propiedad del perfil solicitado.
6. Consultar las valoraciones realizadas por el cliente.
7. Verificar que el cliente haya adquirido el producto mediante un pedido entregado.
8. Validar la puntuación y el comentario recibido.
9. Evitar valoraciones duplicadas para un mismo cliente y producto.
10. Registrar nuevas valoraciones.
11. Permitir actualizar valoraciones existentes.
12. Acreditar cinco Puntos Verdes por cada nueva valoración válida.
13. Mantener la consistencia de las operaciones mediante transacciones.
14. Proporcionar la puntuación promedio y cantidad de valoraciones de los productos.
15. Evitar la exposición de información personal sensible.

---

## Contrato de API

### Operaciones públicas

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/products/:productId/reviews` | Consultar las valoraciones públicas de un producto. |
| GET | `/products/:productId` | Consultar el detalle del producto, incluyendo su puntuación promedio y cantidad de valoraciones. |

### Operaciones del cliente

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/customers/:customerId/reviews` | Consultar las valoraciones realizadas por el cliente. |
| POST | `/customers/:customerId/reviews` | Registrar una nueva valoración. |
| PATCH | `/customers/:customerId/reviews/:reviewId` | Actualizar una valoración existente. |

Las operaciones privadas requieren autenticación mediante JWT.

La definición completa de los métodos HTTP, parámetros, DTOs y respuestas se encuentra centralizada en [[Endpoints]] y [[DTOs]].

---

## Consulta pública de valoraciones

```http
GET /products/:productId/reviews
```

Permite consultar las valoraciones públicas asociadas a un producto del catálogo.

El Backend verifica que el producto solicitado exista y se encuentre disponible para consulta pública.

La respuesta proporciona información relacionada con:

- Identificación de la valoración.
- Nombre público del autor.
- Puntuación.
- Comentario, cuando corresponda.

No se exponen datos privados del autor, como su correo electrónico, contraseña, teléfono o dirección.

### Producto sin valoraciones

Si el producto existe y no dispone de valoraciones públicas, la respuesta corresponde a una colección vacía.

Esta situación no representa un error.

Si el producto solicitado no existe o no se encuentra disponible para consulta pública, se genera una respuesta HTTP 404.

---

## Registro de valoraciones

```http
POST /customers/:customerId/reviews
```

Permite registrar una nueva valoración asociada a un producto previamente adquirido por el cliente.

### Ejemplo de solicitud

```json
{
    "productId": 97,
    "rating": 5,
    "comment": "Excelente producto, muy buena calidad."
}
```

Antes de registrar una nueva valoración, el Backend verifica:

- Que el cliente exista.
- Que la cuenta se encuentre activa.
- Que el usuario autenticado corresponda al cliente solicitado.
- Que el producto exista.
- Que el cliente haya adquirido el producto mediante un pedido entregado.
- Que no exista una valoración previa del mismo cliente para el producto.
- Que la puntuación y el comentario cumplan las validaciones correspondientes.

Cuando todas las validaciones son exitosas, se registra la valoración y se acreditan cinco Puntos Verdes.

---

## Compra verificada

Una valoración solo puede registrarse cuando existe una compra entregada que relaciona al cliente con el producto solicitado.

El Backend consulta los pedidos y sus elementos para verificar esta condición.

| Estado del pedido | Permite valorar |
| --- | --- |
| PENDING | No |
| CONFIRMED | No |
| PREPARING | No |
| SHIPPED | No |
| DELIVERED | Sí |
| CANCELLED | No |

No es suficiente agregar un producto al carrito o confirmar una compra.

El pedido debe encontrarse en estado `DELIVERED` para habilitar una nueva valoración.

Esta regla permite que las valoraciones correspondan a clientes que efectivamente han adquirido los productos.

---

## Puntuación

La puntuación se representa mediante el atributo rating.

Debe corresponder a un número entero entre uno y cinco.

| Puntuación | Representación |
| --- | --- |
| 1 | Una estrella. |
| 2 | Dos estrellas. |
| 3 | Tres estrellas. |
| 4 | Cuatro estrellas. |
| 5 | Cinco estrellas. |

La puntuación es obligatoria al registrar una nueva valoración.

Los valores decimales, negativos, iguales a cero o superiores a cinco no se encuentran permitidos.

La validación se realiza mediante los mecanismos de class-validator y ValidationPipe.

---

## Comentario

El comentario permite al cliente complementar su puntuación mediante una descripción de su experiencia con el producto.

El comentario es opcional.

Por lo tanto, es posible registrar una valoración proporcionando únicamente el producto y su puntuación.

```json
{
    "productId": 97,
    "rating": 4
}
```

También es posible registrar una valoración con un comentario.

```json
{
    "productId": 97,
    "rating": 5,
    "comment": "El producto cumplió con mis expectativas."
}
```

La obligatoriedad de la puntuación se mantiene independientemente de la existencia de un comentario.

---

## Unicidad de las valoraciones

Cada cliente puede registrar una única valoración por producto.

La cantidad de unidades adquiridas y la cantidad de compras realizadas no modifican esta restricción.

### Ejemplo

| Cliente | Producto | Resultado |
| --- | --- | --- |
| Cliente 6 | Producto 97 | Primera valoración permitida. |
| Cliente 6 | Producto 97 | Segunda valoración rechazada. |
| Cliente 6 | Producto 65 | Permitida si existe una compra entregada. |
| Cliente 7 | Producto 97 | Permitida si existe una compra entregada. |

La unicidad se garantiza mediante validaciones de negocio y una restricción de unicidad en PostgreSQL.

La restricción de unicidad documentada es:

```text
uq_reviews_customer_product
```

Esta restricción impide registrar múltiples valoraciones para la misma combinación de cliente y producto.

Los intentos de creación duplicada generan una respuesta HTTP 409.

---

## Consulta de valoraciones propias

```http
GET /customers/:customerId/reviews
```

Permite al cliente consultar las valoraciones realizadas anteriormente.

La operación requiere autenticación y validación de propiedad del perfil.

El cliente únicamente puede consultar las valoraciones asociadas a su propia cuenta mediante este endpoint.

Esta funcionalidad permite identificar los productos que ya han sido valorados y acceder posteriormente a la edición de sus evaluaciones.

---

## Actualización de valoraciones

```http
PATCH /customers/:customerId/reviews/:reviewId
```

Permite modificar la puntuación o el comentario de una valoración existente.

### Actualizar puntuación

```json
{
    "rating": 4
}
```

### Actualizar comentario

```json
{
    "comment": "Después de utilizar el producto, considero que tiene una excelente calidad."
}
```

### Actualizar puntuación y comentario

```json
{
    "rating": 5,
    "comment": "Muy recomendable."
}
```

### Eliminar el comentario

```json
{
    "comment": null
}
```

La actualización se realiza mediante PATCH, permitiendo modificar únicamente los atributos informados.

El cliente no puede modificar:

- El identificador de la valoración.
- El cliente propietario.
- El producto asociado.

La actualización de una valoración no genera nuevos Puntos Verdes.

---

## Puntuación promedio y cantidad de valoraciones

La información general de los productos incorpora indicadores obtenidos a partir de sus valoraciones.

| Atributo | Descripción |
| --- | --- |
| `rating` | Puntuación promedio del producto. |
| `reviewCount` | Cantidad de valoraciones del producto. |

### Ejemplo

Un producto dispone de tres valoraciones:

| Cliente | Puntuación |
| --- | ---: |
| Cliente A | 5 |
| Cliente B | 4 |
| Cliente C | 5 |

El promedio se calcula mediante:

```text
Promedio = (5 + 4 + 5) / 3
```

El producto presenta una puntuación promedio aproximada de 4.67 y un total de tres valoraciones.

Estos indicadores se obtienen a partir de la información registrada en PostgreSQL.

No se requiere almacenar permanentemente el promedio y la cantidad de valoraciones como atributos independientes del producto.

La transformación de la información comercial del producto se realiza mediante los mecanismos de consulta de ProductsService y ProductMapper.

---

## Relación con Puntos Verdes

Cada nueva valoración válida genera cinco Puntos Verdes para el cliente.

La acreditación se registra mediante un movimiento de tipo REVIEW.

| Operación | Puntos Verdes |
| --- | ---: |
| Crear una valoración válida | +5 |
| Actualizar una valoración | 0 |
| Eliminar el comentario de una valoración | 0 |
| Intentar registrar una valoración duplicada | 0 |
| Intentar valorar sin una compra entregada | 0 |

La creación de la valoración y la acreditación de puntos se ejecutan mediante una misma transacción.

Si alguna operación falla, no deben generarse registros parciales ni acreditaciones incorrectas.

Los puntos obtenidos por valoraciones no representan emisiones de CO₂ evitadas y no incrementan la Huella Verde acumulada del cliente.

Para más información, consultar [[Puntos Verdes]].

---

## Relación con devoluciones

Una devolución posterior a la compra no elimina automáticamente las valoraciones realizadas por el cliente.

Los cinco Puntos Verdes obtenidos por registrar una valoración tampoco se revierten como consecuencia de una devolución.

Se distingue entre:

| Origen de los puntos | Comportamiento ante una devolución |
| --- | --- |
| Compra del producto | Se revierten los puntos correspondientes a las unidades devueltas. |
| Valoración del producto | Se conservan los cinco puntos obtenidos. |

La valoración representa una experiencia del cliente con el producto adquirido.

Las devoluciones se gestionan mediante el dominio Returns, sin modificar automáticamente las valoraciones existentes.

Para más información, consultar [[Devoluciones]].

---

## Modelo de datos y persistencia

Las valoraciones se almacenan mediante PostgreSQL y TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `reviews` | Almacenar las valoraciones realizadas por los clientes. |
| `customers` | Identificar al cliente autor de la valoración. |
| `users` | Obtener la información pública del autor. |
| `products` | Identificar el producto valorado. |
| `orders` | Verificar la existencia de una compra entregada. |
| `order_items` | Verificar que el producto corresponda a la compra. |
| `green_point_movements` | Registrar los puntos obtenidos mediante valoraciones. |

### Información principal de una valoración

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador único de la valoración. |
| `customerId` | Identificador del cliente propietario. |
| `productId` | Identificador del producto valorado. |
| `rating` | Puntuación entre uno y cinco. |
| `comment` | Comentario opcional. |
| `createdAt` | Fecha y hora de creación. |
| `updatedAt` | Fecha y hora de última actualización. |

### Relaciones principales

```mermaid
erDiagram
    USERS ||--o| CUSTOMERS : posee
    CUSTOMERS ||--o{ REVIEWS : registra
    PRODUCTS ||--o{ REVIEWS : recibe

    CUSTOMERS {
        int id PK
    }

    PRODUCTS {
        int id PK
    }

    REVIEWS {
        int id PK
        int customer_id FK
        int product_id FK
        int rating
        text comment
    }
```

Un cliente puede realizar múltiples valoraciones correspondientes a diferentes productos.

Un producto puede recibir múltiples valoraciones pertenecientes a diferentes clientes.

La combinación customer_id y product_id debe ser única.

Para más información, consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## Separación de responsabilidades

La funcionalidad utiliza dos dominios principales.

| Dominio | Responsabilidad |
| --- | --- |
| Products | Consultar valoraciones públicas e incorporar indicadores de puntuación en los productos. |
| Reviews | Registrar, consultar y actualizar las valoraciones de los clientes. |

Esta separación permite mantener la consulta pública dentro del dominio de productos y centralizar la lógica de negocio relacionada con la administración de valoraciones en ReviewsService.

```mermaid
flowchart TD
    A[Frontend y Mobile] --> B[Detalle de Producto]
    A --> C[Cuenta de Cliente]

    B --> D[ProductsController]
    D --> E[ProductsService]

    C --> F[ReviewsController]
    F --> G[ReviewsService]

    E --> H[(PostgreSQL Reviews)]
    G --> H

    G --> I[Validar compra entregada]
    I --> J[(PostgreSQL Orders)]

    G --> K[Registrar puntos por valoracion]
    K --> L[(Green Point Movements)]
```

---

## Transacciones y consistencia

La creación de una valoración involucra dos operaciones relacionadas:

1. Registrar la valoración.
2. Registrar el movimiento de cinco Puntos Verdes.

Ambas operaciones deben realizarse dentro de una misma transacción mediante TypeORM.

Las validaciones de negocio y las restricciones de unicidad complementan los mecanismos transaccionales para evitar valoraciones y acreditaciones duplicadas.

Si el registro de la valoración o el movimiento de puntos falla, la transacción se revierte.

La modificación de una valoración existente no genera nuevos movimientos de Puntos Verdes.

---

## Autenticación y autorización

Las valoraciones públicas pueden consultarse sin autenticación.

Para registrar, consultar o actualizar valoraciones propias, el cliente debe proporcionar un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza los siguientes componentes:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar que el usuario disponga del rol autorizado. |
| `CurrentUser` | Identificar al usuario autenticado. |
| `CustomersService` | Validar la propiedad del perfil de cliente. |
| `ReviewsService` | Validar la propiedad de las valoraciones y sus reglas de negocio. |

Un cliente no puede modificar valoraciones pertenecientes a otros clientes.

La identificación del cliente mediante la URL no reemplaza las validaciones de autenticación y autorización.

---

## Reglas de negocio

- Las valoraciones públicas pueden consultarse sin autenticación.
- El producto debe existir para consultar sus valoraciones.
- El cliente debe estar autenticado para registrar o modificar valoraciones.
- La cuenta del cliente debe encontrarse activa.
- El cliente debe haber adquirido el producto mediante un pedido entregado.
- Cada valoración debe pertenecer a un cliente y a un producto.
- Cada cliente puede registrar una única valoración por producto.
- La puntuación debe ser un número entero entre uno y cinco.
- La puntuación es obligatoria al crear una valoración.
- El comentario es opcional.
- El cliente puede modificar la puntuación y el comentario de sus propias valoraciones.
- El cliente no puede modificar el producto asociado a una valoración existente.
- Cada nueva valoración válida genera cinco Puntos Verdes.
- Actualizar una valoración no genera puntos adicionales.
- Las valoraciones duplicadas deben ser rechazadas.
- La creación de valoraciones y acreditación de puntos debe ejecutarse mediante una transacción.
- Las devoluciones no eliminan automáticamente las valoraciones existentes.
- Las devoluciones no revierten los puntos obtenidos por realizar valoraciones.
- La información privada del autor no debe exponerse en las respuestas públicas. Los DTOs de salida deben limitar los datos del usuario a la información pública requerida.
- Los indicadores de puntuación y cantidad deben obtenerse a partir de las valoraciones registradas.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta o actualización exitosa. |
| `201 Created` | Valoración registrada correctamente. |
| `400 Bad Request` | Identificadores, puntuación o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Operación no autorizada. |
| `404 Not Found` | Cliente, producto o valoración no encontrada. |
| `409 Conflict` | Valoración duplicada o incumplimiento de las condiciones de compra. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

Las restricciones de PostgreSQL permiten identificar adicionalmente los intentos de registrar valoraciones duplicadas.

Los conflictos de negocio y las restricciones de unicidad se gestionan mediante los mecanismos de excepciones correspondientes, incluido `ConflictFilter`.

---

## Relación con Detalle de Producto

La página Detalle de Producto puede consultar de forma independiente la información general y las valoraciones públicas.

```mermaid
flowchart TD
    A[Detalle de Producto] --> B[Consultar informacion general]
    A --> C[Consultar valoraciones]

    B --> D[GET products/productId]
    C --> E[GET products/productId/reviews]

    D --> F[Informacion del producto]
    F --> G[Puntuacion promedio]
    F --> H[Cantidad de valoraciones]

    E --> I[Valoraciones publicas]

    G --> J[Mostrar informacion]
    H --> J
    I --> J
```

Esta separación permite que Frontend y Mobile consulten las valoraciones independientemente de la información principal del producto.

---

## Relación con Mis Compras

El cliente puede registrar valoraciones de productos adquiridos mediante pedidos entregados.

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Mis Compras]
    B --> C[Seleccionar producto adquirido]

    C --> D{Pedido entregado}

    D -->|No| E[Valoracion no permitida]
    D -->|Si| F{Valoracion existente}

    F -->|Si| G[Actualizar valoracion]
    F -->|No| H[Crear valoracion]

    H --> I[Ingresar puntuacion]
    I --> J[Comentario opcional]
    J --> K[POST customers/customerId/reviews]

    K --> L[Validar solicitud]

    subgraph TX[Transaccion PostgreSQL]
        L --> M[Registrar valoracion]
        M --> N[Registrar 5 puntos REVIEW]
    end

    N --> O[Valoracion registrada]

    G --> P[PATCH customers/customerId/reviews/reviewId]
    P --> Q[Actualizar puntuacion o comentario]
    Q --> R[Sin acreditacion adicional]

    O --> S[Consultar producto]
    R --> S
```

El Backend realiza las validaciones correspondientes, independientemente de las restricciones visuales implementadas en Frontend o Mobile.

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `ReviewsModule` | Organización del dominio de valoraciones. |
| `ReviewsController` | Recepción de solicitudes privadas de valoraciones. |
| `ReviewsService` | Lógica de creación, consulta y actualización de valoraciones. |
| `ReviewEntity` | Representación persistente de las valoraciones. |
| `ProductsModule` | Organización del dominio de productos. |
| `ProductsController` | Recepción de solicitudes de consulta pública. |
| `ProductsService` | Consulta de valoraciones públicas e indicadores de puntuación. |
| `ProductMapper` | Transformación de la información comercial del producto. |
| `CustomersService` | Validaciones del cliente y propiedad del perfil. |
| `CustomerEntity` | Representación del cliente autor de la valoración. |
| `OrderEntity` | Validación de compras entregadas. |
| `OrderItemEntity` | Identificación de productos adquiridos. |
| `GreenPointMovementEntity` | Registro de puntos obtenidos por valoraciones. |
| `ConflictFilter` | Gestión de conflictos de negocio y persistencia. |
| `ResourceNotFoundFilter` | Gestión de recursos no encontrados. |
| `DataSource` | Administración de transacciones. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización basada en roles. |

---

## Estado de implementación

Los estados de esta tabla reflejan las funcionalidades documentadas para el Backend del Hito 3. La ausencia de una operación de moderación, reporte o eliminación completa no implica que esté pendiente dentro de los requisitos de la entrega.

| Funcionalidad | Estado |
| --- | --- |
| Consulta pública de valoraciones | Implementado |
| Creación de valoraciones | Implementado |
| Consulta de valoraciones propias | Implementado |
| Actualización de valoraciones | Implementado |
| Validación de puntuación entre uno y cinco | Implementado |
| Comentario opcional | Implementado |
| Eliminación del comentario mediante actualización | Implementado |
| Validación de compra entregada | Implementado |
| Una valoración por cliente y producto | Implementado |
| Restricción de unicidad en PostgreSQL | Implementado |
| Puntuación promedio del producto | Implementado |
| Cantidad de valoraciones del producto | Implementado |
| Acreditación de cinco Puntos Verdes | Implementado |
| Prevención de acreditaciones duplicadas | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Procesamiento transaccional | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización y validación de propiedad | Implementado |
| Documentación en Swagger | Implementado |
| Eliminación completa de valoraciones | Fuera del alcance documentado |
| Moderación administrativa | Fuera del alcance documentado |
| Reporte de comentarios | Fuera del alcance documentado |

---

## Código fuente

- [Controlador de valoraciones](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/reviews/reviews.controller.ts)
- [Servicio de valoraciones](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/reviews/reviews.service.ts)
- [Controlador de productos](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts)

---

## Referencias

- [[Autenticación]]
- [[Perfil de Usuario]]
- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Productos Relacionados]]
- [[Mis Compras]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]
