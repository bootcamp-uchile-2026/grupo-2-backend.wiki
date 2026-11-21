# Diagrama Entidad Relación

## Introducción

El modelo entidad-relación de BuenOrigen Backend representa la estructura relacional implementada en PostgreSQL durante el Hito 3.

A diferencia del modelo conceptual desarrollado durante el Hito 2, el presente diagrama representa tablas, claves primarias, claves foráneas y cardinalidades correspondientes al esquema físico de la base de datos.

El esquema está compuesto por 28 tablas del negocio, 204 columnas, 28 claves primarias y 42 claves foráneas.

---

## Nomenclatura

| Sigla | Significado |
|---|---|
| PK | Primary Key: clave primaria. |
| FK | Foreign Key: clave foránea. |
| UK | Unique Key: unicidad. |
| 1:1 | Relación uno a uno. |
| 1:N | Relación uno a muchos. |
| N:M | Relación muchos a muchos. |
| 0..1 | Relación opcional con un máximo de un registro. |
| 0..N | Relación opcional con múltiples registros. |

---

## 1. Diagrama general

El siguiente diagrama representa las 28 tablas del modelo de datos y sus relaciones.

Para facilitar su lectura, se muestran las relaciones y los nombres de las tablas. El detalle de los atributos se presenta en los diagramas específicos por dominio.

```mermaid
erDiagram

    USERS ||--o| CUSTOMERS : "perfil cliente"
    USERS ||--o| PRODUCERS : "perfil productor"

    FILES o|--o{ USERS : "fotografia"
    FILES o|--o{ PRODUCERS : "logotipo"
    FILES o|--o{ PRODUCERS : "banner"
    FILES o|--o{ CATEGORIES : "imagen"

    PRODUCERS ||--o{ PRODUCTS : "ofrece"
    CATEGORIES ||--o{ PRODUCTS : "clasifica"

    PRODUCTS ||--o{ PRODUCT_IMAGES : "contiene"
    FILES ||--o| PRODUCT_IMAGES : "representa"

    PRODUCTS ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : "posee"
    SUSTAINABILITY_ATTRIBUTES ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : "clasifica"

    PRODUCTS ||--o| FOOD_DETAILS : "detalle"
    PRODUCTS ||--o| PERSONAL_CARE_DETAILS : "detalle"
    PRODUCTS ||--o| GARDEN_DETAILS : "detalle"
    PRODUCTS ||--o| HOME_CLEANING_DETAILS : "detalle"
    PRODUCTS ||--o| WELLNESS_DETAILS : "detalle"
    PRODUCTS ||--o| CLOTHING_DETAILS : "detalle"
    PRODUCTS ||--o| PET_DETAILS : "detalle"
    PRODUCTS ||--o| CRAFT_DETAILS : "detalle"

    CUSTOMERS ||--o| CARTS : "posee"
    CARTS ||--o{ CART_ITEMS : "contiene"
    PRODUCTS ||--o{ CART_ITEMS : "incorpora"

    CUSTOMERS ||--o{ ADDRESSES : "registra"

    CUSTOMERS ||--o{ ORDERS : "realiza"
    ADDRESSES ||--o{ ORDERS : "direccion"
    ORDERS ||--o{ ORDER_ITEMS : "contiene"
    PRODUCTS ||--o{ ORDER_ITEMS : "incluye"

    ORDERS ||--o{ RETURNS : "origina"
    USERS o|--o{ RETURNS : "procesa"
    RETURNS ||--o{ RETURN_ITEMS : "contiene"
    ORDER_ITEMS ||--o{ RETURN_ITEMS : "devuelve"

    CUSTOMERS ||--o{ FAVORITES : "selecciona"
    PRODUCTS ||--o{ FAVORITES : "es favorito"

    CUSTOMERS ||--o{ REVIEWS : "publica"
    PRODUCTS ||--o{ REVIEWS : "recibe"

    CUSTOMERS ||--o{ GREEN_POINT_MOVEMENTS : "acumula"
    ORDERS o|--o{ GREEN_POINT_MOVEMENTS : "origina"
    RETURNS o|--o{ GREEN_POINT_MOVEMENTS : "origina"
    REVIEWS o|--o{ GREEN_POINT_MOVEMENTS : "origina"

    USERS ||--o{ ARTICLES : "escribe"
    FILES o|--o{ ARTICLES : "portada"
```

Las cardinalidades representan las posibilidades permitidas por las claves y restricciones del esquema físico, y no necesariamente todas las reglas de negocio.

Las reglas de negocio pueden establecer condiciones adicionales controladas por los services de la aplicación.

---

## 2. Usuarios, perfiles y archivos

Este dominio centraliza la identidad de los usuarios, sus credenciales, roles y perfiles específicos.

```mermaid
erDiagram

    USERS ||--o| CUSTOMERS : "perfil cliente"
    USERS ||--o| PRODUCERS : "perfil productor"

    FILES o|--o{ USERS : "fotografia"
    FILES o|--o{ PRODUCERS : "logotipo"
    FILES o|--o{ PRODUCERS : "banner"

    USERS {
        integer id PK
        varchar email UK
        varchar password_hash
        varchar first_name
        varchar last_name
        varchar phone
        uuid profile_file_id FK
        user_role role
        boolean is_active
        timestamptz privacy_accepted_at
        timestamptz created_at
        timestamptz updated_at
    }

    CUSTOMERS {
        integer id PK
        integer user_id FK, UK
        timestamptz created_at
    }

    PRODUCERS {
        integer id PK
        integer user_id FK, UK
        varchar business_name
        text description
        uuid logo_file_id FK
        uuid banner_file_id FK
        varchar location
        varchar website_url
        timestamptz created_at
        timestamptz updated_at
    }

    FILES {
        uuid id PK
        varchar original_name
        varchar storage_key UK
        varchar mime_type
        integer size
        timestamptz created_at
    }
```

### Consideraciones

- Cada usuario dispone de un correo electrónico único.
- Las credenciales se centralizan en la tabla `users`.
- Las contraseñas se almacenan mediante hashes Argon2id.
- Los perfiles de clientes y productores se relacionan con `users` mediante una clave foránea única.
- Los administradores se identifican mediante el rol ADMIN.
- El atributo `is_active` permite gestionar el estado activo o inactivo de los usuarios.
- La asociación entre los roles y sus perfiles correspondientes se controla desde la aplicación.
- Las fotografías, logotipos y banners utilizan referencias a la tabla `files`.
- La tabla `files` almacena los metadatos de los archivos. Su contenido físico se almacena en el sistema de archivos.

---

## 3. Catálogo de productos

Representa la información general de productos, categorías, productores, imágenes y atributos de sustentabilidad.

```mermaid
erDiagram

    PRODUCERS ||--o{ PRODUCTS : "ofrece"
    CATEGORIES ||--o{ PRODUCTS : "clasifica"

    FILES o|--o{ CATEGORIES : "imagen"

    PRODUCTS ||--o{ PRODUCT_IMAGES : "contiene"
    FILES ||--o| PRODUCT_IMAGES : "representa"

    PRODUCTS ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : "posee"
    SUSTAINABILITY_ATTRIBUTES ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : "clasifica"

    PRODUCERS {
        integer id PK
        varchar business_name
    }

    CATEGORIES {
        integer id PK
        varchar name UK
        text description
        uuid image_file_id FK
    }

    PRODUCTS {
        integer id PK
        integer producer_id FK
        integer category_id FK
        varchar name
        text description
        integer price
        integer offer_price
        timestamptz offer_start_at
        timestamptz offer_end_at
        integer stock
        numeric co2_avoided
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }

    PRODUCT_IMAGES {
        integer id PK
        integer product_id FK
        uuid file_id FK, UK
        integer display_order
        boolean is_primary
    }

    FILES {
        uuid id PK
        varchar storage_key UK
    }

    SUSTAINABILITY_ATTRIBUTES {
        integer id PK
        varchar name UK
        text description
    }

    PRODUCT_SUSTAINABILITY_ATTRIBUTES {
        integer product_id PK, FK
        integer sustainability_attribute_id PK, FK
    }
```

### Consideraciones

- Cada producto pertenece a una categoría y está asociado a un productor.
- Los precios se almacenan como números enteros en pesos chilenos.
- El CO₂ evitado se almacena mediante `numeric(10,4)`.
- Un producto puede tener múltiples imágenes.
- Cada producto puede tener como máximo una imagen principal.
- La posición de una imagen no puede repetirse dentro de un mismo producto.
- Cada categoría puede disponer de una imagen representativa mediante `image_file_id`.
- Los atributos de sustentabilidad utilizan una relación muchos a muchos mediante una tabla intermedia.
- El catálogo no utiliza subcategorías.

Durante el Hito 3 se simplificó la clasificación del catálogo mediante la eliminación de las subcategorías y sus correspondientes componentes Controller y Service, estableciendo una relación directa entre productos y categorías.

### Imágenes de categorías

La relación entre `categories` y `files` se incorporó mediante la migración `1794891399593-AddCategoryImage.ts`.

| Elemento | Configuración |
|---|---|
| Tabla | `categories` |
| Columna | `image_file_id` |
| Tipo | UUID |
| Nulabilidad | Admite NULL |
| Tabla referenciada | `files` |
| Columna referenciada | `id` |
| Restricción | `fk_categories_image_file` |
| ON DELETE | RESTRICT |
| ON UPDATE | NO ACTION |

La asociación es opcional, permitiendo registrar categorías que todavía no disponen de una imagen.

---

## 4. Detalles especializados de productos

Los atributos particulares de cada categoría se almacenan mediante ocho tablas especializadas relacionadas con `products`.

```mermaid
erDiagram

    PRODUCTS ||--o| FOOD_DETAILS : "detalle"
    PRODUCTS ||--o| PERSONAL_CARE_DETAILS : "detalle"
    PRODUCTS ||--o| GARDEN_DETAILS : "detalle"
    PRODUCTS ||--o| HOME_CLEANING_DETAILS : "detalle"
    PRODUCTS ||--o| WELLNESS_DETAILS : "detalle"
    PRODUCTS ||--o| CLOTHING_DETAILS : "detalle"
    PRODUCTS ||--o| PET_DETAILS : "detalle"
    PRODUCTS ||--o| CRAFT_DETAILS : "detalle"

    PRODUCTS {
        integer id PK
        integer category_id FK
        varchar name
    }

    FOOD_DETAILS {
        integer product_id PK, FK
        numeric weight_g
        text ingredients
        text allergens
        date expiration_date
    }

    PERSONAL_CARE_DETAILS {
        integer product_id PK, FK
        numeric volume_ml
        text ingredients
        varchar skin_type
    }

    GARDEN_DETAILS {
        integer product_id PK, FK
        varchar material
        numeric height_cm
        numeric width_cm
        numeric depth_cm
        numeric weight_g
        varchar usage_type
    }

    HOME_CLEANING_DETAILS {
        integer product_id PK, FK
        numeric volume_ml
        text composition
        varchar application_surface
    }

    WELLNESS_DETAILS {
        integer product_id PK, FK
        varchar fragrance
        numeric volume_ml
        numeric duration_hours
        varchar format
    }

    CLOTHING_DETAILS {
        integer product_id PK, FK
        varchar size
        varchar color
        varchar material
    }

    PET_DETAILS {
        integer product_id PK, FK
        varchar pet_type
        varchar size
        numeric weight_g
        varchar material
    }

    CRAFT_DETAILS {
        integer product_id PK, FK
        varchar material
        numeric height_cm
        numeric width_cm
        numeric depth_cm
        varchar color
        numeric weight_g
    }
```

### Consideraciones

Cada tabla especializada utiliza `product_id` como clave primaria y clave foránea.

Esto permite que un producto tenga como máximo un registro dentro de cada tabla especializada.

La correspondencia entre la categoría del producto y la tabla especializada correspondiente se controla mediante las reglas de negocio de la aplicación.

El esquema físico no garantiza por sí solo que un producto tenga un único tipo de detalle entre las ocho tablas.

Consultar [[Servicios de la API]].

---

## 5. Carrito y direcciones

Este dominio representa la preparación de las compras y las direcciones de despacho de los clientes.

```mermaid
erDiagram

    CUSTOMERS ||--o| CARTS : "posee"
    CARTS ||--o{ CART_ITEMS : "contiene"
    PRODUCTS ||--o{ CART_ITEMS : "incorpora"
    CUSTOMERS ||--o{ ADDRESSES : "registra"

    CUSTOMERS {
        integer id PK
        integer user_id FK, UK
    }

    PRODUCTS {
        integer id PK
        varchar name
        integer price
        integer stock
    }

    CARTS {
        integer id PK
        integer customer_id FK, UK
        timestamptz created_at
        timestamptz updated_at
    }

    CART_ITEMS {
        integer cart_id PK, FK
        integer product_id PK, FK
        integer quantity
        timestamptz created_at
        timestamptz updated_at
    }

    ADDRESSES {
        integer id PK
        integer customer_id FK
        varchar label
        varchar recipient_name
        varchar recipient_phone
        varchar street
        varchar street_number
        varchar apartment
        varchar commune
        varchar region
        varchar reference
        boolean is_default
        boolean is_active
        timestamptz created_at
        timestamptz updated_at
    }
```

### Consideraciones

- Cada cliente puede tener como máximo un carrito.
- El registro de clientes implementado por la API crea su carrito automáticamente.
- Cada producto puede aparecer una sola vez dentro de un carrito.
- La cantidad por producto debe estar comprendida entre una y tres unidades.
- Cada cliente puede registrar múltiples direcciones.
- Un cliente puede tener como máximo una dirección activa predeterminada.
- La incorporación de productos al carrito no representa una compra confirmada ni descuenta stock.
- Las operaciones de carrito y direcciones consideran validaciones de propiedad de los recursos.

Consultar [[Carrito de Compras]] y [[Direcciones]].

---

## 6. Pedidos y devoluciones

El modelo permite conservar la información histórica de las compras, gestionar los estados de pedidos y representar devoluciones totales o parciales.

```mermaid
erDiagram

    CUSTOMERS ||--o{ ORDERS : "realiza"
    ADDRESSES ||--o{ ORDERS : "destino"
    ORDERS ||--o{ ORDER_ITEMS : "contiene"
    PRODUCTS ||--o{ ORDER_ITEMS : "incluye"

    ORDERS ||--o{ RETURNS : "origina"
    USERS o|--o{ RETURNS : "procesa"
    RETURNS ||--o{ RETURN_ITEMS : "contiene"
    ORDER_ITEMS ||--o{ RETURN_ITEMS : "devuelve"

    CUSTOMERS {
        integer id PK
    }

    USERS {
        integer id PK
        user_role role
    }

    ADDRESSES {
        integer id PK
        integer customer_id FK
    }

    PRODUCTS {
        integer id PK
        varchar name
    }

    ORDERS {
        integer id PK
        integer customer_id FK
        integer address_id FK
        order_status status
        payment_method payment_method
        payment_status payment_status
        integer shipping_cost
        varchar shipping_recipient_name
        varchar shipping_recipient_phone
        varchar shipping_street
        varchar shipping_street_number
        varchar shipping_apartment
        varchar shipping_commune
        varchar shipping_region
        varchar shipping_reference
        timestamptz created_at
        timestamptz updated_at
        timestamptz confirmed_at
        timestamptz shipped_at
        timestamptz delivered_at
        timestamptz cancelled_at
    }

    ORDER_ITEMS {
        integer id PK
        integer order_id FK
        integer product_id FK
        varchar product_name
        text product_description
        varchar product_size
        varchar product_color
        varchar product_material
        integer quantity
        integer unit_price
        numeric unit_co2_avoided
        integer unit_green_points
        integer green_point_discount
        boolean is_prepared
        timestamptz prepared_at
    }

    RETURNS {
        integer id PK
        integer order_id FK
        return_status status
        text reason
        text admin_notes
        integer processed_by FK
        timestamptz created_at
        timestamptz updated_at
        timestamptz completed_at
    }

    RETURN_ITEMS {
        integer return_id PK, FK
        integer order_item_id PK, FK
        integer quantity
        integer refund_amount
        integer green_points_restored
        boolean restock
    }
```

### Consideraciones

- Cada pedido pertenece a un cliente.
- Un pedido puede contener productos de distintos productores.
- Se utiliza una estructura general de pedido, sin generar pedidos independientes por productor.
- Los detalles del pedido conservan los precios y atributos de los productos al momento de la compra.
- El pedido conserva los antecedentes históricos de despacho.
- Los productores pueden gestionar la preparación de los productos que les corresponden.
- Un pedido puede registrar múltiples solicitudes de devolución.
- Las devoluciones identifican los detalles de pedido y cantidades correspondientes.
- El modelo permite representar devoluciones parciales y totales.
- La aplicación controla la pertenencia de la dirección al cliente, la pertenencia de los productos devueltos al pedido y las cantidades máximas que pueden devolverse.
- Las transiciones de estado y modificaciones de stock se controlan mediante las reglas de negocio de los services.
- Las operaciones de compra, cancelación y procesamiento de devoluciones incorporan mecanismos transaccionales.

Los atributos relacionados con métodos de pago, estados de pago y reembolsos representan registros y operaciones simuladas por el Backend; no acreditan transacciones bancarias reales.

La integración con una pasarela de pago externa no se encuentra implementada y no constituye un requisito obligatorio del Hito 3.

Consultar [[Mis Compras]], [[Mis Ventas]] y [[Devoluciones]].

---

## 7. Interacciones, Puntos Verdes y contenido editorial

Este dominio representa los favoritos, valoraciones, movimientos de Puntos Verdes y artículos del blog.

```mermaid
erDiagram

    CUSTOMERS ||--o{ FAVORITES : "selecciona"
    PRODUCTS ||--o{ FAVORITES : "es favorito"

    CUSTOMERS ||--o{ REVIEWS : "publica"
    PRODUCTS ||--o{ REVIEWS : "recibe"

    CUSTOMERS ||--o{ GREEN_POINT_MOVEMENTS : "acumula"
    ORDERS o|--o{ GREEN_POINT_MOVEMENTS : "origina"
    RETURNS o|--o{ GREEN_POINT_MOVEMENTS : "origina"
    REVIEWS o|--o{ GREEN_POINT_MOVEMENTS : "origina"

    USERS ||--o{ ARTICLES : "escribe"
    FILES o|--o{ ARTICLES : "portada"

    CUSTOMERS {
        integer id PK
    }

    PRODUCTS {
        integer id PK
        varchar name
    }

    ORDERS {
        integer id PK
        integer customer_id FK
    }

    RETURNS {
        integer id PK
        integer order_id FK
    }

    USERS {
        integer id PK
        varchar first_name
        user_role role
    }

    FILES {
        uuid id PK
        varchar storage_key UK
    }

    FAVORITES {
        integer customer_id PK, FK
        integer product_id PK, FK
        timestamptz created_at
    }

    REVIEWS {
        integer id PK
        integer customer_id FK
        integer product_id FK
        integer rating
        text comment
        timestamptz created_at
        timestamptz updated_at
    }

    GREEN_POINT_MOVEMENTS {
        integer id PK
        integer customer_id FK
        green_point_movement_type type
        integer points
        integer order_id FK
        integer return_id FK
        integer review_id FK
        varchar description
        timestamptz created_at
    }

    ARTICLES {
        integer id PK
        integer author_id FK
        uuid cover_file_id FK
        varchar title
        varchar summary
        text content
        article_status status
        timestamptz published_at
        timestamptz created_at
        timestamptz updated_at
    }
```

### Consideraciones

- Los favoritos utilizan una clave primaria compuesta para evitar duplicidades.
- Un cliente puede registrar como máximo una valoración por producto.
- Las valoraciones admiten números enteros entre una y cinco estrellas.
- El registro de valoraciones requiere una compra previa entregada.
- Los Puntos Verdes se administran mediante movimientos individuales.
- Los movimientos pueden asociarse a compras, devoluciones y valoraciones, según su tipo.
- Cada cliente puede recibir como máximo un movimiento de bienvenida.
- La valorización del saldo considera los movimientos que incrementan o disminuyen los Puntos Verdes.
- Los artículos pertenecen a un autor y pueden disponer de una imagen de portada.
- Los artículos pueden encontrarse en estado DRAFT, PUBLISHED o ARCHIVED.

La publicación de valoraciones, la asignación y canje de Puntos Verdes y la administración de artículos se controlan mediante las reglas de negocio de la aplicación.

Consultar [[Favoritos]], [[Valoraciones de Producto]], [[Puntos Verdes]] y [[Artículos de nuestro Blog]].

---

## 8. Relaciones de muchos a muchos

El modelo utiliza tablas intermedias o entidades asociativas para representar relaciones entre distintas entidades.

| Entidad de origen | Tabla asociativa | Entidad relacionada |
|---|---|---|
| products | product_sustainability_attributes | sustainability_attributes |
| customers | favorites | products |
| customers | reviews | products |
| carts | cart_items | products |
| orders | order_items | products |
| returns | return_items | order_items |

Estas tablas permiten incorporar atributos adicionales cuando la relación lo requiere, como cantidades, fechas, valoraciones o información histórica.

La representación de estas relaciones mediante entidades asociativas permite administrar sus atributos y restricciones de manera independiente.

---

## 9. Integridad referencial

Las relaciones entre tablas utilizan claves foráneas y políticas de eliminación definidas según la naturaleza de la información.

| Política | Propósito |
|---|---|
| RESTRICT | Impedir la eliminación de registros referenciados. |
| CASCADE | Eliminar automáticamente determinados registros dependientes. |

Entre los registros que utilizan mecanismos de eliminación en cascada se encuentran los detalles especializados de productos, las imágenes asociadas al producto, determinados registros de favoritos y los detalles asociados al carrito.

Las relaciones correspondientes a pedidos y devoluciones utilizan restricciones orientadas a preservar la información histórica.

La relación entre `categories.image_file_id` y `files.id` utiliza `ON DELETE RESTRICT`, impidiendo eliminar un registro de archivo mientras se encuentre referenciado por una categoría.

Las claves foráneas se complementan con restricciones de unicidad, restricciones CHECK, índices y tipos ENUM.

Las principales restricciones y decisiones de diseño se documentan en [[Modelo de Datos]].

---

## 10. Alcance de los diagramas

Los diagramas presentan las relaciones del modelo implementado en PostgreSQL.

Las tablas compartidas entre dominios se representan nuevamente en los diagramas específicos utilizando únicamente los atributos necesarios para comprender sus relaciones.

Las restricciones de integridad se encuentran definidas en las entidades TypeORM y en las migraciones correspondientes.

La implementación de determinados flujos de negocio requiere validaciones adicionales en los services de NestJS. Por lo tanto, las relaciones físicas del modelo no sustituyen las reglas de negocio de la aplicación.

La consistencia entre las entidades TypeORM y el esquema local de PostgreSQL fue verificada mediante el comando `schema:log`, sin identificarse consultas pendientes de sincronización.

---

## Documentación relacionada

- [[Modelo de Datos]]
- [[Migraciones y Datos de Prueba]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]

---

**Repositorio:** [BuenOrigen Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
