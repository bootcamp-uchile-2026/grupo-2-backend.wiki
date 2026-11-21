# Modelo de Datos

## Introducción

Durante el Hito 3, BuenOrigen Backend incorporó un modelo de datos relacional implementado en PostgreSQL e integrado con NestJS mediante TypeORM.

Con esta implementación se reemplazaron las estructuras de almacenamiento en memoria utilizadas durante el Hito 2, permitiendo la persistencia de la información y la aplicación de restricciones de integridad directamente en la base de datos.

El modelo contempla la administración de usuarios, productores, productos, imágenes, carritos, direcciones, pedidos, devoluciones, valoraciones, favoritos, Puntos Verdes y artículos del blog.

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

Las características del modelo fueron verificadas mediante consultas SQL ejecutadas en DBeaver y la revisión de las entidades y migraciones del repositorio.

| Elemento | Cantidad |
|---|---:|
| Tablas del negocio | 28 |
| Entidades TypeORM | 28 |
| Columnas | 204 |
| Claves primarias | 28 |
| Claves foráneas | 42 |
| Restricciones UNIQUE | 14 |
| Restricciones clasificadas como CHECK | 167 |
| Índices | 45 |
| Tipos ENUM | 7 |
| Migraciones de estructura | 7 |
| Migraciones de datos de prueba | 4 |
| Total de migraciones ejecutadas | 11 |

La tabla técnica de control de migraciones de TypeORM no se considera parte de las tablas del negocio.

Las cantidades de restricciones corresponden a los resultados obtenidos mediante `information_schema.table_constraints`. La clasificación CHECK puede incluir restricciones de obligatoriedad de columnas (`NOT NULL`).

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

El modelo permite gestionar el estado activo o inactivo de las cuentas de usuario.

### 2. Archivos

| Tabla | Descripción |
|---|---|
| `files` | Metadatos de los archivos utilizados por la plataforma. |

El modelo permite asociar archivos a:

- Imágenes de productos.
- Fotografías de perfil.
- Logotipos de emprendimientos.
- Banners de emprendimientos.
- Portadas de artículos.
- Imágenes de categorías.

Los archivos se identifican mediante UUID y disponen de una clave de almacenamiento única.

El contenido de los archivos se almacena en el sistema de archivos, mientras que PostgreSQL conserva sus metadatos y las relaciones con las entidades correspondientes.

### 3. Catálogo de productos

| Tabla | Descripción |
|---|---|
| `categories` | Clasificación de los productos e imagen representativa de cada categoría. |
| `products` | Información general, precios, ofertas, stock y CO₂ evitado. |
| `product_images` | Imágenes asociadas a los productos. |
| `sustainability_attributes` | Catálogo de atributos de sustentabilidad. |
| `product_sustainability_attributes` | Asociación entre productos y atributos de sustentabilidad. |

Cada producto pertenece a una categoría y está asociado a un productor.

El modelo incorpora información relativa a ofertas, disponibilidad de stock, estado del producto y características ambientales.

Las categorías pueden disponer de una imagen representativa mediante la columna `image_file_id`, que referencia un registro de la tabla `files`.

Esta asociación es opcional y utiliza una restricción de clave foránea con `ON DELETE RESTRICT`.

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

El carrito representa una selección de productos previa a la confirmación de una compra.

### 6. Pedidos y devoluciones

| Tabla | Descripción |
|---|---|
| `orders` | Información general del pedido, pago, despacho y estado. |
| `order_items` | Detalle de los productos incluidos en el pedido. |
| `returns` | Solicitudes y gestión de devoluciones. |
| `return_items` | Detalle de los productos y cantidades devueltas. |

El modelo permite representar pedidos que contienen productos de distintos productores.

La información histórica de los productos y las direcciones de despacho se conserva dentro de las estructuras del pedido, evitando que las modificaciones posteriores del catálogo o de las direcciones alteren los antecedentes de una compra.

Los estados de pedidos y devoluciones permiten representar las distintas etapas de su procesamiento.

La información de pago corresponde a la simulación y registro de las operaciones de compra. No se encuentra implementada la integración con una pasarela de pago externa.

### 7. Interacciones y Puntos Verdes

| Tabla | Descripción |
|---|---|
| `favorites` | Productos favoritos asociados a cada cliente. |
| `reviews` | Valoraciones y comentarios de los clientes. |
| `green_point_movements` | Registro de movimientos de Puntos Verdes. |

Los Puntos Verdes se representan mediante un historial de movimientos, permitiendo calcular el saldo de cada cliente y mantener trazabilidad sobre su origen.

El modelo permite registrar movimientos asociados a:

- Bienvenida.
- Compras.
- Valoraciones.
- Canjes.
- Devoluciones.
- Restituciones.
- Ajustes.

El modelo restringe las valoraciones a números enteros entre una y cinco estrellas y evita registros duplicados de favoritos y valoraciones.

### 8. Contenido editorial

| Tabla | Descripción |
|---|---|
| `articles` | Artículos del blog, autores, portadas y estados de publicación. |

Los artículos pueden permanecer en borrador, publicados o archivados.

Las imágenes de portada se relacionan con los registros correspondientes de la tabla `files`.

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

Las entidades TypeORM se encuentran en el directorio [`src/models/`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/models) del repositorio Backend.

---

## Integridad del modelo

La base de datos incorpora distintos mecanismos para mantener la consistencia de la información.

### Claves primarias (PRIMARY KEY)

Permiten identificar de manera única los registros de cada tabla.

Se utilizan claves primarias simples y compuestas, dependiendo de las características de cada entidad.

### Claves foráneas (FOREIGN KEY)

Permiten establecer relaciones entre las tablas y garantizar la integridad referencial.

Las operaciones de eliminación utilizan restricciones como `RESTRICT` o `CASCADE`, dependiendo de la naturaleza de las relaciones.

### Restricciones de unicidad (UNIQUE)

Permiten evitar registros duplicados, incluyendo:

- Correos electrónicos de usuarios.
- Nombres de categorías.
- Nombres de atributos de sustentabilidad.
- Perfiles de clientes y productores asociados a un usuario.
- Carritos asociados a un cliente.
- Valoraciones de un cliente sobre un producto.
- Posiciones de imágenes dentro de un producto.
- Claves de almacenamiento de archivos.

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
- Validaciones sobre los movimientos de Puntos Verdes.

### Índices únicos parciales

El modelo incorpora índices únicos parciales para garantizar determinadas reglas de integridad.

| Índice | Regla |
|---|---|
| `uq_addresses_default` | Máximo una dirección activa predeterminada por cliente. |
| `uq_product_images_primary` | Máximo una imagen principal por producto. |
| `uq_green_point_movements_welcome` | Máximo un movimiento de bienvenida por cliente. |

### Restricciones y validaciones de negocio

Las restricciones de la base de datos complementan las validaciones implementadas en los servicios de la aplicación.

Las reglas que requieren consultar múltiples registros o evaluar condiciones de negocio se gestionan mediante los servicios correspondientes.

Entre estas se encuentran la disponibilidad de stock, el saldo de Puntos Verdes, la propiedad de los recursos, las transiciones de estado y la validación de compras previas para registrar valoraciones.

Consultar [[Servicios de la API]] y [[Componentes Transversales]].

---

## Tipos ENUM

PostgreSQL utiliza tipos enumerados para restringir los valores permitidos en determinados atributos.

Los siguientes tipos y valores fueron verificados directamente en el esquema `public` de PostgreSQL.

| Tipo ENUM | Valores permitidos |
|---|---|
| `user_role` | CUSTOMER, PRODUCER, ADMIN |
| `article_status` | DRAFT, PUBLISHED, ARCHIVED |
| `order_status` | PENDING, CONFIRMED, PREPARING, SHIPPED, DELIVERED, CANCELLED |
| `payment_method` | DEBIT_CARD, CREDIT_CARD, BANK_TRANSFER |
| `payment_status` | PENDING, PAID, FAILED, PARTIALLY_REFUNDED, REFUNDED |
| `return_status` | REQUESTED, APPROVED, REJECTED, COMPLETED |
| `green_point_movement_type` | WELCOME, PURCHASE, REVIEW, REDEMPTION, RETURN, REFUND, ADJUSTMENT |

Los tipos ENUM restringen los valores admitidos por la base de datos. Las transiciones de estado permitidas se controlan mediante las reglas de negocio de los servicios correspondientes.

---

## Decisiones de diseño

### Eliminación de subcategorías

Durante el Hito 3 se simplificó la clasificación del catálogo mediante la eliminación de las subcategorías y sus correspondientes componentes Controller y Service, estableciendo una relación directa entre productos y categorías.

### Separación de usuarios y perfiles

Se centralizaron las credenciales y datos comunes de los usuarios en una única tabla, diferenciando los perfiles de clientes y productores mediante entidades relacionadas.

Las contraseñas se almacenan mediante hashes generados con Argon2id.

### Especialización de productos

Se separaron los atributos particulares de cada categoría en tablas específicas, evitando incorporar columnas innecesarias en la tabla general de productos.

La correspondencia entre la categoría de un producto y su tabla de detalle se controla mediante las reglas de negocio de la aplicación.

### Conservación de información histórica

Se incorporaron atributos históricos en los pedidos y sus detalles, permitiendo conservar los precios, características de productos y antecedentes de despacho correspondientes al momento de una compra.

### Pedido general para múltiples productores

El modelo utiliza una estructura general de pedidos asociada al cliente.

Los productos correspondientes a cada productor se identifican mediante los registros de detalle del pedido.

Esta estructura permite mantener una compra general, diferenciando las responsabilidades de preparación de los distintos emprendimientos.

### Registro de Puntos Verdes mediante movimientos

En lugar de almacenar exclusivamente un saldo acumulado, el modelo registra los movimientos individuales de Puntos Verdes.

Esto permite consultar el saldo, identificar el origen de los puntos y mantener trazabilidad de las operaciones.

### Precisión de datos monetarios y ambientales

Los precios y valores monetarios se representan mediante números enteros en pesos chilenos.

El CO₂ evitado utiliza un tipo decimal de precisión fija para conservar la precisión de los datos ambientales.

### Gestión centralizada de archivos

Los metadatos de archivos se almacenan en una tabla independiente que permite asociarlos con las distintas funcionalidades del negocio.

El almacenamiento del contenido físico se realiza en el sistema de archivos, utilizando el directorio configurado mediante la variable de entorno `BASE_ARCHIVOS`.

La última migración amplía las asociaciones de archivos mediante la incorporación de imágenes representativas de categorías.

### Evolución mediante migraciones

La estructura de PostgreSQL se administra mediante migraciones de TypeORM. La carga de datos de prueba se controla según la configuración del entorno.

La sincronización automática se encuentra desactivada mediante `synchronize: false`.

El modelo dispone de siete migraciones de estructura y cuatro migraciones de datos iniciales o de prueba.

Consultar [[Migraciones y Datos de Prueba]].

---

## Integración con Backend

Los services de NestJS utilizan las entidades TypeORM para consultar y modificar información mediante Repository, QueryBuilder, EntityManager y consultas SQL parametrizadas cuando corresponde.

Los DTOs definen las estructuras de comunicación de la API y los mappers permiten transformar las entidades en objetos de respuesta.

Esta separación evita exponer directamente la estructura completa de las tablas mediante los endpoints de la aplicación.

### Transacciones e integridad

Las operaciones que requieren modificar múltiples registros de manera coordinada utilizan transacciones de TypeORM.

Entre estas operaciones se encuentran:

- Registro de clientes.
- Administración de direcciones.
- Modificaciones del carrito.
- Confirmación de compras.
- Cancelación de pedidos.
- Procesamiento de devoluciones.
- Registro de valoraciones.

Las transacciones permiten revertir las operaciones de persistencia cuando ocurre un error durante su ejecución.

### Control de concurrencia

El Backend incorpora mecanismos de bloqueo de registros para determinadas operaciones que requieren mantener la consistencia ante solicitudes concurrentes.

Estos mecanismos se utilizan sobre recursos como clientes, carritos y productos, complementando las restricciones de integridad de PostgreSQL.

Su implementación permite controlar operaciones relacionadas con el stock, el canje de Puntos Verdes y la modificación simultánea de recursos.

Consultar [[Servicios de la API]].

---

## Persistencia mediante Docker

PostgreSQL se ejecuta mediante la imagen `postgres:18.6`.

La configuración de Docker Compose utiliza un volumen nombrado para conservar los datos de PostgreSQL y un bind mount para almacenar las imágenes de la aplicación.

| Información | Mecanismo | Destino en el contenedor |
|---|---|---|
| Datos de PostgreSQL | Volumen `db-postgres-data` | `/var/lib/postgresql` |
| Imágenes y archivos | Bind mount del directorio `ARCHIVOS` | `/app/ARCHIVOS` |

Esta configuración permite conservar los datos de PostgreSQL y los archivos fuera del ciclo de vida de los contenedores, mientras se mantengan los recursos de almacenamiento correspondientes.

La persistencia de PostgreSQL fue verificada localmente mediante la eliminación y recreación de los contenedores, conservando el volumen.

Consultar [[Docker]].

---

## Verificación del modelo

El modelo implementado fue verificado mediante:

- Compilación de la aplicación NestJS.
- Ejecución de migraciones de estructura y datos de prueba.
- Consultas SQL mediante DBeaver.
- Revisión de claves y restricciones de integridad.
- Comprobación de tablas, columnas, índices y tipos ENUM.
- Pruebas manuales de los servicios conectados a PostgreSQL.
- Pruebas funcionales de compras y solicitudes concurrentes.
- Verificación de persistencia al recrear los contenedores.
- Verificación de consistencia mediante el comando `schema:log` de TypeORM.

### Migraciones ejecutadas

Mediante la consulta a la tabla `migrations` se verificó la ejecución de las 11 migraciones correspondientes al modelo implementado.

La última migración ejecutada corresponde a:

`1794891399593-AddCategoryImage.ts`

Esta migración incorpora una columna UUID opcional denominada `image_file_id` en la tabla `categories` y la restricción de clave foránea `fk_categories_image_file`.

### Consistencia entre entidades y PostgreSQL

Para comprobar la consistencia entre las entidades TypeORM y el esquema de PostgreSQL se ejecutó:

```bash
npx typeorm-ts-node-commonjs schema:log -d src/typeorm.config.ts
```

Resultado:

```text
Your schema is up to date - there are no queries to be executed by schema synchronization.
```

La verificación realizada el 18 de noviembre de 2026 confirmó que TypeORM no detecta modificaciones pendientes de sincronización entre las entidades y el esquema de PostgreSQL del entorno local.

---

## Documentación relacionada

- [[Diagrama Entidad Relación]]
- [[Migraciones y Datos de Prueba]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Componentes Transversales]]
- [[Instalación y Configuración Local]]
- [[Docker]]

---

**Repositorio:** [BuenOrigen Backend](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
