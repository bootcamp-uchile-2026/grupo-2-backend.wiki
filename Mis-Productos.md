# Mis Productos

## Funcionalidad

Permite al emprendedor autenticado administrar los productos asociados a su emprendimiento dentro de BuenOrigen.

La funcionalidad contempla la consulta, creación y actualización de productos, incluyendo su información comercial, inventario, ofertas, atributos especializados, características de sustentabilidad e imágenes.

El emprendedor también puede activar o desactivar sus productos sin eliminarlos físicamente de la base de datos.

---

## Objetivo

Proporcionar al emprendedor los mecanismos necesarios para administrar su catálogo de productos de manera independiente, garantizando la propiedad de los recursos, la consistencia de la información y el cumplimiento de las reglas de negocio de BuenOrigen.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Identificar al usuario autenticado.
2. Verificar que disponga del rol PRODUCER.
3. Validar la propiedad del perfil de emprendedor.
4. Consultar los productos asociados al emprendedor.
5. Permitir consultar productos activos e inactivos.
6. Registrar nuevos productos.
7. Validar la existencia de la categoría seleccionada.
8. Validar los atributos especializados correspondientes a la categoría.
9. Administrar los atributos de sustentabilidad.
10. Permitir actualizar la información comercial del producto.
11. Gestionar los precios y cantidades de stock.
12. Validar y administrar las ofertas.
13. Permitir activar o desactivar productos.
14. Mantener la consistencia de las operaciones mediante transacciones.
15. Impedir la administración de productos pertenecientes a otros emprendedores.
16. Conservar la información histórica de las compras realizadas.

---

## Contrato de API

### Consulta pública

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/producers/:producerId/products` | Consultar los productos públicos del emprendedor. |

### Administración privada

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| GET | `/producers/:producerId/products/manage` | Consultar los productos propios, incluyendo activos e inactivos. |
| GET | `/producers/:producerId/products/:productId` | Consultar el detalle administrativo de un producto propio. |
| POST | `/producers/:producerId/products` | Crear un nuevo producto. |
| PATCH | `/producers/:producerId/products/:productId` | Actualizar un producto existente. |

Las operaciones privadas requieren autenticación mediante JWT, rol PRODUCER y validación de propiedad.

### DTOs asociados

| DTO | Responsabilidad |
| --- | --- |
| [CreateProductDto](DTOs#createproductdto) | Validar la información de creación de un producto. |
| [UpdateProductDto](DTOs#updateproductdto) | Validar la información de actualización. |
| [ProductSpecializedDetailsDto](DTOs#productspecializeddetailsdto) | Representar los atributos especializados del producto. |
| [ManagedProductDto](DTOs#managedproductdto) | Representar el detalle administrativo del producto. |
| [ProductQueryDto](DTOs#productquerydto) | Validar parámetros de consulta de productos. |

La definición completa de métodos HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Consulta de productos propios

```http
GET /producers/:producerId/products/manage
```

Permite consultar los productos pertenecientes al emprendedor autenticado.

A diferencia de la consulta pública del catálogo, esta operación incluye productos activos e inactivos.

La consulta reutiliza los mecanismos existentes de paginación, búsqueda y ordenamiento del dominio Products.

Esto permite al emprendedor administrar productos que temporalmente no se encuentran disponibles para los clientes.

### Ejemplos de consulta

Consultar productos propios:

```http
GET /producers/12/products/manage
```

Consultar productos mediante paginación:

```http
GET /producers/12/products/manage?page=0&size=10
```

Buscar productos por nombre:

```http
GET /producers/12/products/manage?search=miel
```

Ordenar productos según su estado:

```http
GET /producers/12/products/manage?sortBy=isActive&sortDirection=DESC
```

Los resultados corresponden exclusivamente al emprendedor autorizado.

---

## Consulta del detalle administrativo

```http
GET /producers/:producerId/products/:productId
```

Permite consultar la información completa de un producto perteneciente al emprendedor.

El detalle administrativo incorpora información comercial y atributos adicionales necesarios para gestionar el producto.

ManagedProductDto amplía la información proporcionada por ProductDetailDto con los siguientes atributos:

| Atributo | Descripción |
| --- | --- |
| `isActive` | Estado activo o inactivo del producto. |
| `configuredOfferPrice` | Precio de oferta configurado, independientemente de su vigencia actual. |
| `offerStartAt` | Fecha y hora de inicio de la oferta. |
| `offerEndAt` | Fecha y hora de término de la oferta. |
| `sustainabilityAttributeIds` | Identificadores de los atributos de sustentabilidad asociados. |

El emprendedor puede consultar un producto propio aunque este se encuentre inactivo.

---

## Creación de productos

```http
POST /producers/:producerId/products
```

Permite registrar un nuevo producto asociado al emprendedor autenticado.

### Información general

| Atributo | Descripción |
| --- | --- |
| `categoryId` | Categoría a la cual pertenece el producto. |
| `name` | Nombre del producto. |
| `description` | Descripción comercial. |
| `price` | Precio normal expresado en pesos chilenos. |
| `stock` | Cantidad disponible en inventario. |
| `co2Avoided` | CO₂ equivalente estimado que permite evitar una unidad. |
| `isActive` | Estado del producto. |
| `sustainabilityAttributeIds` | Identificadores de atributos de sustentabilidad. |
| `details` | Atributos especializados correspondientes a la categoría. |

El identificador del emprendedor se obtiene a partir de la ruta y se valida mediante el usuario autenticado.

El consumidor de la API no puede asignar arbitrariamente el producto a otro emprendedor mediante el cuerpo de la solicitud.

### Ejemplo de creación

```json
{
    "categoryId": 9,
    "name": "Miel artesanal",
    "description": "Miel natural producida artesanalmente.",
    "price": 6990,
    "stock": 20,
    "co2Avoided": 3.0562,
    "isActive": true,
    "sustainabilityAttributeIds": [11, 12],
    "details": {
        "weightG": 500,
        "ingredients": "Miel natural",
        "expirationDate": "2027-12-31"
    }
}
```

Los identificadores utilizados corresponden al entorno de datos de prueba y pueden variar en otras instalaciones.

---

## Validación de categorías

Cada producto debe pertenecer a una categoría existente.

La creación de productos incorpora un pipe personalizado denominado CategoryExistsPipe.

Este componente utiliza CategoriesService para verificar la existencia de la categoría indicada en CreateProductDto.

```mermaid
flowchart TD
    A[Solicitud de creacion] --> B[ValidationPipe]
    B --> C[CategoryExistsPipe]
    C --> D[CategoriesService]
    D --> E{Categoria existente}
    E -->|No| F[HTTP 404]
    E -->|Si| G[ProducersController]
    G --> H[ProducersService]
    H --> I[ProductsService]
    I --> J[Crear producto]
```

El pipe permite reutilizar mecanismos de validación existentes y comprobar referencias a información persistida.

La lógica de negocio correspondiente a la creación del producto permanece en los servicios.

---

## Categorías y atributos especializados

BuenOrigen contempla ocho categorías de productos.

Cada categoría dispone de una estructura especializada de información.

| Categoría | Atributos especializados |
| --- | --- |
| Alimentos | Peso, ingredientes, alérgenos y fecha de vencimiento. |
| Cuidado personal | Volumen, ingredientes y tipo de piel. |
| Huerto y jardín | Material, dimensiones, peso y tipo de uso. |
| Limpieza del hogar | Volumen, composición y superficie de aplicación. |
| Aromas y bienestar | Fragancia, volumen, duración y formato. |
| Ropa y accesorios | Talla, color y material. |
| Mascotas | Tipo de mascota, talla, peso y material. |
| Decoración y artesanía | Material, dimensiones, peso y color. |

Los atributos especializados se proporcionan mediante ProductSpecializedDetailsDto.

ProductsService valida que los atributos informados correspondan a la categoría seleccionada.

### Ejemplo válido

Para un producto perteneciente a la categoría Alimentos:

```json
{
    "weightG": 500,
    "ingredients": "Miel natural"
}
```

### Ejemplo incompatible

Para un producto perteneciente a la categoría Alimentos:

```json
{
    "skinType": "Piel sensible"
}
```

El atributo skinType corresponde a Cuidado personal y no puede registrarse como atributo especializado de un alimento.

La utilización de atributos incompatibles con la categoría genera un conflicto de negocio.

---

## Persistencia de atributos especializados

Los datos generales del producto se almacenan en la tabla products.

Los atributos especializados se almacenan en una tabla correspondiente a su categoría.

| Categoría | Entidad especializada |
| --- | --- |
| Alimentos | `FoodDetailEntity` |
| Cuidado personal | `PersonalCareDetailEntity` |
| Huerto y jardín | `GardenDetailEntity` |
| Limpieza del hogar | `HomeCleaningDetailEntity` |
| Aromas y bienestar | `WellnessDetailEntity` |
| Ropa y accesorios | `ClothingDetailEntity` |
| Mascotas | `PetDetailEntity` |
| Decoración y artesanía | `CraftDetailEntity` |

Cada registro especializado utiliza el identificador del producto como clave primaria y clave foránea.

Durante la creación se genera el registro especializado correspondiente a la categoría, incluso cuando no se informan atributos opcionales.

El producto no debe disponer de registros especializados pertenecientes a otras categorías.

---

## Actualización de productos

```http
PATCH /producers/:producerId/products/:productId
```

Permite modificar parcialmente la información de un producto perteneciente al emprendedor autenticado.

### Atributos modificables

| Atributo | Funcionalidad |
| --- | --- |
| `name` | Actualizar el nombre. |
| `description` | Actualizar la descripción. |
| `price` | Actualizar el precio normal. |
| `stock` | Actualizar el inventario disponible. |
| `co2Avoided` | Actualizar el valor ambiental unitario. |
| `isActive` | Activar o desactivar el producto. |
| `offerPrice` | Configurar el precio de oferta. |
| `offerStartAt` | Configurar el inicio de la oferta. |
| `offerEndAt` | Configurar el término de la oferta. |
| `sustainabilityAttributeIds` | Actualizar las asociaciones de sustentabilidad. |
| `details` | Actualizar los atributos especializados. |

Los atributos omitidos conservan sus valores actuales.

No se permite modificar directamente:

- El identificador del producto.
- El emprendedor propietario.
- La categoría del producto.
- Los valores históricos registrados en pedidos anteriores.

Una solicitud de actualización vacía no constituye una modificación válida.

---

## Administración de precios

El precio normal debe corresponder a un número entero positivo expresado en pesos chilenos.

### Ejemplo

```json
{
    "price": 7500
}
```

Las modificaciones de precio se aplican al catálogo vigente.

Los pedidos realizados anteriormente conservan los precios unitarios registrados durante la confirmación de compra.

Cuando el producto dispone de una oferta configurada, el nuevo precio normal debe mantener la consistencia con el precio de oferta.

---

## Administración de stock

El emprendedor puede actualizar las unidades disponibles de sus productos.

El stock debe corresponder a un número entero no negativo.

### Ejemplo

```json
{
    "stock": 30
}
```

Esta operación establece el nuevo valor del inventario del producto.

### Producto sin stock

```json
{
    "stock": 0
}
```

Un producto activo sin stock puede permanecer visible dentro del catálogo, pero no puede incorporarse a una nueva compra.

La falta de stock no implica la desactivación automática del producto.

El Backend verifica nuevamente la disponibilidad durante las operaciones del carrito y la confirmación de compra.

Las actualizaciones directas de stock y las operaciones de compra se encuentran sujetas a las reglas de consistencia correspondientes.

---

## Administración de ofertas

El emprendedor puede configurar ofertas comerciales para sus productos.

Una oferta se encuentra compuesta por tres atributos.

| Atributo | Descripción |
| --- | --- |
| `offerPrice` | Precio promocional del producto. |
| `offerStartAt` | Fecha y hora de inicio de la oferta. |
| `offerEndAt` | Fecha y hora de término de la oferta. |

### Reglas de las ofertas

- El precio de oferta debe ser positivo.
- El precio de oferta debe ser inferior al precio normal.
- La fecha de término debe ser posterior a la fecha de inicio.
- Los tres atributos deben mantener una configuración consistente.
- Una oferta puede encontrarse programada para una fecha futura.
- Una oferta finalizada no debe aplicarse al precio efectivo del producto.

### Ejemplo de configuración

Considerando un producto cuyo precio normal es de 7500 pesos:

```json
{
    "offerPrice": 5990,
    "offerStartAt": "2027-01-01T00:00:00-03:00",
    "offerEndAt": "2027-01-31T23:59:59-03:00"
}
```

### Vigencia de una oferta

ProductsService determina si una oferta se encuentra vigente considerando sus fechas de inicio y término.

| Situación | Comportamiento |
| --- | --- |
| Oferta sin configurar | Se aplica el precio normal. |
| Oferta programada | Se aplica el precio normal hasta su inicio. |
| Oferta vigente | Se aplica el precio de oferta. |
| Oferta finalizada | Se aplica nuevamente el precio normal. |

El método getActiveOfferPrice() centraliza esta lógica.

No se requiere modificar manualmente el precio normal cuando comienza o finaliza una oferta.

### Eliminación de una oferta

El emprendedor puede eliminar la configuración de una oferta mediante:

```json
{
    "offerPrice": null,
    "offerStartAt": null,
    "offerEndAt": null
}
```

El producto vuelve a utilizar exclusivamente su precio normal.

La eliminación de una oferta no modifica los precios históricos de pedidos realizados anteriormente.

---

## Administración de atributos de sustentabilidad

El emprendedor puede asociar atributos de sustentabilidad a sus productos.

BuenOrigen dispone de un catálogo compartido de siete atributos:

- Vegano.
- Cruelty-free.
- Material reciclado.
- Reutilizable.
- Libre de plástico.
- Orgánico certificado.
- Compostable certificado.

Las asociaciones se proporcionan mediante el atributo sustainabilityAttributeIds.

### Ejemplo

```json
{
    "sustainabilityAttributeIds": [11, 12, 13]
}
```

El Backend verifica que todos los identificadores informados correspondan a atributos existentes.

No se permiten identificadores duplicados.

Cuando se proporciona una nueva colección de identificadores durante una actualización, esta reemplaza las asociaciones anteriormente registradas.

### Eliminar asociaciones

```json
{
    "sustainabilityAttributeIds": []
}
```

Un arreglo vacío permite eliminar todas las asociaciones de sustentabilidad del producto.

Si el atributo sustainabilityAttributeIds se omite, se conservan las asociaciones existentes.

Los atributos se administran mediante la tabla product_sustainability_attributes.

Para más información, consultar [[Huella Verde del Producto]].

---

## Actualización de atributos especializados

El emprendedor puede modificar los atributos especializados correspondientes a la categoría de su producto.

### Ejemplo

Para un producto perteneciente a la categoría Alimentos:

```json
{
    "details": {
        "weightG": 600,
        "ingredients": "Miel natural"
    }
}
```

Los atributos especializados omitidos conservan sus valores actuales.

Cuando un atributo especializado admite valores nulos, puede eliminarse su información mediante una actualización explícita.

```json
{
    "details": {
        "allergens": null
    }
}
```

El Backend valida que los atributos proporcionados correspondan a la categoría del producto.

La actualización de atributos especializados no permite cambiar la categoría originalmente asignada.

---

## Administración de Huella Verde

El emprendedor puede registrar y actualizar el atributo co2Avoided de sus productos.

Este atributo representa los kilogramos de CO₂ equivalente estimados que permite evitar una unidad del producto.

### Ejemplo

```json
{
    "co2Avoided": 3.2500
}
```

El valor debe ser no negativo y admite hasta cuatro decimales.

Los Puntos Verdes se calculan automáticamente utilizando el CO₂ evitado registrado.

```text
Puntos Verdes unitarios = Parte entera de (CO₂ evitado × 100)
```

Para el ejemplo anterior:

| Indicador | Resultado |
| --- | ---: |
| CO₂ evitado unitario | 3.2500 kg |
| Puntos Verdes unitarios | 325 |

El emprendedor no administra directamente un atributo independiente de Puntos Verdes.

Las actualizaciones ambientales se aplican al producto vigente y no modifican los valores históricos registrados en compras anteriores.

---

## Activación y desactivación de productos

El emprendedor puede controlar la disponibilidad pública de sus productos mediante el atributo isActive.

### Desactivar un producto

```json
{
    "isActive": false
}
```

### Activar un producto

```json
{
    "isActive": true
}
```

La desactivación no elimina físicamente el producto de PostgreSQL.

### Comportamiento según estado

| Situación | Consulta pública | Consulta privada del propietario | Compra |
| --- | --- | --- | --- |
| Producto activo con stock | Sí | Sí | Permitida |
| Producto activo sin stock | Sí | Sí | No permitida |
| Producto inactivo | No | Sí | No permitida |

La disponibilidad pública también depende del estado activo del emprendedor propietario.

La desactivación permite conservar:

- Información histórica de pedidos.
- Valoraciones registradas.
- Asociaciones de favoritos.
- Imágenes asociadas.
- Atributos especializados.
- Características de sustentabilidad.

El emprendedor puede consultar y reactivar posteriormente sus productos inactivos.

---

## Eliminación de productos

BuenOrigen no contempla un endpoint de eliminación física de productos por parte del emprendedor.

La administración del ciclo de disponibilidad se realiza mediante la activación y desactivación.

Esta decisión permite mantener la integridad referencial y conservar la información correspondiente a compras y operaciones anteriores.

---

## Imágenes de productos

La administración de imágenes **está implementada** y utiliza endpoints independientes de la creación y actualización de atributos comerciales del producto.

| Método | Endpoint | Función |
| --- | --- | --- |
| `POST` | `/producers/:producerId/products/:productId/images` | Incorporar una imagen al producto. |
| `PATCH` | `/producers/:producerId/products/:productId/images/:imageId/primary` | Designar la imagen principal. |
| `DELETE` | `/producers/:producerId/products/:productId/images/:imageId` | Eliminar una imagen del producto. |

La eliminación exitosa de una imagen utiliza HTTP `204 No Content` según el contrato documentado en [[Endpoints]].

Las asociaciones entre productos e imágenes se representan mediante `ProductImageEntity`, mientras que el sistema de archivos y sus metadatos se administran desde el dominio Files. Las operaciones de administración requieren JWT, rol `PRODUCER` y verificación de propiedad del producto.

La imagen de perfil, el logo y el banner del emprendimiento disponen además de endpoints específicos, documentados en [[Endpoints]].

## Conservación de información histórica

Las modificaciones realizadas por el emprendedor afectan la información vigente de sus productos.

Sin embargo, existen datos que deben mantenerse dentro del historial de compras.

| Atributo actualizado | Efecto sobre pedidos anteriores |
| --- | --- |
| Precio normal | No modifica el precio histórico. |
| Precio de oferta | No modifica el precio aplicado anteriormente. |
| Stock | No modifica las cantidades adquiridas. |
| CO₂ evitado | No modifica el CO₂ histórico. |
| Puntos Verdes calculados | No modifica los puntos unitarios históricos. |
| Estado activo | No elimina el producto del historial de compras. |

La propiedad del producto y su categoría permanecen inmutables mediante las operaciones de actualización.

Esto contribuye a mantener la consistencia de las relaciones históricas entre productos, emprendedores y pedidos.

---

## Autenticación y autorización

Todas las operaciones privadas requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El usuario debe disponer del rol PRODUCER.

### Componentes de seguridad

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar el rol autorizado. |
| `@Roles(UserRole.PRODUCER)` | Restringir la operación al rol emprendedor. |
| `CurrentUser` | Recuperar la identidad del usuario autenticado. |
| `ProducersService` | Validar la propiedad del perfil de emprendedor. |
| `ProductsService` | Validar la propiedad del producto solicitado. |

### Validación de propiedad

La autorización considera dos relaciones:

1. El perfil del emprendedor debe pertenecer al usuario autenticado.
2. El producto solicitado debe pertenecer al emprendedor identificado.

```mermaid
flowchart TD
    A[Solicitud privada] --> B[JwtAuthGuard]
    B --> C[RolesGuard]
    C --> D[CurrentUser]
    D --> E[Validar propiedad del emprendedor]

    E --> F{Emprendedor autorizado}

    F -->|No| G[HTTP 403]
    F -->|Si| H[Consultar producto propio]

    H --> I{Producto encontrado}

    I -->|No| J[HTTP 404]
    I -->|Si| K[Ejecutar operacion]
```

Un emprendedor no puede consultar administrativamente ni modificar productos pertenecientes a otros emprendedores.

El administrador de la plataforma no dispone de autorización para administrar productos mediante estos endpoints exclusivos del rol PRODUCER.

---

## Modelo de datos y persistencia

La administración de productos utiliza PostgreSQL mediante TypeORM.

### Tablas principales

| Tabla | Responsabilidad |
| --- | --- |
| `users` | Identificar al usuario autenticado. |
| `producers` | Identificar al emprendedor propietario. |
| `categories` | Identificar la categoría del producto. |
| `products` | Almacenar los atributos generales del producto. |
| `sustainability_attributes` | Almacenar el catálogo de atributos de sustentabilidad. |
| `product_sustainability_attributes` | Registrar las asociaciones de sustentabilidad. |
| `product_images` | Registrar las asociaciones de imágenes. |
| `order_items` | Conservar la información histórica de compras. |

### Tablas especializadas

| Tabla | Categoría |
| --- | --- |
| `food_details` | Alimentos |
| `personal_care_details` | Cuidado personal |
| `garden_details` | Huerto y jardín |
| `home_cleaning_details` | Limpieza del hogar |
| `wellness_details` | Aromas y bienestar |
| `clothing_details` | Ropa y accesorios |
| `pet_details` | Mascotas |
| `craft_details` | Decoración y artesanía |

### Relaciones principales

```mermaid
erDiagram
    USERS ||--o| PRODUCERS : posee
    PRODUCERS ||--o{ PRODUCTS : comercializa
    CATEGORIES ||--o{ PRODUCTS : clasifica

    PRODUCTS ||--o| FOOD_DETAILS : especializa
    PRODUCTS ||--o| PERSONAL_CARE_DETAILS : especializa
    PRODUCTS ||--o| GARDEN_DETAILS : especializa
    PRODUCTS ||--o| HOME_CLEANING_DETAILS : especializa
    PRODUCTS ||--o| WELLNESS_DETAILS : especializa
    PRODUCTS ||--o| CLOTHING_DETAILS : especializa
    PRODUCTS ||--o| PET_DETAILS : especializa
    PRODUCTS ||--o| CRAFT_DETAILS : especializa

    PRODUCTS ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : posee
    SUSTAINABILITY_ATTRIBUTES ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : clasifica

    PRODUCTS ||--o{ PRODUCT_IMAGES : contiene
    PRODUCTS ||--o{ ORDER_ITEMS : referencia
```

El diagrama representa las posibles relaciones especializadas.

Cada producto debe disponer únicamente del registro especializado correspondiente a su categoría.

Para más información, consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## Transacciones y consistencia

La creación y actualización de productos utiliza transacciones mediante TypeORM.

### Transacción de creación

Durante la creación se realizan las siguientes operaciones:

1. Validar la información general del producto.
2. Registrar el producto.
3. Crear el registro especializado correspondiente.
4. Validar las referencias a atributos de sustentabilidad.
5. Registrar las asociaciones de sustentabilidad.
6. Confirmar la transacción.

Si alguna operación falla, la transacción se revierte.

Esto evita almacenar productos incompletos o asociaciones inconsistentes.

### Transacción de actualización

Durante la actualización se realizan las operaciones correspondientes a:

1. Consultar y bloquear el producto que será modificado.
2. Validar su propiedad.
3. Aplicar las modificaciones solicitadas.
4. Verificar la consistencia de precios y ofertas.
5. Actualizar los atributos especializados.
6. Actualizar las asociaciones de sustentabilidad cuando corresponda.
7. Confirmar la transacción.

La actualización utiliza un bloqueo pesimista de escritura sobre el producto.

Este mecanismo contribuye a mantener la consistencia durante modificaciones concurrentes.

---

## Separación de responsabilidades

La funcionalidad utiliza los dominios Producers, Products y Categories.

| Dominio | Responsabilidad |
| --- | --- |
| Producers | Identificar y autorizar al emprendedor propietario. |
| Products | Administrar los productos y sus reglas de negocio. |
| Categories | Validar la existencia de las categorías. |

ProducersController recibe las solicitudes privadas de administración de productos.

ProducersService verifica la propiedad del perfil y delega las operaciones correspondientes a ProductsService.

ProductsService concentra la lógica de creación, consulta, actualización y persistencia de productos.

Esta arquitectura permite reutilizar los mecanismos existentes sin crear un módulo independiente para Mis Productos.

```mermaid
flowchart TD
    A[Frontend y Mobile] --> B[ProducersController]
    B --> C[ProducersService]

    C --> D[Validar propiedad del emprendedor]
    D --> E[ProductsService]

    B --> F[CategoryExistsPipe]
    F --> G[CategoriesService]

    E --> H[Validaciones de negocio]
    H --> I[DataSource]

    I --> J[(PostgreSQL)]

    E --> K[ProductMapper]
    K --> L[DTO de respuesta]
```

---

## Reglas de negocio

- El emprendedor debe estar autenticado.
- El usuario debe disponer del rol PRODUCER.
- La cuenta del emprendedor debe encontrarse activa.
- El emprendedor únicamente puede administrar sus propios productos.
- Cada producto debe pertenecer a un único emprendedor.
- Cada producto debe pertenecer a una categoría existente.
- La categoría no puede modificarse después de crear el producto.
- El emprendedor propietario no puede modificarse mediante PATCH.
- El nombre y la descripción deben cumplir las validaciones correspondientes.
- El precio normal debe ser un número entero positivo.
- El stock debe ser un número entero no negativo.
- El CO₂ evitado debe ser un valor no negativo.
- Los Puntos Verdes unitarios deben calcularse a partir del CO₂ evitado.
- Los atributos especializados deben corresponder a la categoría del producto.
- Cada producto debe disponer de un único registro especializado correspondiente a su categoría.
- Los atributos de sustentabilidad asociados deben existir.
- No se permiten asociaciones duplicadas de sustentabilidad.
- El precio de oferta debe ser inferior al precio normal.
- Las fechas de las ofertas deben mantener una secuencia válida.
- El precio efectivo debe considerar únicamente ofertas vigentes.
- Los atributos omitidos en una actualización deben conservar sus valores.
- Los productos activos sin stock pueden permanecer visibles.
- Los productos inactivos no deben mostrarse en el catálogo público.
- Los productos inactivos pueden consultarse administrativamente por su propietario.
- La desactivación no debe eliminar físicamente los productos.
- Las modificaciones no deben alterar los valores históricos de las compras.
- Las operaciones de creación y actualización deben ejecutarse mediante transacciones.
- Los administradores no pueden utilizar los endpoints exclusivos de administración de productos del emprendedor.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta o actualización exitosa. |
| `201 Created` | Producto creado correctamente. |
| `400 Bad Request` | Identificadores o datos de entrada inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente. |
| `403 Forbidden` | Perfil de emprendedor no autorizado o rol incompatible. |
| `404 Not Found` | Emprendedor, producto o categoría no encontrada. |
| `409 Conflict` | Incumplimiento de las reglas de negocio del producto. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

### Excepciones relacionadas

| Excepción | Situación |
| --- | --- |
| `ProducerNotFoundError` | Emprendedor no encontrado. |
| `ProductNotFoundError` | Producto no encontrado dentro del alcance de la consulta. |
| `CategoryNotFoundError` | Categoría inexistente. |
| `InvalidProductError` | Incumplimiento de las reglas de negocio del producto. |

Las excepciones se procesan mediante ResourceNotFoundFilter y ConflictFilter, según corresponda.

---

## Relación con la página Mis Productos

```mermaid
flowchart TD
    A[Emprendedor autenticado] --> B[Cuenta de Emprendedor]
    B --> C[Mis Productos]

    C --> D[Consultar productos propios]
    D --> E[GET products/manage]
    E --> F[Listado de productos]

    F --> G[Crear producto]
    F --> H[Seleccionar producto]

    G --> I[Seleccionar categoria]
    I --> J[Ingresar informacion general]
    J --> K[Ingresar atributos especializados]
    K --> L[Seleccionar atributos de sustentabilidad]
    L --> M[POST products]

    H --> N[Consultar detalle administrativo]
    N --> O[Modificar informacion]

    O --> P[Actualizar precio y stock]
    O --> Q[Administrar ofertas]
    O --> R[Actualizar atributos]
    O --> S[Activar o desactivar]

    P --> T[PATCH products/productId]
    Q --> T
    R --> T
    S --> T

    M --> U[Validar y persistir]
    T --> U

    U --> V[(PostgreSQL)]
    V --> W[Producto actualizado]
    W --> F
```

Frontend y Mobile pueden utilizar estas operaciones para construir la interfaz de administración de productos del emprendedor.

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `ProducersModule` | Organización del dominio de emprendedores. |
| `ProducersController` | Recepción de solicitudes privadas de administración de productos. |
| `ProducersService` | Validación de propiedad y delegación de operaciones. |
| `ProductsModule` | Organización del dominio de productos. |
| `ProductsService` | Lógica de negocio y persistencia de productos. |
| `CategoriesService` | Consulta y validación de categorías. |
| `CategoryExistsPipe` | Validación personalizada de categorías existentes. |
| `ProductEntity` | Representación persistente de los productos. |
| `ProductSustainabilityAttributeEntity` | Representación de asociaciones de sustentabilidad. |
| `SustainabilityAttributeEntity` | Representación del catálogo de sustentabilidad. |
| `ProductMapper` | Transformación de información del producto. |
| `CreateProductDto` | Validación de creación. |
| `UpdateProductDto` | Validación de actualización. |
| `ProductSpecializedDetailsDto` | Validación de atributos especializados. |
| `ManagedProductDto` | Contrato de respuesta administrativa. |
| `InvalidProductError` | Identificación de conflictos de negocio del producto. |
| `ConflictFilter` | Gestión de conflictos de negocio. |
| `ResourceNotFoundFilter` | Gestión de recursos no encontrados. |
| `DataSource` | Administración de transacciones. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización mediante roles. |
| `CurrentUser` | Identificación del usuario autenticado. |

---

## Pruebas funcionales

Durante el desarrollo se realizaron pruebas manuales mediante solicitudes HTTP, Swagger y consultas sobre PostgreSQL.

### Escenarios verificados

| Prueba | Resultado |
| --- | --- |
| Creación con categoría inexistente | HTTP 404 |
| Creación con atributos incompatibles con la categoría | HTTP 409 |
| Creación con atributo de sustentabilidad inexistente | HTTP 409 |
| Creación válida de producto | HTTP 201 |
| Administración de productos de otro emprendedor | Operación rechazada |
| Configuración de oferta superior al precio normal | HTTP 409 |
| Actualización válida de información comercial y especializada | HTTP 200 |
| Consulta de listado y detalle administrativo | HTTP 200 |
| Activación, desactivación y eliminación de oferta | Operaciones exitosas |

También se verificó que las operaciones fallidas de creación no generaran registros parciales en las tablas correspondientes.

### Ejemplo de producto administrado

| Atributo | Valor de prueba |
| --- | --- |
| Producto | Miel artesanal |
| Categoría | Alimentos |
| Precio | 7500 |
| Stock | 30 |
| CO₂ evitado unitario | 3.2500 kg |
| Puntos Verdes unitarios | 325 |
| Peso | 600 gramos |
| Ingredientes | Miel natural |
| Fecha de vencimiento | 2027-12-31 |

Se verificó adicionalmente que un producto desactivado dejara de estar disponible mediante la consulta pública, pero continuara disponible mediante la consulta administrativa de su propietario.

Las pruebas corresponden a escenarios funcionales representativos.

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta privada de productos propios | Implementado |
| Paginación y búsqueda | Implementado |
| Consulta de productos activos e inactivos | Implementado |
| Consulta de detalle administrativo | Implementado |
| Creación de productos | Implementado |
| Actualización parcial de productos | Implementado |
| Validación de categorías | Implementado |
| Pipe personalizado CategoryExistsPipe | Implementado |
| Validación de atributos especializados | Implementado |
| Persistencia de atributos especializados | Implementado |
| Administración de atributos de sustentabilidad | Implementado |
| Validación de precios | Implementado |
| Administración de stock | Implementado |
| Configuración de ofertas | Implementado |
| Eliminación de ofertas | Implementado |
| Cálculo de ofertas vigentes | Implementado |
| Actualización de CO₂ evitado | Implementado |
| Cálculo de Puntos Verdes unitarios | Implementado |
| Activación y desactivación de productos | Implementado |
| Conservación de información histórica | Implementado |
| Prevención de eliminación física | Implementado mediante ausencia de operación DELETE |
| Autenticación mediante JWT | Implementado |
| Autorización mediante rol PRODUCER | Implementado |
| Validación de propiedad | Implementado |
| Persistencia mediante PostgreSQL | Implementado |
| Procesamiento transaccional | Implementado |
| Bloqueo pesimista de escritura en actualizaciones | Implementado |
| Gestión de excepciones personalizadas | Implementado |
| Documentación en Swagger | Implementado |
| Carga y administración de imágenes | Implementado |

---

## Referencias

- [[Autenticación]]
- [[Perfil del Emprendedor]]
- [[Dashboard del Emprendedor]]
- [[Mis Ventas]]
- [[Categorías Existentes]]
- [[Productos por Categoría]]
- [[Productos del Emprendedor]]
- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]