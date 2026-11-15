
# Modelo de Datos

## Introducción

Durante el Hito 3, BuenOrigen Backend incorpora un modelo de datos relacional implementado en PostgreSQL e integrado con NestJS mediante TypeORM.

Esta implementación reemplaza las estructuras de almacenamiento en memoria utilizadas durante el Hito 2, permitiendo la persistencia de la información y la aplicación de restricciones de integridad directamente en la base de datos.

El modelo contempla las funcionalidades identificadas para BuenOrigen, incluyendo la administración de usuarios, productores, productos, carritos, pedidos, devoluciones, valoraciones, favoritos, puntos verdes y contenido editorial.

La existencia de una tabla en el modelo de datos no implica necesariamente que todas sus operaciones se encuentren implementadas mediante servicios REST.

---

## Objetivos del modelo

- Garantizar la persistencia de la información.
- Organizar los datos de acuerdo con los dominios del negocio.
- Reducir la redundancia de información.
- Mantener la integridad referencial entre las entidades.
- Incorporar restricciones de validación en la base de datos.
- Preservar la información histórica de las transacciones.
- Facilitar la implementación de las reglas de negocio de BuenOrigen.
- Permitir la evolución controlada de la estructura mediante migraciones.

---

## Tecnologías utilizadas

| Tecnología | Propósito |
|---|---|
| PostgreSQL | Sistema gestor de base de datos relacional. |
| TypeORM | Integración entre las entidades TypeScript y PostgreSQL. |
| NestJS | Arquitectura y servicios de la aplicación Backend. |
| TypeScript | Definición de entidades, tipos de datos y lógica de negocio. |
| Docker | Ejecución de PostgreSQL mediante contenedores. |
| DBeaver | Administración y verificación de la base de datos. |
| Argon2id | Generación y verificación de hashes de contraseñas. |
| Mermaid | Representación documental del modelo entidad-relación. |

---

## Características generales

El modelo de datos utiliza el esquema `public` de PostgreSQL.

| Elemento | Cantidad |
|---|---:|
| Tablas del negocio | 28 |
| Entidades TypeORM | 28 |
| Columnas | 203 |
| Restricciones PK, FK, UNIQUE y CHECK | 117 |
| Índices | 45 |
| Tipos ENUM | 7 |
| Migraciones de estructura | 6 |
| Migraciones de datos de prueba | 4 |

La tabla técnica de control de migraciones de TypeORM no se considera parte de las tablas del negocio.

---

## Organización del modelo por dominios

### 1. Usuarios y perfiles

Centraliza la identificación de usuarios, credenciales, roles, estados y datos específicos de los distintos perfiles.

| Tabla | Descripción |
|---|---|
| `users` | Información de identificación, autenticación y perfil general de los usuarios. |
| `customers` | Perfil asociado a los clientes de la plataforma. |
| `producers` | Información específica de los productores y emprendimientos. |

Los usuarios pueden tener los roles `CUSTOMER`, `PRODUCER` o `ADMIN`.

La información común se almacena en `users`, mientras que los atributos específicos se mantienen en las tablas correspondientes a cada perfil.

### 2. Archivos

| Tabla | Descripción |
|---|---|
| `files` | Metadatos de los archivos utilizados por la plataforma. |

El modelo permite asociar archivos a imágenes de productos, fotografías de perfil, logotipos, banners y portadas de artículos.

Los archivos se identifican mediante UUID y disponen de una clave de almacenamiento única.

### 3. Catálogo de productos

| Tabla | Descripción |
|---|---|
| `categories` | Clasificación de los productos disponibles. |
| `products` | Información general, precios, ofertas, stock y CO₂ evitado. |
| `product_images` | Imágenes asociadas a los productos. |
| `sustainability_attributes` | Catálogo de atributos de sustentabilidad. |
| `product_sustainability_attributes` | Asociación entre productos y atributos de sustentabilidad. |

Cada producto pertenece a una categoría y está asociado a un productor.

El modelo incorpora información relativa a ofertas, disponibilidad de stock, estado del producto y características ambientales.

### 4. Detalles especializados de productos

Los atributos específicos de las distintas categorías se almacenan en tablas independientes.

| Tabla | Categoría |
|---|---|
| `food_details` | Alimentos |
| `personal_care_details` | Cuidado personal |
| `garden_details` | Huerto y jardín |
| `home_cleaning_details` | Limpieza del hogar |
| `wellness_details` | Aromas y bienestar |
| `clothing_details` | Ropa y accesorios |
| `pet_details` | Mascotas |
| `craft_details` | Decoración y artesanía |

Esta separación permite mantener una estructura general de productos y almacenar únicamente los atributos especializados que correspondan a cada categoría.

Cada tabla especializada utiliza `product_id` como clave primaria y clave foránea.

### 5. Carrito y direcciones

| Tabla | Descripción |
|---|---|
| `carts` | Carrito asociado a cada cliente. |
| `cart_items` | Productos y cantidades incorporadas al carrito. |
| `addresses` | Direcciones de despacho registradas por los clientes. |

El modelo establece un máximo de un carrito por cliente y una cantidad de entre una y tres unidades por producto dentro del carrito.

También permite establecer una dirección activa predeterminada para cada cliente.

### 6. Pedidos y devoluciones

| Tabla | Descripción |
|---|---|
| `orders` | Información general del pedido, pago, despacho y estado. |
| `order_items` | Detalle de los productos incluidos en el pedido. |
| `returns` | Solicitudes y gestión de devoluciones. |
| `return_items` | Detalle de los productos y cantidades devueltas. |

El modelo permite representar pedidos que contienen productos de distintos productores.

La información histórica de los productos y las direcciones de despacho se conserva dentro de las estructuras del pedido, evitando que las modificaciones posteriores del catálogo o de las direcciones alteren los antecedentes de una compra.

### 7. Interacciones y puntos verdes

| Tabla | Descripción |
|---|---|
| `favorites` | Productos favoritos asociados a cada cliente. |
| `reviews` | Valoraciones y comentarios de los clientes. |
| `green_point_movements` | Registro de movimientos de puntos verdes. |

Los puntos verdes se representan mediante un historial de movimientos, permitiendo calcular el saldo de cada cliente y mantener trazabilidad sobre su origen.

El modelo restringe las valoraciones a números enteros entre una y cinco estrellas y evita registros duplicados de favoritos y valoraciones.

### 8. Contenido editorial

| Tabla | Descripción |
|---|---|
| `articles` | Artículos del blog, autores, portadas y estados de publicación. |

Los artículos pueden permanecer en borrador, publicados o archivados.

---

## Convenciones del modelo de datos

| Elemento | Convención |
|---|---|
| Nombres de tablas | Inglés, plural y `snake_case`. |
| Nombres de columnas | Inglés y `snake_case`. |
| Entidades TypeORM | PascalCase y sufijo Entity. |
| Archivos de entidades | Sufijo `.entity.ts`. |
| Identificadores generales | Integer. |
| Identificadores de archivos | UUID. |
| Valores monetarios | Integer, expresados en pesos chilenos. |
| CO₂ evitado | Numeric(10,4), expresado en kilogramos. |
| Fechas y horas | Timestamp with time zone, cuando corresponde. |
| Estados y roles | ENUM de PostgreSQL. |
| Claves foráneas | Identificadores asociados a las entidades relacionadas. |

Las entidades TypeORM se encuentran en el directorio `src/models` del repositorio Backend.

---

## Integridad del modelo

La base de datos incorpora distintos mecanismos para garantizar la consistencia de la información.

### Claves primarias (PRIMARY KEY)

Permiten identificar de manera única los registros de cada tabla.

Se utilizan claves primarias simples y compuestas, dependiendo de las características de cada entidad.

### Claves foráneas (FOREIGN KEY)

Permiten establecer relaciones entre las tablas y garantizar la integridad referencial.

Las operaciones de eliminación utilizan restricciones `RESTRICT` o `CASCADE`, dependiendo de la naturaleza de las relaciones.

### Restricciones de unicidad (UNIQUE)

Permiten evitar registros duplicados, incluyendo:

- Correos electrónicos de usuarios.
- Nombres de categorías.
- Nombres de atributos de sustentabilidad.
- Perfiles de clientes y productores asociados a un usuario.
- Carritos asociados a un cliente.
- Valoraciones de un cliente sobre un producto.
- Posiciones de imágenes dentro de un producto.
- Movimientos de puntos asociados a determinados eventos.

### Restricciones CHECK

Permiten controlar valores específicos directamente en PostgreSQL.

Entre las principales restricciones se encuentran:

- Precios mayores que cero.
- Stock igual o mayor que cero.
- CO₂ evitado igual o mayor que cero.
- Cantidades de productos entre una y tres unidades en las tablas correspondientes.
- Valoraciones entre una y cinco estrellas.
- Dimensiones, volúmenes y pesos positivos cuando se encuentran informados.
- Coherencia de los datos de ofertas.
- Validaciones sobre los movimientos de puntos verdes.

### Índices únicos parciales

El modelo incorpora índices únicos parciales para garantizar determinadas reglas de integridad.

| Índice | Regla |
|---|---|
| `uq_addresses_default` | Máximo una dirección activa predeterminada por cliente. |
| `uq_product_images_primary` | Máximo una imagen principal por producto. |
| `uq_green_point_movements_welcome` | Máximo un movimiento de bienvenida por cliente. |

Las restricciones de la base de datos complementan las validaciones y reglas de negocio implementadas en la aplicación Backend.

---

## Tipos ENUM

PostgreSQL utiliza tipos enumerados para restringir los valores permitidos en determinados atributos.

| Tipo ENUM | Valores permitidos |
|---|---|
| `user_role` | CUSTOMER, PRODUCER, ADMIN |
| `article_status` | DRAFT, PUBLISHED, ARCHIVED |
| `order_status` | PENDING, CONFIRMED, PREPARING, SHIPPED, DELIVERED, CANCELLED |
| `payment_method` | DEBIT_CARD, CREDIT_CARD, BANK_TRANSFER |
| `payment_status` | PENDING, PAID, FAILED, PARTIALLY_REFUNDED, REFUNDED |
| `return_status` | REQUESTED, APPROVED, REJECTED, COMPLETED |
| `green_point_movement_type` | WELCOME, PURCHASE, REVIEW, REDEMPTION, RETURN, REFUND, ADJUSTMENT |

---

## Decisiones de diseño

### Eliminación de subcategorías

Durante el Hito 3 se simplificó la clasificación del catálogo, eliminando las subcategorías y utilizando una relación directa entre productos y categorías.

### Separación de usuarios y perfiles

Se centralizaron las credenciales y datos comunes de los usuarios en una única tabla, diferenciando los perfiles de clientes y productores mediante entidades relacionadas.

Las contraseñas se almacenan mediante hashes generados con Argon2id.

### Especialización de productos

Se separaron los atributos particulares de cada categoría en tablas específicas, evitando incorporar columnas innecesarias en la tabla general de productos.

La correspondencia entre la categoría de un producto y su tabla de detalle debe ser controlada por las reglas de negocio de la aplicación.

### Conservación de información histórica

Se incorporaron atributos históricos en los pedidos y sus detalles, permitiendo conservar los precios, características de productos y antecedentes de despacho correspondientes al momento de una compra.

### Registro de puntos verdes mediante movimientos

En lugar de almacenar exclusivamente un saldo acumulado, el modelo registra los movimientos individuales de puntos verdes.

Esto permite consultar el saldo, identificar el origen de los puntos y mantener trazabilidad de las operaciones.

### Precisión de datos monetarios y ambientales

Los precios y valores monetarios se representan mediante números enteros en pesos chilenos.

El CO₂ evitado utiliza un tipo decimal de precisión fija para conservar la precisión de los datos ambientales.

### Gestión centralizada de archivos

Los metadatos de archivos se almacenan en una tabla independiente que permite asociarlos con las distintas funcionalidades del negocio.

### Evolución mediante migraciones

La estructura de PostgreSQL se administra mediante migraciones de TypeORM.

La sincronización automática se encuentra desactivada mediante `synchronize: false`, permitiendo mantener control y trazabilidad sobre las modificaciones del esquema.

---

## Integración con Backend

Los services de NestJS utilizan las entidades TypeORM para consultar y modificar información mediante Repository, QueryBuilder y consultas SQL parametrizadas cuando corresponde.

Los DTOs definen las estructuras de comunicación de la API y los mappers permiten transformar las entidades en objetos de respuesta.

Esta separación evita exponer directamente la estructura completa de las tablas mediante los endpoints de la aplicación.

---

## Verificación del modelo

El modelo implementado fue verificado mediante:

- Compilación de la aplicación NestJS.
- Ejecución de migraciones de estructura y datos de prueba.
- Consultas SQL mediante DBeaver.
- Comprobación de claves y restricciones de integridad.
- Pruebas manuales de los servicios conectados a PostgreSQL.
- Verificación de consistencia mediante el comando `schema:log` de TypeORM.

La verificación realizada confirmó que el esquema de PostgreSQL se encuentra actualizado respecto de las entidades TypeORM, sin requerir consultas adicionales de sincronización.

---

## Documentación relacionada

- [[Diagrama Entidad Relación]]
- [[Diccionario de Datos]]
- [[Migraciones y Datos de Prueba]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Instalación y Configuración Local]]

---

**Repositorio:** [BuenOrigen Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
