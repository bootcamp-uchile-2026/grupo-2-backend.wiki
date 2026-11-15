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
    C --> D["Repository"]
    D --> E[("PostgreSQL")]
    E --> D
    D --> C
    C --> F["Mapper"]
    F --> G["DTO"]
    G --> B
    B --> A
```

Los DTOs también participan en la recepción y validación de los datos de entrada.

---

# Servicios Existentes

| Service | Responsabilidad | Estado |
|---|---|---|
| CategoriesService | Consultar categorías. | Integrado |
| ProductsService | Consultar productos y ejecutar operaciones del catálogo. | Integrado |
| ProducersService | Consultar productores y sus productos. | Integrado |
| CustomersService | Registrar y administrar información de clientes. | Integrado |
| FavoritesService | Administrar productos favoritos. | Integrado |
| ArticlesService | Consultar artículos publicados. | Integrado |
| CartsService | Administrar el carrito de compras. | PR pendiente de integración |

---

# CategoriesService

Responsable de consultar las categorías almacenadas en PostgreSQL.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| findAll() | Consultar categorías paginadas y ordenadas. |
| findOne() | Consultar una categoría mediante su identificador. |

## Persistencia

Utiliza el repositorio de CategoryEntity.

## Código fuente

[`categories.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/categories/categories.service.ts)

---

# ProductsService

Responsable de centralizar las operaciones relacionadas con la consulta del catálogo.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| findAll() | Consultar productos aplicando filtros, paginación y ordenamiento. |
| findProductsOnSale() | Consultar productos con ofertas vigentes. |
| findNewProducts() | Consultar productos nuevos mediante paginación. |
| findBestSellingProducts() | Consultar productos según sus unidades netas vendidas. |
| findOne() | Consultar el detalle de un producto. |
| findGreenFootprint() | Consultar información ambiental del producto. |
| findReviews() | Consultar valoraciones paginadas. |
| findRelatedProducts() | Consultar productos de la misma categoría. |
| findProductsByProducer() | Consultar productos asociados a un productor. |
| findFavoriteProduct() | Obtener información de un producto favorito. |
| findFavoriteProducts() | Consultar los productos favoritos de un cliente. |

## Consultas del catálogo

Las consultas utilizan condiciones comunes de visibilidad para considerar productos activos asociados a productores activos.

El servicio utiliza QueryBuilder para combinar filtros, relaciones y condiciones de consulta.

## Paginación y ordenamiento

Las consultas paginadas permiten limitar la cantidad de registros y ordenar los resultados mediante campos autorizados.

La respuesta contiene información sobre la cantidad total de elementos y páginas disponibles.

## Ofertas

El servicio verifica la existencia de un precio de oferta y su período de vigencia.

Cuando corresponde, el precio de oferta se utiliza como precio efectivo del producto.

## Productos más vendidos

El cálculo utiliza información de pedidos entregados durante los últimos 30 días y descuenta las unidades correspondientes a devoluciones completadas.

Los resultados se ordenan de mayor a menor cantidad de unidades netas vendidas.

La consulta se realiza sobre PostgreSQL mediante una sentencia SQL ejecutada desde TypeORM.

## Valoraciones e imágenes

Para construir los resúmenes de productos, el servicio consulta las valoraciones agrupadas y las imágenes principales correspondientes.

Las valoraciones permiten calcular el promedio de puntuación y la cantidad de reseñas.

## Huella Verde

El servicio utiliza la información ambiental registrada para cada producto y sus atributos de sustentabilidad.

Los puntos verdes asociados al producto se calculan utilizando la regla de 100 puntos por kilogramo de CO2 evitado, redondeando hacia abajo a puntos enteros.

## Transformación de resultados

Utiliza ProductMapper para construir los DTOs de respuesta.

## Reutilización

ProductsService se encuentra exportado por ProductsModule.

Es utilizado por ProducersService y FavoritesService, y también por CartsService en la rama feature/cart.

## Código fuente

[`products.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/products/products.service.ts)

---

# ProducersService

Responsable de proporcionar información pública de los emprendimientos registrados.

## Operaciones principales

- Consultar productores activos.
- Consultar el detalle público de un productor.
- Consultar los productos asociados a un productor.
- Aplicar paginación y ordenamiento cuando corresponda.

## Persistencia

Utiliza el repositorio de ProducerEntity.

## Transformación de resultados

Utiliza ProducerMapper para construir los DTOs de respuesta.

## Reutilización de servicios

Delega las consultas de productos en ProductsService, manteniendo centralizada la lógica del catálogo.

```mermaid
flowchart LR
    A["ProducersController"] --> B["ProducersService"]
    B --> C["Producer Repository"]
    B --> D["ProductsService"]
    D --> E["Product Repository"]
    C --> F[("PostgreSQL")]
    E --> F
```

## Código fuente

[`producers.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/producers/producers.service.ts)

---

# CustomersService

Responsable del registro, consulta y administración de información de clientes.

## Operaciones principales

- Registrar clientes.
- Consultar clientes mediante paginación.
- Consultar un cliente mediante su identificador.
- Actualizar información de un cliente.
- Validar la existencia de clientes.
- Obtener el saldo de puntos verdes.

## Registro de clientes

El registro incorpora las siguientes operaciones:

1. Validar los datos correspondientes.
2. Verificar que el correo electrónico no esté registrado.
3. Generar el hash de la contraseña mediante Argon2.
4. Crear el usuario.
5. Crear el cliente.
6. Crear su carrito.
7. Registrar el movimiento de bienvenida de 80 puntos verdes.

Las operaciones de escritura se realizan mediante una transacción.

```mermaid
flowchart TD
    A["Registrar cliente"] --> B["Validar datos"]
    B --> C["Verificar correo"]
    C --> D["Generar hash"]
    D --> E["Iniciar transacción"]
    E --> F["Crear usuario"]
    F --> G["Crear cliente"]
    G --> H["Crear carrito"]
    H --> I["Registrar puntos verdes"]
    I --> J["Confirmar transacción"]
    J --> K["Retornar DTO"]
    F -. "Error" .-> R["Rollback"]
    G -. "Error" .-> R
    H -. "Error" .-> R
    I -. "Error" .-> R
```

La transacción evita que queden registros parcialmente creados cuando ocurre un error durante las operaciones de persistencia.

## Persistencia

El módulo registra las entidades UserEntity, CustomerEntity, CartEntity y GreenPointMovementEntity.

## Transformación de resultados

Utiliza CustomerMapper para construir los DTOs de respuesta, evitando exponer información privada como el hash de la contraseña.

## Reutilización

CustomersService es exportado para que otros módulos puedan utilizar sus operaciones de validación de clientes.

## Código fuente

[`customers.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/customers/customers.service.ts)

---

# FavoritesService

Responsable de administrar los productos favoritos de los clientes.

## Operaciones principales

- Consultar favoritos.
- Agregar productos a favoritos.
- Eliminar productos de favoritos.
- Validar la existencia de los recursos correspondientes.
- Evitar registros duplicados.

## Persistencia

Utiliza el repositorio de FavoriteEntity.

La relación entre el cliente y el producto se mantiene mediante una clave primaria compuesta en PostgreSQL.

## Reutilización

Utiliza CustomersService para validar clientes y ProductsService para consultar los datos del catálogo.

```mermaid
flowchart TD
    A["FavoritesController"] --> B["FavoritesService"]
    B --> C["CustomersService"]
    B --> D["ProductsService"]
    B --> E["Favorite Repository"]
    E --> F[("PostgreSQL")]
```

## Código fuente

[`favorites.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/favorites/favorites.service.ts)

---

# ArticlesService

Responsable de consultar los artículos publicados del blog de BuenOrigen.

## Operaciones principales

- Consultar artículos publicados.
- Consultar un artículo mediante su identificador.
- Aplicar condiciones de publicación y visibilidad.

## Persistencia

Utiliza el repositorio de ArticleEntity.

La consulta pública considera artículos con estado PUBLISHED y una fecha de publicación válida respecto del momento de consulta.

## Transformación de resultados

Utiliza ArticleMapper para construir los DTOs de respuesta.

## Código fuente

[`articles.service.ts`](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/articles/articles.service.ts)

---

# CartsService

**Estado:** desarrollado en feature/cart, pendiente de integración en develop.

Responsable de administrar los productos y cantidades incorporados al carrito de compras de los clientes.

## Operaciones principales

| Método | Responsabilidad |
|---|---|
| findOne() | Consultar el carrito y sus totales. |
| add() | Incorporar productos al carrito. |
| update() | Actualizar la cantidad de un producto. |
| remove() | Eliminar un producto. |
| clear() | Vaciar el carrito. |

## Validaciones

El servicio considera:

- Existencia del cliente.
- Estado activo del cliente.
- Existencia del carrito.
- Existencia y visibilidad del producto.
- Cantidades entre 1 y 3 unidades por producto.
- Stock disponible.

## Persistencia

Utiliza repositorios de CartEntity, CartItemEntity y ProductImageEntity.

Las operaciones de modificación utilizan transacciones y bloqueo pesimista sobre el registro del carrito.

El bloqueo busca evitar modificaciones incompatibles realizadas simultáneamente sobre un mismo carrito.

## Cálculos

El servicio reutiliza las operaciones de ProductsService relacionadas con ofertas vigentes y puntos verdes.

CartMapper calcula los valores correspondientes a cada producto y los totales del carrito.

Entre estos valores se encuentran:

- Precio efectivo.
- Descuento.
- Subtotal.
- Cantidad total de productos.
- Cantidad total de unidades.
- CO2 evitado.
- Puntos verdes.
- Condición para continuar al checkout.

Los cálculos del carrito no modifican el saldo de puntos verdes del cliente ni descuentan stock.

## Reutilización

```mermaid
flowchart TD
    A["CartsController"] --> B["CartsService"]
    B --> C["CustomersService"]
    B --> D["ProductsService"]
    B --> E["DataSource / Repository"]
    E --> F[("PostgreSQL")]
    B --> G["CartMapper"]
    G --> H["CartResponseDto"]
```

La documentación definitiva de este servicio se actualizará después de incorporar su Pull Request a develop.

---

# Operaciones de Persistencia

Los services utilizan TypeORM para realizar consultas y operaciones sobre PostgreSQL.

## Repository

Permite trabajar con entidades mediante operaciones como:

- find()
- findOne()
- create()
- save()
- delete()

El método create() construye una instancia de la entidad, mientras que save() permite persistir sus datos.

## QueryBuilder

Permite construir consultas que requieren:

- Filtros combinados.
- Relaciones entre entidades.
- Ordenamiento.
- Paginación.
- Agrupaciones.
- Funciones de agregación.

## Consultas SQL

Cuando una operación requiere consultas específicas, los services pueden ejecutar sentencias SQL parametrizadas mediante TypeORM.

Un ejemplo corresponde al cálculo de productos más vendidos.

## Transacciones

Las transacciones permiten ejecutar múltiples operaciones de persistencia como una unidad de trabajo.

Cuando ocurre un error dentro de una transacción, los cambios realizados mediante su gestor transaccional pueden revertirse.

Este mecanismo se utiliza en operaciones como el registro de clientes y las modificaciones del carrito.

---

# Componentes Compartidos

Los services pueden reutilizar:

- DTOs.
- Entidades.
- Mappers.
- Excepciones personalizadas.
- Repositorios.
- Servicios exportados por otros módulos.

La reutilización permite mantener las reglas de negocio centralizadas y evitar duplicar operaciones.

Los componentes responsables del acceso, validación de solicitudes, trazabilidad y tratamiento de excepciones se documentan en [[Componentes Transversales]].

---

# Servicios y Operaciones Pendientes

Las principales responsabilidades pendientes corresponden a:

- Autenticación y autorización.
- Administración de direcciones.
- Checkout y creación de pedidos.
- Historial y detalle de compras.
- Gestión de pagos y despachos.
- Administración de devoluciones.
- Registro de valoraciones.
- Gestión de puntos verdes y CO2 evitado.
- Administración de productos por parte de productores.
- Administración de usuarios y productores.
- Administración de artículos.
- Gestión de archivos.
- Dashboards.

La distribución de estas responsabilidades se definirá conforme a las necesidades de cada dominio y las reglas de negocio correspondientes.

---

# Documentación Relacionada

- [[Módulos y Dominios]]
- [[Funcionalidades Backend]]
- [[Componentes Transversales]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

Para consultar las firmas exactas de los métodos y sus implementaciones, utilizar el código fuente vigente del repositorio.

