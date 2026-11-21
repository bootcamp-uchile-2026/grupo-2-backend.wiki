# Servicios de la API

Esta página documenta las responsabilidades de los services de BuenOrigen Backend y su relación con los controllers, repositorios, entidades, DTOs y mappers.

Durante el Hito 3 los servicios fueron adaptados para trabajar con PostgreSQL mediante TypeORM, reemplazando la administración de datos en memoria.

---

# Separación de Responsabilidades

Los controllers reciben solicitudes HTTP y delegan las operaciones en los services.

Los services ejecutan las reglas de negocio, realizan consultas y administran las operaciones de persistencia correspondientes.

Los mappers permiten transformar las entidades y los resultados obtenidos en estructuras de respuesta.

```mermaid
flowchart LR
    A["Frontend / Mobile"] --> B["Controller"]
    B --> C["Service"]
    C --> D["Repository / QueryBuilder / EntityManager"]
    D --> E[("PostgreSQL")]
    E --> D
    D --> C
    C --> F["Mapper"]
    F --> G["DTO de respuesta"]
    G --> B
    B --> A
```

El diagrama representa el flujo conceptual de las operaciones de la API. No todos los servicios utilizan necesariamente todos los componentes representados.

Los DTOs también participan en la recepción y validación de los datos de entrada.

---

# Servicios Existentes

| Service | Responsabilidad |
|---|---|
| AuthService | Autenticación de usuarios y generación de tokens JWT. |
| CategoriesService | Consulta de categorías y administración de sus imágenes. |
| ProductsService | Consultas, administración y reglas de negocio del catálogo. |
| ProducersService | Gestión de productores, perfiles, productos e indicadores comerciales. |
| CustomersService | Gestión de clientes, Puntos Verdes y Huella Verde. |
| FavoritesService | Administración de productos favoritos. |
| ArticlesService | Consulta y administración de artículos. |
| CartsService | Administración del carrito de compras. |
| AddressesService | Administración de direcciones de despacho. |
| OrdersService | Checkout, pedidos, preparación, despacho y cancelaciones. |
| ReturnsService | Registro y gestión de devoluciones. |
| ReviewsService | Administración de valoraciones de clientes. |
| FilesService | Almacenamiento, validación y acceso a archivos. |

Los 13 servicios forman parte de la implementación del Backend.

---

# AuthService

Responsable de autenticar usuarios mediante sus credenciales y generar los tokens de acceso.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `login()` | Validar las credenciales del usuario y generar el token JWT. |

## Autenticación

El servicio considera:

- Identificación del usuario.
- Verificación de su estado activo.
- Validación de la contraseña mediante Argon2.
- Identificación del rol y perfil correspondiente.
- Generación del token JWT.

La validación de los tokens en solicitudes posteriores se realiza mediante `JwtStrategy` y los mecanismos de autenticación correspondientes.

La autenticación mediante Google no se encuentra implementada y no constituye un requisito obligatorio del Hito 3.

Código fuente: [`auth.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/auth/auth.service.ts).

Consultar [[Autenticación]].

---

# CategoriesService

Responsable de consultar las categorías almacenadas en PostgreSQL y administrar sus imágenes representativas.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `findAll()` | Consultar categorías paginadas y ordenadas. |
| `findOne()` | Consultar una categoría mediante su identificador. |
| `uploadImage()` | Cargar y asociar una imagen a una categoría. |

Utiliza el repositorio de `CategoryEntity` y reutiliza las funcionalidades de `FilesService` para la administración de imágenes.

Durante el Hito 3 se eliminaron las subcategorías y sus correspondientes componentes Controller y Service, estableciendo una relación directa entre productos y categorías.

Código fuente: [`categories.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/categories/categories.service.ts).

Consultar [[Categorías Existentes]].

---

# ProductsService

Responsable de centralizar las operaciones de consulta y administración del catálogo de productos.

## Consultas públicas

| Método | Responsabilidad |
|---|---|
| `findAll()` | Consultar productos aplicando filtros, paginación y ordenamiento. |
| `findProductsOnSale()` | Consultar productos con ofertas vigentes. |
| `findNewProducts()` | Consultar productos nuevos. |
| `findBestSellingProducts()` | Consultar productos según sus unidades netas vendidas, con filtro opcional por categoría. |
| `findOne()` | Consultar el detalle de un producto. |
| `findGreenFootprint()` | Consultar información ambiental del producto. |
| `findReviews()` | Consultar valoraciones paginadas. |
| `findRelatedProducts()` | Consultar productos relacionados. |

## Administración de productos

| Método | Responsabilidad |
|---|---|
| `create()` | Registrar un producto. |
| `update()` | Actualizar información de un producto. |
| `findManagedProducts()` | Consultar productos administrados por un productor. |
| `findManagedProduct()` | Consultar el detalle administrativo de un producto. |
| `addImage()` | Incorporar una imagen al producto. |
| `setPrimaryImage()` | Establecer la imagen principal. |
| `deleteImage()` | Eliminar una imagen asociada al producto. |

## Operaciones reutilizables

| Método | Responsabilidad |
|---|---|
| `findProductsByProducer()` | Consultar productos asociados a un productor. |
| `findFavoriteProduct()` | Obtener información de un producto favorito. |
| `findFavoriteProducts()` | Consultar productos favoritos de un cliente. |
| `findPublicProduct()` | Obtener un producto aplicando condiciones de visibilidad pública. |
| `getActiveOfferPrice()` | Determinar el precio de oferta vigente. |
| `calculateGreenPoints()` | Calcular los Puntos Verdes asociados al CO₂e evitado. |
| `findSpecializedDetails()` | Consultar las características especializadas del producto. |

## Reglas de negocio

El servicio centraliza las reglas relacionadas con:

- Visibilidad de productos y productores activos.
- Filtros generales y especializados.
- Paginación y ordenamiento.
- Precios y vigencia de ofertas.
- Características especializadas según categoría.
- Atributos de sustentabilidad.
- Imágenes y valoraciones.
- Cálculo de productos más vendidos.
- Cálculo de Puntos Verdes.

Los productos más vendidos se determinan considerando los pedidos entregados durante los últimos 30 días y descontando las unidades correspondientes a devoluciones completadas.

Los Puntos Verdes asociados al producto se calculan utilizando la regla de 100 puntos por kilogramo de CO₂e evitado, redondeando hacia abajo a puntos enteros.

El servicio utiliza repositorios, QueryBuilder, consultas SQL y transacciones conforme a las operaciones correspondientes.

Código fuente: [`products.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.service.ts).

Consultar [[Detalle de Producto]], [[Huella Verde del Producto]] y [[Mis Productos]].

---

# ProducersService

Responsable de gestionar la información pública y privada de los emprendimientos registrados en BuenOrigen.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `create()` | Registrar un productor. |
| `findAll()` | Consultar productores mediante los criterios de visibilidad pública. |
| `findOne()` | Consultar el detalle público de un productor. |
| `findManagedProducers()` | Consultar productores para administración. |
| `findManagedProducer()` | Consultar información administrativa de un productor. |
| `findProfile()` | Consultar el perfil privado del productor. |
| `updateProfile()` | Actualizar información del emprendimiento. |
| `updateStatus()` | Gestionar el estado de la cuenta. |
| `uploadImage()` | Administrar imágenes de perfil, logos y banners. |
| `getStatistics()` | Consultar indicadores comerciales y ambientales. |
| `validateOwnership()` | Validar la propiedad de los recursos del productor. |

## Administración del catálogo

ProducersService proporciona operaciones para la gestión del catálogo propio de cada emprendimiento.

| Método | Responsabilidad |
|---|---|
| `findProductsByProducer()` | Consultar los productos públicos del emprendimiento. |
| `findManagedProducts()` | Consultar los productos administrados por el productor. |
| `findManagedProduct()` | Consultar un producto para su administración. |
| `createProduct()` | Registrar un producto del emprendimiento. |
| `updateProduct()` | Actualizar un producto propio. |
| `addProductImage()` | Incorporar una imagen al producto. |
| `setPrimaryProductImage()` | Establecer la imagen principal. |
| `deleteProductImage()` | Eliminar una imagen del producto. |

El servicio reutiliza `ProductsService` para centralizar las operaciones del catálogo, incorporando las validaciones de propiedad correspondientes.

```mermaid
flowchart TD
    A["ProducersController"] --> B["ProducersService"]
    B --> C["Validación de propiedad"]
    B --> D["ProductsService"]
    B --> E["FilesService"]
    B --> F["Producer Repository"]
    D --> G["Operaciones del catálogo"]
    E --> H["Gestión de imágenes"]
    F --> I[("PostgreSQL")]
```

## Estadísticas

Las consultas estadísticas proporcionan información relacionada con:

- Productos registrados.
- Productos activos e inactivos.
- Productos sin stock.
- Unidades netas vendidas.
- Ventas netas.
- Productos pendientes de preparación.
- CO₂e evitado.

Código fuente: [`producers.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/producers/producers.service.ts).

Consultar [[Perfil del Emprendedor]], [[Dashboard del Emprendedor]] y [[Mis Productos]].

---

# CustomersService

Responsable del registro, consulta y administración de información de los clientes.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `create()` | Registrar un cliente. |
| `findAll()` | Consultar clientes mediante paginación. |
| `findOne()` | Consultar información de un cliente. |
| `update()` | Actualizar información del cliente. |
| `updateStatus()` | Gestionar el estado de la cuenta. |
| `uploadProfileImage()` | Administrar la imagen de perfil. |
| `validateOwnership()` | Validar la propiedad de los recursos del cliente. |
| `getGreenPointsBalance()` | Obtener el saldo de Puntos Verdes. |
| `findGreenPointMovements()` | Consultar el historial de movimientos de Puntos Verdes. |
| `getGreenFootprint()` | Consultar la Huella Verde del cliente. |

## Registro de clientes

El registro contempla la creación coordinada del usuario, cliente, carrito y movimiento de Puntos Verdes de bienvenida.

```mermaid
flowchart TD
    A["Registrar cliente"] --> B["Validar datos y correo"]
    B --> C["Generar hash de contraseña"]
    C --> D["Operaciones transaccionales"]
    D --> E["Crear usuario"]
    E --> F["Crear cliente"]
    F --> G["Crear carrito"]
    G --> H["Registrar 80 Puntos Verdes"]
    H --> I["Confirmar transacción"]
    I --> J["Retornar DTO de respuesta"]

    E -. Error .-> R["Rollback"]
    F -. Error .-> R
    G -. Error .-> R
    H -. Error .-> R
```

La transacción evita que queden registros parcialmente creados cuando ocurre un error durante las operaciones de persistencia.

## Puntos Verdes y Huella Verde

El saldo se obtiene a partir de los movimientos de Puntos Verdes asociados al cliente.

El historial permite consultar las operaciones que incrementan o disminuyen su saldo.

La Huella Verde considera la información ambiental asociada a las compras y devoluciones, conforme a las reglas de negocio correspondientes.

CustomersService se exporta para permitir que otros módulos reutilicen las validaciones de clientes y las operaciones relacionadas con sus recursos.

Código fuente: [`customers.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/customers/customers.service.ts).

Consultar [[Registro de Usuario]], [[Perfil de Usuario]], [[Puntos Verdes]] y [[Huella Verde del Cliente]].

---

# FavoritesService

Responsable de administrar los productos favoritos de los clientes.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `findAll()` | Consultar los favoritos del cliente. |
| `add()` | Incorporar un producto a favoritos. |
| `remove()` | Eliminar un producto de favoritos. |

El servicio contempla validaciones de propiedad, existencia de recursos y prevención de registros duplicados.

La relación entre el cliente y el producto se mantiene mediante `FavoriteEntity`, utilizando una clave primaria compuesta.

Reutiliza `CustomersService` para las validaciones del cliente y `ProductsService` para las consultas del catálogo.

Código fuente: [`favorites.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/favorites/favorites.service.ts).

Consultar [[Favoritos]].

---

# ArticlesService

Responsable de consultar y administrar los artículos del blog de BuenOrigen.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `findAll()` | Consultar artículos publicados. |
| `findOne()` | Consultar el detalle público de un artículo. |
| `create()` | Registrar un artículo. |
| `findManagedArticles()` | Consultar artículos para administración. |
| `findManagedArticle()` | Consultar el detalle administrativo de un artículo. |
| `update()` | Actualizar información de un artículo. |
| `updateStatus()` | Gestionar su estado de publicación. |
| `uploadCover()` | Cargar una imagen de portada. |

La consulta pública considera las condiciones de publicación y visibilidad del artículo.

Las operaciones administrativas permiten gestionar artículos independientemente de su disponibilidad mediante las consultas públicas.

El servicio utiliza el repositorio de `ArticleEntity` y reutiliza `FilesService` para administrar las imágenes de portada.

Código fuente: [`articles.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/articles/articles.service.ts).

Consultar [[Artículos de nuestro Blog]].

---

# CartsService

Responsable de administrar los productos y cantidades incorporados al carrito de compras de los clientes.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `findOne()` | Consultar el carrito y sus totales. |
| `add()` | Incorporar productos al carrito. |
| `update()` | Actualizar la cantidad de un producto. |
| `remove()` | Eliminar un producto. |
| `clear()` | Vaciar el carrito. |
| `findCartForUpdate()` | Obtener el carrito dentro de una operación transaccional con bloqueo. |

## Reglas de negocio

El servicio considera:

- Existencia y propiedad del carrito.
- Estado activo del cliente.
- Existencia y visibilidad de los productos.
- Cantidades entre 1 y 3 unidades por producto.
- Stock disponible.
- Precios y ofertas vigentes.
- Cálculo de subtotales, descuentos, Puntos Verdes y CO₂e evitado.

Las operaciones de modificación utilizan transacciones y bloqueo pesimista sobre el registro del carrito.

El carrito no descuenta stock, no genera pedidos y no acredita Puntos Verdes al cliente.

CartsService reutiliza las operaciones de `CustomersService` y `ProductsService`.

Código fuente: [`carts.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/carts/carts.service.ts).

Consultar [[Carrito de Compras]].

---

# AddressesService

Responsable de administrar las direcciones de despacho asociadas a los clientes.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `findAll()` | Consultar las direcciones del cliente. |
| `findOne()` | Consultar una dirección específica. |
| `create()` | Registrar una dirección. |
| `update()` | Actualizar información de una dirección. |
| `setDefault()` | Establecer una dirección predeterminada. |
| `remove()` | Eliminar una dirección. |

## Reglas de negocio

Las operaciones consideran la existencia, vigencia y propiedad de las direcciones.

El servicio incorpora el tratamiento de la dirección predeterminada y mecanismos para mantener la consistencia de estas operaciones ante modificaciones concurrentes.

Para ello utiliza transacciones y operaciones auxiliares como:

| Método interno | Responsabilidad |
|---|---|
| `findActiveAddress()` | Obtener una dirección activa del cliente. |
| `clearDefaultAddress()` | Eliminar la condición predeterminada anterior. |
| `lockCustomer()` | Bloquear el registro del cliente durante las operaciones correspondientes. |

Código fuente: [`addresses.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/addresses/addresses.service.ts).

Consultar [[Direcciones]].

---

# OrdersService

Responsable de centralizar las reglas de negocio asociadas al proceso de compra, creación de pedidos, preparación, despacho, cancelación y estadísticas.

El servicio es utilizado por los controllers de checkout, clientes, productores y administración.

## Checkout

| Método | Responsabilidad |
|---|---|
| `preview()` | Calcular la vista previa de una compra. |
| `confirm()` | Validar y confirmar una compra. |

La vista previa permite calcular productos, precios, descuentos, despacho, Puntos Verdes e importes asociados a la compra.

La confirmación vuelve a validar las condiciones de la operación antes de registrar el pedido.

## Consultas de pedidos

| Método | Responsabilidad |
|---|---|
| `findOrdersByCustomer()` | Consultar los pedidos del cliente. |
| `findOrderByCustomer()` | Consultar el detalle de un pedido del cliente. |
| `findOrdersByProducer()` | Consultar los pedidos asociados a un productor. |
| `findOrderByProducer()` | Consultar el detalle correspondiente al productor. |
| `findAllOrders()` | Consultar pedidos para administración. |
| `findOrderByAdmin()` | Consultar el detalle administrativo de un pedido. |
| `getStatistics()` | Obtener estadísticas de pedidos y ventas. |

## Gestión de pedidos

| Método | Responsabilidad |
|---|---|
| `cancelOrderByCustomer()` | Gestionar la cancelación solicitada por un cliente. |
| `updateOrderStatus()` | Gestionar las transiciones de estado del pedido. |
| `prepareOrderItem()` | Registrar la preparación de un producto por parte del emprendedor. |

## Confirmación de compra

La confirmación contempla operaciones relacionadas con:

- Validación del cliente y dirección de despacho.
- Consulta y validación del carrito.
- Disponibilidad y stock de productos.
- Precios y ofertas vigentes.
- Validación del saldo y canje de Puntos Verdes.
- Distribución de descuentos.
- Registro del pedido y sus productos.
- Simulación del pago.
- Actualización del stock.
- Registro de movimientos de Puntos Verdes.
- Actualización del carrito.

```mermaid
flowchart TD
    A["Solicitud de confirmación"] --> B["Validar cliente"]
    B --> C["Operaciones transaccionales"]
    C --> D["Bloquear registros correspondientes"]
    D --> E["Consultar y validar carrito"]
    E --> F["Validar productos, stock y dirección"]
    F --> G["Calcular importes y validar canje"]
    G --> H["Registrar pedido y productos"]
    H --> I["Actualizar stock y movimientos de puntos"]
    I --> J["Actualizar carrito"]
    J --> K["Confirmar transacción"]
    K --> L["Retornar pedido"]

    E -. Error .-> R["Rollback"]
    F -. Error .-> R
    G -. Error .-> R
    H -. Error .-> R
    I -. Error .-> R
    J -. Error .-> R
```

El diagrama representa conceptualmente las responsabilidades del proceso de confirmación y no la secuencia exacta de cada instrucción del método.

## Transacciones y concurrencia

OrdersService incorpora métodos auxiliares para bloquear registros y validar las condiciones de compra.

| Método interno | Responsabilidad |
|---|---|
| `lockCustomer()` | Bloquear el registro del cliente. |
| `lockProducts()` | Bloquear los productos involucrados en la operación. |
| `calculateCheckout()` | Calcular importes y condiciones de la compra. |
| `validateProductAvailability()` | Validar disponibilidad y stock. |
| `validateRedemption()` | Validar las condiciones del canje de Puntos Verdes. |
| `distributeDiscount()` | Distribuir el descuento correspondiente entre los productos. |
| `cancelOrder()` | Ejecutar las operaciones de cancelación. |
| `shipOrder()` | Gestionar las operaciones asociadas al despacho. |
| `deliverOrder()` | Gestionar las operaciones asociadas a la entrega. |

Estos mecanismos buscan mantener la consistencia de las operaciones que modifican simultáneamente pedidos, stock, carritos y Puntos Verdes.

## Alcance del pago

El proceso contempla la simulación y registro del pago asociado al pedido.

La integración con una pasarela de pago externa no está implementada. El checkout registra un pago simulado, sin procesar transacciones bancarias reales.

Código fuente: [`orders.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/orders/orders.service.ts).

Consultar [[Carrito de Compras]], [[Mis Compras]], [[Mis Ventas]] y [[Puntos Verdes]].

---

# ReturnsService

Responsable de administrar las solicitudes de devolución y sus efectos sobre las operaciones de compra.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `create()` | Registrar una solicitud de devolución. |
| `findAllByCustomer()` | Consultar las devoluciones del cliente. |
| `findOneByCustomer()` | Consultar el detalle de una devolución del cliente. |
| `findAllByAdmin()` | Consultar devoluciones para administración. |
| `findOneByAdmin()` | Consultar el detalle administrativo de una devolución. |
| `updateStatus()` | Gestionar las transiciones de estado de la devolución. |

## Procesamiento de devoluciones

| Método interno | Responsabilidad |
|---|---|
| `approveReturn()` | Procesar la aprobación de una devolución. |
| `rejectReturn()` | Procesar su rechazo. |
| `completeReturn()` | Ejecutar las operaciones asociadas a una devolución completada. |
| `updateOrderPaymentStatus()` | Actualizar el estado de pago del pedido cuando corresponde. |
| `findReturnedQuantities()` | Consultar las cantidades asociadas a devoluciones. |

## Reglas de negocio

El servicio contempla validaciones relacionadas con:

- Propiedad del pedido.
- Estado de la compra.
- Productos adquiridos.
- Cantidades disponibles para devolución.
- Solicitudes previamente registradas.
- Transiciones de estado permitidas.

El procesamiento considera los ajustes correspondientes sobre stock, Puntos Verdes y estados de pago.

Las operaciones de persistencia utilizan mecanismos transaccionales y bloqueos de registros cuando corresponde.

La actualización del estado de pago no representa la ejecución de un reembolso financiero real.

Código fuente: [`returns.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/returns/returns.service.ts).

Consultar [[Devoluciones]].

---

# ReviewsService

Responsable de administrar las valoraciones realizadas por los clientes.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `findAll()` | Consultar las valoraciones realizadas por un cliente. |
| `create()` | Registrar una valoración. |
| `update()` | Modificar una valoración existente. |

## Reglas de negocio

El servicio considera:

- Identificación y propiedad de los recursos del cliente.
- Existencia del producto.
- Validación de una compra entregada.
- Prevención de valoraciones duplicadas.
- Acreditación de 5 Puntos Verdes por una nueva valoración.

La modificación de una valoración existente no genera nuevamente el beneficio de Puntos Verdes.

El servicio incorpora el método `validateDeliveredPurchase()` para verificar la compra previa y mecanismos transaccionales asociados al registro de valoraciones.

Código fuente: [`reviews.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/reviews/reviews.service.ts).

Consultar [[Valoraciones de Producto]].

---

# FilesService

Responsable de gestionar las imágenes y archivos utilizados por las diferentes funcionalidades de BuenOrigen.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| `validateImage()` | Validar las imágenes recibidas. |
| `saveImage()` | Almacenar una imagen y registrar sus metadatos. |
| `findPublicFile()` | Consultar información de un archivo público. |
| `readPublicContent()` | Obtener el contenido de un archivo público. |
| `readPrivateContent()` | Obtener contenido privado aplicando validaciones de acceso. |
| `deletePhysicalImage()` | Eliminar un archivo del sistema de archivos. |

## Almacenamiento

FilesService utiliza `ImagesStorage` para administrar el almacenamiento físico de imágenes.

Los metadatos se registran mediante `FileEntity` en PostgreSQL.

El almacenamiento considera los siguientes directorios:

| Directorio | Contenido |
|---|---|
| productos | Imágenes de productos. |
| perfiles | Imágenes de perfil. |
| logos | Logos de emprendimientos. |
| banners | Banners de emprendimientos. |
| articulos | Imágenes de portada de artículos. |
| categorias | Imágenes de categorías. |

La ubicación base se determina mediante la variable de entorno `BASE_ARCHIVOS`.

## Acceso a archivos

El servicio diferencia el acceso público del acceso privado y considera las restricciones correspondientes a cada recurso.

Las imágenes públicas de productos, logos, banners y categorías también pueden consultarse mediante las rutas configuradas en `ServeStaticModule`.

FilesService se exporta para permitir que otros módulos reutilicen las operaciones de administración de imágenes.

Código fuente: [`files.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/files/files.service.ts).

---

# Operaciones de Persistencia

Los services utilizan TypeORM para realizar consultas y operaciones sobre PostgreSQL.

## Repository

Permite trabajar con entidades mediante operaciones como:

| Método | Propósito |
|---|---|
| `find()` | Consultar registros. |
| `findOne()` | Consultar un registro. |
| `create()` | Construir una instancia de una entidad. |
| `save()` | Persistir una entidad. |
| `delete()` | Eliminar registros. |

El método `create()` construye una instancia de la entidad, mientras que `save()` permite persistir sus datos.

## QueryBuilder

Permite construir consultas que requieren:

- Filtros combinados.
- Relaciones entre entidades.
- Ordenamiento y paginación.
- Agrupaciones.
- Funciones de agregación.
- Bloqueos de registros.

## Consultas SQL

Los servicios utilizan consultas SQL cuando requieren operaciones específicas de PostgreSQL.

Entre sus aplicaciones se encuentran:

- Cálculo de productos más vendidos.
- Cálculo de la Huella Verde del cliente.
- Estadísticas de pedidos.
- Estadísticas de productores.
- Cálculo de unidades y ventas netas.

## Transacciones

Las transacciones permiten ejecutar múltiples operaciones de persistencia como una unidad de trabajo.

El mecanismo utiliza `DataSource` y `EntityManager` para coordinar las operaciones correspondientes.

```mermaid
flowchart TD
    A["Service"] --> B["Iniciar transacción"]
    B --> C["EntityManager transaccional"]
    C --> D["Operaciones sobre PostgreSQL"]
    D --> E{"¿Operación exitosa?"}
    E -->|Sí| F["Commit"]
    E -->|No| G["Rollback"]
    F --> H["Cambios persistidos"]
    G --> I["Cambios revertidos"]
```

Las transacciones se utilizan en operaciones que requieren mantener la consistencia de múltiples registros, como el registro de clientes, administración de carritos, gestión de direcciones, confirmación de compras y procesamiento de devoluciones.

## Bloqueos de registros

Determinadas operaciones transaccionales utilizan bloqueos para controlar modificaciones concurrentes sobre los mismos recursos.

Entre los recursos considerados se encuentran:

- Clientes.
- Carritos.
- Productos.

Los bloqueos complementan las validaciones de negocio y las restricciones de integridad definidas en PostgreSQL.

---

# Reutilización de Servicios

Los módulos permiten reutilizar servicios mediante las propiedades `imports` y `exports` de NestJS.

Entre los principales servicios reutilizados se encuentran:

| Servicio | Responsabilidad compartida |
|---|---|
| ProductsService | Consultas del catálogo, precios, ofertas, productos y características especializadas. |
| CustomersService | Validación de clientes, propiedad de recursos y Puntos Verdes. |
| ProducersService | Validación de productores y propiedad de recursos. |
| CartsService | Operaciones relacionadas con el carrito de compras. |
| FilesService | Validación, almacenamiento y administración de imágenes. |

La reutilización permite centralizar las reglas de negocio y reducir la duplicación de operaciones.

Las dependencias entre módulos y la configuración de sus proveedores se documentan en [[Módulos y Dominios]].

---

# Documentación Relacionada

- [[Módulos y Dominios]]
- [[Funcionalidades Backend]]
- [[Componentes Transversales]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
