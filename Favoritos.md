# Favoritos

## Funcionalidad

Permite al cliente autenticado guardar productos de su interés para consultarlos posteriormente.

Esta funcionalidad se encuentra disponible desde distintas secciones de BuenOrigen:

- Búsqueda de Productos.
- Página de Inicio.
- Detalle de Producto.
- Listados del catálogo.
- Página de Favoritos.

Desde la perspectiva del Backend, corresponde a una relación persistente entre los clientes y los productos del catálogo.

---

## Objetivo

Permitir que Frontend y Mobile consulten, agreguen y eliminen productos favoritos, manteniendo una lista independiente para cada cliente.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado mediante JWT.
2. Validar la autorización sobre el perfil solicitado.
3. Consultar los productos favoritos del cliente.
4. Verificar la existencia y disponibilidad pública del producto antes de agregarlo.
5. Evitar relaciones duplicadas entre clientes y productos.
6. Registrar las asociaciones en PostgreSQL.
7. Permitir eliminar productos de favoritos.
8. Reutilizar la información disponible en el dominio de productos.
9. Retornar la información necesaria para representar los productos favoritos.
10. Garantizar que eliminar un favorito no modifique el producto original.

---

## Contrato de API

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/customers/:customerId/favorites` | Consultar los productos favoritos. |
| POST | `/customers/:customerId/favorites` | Agregar un producto a favoritos. |
| DELETE | `/customers/:customerId/favorites/:productId` | Eliminar un producto de favoritos. |

### DTOs asociados

| DTO | Responsabilidad |
| --- | --- |
| [AddFavoriteDto](DTOs#addfavoritedto) | Validar el identificador del producto que se desea agregar. |
| [FavoriteProductDto](DTOs#favoriteproductdto) | Representar la información de un producto favorito. |

Todas las operaciones requieren autenticación mediante JWT.

La definición completa de los métodos HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Gestión de productos favoritos

### Consulta de favoritos

```http
GET /customers/:customerId/favorites
```

Permite obtener los productos favoritos asociados al cliente.

La respuesta corresponde a un arreglo de FavoriteProductDto.

Si el cliente no dispone de productos favoritos visibles en el catálogo, el Backend devuelve un arreglo vacío.

```json
[]
```

Esta situación corresponde a una respuesta HTTP 200 y no representa un error.

La consulta no utiliza paginación.

### Agregar producto a favoritos

```http
POST /customers/:customerId/favorites
```

El identificador del producto se proporciona mediante AddFavoriteDto.

```json
{
    "productId": 65
}
```

El Backend verifica:

- La existencia del cliente.
- La autorización sobre el perfil solicitado.
- La existencia del producto en el catálogo público.
- Que el producto no haya sido agregado previamente a favoritos.

Cuando las validaciones son exitosas, se registra la asociación y se retorna la información del producto agregado.

### Eliminar producto de favoritos

```http
DELETE /customers/:customerId/favorites/:productId
```

Esta operación elimina exclusivamente la asociación entre el cliente y el producto.

No modifica ni elimina:

- El producto del catálogo.
- El precio.
- El stock.
- Las imágenes.
- Los atributos especializados.
- Las valoraciones.
- Las asociaciones de otros clientes.

Cuando la operación es exitosa, el Backend devuelve HTTP 204 sin cuerpo de respuesta.

Si la asociación no existe, se genera una respuesta HTTP 404.

---

## Información de los productos favoritos

La información de los productos favoritos se obtiene reutilizando los mecanismos de consulta y transformación del dominio Products.

FavoriteProductDto representa la información comercial del producto.

| Atributo | Descripción |
| --- | --- |
| `id` | Identificador del producto. |
| `name` | Nombre del producto. |
| `producerId` | Identificador del emprendedor. |
| `producerName` | Nombre comercial del emprendedor. |
| `categoryId` | Identificador de la categoría. |
| `price` | Precio normal. |
| `offerPrice` | Precio de oferta vigente, cuando corresponda. |
| `finalPrice` | Precio efectivo del producto. |
| `discountPercentage` | Porcentaje de descuento. |
| `stock` | Cantidad disponible. |
| `available` | Disponibilidad del producto. |
| `co2Avoided` | CO₂ estimado que permite evitar una unidad del producto. |
| `greenPoints` | Puntos verdes asociados a una unidad del producto. |
| `rating` | Promedio de valoraciones. |
| `reviewCount` | Cantidad de valoraciones. |
| `primaryImageFileId` | Identificador de la imagen principal, cuando corresponda. |

La información comercial no se duplica en la tabla de favoritos.

Los precios, ofertas, stock y valoraciones se obtienen a partir de la información vigente del producto.

---

## Modelo de datos y persistencia

La funcionalidad se encuentra implementada mediante la entidad FavoriteEntity y la tabla favorites de PostgreSQL.

| Atributo | Descripción |
| --- | --- |
| `customerId` | Identificador del cliente. |
| `productId` | Identificador del producto. |
| `createdAt` | Fecha y hora de creación de la asociación. |

### Clave primaria compuesta

La tabla favorites utiliza una clave primaria compuesta por los siguientes atributos:

```text
customer_id + product_id
```

Esta restricción impide almacenar más de una asociación entre un mismo cliente y un mismo producto.

### Relaciones

```mermaid
erDiagram
    CUSTOMERS ||--o{ FAVORITES : registra
    PRODUCTS ||--o{ FAVORITES : referencia

    CUSTOMERS {
        int id PK
    }

    FAVORITES {
        int customer_id PK, FK
        int product_id PK, FK
        timestamp created_at
    }

    PRODUCTS {
        int id PK
    }
```

Un cliente puede tener múltiples productos favoritos y un producto puede encontrarse en los favoritos de diferentes clientes.

La entidad FavoriteEntity permite representar esta relación de muchos a muchos.

---

## Autenticación y autorización

Las operaciones de favoritos requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza los siguientes componentes:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación. |
| `RolesGuard` | Verificar los roles autorizados. |
| `CurrentUser` | Identificar al usuario autenticado. |
| `CustomersService` | Validar el perfil de cliente y las autorizaciones correspondientes. |

Los clientes únicamente pueden administrar sus propios favoritos.

Las operaciones que contemplan acceso administrativo se encuentran restringidas mediante los roles definidos en el Controller.

El identificador customerId proporcionado en la URL no reemplaza las validaciones de identidad y autorización.

---

## Reutilización del dominio Products

FavoritesService utiliza ProductsService para consultar y validar la información de los productos.

Entre los métodos reutilizados se encuentran:

| Método | Responsabilidad |
| --- | --- |
| `findPublicProduct()` | Consultar un producto disponible en el catálogo público. |
| `findFavoriteProduct()` | Obtener la información de un producto favorito. |
| `findFavoriteProducts()` | Obtener los productos favoritos de un cliente. |

La transformación de los productos reutiliza ProductMapper y los mecanismos de construcción de respuestas del dominio Products.

Esto permite mantener criterios consistentes para:

- Precios y ofertas vigentes.
- Disponibilidad de stock.
- Puntos verdes.
- CO₂ evitado.
- Valoraciones.
- Imágenes principales.

Los productos inactivos o pertenecientes a emprendedores inactivos no se muestran en el listado de favoritos.

Esto no implica necesariamente eliminar la asociación registrada en la base de datos.

---

## Reglas de negocio

- Las operaciones de favoritos requieren autenticación.
- Cada cliente dispone de una lista independiente de favoritos.
- Los clientes únicamente pueden administrar sus propios favoritos.
- El producto debe existir y encontrarse disponible en el catálogo público para agregarlo a favoritos.
- Un mismo cliente no puede agregar dos veces el mismo producto.
- Diferentes clientes pueden agregar el mismo producto a sus favoritos.
- Las asociaciones deben almacenarse en PostgreSQL.
- La unicidad de la asociación se garantiza mediante validaciones de negocio y una clave primaria compuesta.
- La eliminación de un favorito no debe eliminar ni modificar el producto original.
- Los productos que dejan de estar disponibles en el catálogo público no deben mostrarse en el listado de favoritos.
- Los productos sin stock pueden permanecer en favoritos si continúan activos en el catálogo.
- La información comercial de los favoritos debe corresponder a los datos vigentes del producto.
- Una lista sin favoritos debe devolver un arreglo vacío.
- Agregar un producto a favoritos no modifica el stock ni genera puntos verdes.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Productos favoritos consultados correctamente. |
| `201 Created` | Producto agregado correctamente a favoritos. |
| `204 No Content` | Asociación eliminada correctamente. |
| `400 Bad Request` | Identificadores o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Acceso a un perfil no autorizado. |
| `404 Not Found` | Cliente, producto o asociación no encontrada. |
| `409 Conflict` | Producto previamente agregado a favoritos. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

### Excepciones personalizadas

| Excepción | Situación |
| --- | --- |
| `CustomerNotFoundError` | Cliente no encontrado. |
| `ProductNotFoundError` | Producto no encontrado. |
| `FavoriteNotFoundError` | Asociación de favorito no encontrada. |
| `FavoriteAlreadyExistsError` | Asociación previamente registrada. |

Las excepciones se procesan mediante ResourceNotFoundFilter y ConflictFilter, según corresponda.

---

## Relación con el Header

Desde el Header, el cliente puede acceder a su listado de productos favoritos.

También puede agregar o eliminar favoritos desde las distintas páginas del catálogo.

```mermaid
flowchart TD
    A[Cliente autenticado] --> B[Header]
    A --> C[Catalogo de productos]

    B --> D[Consultar favoritos]
    C --> E[Agregar favorito]
    C --> F[Eliminar favorito]

    D --> G[GET /customers/:customerId/favorites]
    E --> H[POST /customers/:customerId/favorites]
    F --> I[DELETE /customers/:customerId/favorites/:productId]

    G --> J[Autenticacion y autorizacion]
    H --> J
    I --> J

    J --> K[FavoritesController]
    K --> L[FavoritesService]

    L --> M[Validar cliente y autorizacion]
    M --> N[Gestionar favoritos]

    N --> O[(PostgreSQL)]
    N --> P[ProductsService]

    P --> Q[ProductMapper]
    Q --> R[Respuesta HTTP]
    O --> R

    R --> S[Actualizar interfaz]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `FavoritesModule` | Organización del dominio de favoritos. |
| `FavoritesController` | Recepción de solicitudes HTTP. |
| `FavoritesService` | Lógica de negocio y gestión de asociaciones. |
| `FavoriteEntity` | Representación persistente de favoritos. |
| `CustomersService` | Validaciones del cliente y acceso al perfil. |
| `ProductsService` | Consulta y validación de productos. |
| `ProductMapper` | Transformación de información comercial. |
| `AddFavoriteDto` | Validación de datos de entrada. |
| `FavoriteProductDto` | Contrato de respuesta. |
| `FavoriteAlreadyExistsError` | Identificación de favoritos duplicados. |
| `FavoriteNotFoundError` | Identificación de asociaciones inexistentes. |
| `ResourceNotFoundFilter` | Gestión de recursos no encontrados. |
| `ConflictFilter` | Gestión de conflictos de negocio. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| FavoritesModule | Implementado |
| FavoritesController | Implementado |
| FavoritesService | Implementado |
| Consulta de favoritos | Implementado |
| Creación de favoritos | Implementado |
| Eliminación de favoritos | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Relación Customer - Product | Implementado |
| Prevención de duplicados | Implementado |
| Clave primaria compuesta | Implementado |
| Autenticación mediante JWT | Implementado |
| Autorización por roles | Implementado |
| Validación de propiedad | Implementado |
| Reutilización de ProductsService | Implementado |
| Gestión de excepciones personalizadas | Implementado |
| Documentación en Swagger | Implementado |

---

## Referencias

- [[Autenticación]]
- [[Perfil de Usuario]]
- [[Búsqueda de Productos]]
- [[Detalle de Producto]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Componentes Transversales]]
