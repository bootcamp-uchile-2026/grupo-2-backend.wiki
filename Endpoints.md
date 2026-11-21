# Endpoints

La API REST de BuenOrigen Backend expone operaciones para las aplicaciones Frontend y Mobile, permitiendo consultar información, administrar recursos y ejecutar las reglas de negocio de la plataforma.

Durante el Hito 3 se consolidaron los servicios REST, incorporando persistencia mediante PostgreSQL, autenticación JWT, autorización por roles, validaciones y gestión de imágenes.

La página documenta 86 endpoints REST distribuidos en 17 controllers.

Los contratos de entrada y salida, parámetros y códigos de respuesta específicos de cada operación se encuentran documentados mediante OpenAPI y Swagger.

---

## 1. Métodos HTTP

| Método | Propósito |
|---|---|
| GET | Consultar recursos e información. |
| POST | Crear recursos o ejecutar operaciones específicas. |
| PATCH | Actualizar parcialmente recursos o gestionar sus estados. |
| DELETE | Eliminar recursos o asociaciones. |

Las rutas utilizan nombres en inglés y representan los recursos y operaciones correspondientes a cada dominio.

---

## 2. Autenticación y autorización

Los endpoints se clasifican según los mecanismos de autenticación y autorización definidos en los controllers.

| Acceso | Descripción |
|---|---|
| Público | No requiere autenticación. |
| Autenticado | Requiere un token JWT válido, sin una restricción explícita de rol en el controller. |
| CUSTOMER | Requiere autenticación y rol de cliente. |
| PRODUCER | Requiere autenticación y rol de emprendedor. |
| ADMIN | Requiere autenticación y rol de administrador. |
| CUSTOMER / ADMIN | Permite el acceso a cualquiera de los roles indicados. |

Las solicitudes dirigidas a endpoints protegidos deben incorporar el token de acceso mediante el encabezado HTTP:

```http
Authorization: Bearer <access_token>
```

La autorización por roles se complementa con validaciones de propiedad y acceso a los recursos en los servicios correspondientes.

Disponer del rol requerido no implica tener acceso a todos los recursos asociados a dicho rol.

Consultar [[Autenticación]] y [[Componentes Transversales]].

---

## 3. Autenticación

Controller: `AuthController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| POST | `/auth/login` | Autenticar al usuario mediante sus credenciales y generar el token JWT. | Público |

La autenticación mediante Google no se encuentra implementada y no constituye un requisito obligatorio del Hito 3.

Código fuente: [`auth.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/auth/auth.controller.ts).

Consultar [[Autenticación]].

---

## 4. Categorías

Controller: `CategoriesController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/categories` | Consultar las categorías existentes. | Público |
| GET | `/categories/:categoryId` | Consultar el detalle de una categoría. | Público |
| POST | `/categories/:categoryId/image` | Cargar una imagen representativa de una categoría. | ADMIN |

Durante el Hito 3 se simplificó la clasificación del catálogo mediante la eliminación de las subcategorías y sus correspondientes componentes Controller y Service, estableciendo una relación directa entre productos y categorías.

Código fuente: [`categories.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/categories/categories.controller.ts).

Consultar [[Categorías Existentes]] y [[Productos por Categoría]].

---

## 5. Productos

Controller: `ProductsController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/products` | Consultar el catálogo aplicando filtros, paginación y ordenamiento. | Público |
| GET | `/products/offers` | Consultar productos con ofertas vigentes. | Público |
| GET | `/products/best-sellers` | Consultar productos más vendidos. | Público |
| GET | `/products/new` | Consultar productos nuevos. | Público |
| GET | `/products/:productId` | Consultar el detalle de un producto. | Público |
| GET | `/products/:productId/green-footprint` | Consultar la Huella Verde del producto. | Público |
| GET | `/products/:productId/reviews` | Consultar las valoraciones de un producto. | Público |
| GET | `/products/:productId/related` | Consultar productos relacionados. | Público |

### Filtros generales del catálogo

El endpoint `GET /products` utiliza `ProductQueryDto`, que incorpora los siguientes parámetros opcionales:

| Parámetro | Tipo | Descripción |
|---|---|---|
| `search` | String | Buscar productos por nombre. |
| `categoryId` | Integer | Filtrar por categoría. |
| `producerId` | Integer | Filtrar por productor. |
| `minPrice` | Integer | Precio efectivo mínimo. |
| `maxPrice` | Integer | Precio efectivo máximo. |
| `available` | Boolean | Filtrar por disponibilidad de stock. |
| `onSale` | Boolean | Filtrar por ofertas vigentes. |
| `sustainabilityAttributeIds` | Integer[] | Filtrar por atributos de sustentabilidad. |

Los identificadores de atributos de sustentabilidad pueden enviarse separados por comas.

### Filtros especializados

El catálogo también contempla parámetros asociados a las características específicas de los productos.

| Parámetro | Descripción |
|---|---|
| `minWeightG` | Peso mínimo en gramos. |
| `maxWeightG` | Peso máximo en gramos. |
| `minVolumeMl` | Volumen mínimo en mililitros. |
| `maxVolumeMl` | Volumen máximo en mililitros. |
| `skinType` | Tipo de piel. |
| `material` | Material del producto. |
| `usageType` | Tipo de uso. |
| `applicationSurface` | Superficie de aplicación. |
| `fragrance` | Fragancia. |
| `format` | Formato del producto. |
| `productSize` | Talla del producto. |
| `color` | Color. |
| `petType` | Tipo de mascota. |

Los filtros especializados se relacionan con las características de las categorías correspondientes.

### Productos más vendidos

`BestSellingProductsQueryDto` contempla los siguientes parámetros:

| Parámetro | Tipo | Obligatorio | Restricción |
|---|---|---|---|
| `quantity` | Integer | Sí | Entre 1 y 100. |
| `categoryId` | Integer | No | Entero positivo. |

### Productos nuevos

`NewProductsQueryDto` incorpora la configuración predeterminada de ordenamiento por fecha de creación.

| Parámetro | Valor predeterminado |
|---|---|
| `sortBy` | `createdAt` |
| `sortDirection` | `DESC` |

### Ejemplos de consultas

```http
GET /products?search=polera
```

```http
GET /products?categoryId=9
```

```http
GET /products?minPrice=3000&maxPrice=15000
```

```http
GET /products?available=true&onSale=true
```

```http
GET /products?sustainabilityAttributeIds=11,12
```

```http
GET /products/best-sellers?quantity=5
```

Los identificadores utilizados en los ejemplos deben corresponder a registros existentes en la base de datos consultada.

Código fuente: [`products.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts).

Consultar:

- [[Búsqueda de Productos]]
- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Productos más Populares por Categoría]]
- [[Novedades o Nuevos Productos]]
- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

---

## 6. Productores

Controller: `ProducersController`.

### Consultas públicas

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/producers` | Consultar los emprendimientos disponibles. | Público |
| GET | `/producers/:producerId` | Consultar el detalle público de un emprendimiento. | Público |
| GET | `/producers/:producerId/products` | Consultar los productos públicos de un emprendimiento. | Público |

### Administración de productores

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| POST | `/producers` | Registrar un productor. | ADMIN |
| GET | `/producers/manage` | Consultar productores para administración. | ADMIN |
| GET | `/producers/:producerId/manage` | Consultar información administrativa de un productor. | ADMIN |
| PATCH | `/producers/:producerId/status` | Actualizar el estado de la cuenta del productor. | ADMIN |

### Perfil y estadísticas

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/producers/:producerId/profile` | Consultar el perfil privado del productor. | PRODUCER |
| PATCH | `/producers/:producerId/profile` | Actualizar información del perfil. | PRODUCER |
| GET | `/producers/:producerId/statistics` | Consultar estadísticas del emprendimiento. | PRODUCER |
| POST | `/producers/:producerId/profile/image` | Cargar una imagen de perfil. | PRODUCER |
| POST | `/producers/:producerId/logo` | Cargar el logo del emprendimiento. | PRODUCER |
| POST | `/producers/:producerId/banner` | Cargar el banner del emprendimiento. | PRODUCER |

### Administración de productos

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/producers/:producerId/products/manage` | Consultar los productos propios para administración. | PRODUCER |
| GET | `/producers/:producerId/products/:productId` | Consultar un producto propio para administración. | PRODUCER |
| POST | `/producers/:producerId/products` | Registrar un producto. | PRODUCER |
| PATCH | `/producers/:producerId/products/:productId` | Actualizar un producto. | PRODUCER |
| POST | `/producers/:producerId/products/:productId/images` | Incorporar una imagen al producto. | PRODUCER |
| PATCH | `/producers/:producerId/products/:productId/images/:imageId/primary` | Establecer la imagen principal del producto. | PRODUCER |
| DELETE | `/producers/:producerId/products/:productId/images/:imageId` | Eliminar una imagen del producto. | PRODUCER |

La eliminación de imágenes de productos utiliza explícitamente el código HTTP 204 No Content.

Las operaciones privadas contemplan validaciones de propiedad de los recursos correspondientes al productor autenticado.

Código fuente: [`producers.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/producers/producers.controller.ts).

Consultar:

- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]
- [[Perfil del Emprendedor]]
- [[Dashboard del Emprendedor]]
- [[Mis Productos]]

---

## 7. Clientes

Controller: `CustomersController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| POST | `/customers` | Registrar un cliente. | Público |
| GET | `/customers` | Consultar los clientes registrados. | ADMIN |
| GET | `/customers/:id` | Consultar información de un cliente. | CUSTOMER / ADMIN |
| PATCH | `/customers/:id` | Actualizar información de un cliente. | CUSTOMER / ADMIN |
| PATCH | `/customers/:id/status` | Actualizar el estado de la cuenta del cliente. | ADMIN |
| POST | `/customers/:customerId/profile/image` | Cargar una imagen de perfil. | CUSTOMER |
| GET | `/customers/:customerId/green-footprint` | Consultar la Huella Verde del cliente. | CUSTOMER |
| GET | `/customers/:customerId/green-points/movements` | Consultar el historial de movimientos de Puntos Verdes. | CUSTOMER |

El acceso de los clientes a sus recursos se complementa con las validaciones de propiedad correspondientes.

Código fuente: [`customers.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/customers/customers.controller.ts).

Consultar:

- [[Registro de Usuario]]
- [[Perfil de Usuario]]
- [[Huella Verde del Cliente]]
- [[Puntos Verdes]]

---

## 8. Direcciones

Controller: `AddressesController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/customers/:customerId/addresses` | Consultar las direcciones del cliente. | CUSTOMER |
| GET | `/customers/:customerId/addresses/:addressId` | Consultar una dirección específica. | CUSTOMER |
| POST | `/customers/:customerId/addresses` | Registrar una dirección. | CUSTOMER |
| PATCH | `/customers/:customerId/addresses/:addressId` | Actualizar una dirección. | CUSTOMER |
| PATCH | `/customers/:customerId/addresses/:addressId/default` | Establecer una dirección predeterminada. | CUSTOMER |
| DELETE | `/customers/:customerId/addresses/:addressId` | Eliminar una dirección. | CUSTOMER |

Código fuente: [`addresses.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/addresses/addresses.controller.ts).

Consultar [[Direcciones]].

---

## 9. Favoritos

Controller: `FavoritesController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/customers/:customerId/favorites` | Consultar favoritos del cliente. | CUSTOMER |
| POST | `/customers/:customerId/favorites` | Incorporar un producto a favoritos. | CUSTOMER |
| DELETE | `/customers/:customerId/favorites/:productId` | Eliminar un producto de favoritos. | CUSTOMER |

Código fuente: [`favorites.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/favorites/favorites.controller.ts).

Consultar [[Favoritos]].

---

## 10. Carrito de compras

Controller: `CartsController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/customers/:customerId/cart` | Consultar el carrito y sus totales. | CUSTOMER |
| POST | `/customers/:customerId/cart/items` | Incorporar un producto al carrito. | CUSTOMER |
| PATCH | `/customers/:customerId/cart/items/:productId` | Modificar la cantidad de un producto. | CUSTOMER |
| DELETE | `/customers/:customerId/cart/items/:productId` | Eliminar un producto del carrito. | CUSTOMER |
| DELETE | `/customers/:customerId/cart/items` | Vaciar el carrito. | CUSTOMER |

Código fuente: [`carts.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/carts/carts.controller.ts).

Consultar [[Carrito de Compras]].

---

## 11. Checkout

Controller: `CheckoutController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/customers/:customerId/checkout/preview` | Obtener la vista previa de la compra. | CUSTOMER |
| POST | `/customers/:customerId/checkout` | Confirmar la compra y registrar el pedido. | CUSTOMER |

El checkout contempla las validaciones de disponibilidad, stock, precios, dirección de despacho y canje de Puntos Verdes.

La confirmación de compra incorpora operaciones transaccionales para mantener la consistencia de los registros asociados.

El pago se simula mediante el Backend. La integración con una pasarela de pago externa no se encuentra implementada y no constituye un requisito obligatorio del Hito 3.

Código fuente: [`checkout.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/orders/checkout.controller.ts).

Consultar [[Carrito de Compras]], [[Mis Compras]] y [[Puntos Verdes]].

---

## 12. Pedidos del cliente

Controller: `CustomerOrdersController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/customers/:customerId/orders` | Consultar los pedidos del cliente. | CUSTOMER |
| GET | `/customers/:customerId/orders/:orderId` | Consultar el detalle de un pedido. | CUSTOMER |
| PATCH | `/customers/:customerId/orders/:orderId/cancel` | Cancelar un pedido conforme a las reglas de negocio. | CUSTOMER |

Código fuente: [`customer-orders.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/orders/customer-orders.controller.ts).

Consultar [[Mis Compras]].

---

## 13. Pedidos del emprendedor

Controller: `ProducerOrdersController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/producers/:producerId/orders` | Consultar los pedidos asociados al productor. | PRODUCER |
| GET | `/producers/:producerId/orders/:orderId` | Consultar el detalle correspondiente al productor. | PRODUCER |
| PATCH | `/producers/:producerId/orders/:orderId/items/:itemId/prepare` | Registrar la preparación de un producto del pedido. | PRODUCER |

Los productores pueden administrar únicamente los productos que les corresponden dentro de cada pedido.

Código fuente: [`producer-orders.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/orders/producer-orders.controller.ts).

Consultar [[Mis Ventas]].

---

## 14. Administración de pedidos

Controller: `AdminOrdersController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/orders` | Consultar pedidos para administración. | ADMIN |
| GET | `/orders/statistics` | Consultar estadísticas generales de pedidos y ventas. | ADMIN |
| GET | `/orders/:orderId` | Consultar el detalle administrativo de un pedido. | ADMIN |
| PATCH | `/orders/:orderId/status` | Gestionar el estado de un pedido. | ADMIN |

Código fuente: [`admin-orders.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/orders/admin-orders.controller.ts).

---

## 15. Devoluciones del cliente

Controller: `CustomerReturnsController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/customers/:customerId/returns` | Consultar las devoluciones del cliente. | CUSTOMER |
| GET | `/customers/:customerId/returns/:returnId` | Consultar el detalle de una devolución. | CUSTOMER |
| POST | `/customers/:customerId/returns` | Registrar una solicitud de devolución. | CUSTOMER |

Código fuente: [`customer-returns.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/returns/customer-returns.controller.ts).

Consultar [[Devoluciones]].

---

## 16. Administración de devoluciones

Controller: `AdminReturnsController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/returns` | Consultar devoluciones para administración. | ADMIN |
| GET | `/returns/:returnId` | Consultar el detalle administrativo de una devolución. | ADMIN |
| PATCH | `/returns/:returnId/status` | Gestionar el estado de una devolución. | ADMIN |

Código fuente: [`admin-returns.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/returns/admin-returns.controller.ts).

Consultar [[Devoluciones]].

---

## 17. Valoraciones

Controller: `ReviewsController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/customers/:customerId/reviews` | Consultar las valoraciones realizadas por un cliente. | CUSTOMER |
| POST | `/customers/:customerId/reviews` | Registrar una valoración de producto. | CUSTOMER |
| PATCH | `/customers/:customerId/reviews/:reviewId` | Actualizar una valoración existente. | CUSTOMER |

La consulta pública de las valoraciones de un producto se realiza mediante:

```http
GET /products/:productId/reviews
```

Código fuente: [`reviews.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/reviews/reviews.controller.ts).

Consultar [[Valoraciones de Producto]].

---

## 18. Artículos

Controller: `ArticlesController`.

### Consultas públicas

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/articles` | Consultar los artículos publicados. | Público |
| GET | `/articles/:articleId` | Consultar el detalle público de un artículo. | Público |

### Administración de artículos

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| POST | `/articles` | Registrar un artículo. | ADMIN |
| GET | `/articles/manage` | Consultar artículos para administración. | ADMIN |
| GET | `/articles/:articleId/manage` | Consultar el detalle administrativo de un artículo. | ADMIN |
| PATCH | `/articles/:articleId` | Actualizar información de un artículo. | ADMIN |
| PATCH | `/articles/:articleId/status` | Gestionar su estado de publicación. | ADMIN |
| POST | `/articles/:articleId/cover` | Cargar la imagen de portada del artículo. | ADMIN |

Código fuente: [`articles.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/articles/articles.controller.ts).

Consultar [[Artículos de nuestro Blog]].

---

## 19. Archivos

Controller: `FilesController`.

| Método | Ruta | Responsabilidad | Acceso |
|---|---|---|---|
| GET | `/files/:fileId` | Consultar los metadatos de un archivo público. | Público |
| GET | `/files/:fileId/content` | Obtener el contenido de un archivo público. | Público |
| GET | `/files/:fileId/private` | Obtener el contenido de un archivo privado. | Autenticado |

El parámetro `fileId` utiliza identificadores UUID y se valida mediante `ParseUUIDPipe`.

El acceso a los archivos públicos considera las condiciones de visibilidad correspondientes.

Las solicitudes de archivos privados requieren autenticación JWT y las validaciones de acceso implementadas en `FilesService`.

Código fuente: [`files.controller.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/files/files.controller.ts).

---

## 20. Carga de imágenes

Las operaciones de carga de imágenes se encuentran distribuidas entre los controllers correspondientes a cada dominio.

| Imagen | Método y ruta | Acceso |
|---|---|---|
| Perfil del cliente | `POST /customers/:customerId/profile/image` | CUSTOMER |
| Perfil del productor | `POST /producers/:producerId/profile/image` | PRODUCER |
| Logo del emprendimiento | `POST /producers/:producerId/logo` | PRODUCER |
| Banner del emprendimiento | `POST /producers/:producerId/banner` | PRODUCER |
| Imagen de producto | `POST /producers/:producerId/products/:productId/images` | PRODUCER |
| Imagen de categoría | `POST /categories/:categoryId/image` | ADMIN |
| Portada de artículo | `POST /articles/:articleId/cover` | ADMIN |

Las siete operaciones utilizan solicitudes `multipart/form-data`, mediante el campo `file`.

El procesamiento de archivos utiliza `FileInterceptor`, `@UploadedFile()` y los mecanismos de validación correspondientes.

Consultar [[Componentes Transversales]] y [[Servicios de la API]].

---

## 21. Archivos estáticos públicos

La aplicación utiliza `ServeStaticModule` para proporcionar acceso HTTP directo a determinadas imágenes públicas.

| Recurso | Ruta base |
|---|---|
| Imágenes de productos | `/public/productos/` |
| Logos de emprendimientos | `/public/logos/` |
| Banners de emprendimientos | `/public/banners/` |
| Imágenes de categorías | `/public/categorias/` |

Estas rutas corresponden a directorios de archivos estáticos y no a endpoints declarados mediante controllers REST.

El directorio base de almacenamiento se configura mediante la variable de entorno `BASE_ARCHIVOS`.

Ejemplo de URL de acceso:

```text
http://localhost:3000/public/productos/nombre-archivo.jpg
```

El nombre del archivo debe corresponder a una imagen existente.

Las imágenes privadas y las portadas de artículos disponen de mecanismos diferenciados de consulta mediante `FilesController`.

---

## 22. Parámetros de consulta

Los endpoints de consulta utilizan DTOs para definir y validar sus parámetros.

| DTO | Aplicación |
|---|---|
| `PaginationDto` | Paginación y ordenamiento de consultas. |
| `ProductQueryDto` | Búsqueda y filtros generales y especializados del catálogo. |
| `BestSellingProductsQueryDto` | Cantidad de resultados y categoría opcional para productos más vendidos. |
| `NewProductsQueryDto` | Consulta paginada de productos nuevos. |
| `OrderQueryDto` | Consultas de pedidos. |
| `ReturnQueryDto` | Consultas de devoluciones. |
| `StatisticsQueryDto` | Consultas estadísticas. |

La disponibilidad, obligatoriedad, tipos y restricciones de cada parámetro se encuentran definidos en los DTOs correspondientes.

Consultar [[DTOs]] y [[OpenAPI y Swagger]].

---

## 23. Códigos de respuesta HTTP

| Código | Significado | Aplicación general |
|---|---|---|
| 200 | OK | Operación exitosa. |
| 201 | Created | Creación exitosa u otras operaciones POST. |
| 204 | No Content | Operación exitosa sin cuerpo de respuesta. |
| 400 | Bad Request | Datos o parámetros inválidos. |
| 401 | Unauthorized | Autenticación inválida o inexistente. |
| 403 | Forbidden | Operación no autorizada. |
| 404 | Not Found | Recurso no encontrado. |
| 409 | Conflict | Conflicto con las reglas de negocio o restricciones del recurso. |
| 500 | Internal Server Error | Error interno de la aplicación. |

Los códigos específicos de cada endpoint se documentan mediante Swagger.

Consultar [[Componentes Transversales]].

---

## 24. Resumen de endpoints

### Distribución por controller

| Controller | Endpoints |
|---|---:|
| AuthController | 1 |
| CategoriesController | 3 |
| ProductsController | 8 |
| ProducersController | 20 |
| CustomersController | 8 |
| AddressesController | 6 |
| FavoritesController | 3 |
| CartsController | 5 |
| CheckoutController | 2 |
| CustomerOrdersController | 3 |
| ProducerOrdersController | 3 |
| AdminOrdersController | 4 |
| CustomerReturnsController | 3 |
| AdminReturnsController | 3 |
| ReviewsController | 3 |
| ArticlesController | 8 |
| FilesController | 3 |
| **Total** | **86** |

### Distribución por acceso

| Tipo de acceso | Endpoints |
|---|---:|
| Público | 19 |
| Protegido mediante JWT | 67 |
| **Total** | **86** |

Las operaciones de carga de imágenes forman parte de los 86 endpoints REST y no se contabilizan adicionalmente.

Las rutas de Swagger y los directorios de archivos estáticos no se consideran dentro de este recuento. Las cantidades reflejan las rutas enumeradas en esta página; para comprobar la API en ejecución se debe consultar Swagger/OpenAPI.

---

## 25. Documentación OpenAPI y Swagger

La documentación de los contratos de la API se encuentra disponible mediante Swagger.

| Recurso | Ruta local |
|---|---|
| Swagger UI | `http://localhost:3000/api` |
| OpenAPI JSON | `http://localhost:3000/api-json` |

Swagger permite consultar los métodos HTTP, rutas, parámetros, DTOs, ejemplos, respuestas y requisitos de autenticación de las operaciones.

Consultar [[OpenAPI y Swagger]].

---

## Documentación relacionada

- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Componentes Transversales]]
- [[DTOs]]
- [[OpenAPI y Swagger]]