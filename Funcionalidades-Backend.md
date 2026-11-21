# Funcionalidades Backend

Esta página documenta las funcionalidades de BuenOrigen que requieren soporte de la API REST, considerando los requerimientos de UX/UI, las reglas de negocio y la implementación desarrollada durante el Hito 3.

El Backend proporciona información, ejecuta reglas de negocio, administra la persistencia y expone servicios para las aplicaciones Frontend y Mobile. El checkout registra pedidos y actualiza los datos en PostgreSQL, pero el pago es simulado y no realiza cobros bancarios.

---

# Estados de Implementación

| Estado | Descripción |
|---|---|
| Implementado | La funcionalidad dispone de servicios desarrollados e incorporados al Backend. |
| Fuera del alcance del Hito 3 | Funcionalidad no implementada que no constituye un requisito obligatorio del hito. |

Los estados corresponden a la cobertura funcional del Backend y no necesariamente al estado completo de las interfaces Frontend y Mobile.

---

# Página de Inicio

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Carrusel de Ofertas]] | `GET /products/offers` | Implementado |
| [[Productos más Populares]] | `GET /products/best-sellers` | Implementado |
| [[Novedades o Nuevos Productos]] | `GET /products/new` | Implementado |
| [[Nuestros Emprendedores]] | `GET /producers` | Implementado |
| [[Artículos de nuestro Blog]] | `GET /articles` | Implementado |
| Detalle de artículo | `GET /articles/:articleId` | Implementado |

## Ofertas

Permite consultar productos que cuentan con una oferta vigente durante el período definido para esta.

El Backend calcula el precio efectivo y el porcentaje de descuento correspondiente.

## Productos más populares

Permite consultar los productos con mayor cantidad de unidades netas vendidas durante los últimos 30 días.

Se consideran los pedidos entregados y se descuentan las unidades correspondientes a devoluciones completadas.

## Novedades

Permite consultar productos recientes mediante consultas paginadas y ordenadas por fecha de creación, conforme a los parámetros correspondientes.

## Emprendedores

Permite consultar información pública de los productores registrados y activos, incluyendo las imágenes asociadas a sus emprendimientos cuando se encuentran disponibles.

## Artículos

Permite consultar los artículos publicados del blog de BuenOrigen y acceder a sus contenidos e imágenes de portada cuando corresponda.

---

# Catálogo de Productos

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Búsqueda de Productos]] | `GET /products` | Implementado |
| [[Categorías Existentes]] | `GET /categories` | Implementado |
| Detalle de categoría | `GET /categories/:categoryId` | Implementado |
| [[Productos por Categoría]] | `GET /products?categoryId=9` | Implementado |
| [[Productos más Populares por Categoría]] | Consulta de productos más vendidos con filtro por categoría | Implementado |

## Búsqueda y filtros

La consulta general del catálogo permite combinar filtros por:

- Nombre del producto.
- Categoría.
- Productor.
- Precio.
- Atributos de sustentabilidad.

También permite aplicar paginación y ordenamiento conforme a los parámetros definidos para las consultas.

Los parámetros disponibles se encuentran definidos en los DTOs correspondientes y documentados mediante Swagger.

## Visibilidad del catálogo

Las consultas públicas consideran productos activos asociados a productores activos.

Los productos sin stock pueden continuar visibles, indicando su condición de disponibilidad.

## Clasificación de productos

Durante el Hito 3 se simplificó la clasificación del catálogo mediante la eliminación de las subcategorías y sus correspondientes componentes Controller y Service, estableciendo una relación directa entre productos y categorías.

Cada categoría puede disponer de una imagen representativa asociada.

La administración de las imágenes de categorías se realiza mediante una operación protegida.

---

# Detalle de Producto

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Detalle de Producto]] | `GET /products/:productId` | Implementado |
| [[Huella Verde del Producto]] | `GET /products/:productId/green-footprint` | Implementado |
| [[Valoraciones de Producto]] | `GET /products/:productId/reviews` | Implementado |
| [[Productos Relacionados]] | `GET /products/:productId/related` | Implementado |
| Registrar valoración | `POST /customers/:customerId/reviews` | Implementado |
| Modificar valoración | `PATCH /customers/:customerId/reviews/:reviewId` | Implementado |
| Consultar valoraciones propias | `GET /customers/:customerId/reviews` | Implementado |

## Información disponible

El detalle y las consultas asociadas permiten obtener información relacionada con:

- Identificación del producto.
- Productor y categoría.
- Descripción.
- Precio y ofertas.
- Stock y disponibilidad.
- Imágenes.
- Imagen principal.
- Características especializadas.
- CO2 evitado.
- Puntos Verdes asociados.
- Valoraciones.
- Atributos de sustentabilidad.

La información ambiental corresponde a los datos registrados en la plataforma.

## Imágenes

Los productos pueden disponer de imágenes asociadas, incluyendo una imagen identificada como principal.

Las imágenes públicas de productos pueden consultarse mediante las rutas de archivos estáticos habilitadas por el Backend.

Su administración corresponde a las operaciones protegidas de la cuenta del emprendedor.

## Valoraciones

El Backend permite consultar las valoraciones de un producto y administrar las valoraciones realizadas por un cliente.

El registro de valoraciones contempla la validación de compras previas entregadas y las restricciones definidas para evitar valoraciones duplicadas.

La creación de una valoración permite acreditar 5 Puntos Verdes al cliente, conforme a las reglas de negocio correspondientes.

La modificación de una valoración existente no constituye una nueva valoración para efectos de la acreditación de Puntos Verdes.

## Productos relacionados

Permite consultar productos pertenecientes a la misma categoría, excluyendo el producto consultado.

---

# Emprendedores: Consultas Públicas

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Nuestros Emprendedores]] | `GET /producers` | Implementado |
| [[Perfil de Emprendedor]] | `GET /producers/:producerId` | Implementado |
| [[Productos del Emprendedor]] | `GET /producers/:producerId/products` | Implementado |

Estas operaciones proporcionan información pública de los emprendimientos y sus productos.

La información pública puede incluir antecedentes del emprendimiento, logo, banner y productos disponibles, conforme a los datos registrados en la plataforma.

El Backend reutiliza las consultas del catálogo para evitar duplicar reglas de negocio entre productores y productos.

La consulta pública de un emprendimiento se diferencia de las operaciones administrativas privadas que puede realizar su propietario.

---

# Autenticación y Autorización

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Autenticación]] | `POST /auth/login` | Implementado |
| Autenticación mediante JWT | Validación del token de acceso | Implementado |
| Autorización por rol | Restricción de operaciones según el perfil del usuario | Implementado |
| Autorización por propiedad | Validación de acceso a recursos propios | Implementado |
| Validación de usuarios activos | Verificación del estado del usuario | Implementado |
| Autenticación mediante Google | Integración con proveedor externo de identidad | Fuera del alcance del Hito 3 |

## Autenticación

El inicio de sesión permite autenticar usuarios mediante sus credenciales.

Las contraseñas se almacenan mediante hashing con Argon2.

Una vez validadas las credenciales, el Backend genera un token JWT que permite acceder a las operaciones protegidas.

Las solicitudes autenticadas deben incorporar el token mediante el encabezado HTTP:

```http
Authorization: Bearer <access_token>
```

El Backend verifica la validez y expiración del token, además de comprobar que el usuario correspondiente se encuentre activo.

## Autorización

Las operaciones protegidas consideran los siguientes roles:

- CUSTOMER.
- PRODUCER.
- ADMIN.

El Backend aplica restricciones según el rol requerido y la propiedad de los recursos cuando corresponde.

La autenticación mediante Google no se encuentra implementada y no constituye un requisito obligatorio del Hito 3.

Consultar [[Autenticación]] y [[Componentes Transversales]].

---

# Favoritos

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Consultar favoritos | `GET /customers/:customerId/favorites` | Implementado |
| Agregar favorito | `POST /customers/:customerId/favorites` | Implementado |
| Eliminar favorito | `DELETE /customers/:customerId/favorites/:productId` | Implementado |

El Backend permite guardar productos favoritos asociados a un cliente y evita registros duplicados.

La información de los productos se obtiene mediante los servicios del catálogo.

Las operaciones requieren autenticación y contemplan validaciones de autorización asociadas al cliente correspondiente.

Consultar [[Favoritos]].

---

# Carrito de Compras

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Consultar carrito | `GET /customers/:customerId/cart` | Implementado |
| Agregar producto | `POST /customers/:customerId/cart/items` | Implementado |
| Modificar cantidad | `PATCH /customers/:customerId/cart/items/:productId` | Implementado |
| Eliminar producto | `DELETE /customers/:customerId/cart/items/:productId` | Implementado |
| Vaciar carrito | `DELETE /customers/:customerId/cart/items` | Implementado |

Cada cliente dispone de un carrito de compras asociado.

El carrito permite calcular:

- Cantidad de productos.
- Cantidad total de unidades.
- Subtotal.
- Descuentos por ofertas.
- CO2 evitado asociado a los productos.
- Puntos Verdes asociados a los productos.

También incorpora validaciones de stock, disponibilidad y cantidad máxima por producto.

Las operaciones del carrito requieren autenticación y autorización sobre los recursos del cliente.

El carrito no representa una compra confirmada ni acredita beneficios ambientales al cliente.

Los productos, precios, cantidades y disponibilidades se validan nuevamente durante el proceso de confirmación de compra.

Consultar [[Carrito de Compras]].

---

# Cuenta de Cliente

| Funcionalidad | Cobertura Backend | Estado |
|---|---|---|
| [[Registro de Usuario]] | Creación de usuarios con rol CUSTOMER y registro de clientes. | Implementado |
| [[Perfil de Usuario]] | Consulta y actualización de información de clientes e imagen de perfil. | Implementado |
| [[Autenticación]] | Inicio de sesión y acceso mediante JWT. | Implementado |
| [[Direcciones]] | Administración de direcciones de despacho. | Implementado |
| [[Mis Compras]] | Consulta de historial, detalle y cancelación de pedidos. | Implementado |
| [[Devoluciones]] | Solicitud y seguimiento de devoluciones. | Implementado |
| [[Puntos Verdes]] | Consulta de saldo y movimientos, acumulación, canje y restitución. | Implementado |
| [[Huella Verde del Cliente]] | Consulta de indicadores ambientales asociados a las compras. | Implementado |
| Valoraciones | Consulta, registro y modificación de valoraciones propias. | Implementado |
| Dashboard del cliente | Información de compras, Puntos Verdes y CO2 evitado mediante los servicios correspondientes. | Implementado |

## Registro del cliente

El registro de un cliente contempla:

1. Validar los datos recibidos.
2. Verificar la disponibilidad del correo electrónico.
3. Generar el hash de la contraseña.
4. Crear el usuario con rol CUSTOMER.
5. Crear el registro del cliente.
6. Crear su carrito de compras.
7. Registrar 80 Puntos Verdes de bienvenida.

Estas operaciones de persistencia se realizan mediante una transacción.

## Perfil del cliente

| Funcionalidad | Operación de soporte |
|---|---|
| Registrar cliente | `POST /customers` |
| Consultar cliente | `GET /customers/:id` |
| Actualizar cliente | `PATCH /customers/:id` |
| Cargar imagen de perfil | `POST /customers/:customerId/profile/image` |

El Backend permite consultar y actualizar la información del cliente, incorporando las correspondientes validaciones de acceso.

La imagen de perfil del cliente se administra mediante el servicio de archivos y los mecanismos de acceso definidos para recursos privados.

## Direcciones

| Funcionalidad | Operación de soporte |
|---|---|
| Consultar direcciones | `GET /customers/:customerId/addresses` |
| Consultar dirección | `GET /customers/:customerId/addresses/:addressId` |
| Registrar dirección | `POST /customers/:customerId/addresses` |
| Actualizar dirección | `PATCH /customers/:customerId/addresses/:addressId` |
| Establecer dirección predeterminada | `PATCH /customers/:customerId/addresses/:addressId/default` |
| Eliminar dirección | `DELETE /customers/:customerId/addresses/:addressId` |

Las direcciones se encuentran asociadas al cliente y pueden utilizarse durante el proceso de compra.

Las operaciones contemplan validaciones de existencia, propiedad y autorización.

## Mis compras

| Funcionalidad | Operación de soporte |
|---|---|
| Consultar pedidos | `GET /customers/:customerId/orders` |
| Consultar detalle de pedido | `GET /customers/:customerId/orders/:orderId` |
| Cancelar pedido | `PATCH /customers/:customerId/orders/:orderId/cancel` |

El Backend permite consultar los pedidos correspondientes al cliente, incluyendo los productos adquiridos y la información asociada al estado de la compra.

La cancelación se encuentra sujeta a las reglas de negocio y al estado del pedido.

## Puntos Verdes

El sistema incorpora un registro de movimientos de Puntos Verdes asociados a los clientes.

Los movimientos permiten mantener la trazabilidad de las operaciones que incrementan o disminuyen el saldo disponible.

Entre las operaciones contempladas se encuentran:

- Asignación de Puntos Verdes de bienvenida.
- Acumulación de Puntos Verdes asociados a compras.
- Acreditación de Puntos Verdes por valoraciones.
- Canje de Puntos Verdes durante el checkout.
- Restitución de Puntos Verdes utilizados cuando corresponde.
- Ajustes asociados a cancelaciones y devoluciones conforme a las reglas de negocio.

El historial de movimientos puede consultarse mediante:

```http
GET /customers/:customerId/green-points/movements
```

## Huella Verde del Cliente

El Backend permite consultar información sobre el impacto ambiental asociado a las compras realizadas por el cliente.

```http
GET /customers/:customerId/green-footprint
```

La información se obtiene a partir de los registros de compras y las reglas de negocio correspondientes.

El CO2 evitado asociado a los productos de un carrito no representa un beneficio ambiental efectivo mientras la compra no cumpla las condiciones establecidas para su contabilización.

## Dashboard del cliente

Los indicadores de la cuenta del cliente pueden obtenerse mediante los servicios de consulta de perfil, pedidos, Puntos Verdes y Huella Verde.

La información se proporciona mediante las operaciones correspondientes a cada dominio.

---

# Compra y Despacho

El Backend permite gestionar el proceso de compra a partir de los productos incorporados al carrito del cliente.

| Funcionalidad | Responsabilidad Backend | Estado |
|---|---|---|
| Direcciones de despacho | Administrar las direcciones del cliente. | Implementado |
| Vista previa de compra | Calcular los importes y condiciones de la compra. | Implementado |
| Checkout | Validar productos, cantidades, precios, stock y dirección. | Implementado |
| Canje de Puntos Verdes | Aplicar descuentos conforme a las reglas de negocio. | Implementado |
| Creación de pedido | Registrar una compra y sus productos. | Implementado |
| Pago simulado | Registrar el estado de pago asociado a la compra. | Implementado |
| Preparación | Gestionar la preparación de los productos del pedido. | Implementado |
| Despacho | Gestionar los estados del pedido asociados a su envío y entrega. | Implementado |
| Cancelación | Gestionar la cancelación conforme al estado del pedido. | Implementado |
| Pasarela de pago externa | Procesar pagos mediante un proveedor externo. | Fuera del alcance del Hito 3 |

## Checkout

| Funcionalidad | Operación de soporte |
|---|---|
| Obtener vista previa de compra | `GET /customers/:customerId/checkout/preview` |
| Confirmar compra | `POST /customers/:customerId/checkout` |

La vista previa permite obtener información relacionada con los productos, importes, descuentos, costos de despacho y Puntos Verdes asociados a la compra.

La confirmación del checkout contempla:

- Identificación y validación del cliente.
- Validación de la dirección de despacho.
- Consulta de productos incorporados al carrito.
- Verificación de productos y productores activos.
- Validación de cantidades y stock disponible.
- Cálculo de precios y ofertas vigentes.
- Validación del saldo de Puntos Verdes disponible.
- Aplicación del canje de Puntos Verdes solicitado.
- Registro del pedido y sus productos.
- Actualización del stock.
- Registro de los movimientos de Puntos Verdes correspondientes.
- Actualización del carrito.

Las operaciones de persistencia asociadas a la confirmación de compra se ejecutan mediante una transacción.

## Integridad y concurrencia

La confirmación de compra incorpora mecanismos orientados a mantener la consistencia del stock y del saldo de Puntos Verdes ante solicitudes concurrentes.

Los mecanismos implementados incluyen validaciones y bloqueos de registros durante la ejecución de las operaciones transaccionales.

Durante las pruebas funcionales se verificaron escenarios de compras concurrentes sobre un producto con stock limitado y solicitudes duplicadas de confirmación de compra.

## Pago

El proceso de compra contempla el registro y simulación del pago asociado al pedido.

Actualmente no se encuentra implementada la integración con una pasarela de pago externa ni el procesamiento de transacciones financieras reales.

La integración con una pasarela de pago no constituye un requisito obligatorio del Hito 3.

## Preparación y despacho

El Backend permite gestionar el pedido y la preparación de sus productos mediante operaciones destinadas a productores y administradores.

Los productores pueden gestionar la preparación de los productos que les corresponden dentro de un pedido.

Los administradores pueden gestionar los estados generales del pedido conforme a las transiciones permitidas.

## Cancelación

La cancelación de pedidos se encuentra condicionada por el estado de la compra y las reglas de negocio correspondientes.

Cuando procede la cancelación, el Backend contempla la restitución del stock y de los Puntos Verdes utilizados en la compra.

---

# Devoluciones

El Backend permite registrar y gestionar solicitudes de devolución asociadas a productos adquiridos mediante pedidos.

## Operaciones del cliente

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Consultar devoluciones | `GET /customers/:customerId/returns` | Implementado |
| Consultar detalle de devolución | `GET /customers/:customerId/returns/:returnId` | Implementado |
| Solicitar devolución | `POST /customers/:customerId/returns` | Implementado |

## Operaciones administrativas

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Consultar devoluciones | `GET /returns` | Implementado |
| Consultar detalle de devolución | `GET /returns/:returnId` | Implementado |
| Actualizar estado de devolución | `PATCH /returns/:returnId/status` | Implementado |

Las solicitudes de devolución consideran la relación entre el cliente, el pedido y los productos adquiridos.

El Backend contempla validaciones relacionadas con:

- Existencia del pedido.
- Propiedad del pedido.
- Estado del pedido.
- Productos asociados a la compra.
- Cantidades disponibles para devolución.
- Solicitudes de devolución previamente registradas.
- Transiciones de estado permitidas.

La gestión de devoluciones considera los efectos sobre el stock, los Puntos Verdes y los indicadores ambientales cuando corresponde, conforme a las reglas de negocio implementadas.

La devolución de productos y la actualización del estado de pago no representan la ejecución de un reembolso financiero mediante una pasarela externa.

Consultar [[Devoluciones]].

---

# Cuenta de Emprendedor

| Funcionalidad | Responsabilidad Backend | Estado |
|---|---|---|
| [[Dashboard del Emprendedor]] | Consultar indicadores de ventas y actividad. | Implementado |
| [[Perfil del Emprendedor]] | Administrar información privada del emprendimiento y sus imágenes. | Implementado |
| [[Mis Productos]] | Crear y administrar productos propios. | Implementado |
| [[Mis Ventas]] | Consultar productos vendidos y pedidos asociados. | Implementado |
| Preparación de productos | Gestionar la preparación de productos correspondientes al emprendedor. | Implementado |

Estas operaciones contemplan mecanismos de autenticación y autorización que permiten limitar el acceso a la información correspondiente a cada productor.

## Dashboard del emprendedor

```http
GET /producers/:producerId/statistics
```

Permite consultar información estadística asociada a la actividad comercial del emprendimiento, conforme a los parámetros y reglas definidos para estas consultas.

## Perfil del emprendedor

| Funcionalidad | Operación de soporte |
|---|---|
| Consultar perfil | `GET /producers/:producerId/profile` |
| Actualizar perfil | `PATCH /producers/:producerId/profile` |
| Cargar imagen de perfil | `POST /producers/:producerId/profile/image` |
| Cargar logo | `POST /producers/:producerId/logo` |
| Cargar banner | `POST /producers/:producerId/banner` |

El Backend permite gestionar la información del emprendimiento diferenciando los datos de consulta pública de aquellos correspondientes a su administración privada.

Las imágenes de perfil, logos y banners disponen de mecanismos de almacenamiento y acceso conforme a su finalidad.

## Mis productos

| Funcionalidad | Operación de soporte |
|---|---|
| Consultar productos propios | `GET /producers/:producerId/products/manage` |
| Consultar producto | `GET /producers/:producerId/products/:productId` |
| Crear producto | `POST /producers/:producerId/products` |
| Actualizar producto | `PATCH /producers/:producerId/products/:productId` |
| Cargar imagen de producto | `POST /producers/:producerId/products/:productId/images` |
| Establecer imagen principal | `PATCH /producers/:producerId/products/:productId/images/:imageId/primary` |
| Eliminar imagen de producto | `DELETE /producers/:producerId/products/:productId/images/:imageId` |

Las operaciones de administración permiten gestionar la información de los productos correspondientes al emprendedor, incluyendo:

- Nombre y descripción.
- Categoría.
- Precio.
- Stock.
- Información de ofertas.
- Estado del producto.
- Características especializadas.
- Información ambiental.
- Atributos de sustentabilidad.
- Imágenes asociadas.

El Backend contempla validaciones de propiedad, existencia de registros y consistencia de los datos.

## Mis ventas

| Funcionalidad | Operación de soporte |
|---|---|
| Consultar pedidos asociados | `GET /producers/:producerId/orders` |
| Consultar detalle de pedido | `GET /producers/:producerId/orders/:orderId` |
| Preparar producto de un pedido | `PATCH /producers/:producerId/orders/:orderId/items/:itemId/prepare` |

Un pedido puede contener productos pertenecientes a distintos emprendimientos.

Cada productor puede consultar y gestionar los productos que le corresponden dentro del pedido, sin administrar los productos pertenecientes a otros emprendimientos.

El pedido mantiene una estructura general asociada a la compra del cliente.

---

# Administración de la Plataforma

| Funcionalidad | Responsabilidad Backend | Estado |
|---|---|---|
| Administración de clientes | Consultar, actualizar y gestionar el estado de clientes. | Implementado |
| Administración de usuarios | Gestionar el estado de las cuentas mediante las operaciones de clientes y productores. | Implementado |
| Administración de productores | Registrar, consultar y gestionar el estado de productores. | Implementado |
| Administración de pedidos | Consultar pedidos, estadísticas y gestionar sus estados. | Implementado |
| Administración de devoluciones | Consultar y gestionar estados de devoluciones. | Implementado |
| Administración de artículos | Crear, consultar, actualizar y gestionar estados de artículos. | Implementado |
| Administración de imágenes de categorías | Cargar imágenes representativas de categorías. | Implementado |
| Gestión de archivos | Almacenar y consultar imágenes y archivos. | Implementado |

Las operaciones administrativas se diferencian de las consultas públicas y de las operaciones privadas de clientes y productores.

El acceso se encuentra sujeto a las restricciones de autenticación y autorización correspondientes.

## Administración de clientes

| Funcionalidad | Operación de soporte |
|---|---|
| Consultar clientes | `GET /customers` |
| Consultar cliente | `GET /customers/:id` |
| Actualizar cliente | `PATCH /customers/:id` |
| Actualizar estado del cliente | `PATCH /customers/:id/status` |

Los estados permiten gestionar la condición activa o inactiva de las cuentas de usuario correspondientes.

## Administración de productores

| Funcionalidad | Operación de soporte |
|---|---|
| Registrar productor | `POST /producers` |
| Consultar productores para administración | `GET /producers/manage` |
| Consultar detalle para administración | `GET /producers/:producerId/manage` |
| Actualizar estado del productor | `PATCH /producers/:producerId/status` |

La administración de productores permite gestionar los emprendimientos registrados y su estado dentro de la plataforma.

## Administración de pedidos

| Funcionalidad | Operación de soporte |
|---|---|
| Consultar pedidos | `GET /orders` |
| Consultar estadísticas de pedidos | `GET /orders/statistics` |
| Consultar detalle de pedido | `GET /orders/:orderId` |
| Actualizar estado de pedido | `PATCH /orders/:orderId/status` |

La actualización del estado de un pedido contempla las transiciones y las reglas de negocio correspondientes.

## Administración de artículos

| Funcionalidad | Operación de soporte |
|---|---|
| Crear artículo | `POST /articles` |
| Consultar artículos para administración | `GET /articles/manage` |
| Consultar detalle para administración | `GET /articles/:articleId/manage` |
| Actualizar artículo | `PATCH /articles/:articleId` |
| Actualizar estado del artículo | `PATCH /articles/:articleId/status` |
| Cargar imagen de portada | `POST /articles/:articleId/cover` |

Las consultas administrativas permiten gestionar los artículos independientemente de su disponibilidad mediante las consultas públicas.

## Administración de imágenes de categorías

```http
POST /categories/:categoryId/image
```

Permite cargar una imagen representativa y asociarla a una categoría existente.

---

# Gestión de Imágenes y Archivos

El Backend incorpora servicios para almacenar y consultar imágenes utilizadas por las distintas funcionalidades de BuenOrigen.

Los archivos se almacenan en el sistema de archivos, mientras que sus metadatos y relaciones con las entidades correspondientes se registran en PostgreSQL.

El directorio base de almacenamiento se configura mediante la variable de entorno `BASE_ARCHIVOS`.

## Carga de imágenes

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Imagen de perfil del cliente | `POST /customers/:customerId/profile/image` | Implementado |
| Imagen de perfil del productor | `POST /producers/:producerId/profile/image` | Implementado |
| Logo del emprendimiento | `POST /producers/:producerId/logo` | Implementado |
| Banner del emprendimiento | `POST /producers/:producerId/banner` | Implementado |
| Imágenes de productos | `POST /producers/:producerId/products/:productId/images` | Implementado |
| Imagen de categoría | `POST /categories/:categoryId/image` | Implementado |
| Portada de artículo | `POST /articles/:articleId/cover` | Implementado |

Las operaciones de carga utilizan solicitudes `multipart/form-data`.

El Backend incorpora validaciones sobre los archivos recibidos y su asociación con los recursos correspondientes.

## Consulta de archivos

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Consultar información del archivo | `GET /files/:fileId` | Implementado |
| Consultar contenido del archivo | `GET /files/:fileId/content` | Implementado |
| Consultar archivo privado | `GET /files/:fileId/private` | Implementado |

El acceso a los archivos considera su clasificación y las validaciones correspondientes.

## Archivos estáticos públicos

El Backend utiliza `ServeStaticModule` para proporcionar acceso HTTP directo a determinadas imágenes públicas.

| Tipo de imagen | Ruta base |
|---|---|
| Imágenes de productos | `/public/productos/` |
| Logos de emprendimientos | `/public/logos/` |
| Banners de emprendimientos | `/public/banners/` |
| Imágenes de categorías | `/public/categorias/` |

Las rutas se configuran en función de los directorios correspondientes dentro de `BASE_ARCHIVOS`.

Las imágenes de perfil privadas y las portadas de artículos disponen de mecanismos de consulta diferenciados mediante los servicios del módulo de archivos.

---

# Relación con las Reglas de Negocio

Las funcionalidades del Backend incorporan las reglas de negocio acordadas para BuenOrigen.

Entre los principales ámbitos se encuentran:

- Clasificación de productos.
- Visibilidad de productos y productores.
- Registro y estado de usuarios.
- Autenticación y autorización.
- Propiedad de los recursos.
- Gestión de favoritos.
- Gestión del carrito.
- Disponibilidad y stock.
- Precios y descuentos.
- Direcciones de despacho.
- Confirmación de compras.
- Gestión de pedidos y sus estados.
- Preparación de productos.
- Cancelaciones y devoluciones.
- Acumulación, canje y restitución de Puntos Verdes.
- CO2 evitado.
- Valoraciones de productos.
- Gestión de imágenes.
- Integridad y consistencia de las operaciones de persistencia.

La implementación de estas reglas se distribuye entre los servicios, DTOs, mecanismos de autorización, restricciones de la base de datos y operaciones transaccionales correspondientes.

---

# Alcance del Hito 3

La implementación del Backend contempla los servicios necesarios para soportar las funcionalidades desarrolladas durante el Hito 3.

Las siguientes funcionalidades no se encuentran implementadas y no constituyen requisitos obligatorios del hito:

| Funcionalidad | Alcance actual |
|---|---|
| Autenticación mediante Google | El inicio de sesión se realiza mediante credenciales propias y JWT. |
| Integración con pasarela de pago | El proceso de compra contempla la simulación y registro del pago. No procesa transacciones financieras reales. |

La implementación de los servicios Backend no implica que todas las funcionalidades se encuentren integradas o verificadas en las aplicaciones Frontend y Mobile.

---

# Documentación Relacionada

- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Componentes Transversales]]

Los contratos específicos de las operaciones se encuentran documentados mediante Swagger.
