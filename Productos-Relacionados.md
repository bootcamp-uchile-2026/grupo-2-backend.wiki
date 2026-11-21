# Productos Relacionados

## 1. Funcionalidad

La funcionalidad **Productos Relacionados** permite consultar otros productos del catálogo de **BuenOrigen** asociados al producto que un usuario está visualizando. Su propósito es facilitar el descubrimiento de alternativas desde la página [[Detalle de Producto]].

Desde el Backend, la funcionalidad se expone mediante una operación REST pública del dominio `Products`. La interfaz de presentación, el carrusel, la navegación y la interacción del usuario corresponden a Frontend y Mobile.

Durante el Hito 3, el catálogo pasó de estructuras en memoria a persistencia mediante **PostgreSQL y TypeORM**. Además, se eliminaron las subcategorías: los productos se relacionan directamente con una categoría.

## 2. Objetivo

Proporcionar a Frontend y Mobile una colección de productos relacionados con un producto consultado, utilizando el contrato público de la API y manteniendo separadas la búsqueda de relacionados y la consulta del detalle principal.

## 3. Estado de implementación

**Implementado en Backend.** La API dispone de la operación `GET /products/:productId/related`, documentada en [[Endpoints]].

La existencia de esta ruta no implica que se haya verificado aquí la integración visual del carrusel en las aplicaciones Frontend y Mobile.

## 4. Responsabilidad del Backend

La operación debe atender la consulta de productos relacionados mediante las responsabilidades del dominio:

1. Recibir el identificador `productId` del producto consultado.
2. Validar el formato del identificador.
3. Consultar el producto de referencia y aplicar las condiciones de acceso público del catálogo.
4. Obtener los productos relacionados desde la información persistida en PostgreSQL.
5. Evitar que el producto de referencia se presente como una recomendación de sí mismo.
6. Devolver información comercial pública utilizable por Frontend y Mobile.
7. Gestionar correctamente los casos sin resultados y los errores de consulta.

**Alcance de la documentación:** la ruta está identificada, pero el material revisado no acredita el algoritmo exacto de selección, el ordenamiento ni los parámetros opcionales aceptados actualmente por el método. Esos detalles deben contrastarse con `ProductsController`, `ProductsService` y Swagger antes de describirlos como reglas implementadas.

## 5. Contrato de API

### Endpoint

```http
GET /products/:productId/related
```

Ejemplo:

```http
GET /products/65/related
```

| Elemento | Descripción |
|---|---|
| Método HTTP | `GET` |
| Ruta | `/products/:productId/related` |
| Parámetro de ruta | `productId`: identificador del producto de referencia |
| Autenticación | Consulta pública |
| Body | No requiere |
| Respuesta | Productos relacionados, según el contrato documentado en Swagger |

La documentación anterior utilizaba `/productos/:productoId/relacionados?cantidad=4`. **Esa ruta y el parámetro `cantidad` pertenecían al Hito 2 y no deben utilizarse como contrato vigente.** La existencia y obligatoriedad de un eventual parámetro para limitar resultados deben verificarse en la implementación actual; no se presume el antiguo `cantidad`.

Consultar [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]].

## 6. Identificador del producto

La ruta contiene el identificador del producto que origina la consulta:

```http
GET /products/65/related
```

Los parámetros de ruta HTTP llegan como texto y NestJS puede validarlos y convertirlos a enteros mediante pipes, según la declaración del Controller.

| Situación | Comportamiento esperado |
|---|---|
| Identificador válido y producto consultable | Se procesa la búsqueda de relacionados |
| Identificador con formato inválido | Error de validación, habitualmente HTTP `400` |
| Producto inexistente o no disponible para consulta pública | Error de recurso no encontrado, habitualmente HTTP `404` |

Los códigos definitivos y sus cuerpos deben consultarse en Swagger y en el manejo de excepciones del servicio.

## 7. Criterio de relación entre productos

### Cambio respecto del Hito 2

En el Hito 2 se utilizaba `subcategoriaId` como criterio de vinculación. **Esa propiedad ya no corresponde al modelo del Hito 3**, porque se eliminaron las subcategorías.

La entidad `products` incorpora `category_id`, que permite identificar su categoría, además de `producer_id` y otros atributos del producto. No obstante, que un campo exista en PostgreSQL **no demuestra por sí solo** que el algoritmo de relacionados lo utilice.

Por ejemplo, una búsqueda por la misma categoría sería una estrategia técnicamente posible:

```text
Producto consultado
        |
        v
Consultar categoría del producto
        |
        v
Buscar otros productos de esa categoría
        |
        v
Excluir producto original
        |
        v
Entregar resultados públicos
```

**Este flujo es ilustrativo, no una transcripción verificada de `ProductsService`.** Para afirmar el criterio concreto de la versión implementada hay que examinar el método que atiende `/products/:productId/related`.

### Criterios que no deben darse por implementados sin verificación

- Ordenamiento por ventas netas o por las ventas de los últimos 30 días.
- Ordenamiento por puntuación promedio, favoritos o fecha de creación.
- Productos del mismo productor.
- Compras conjuntas o preferencias del usuario.
- Personalización basada en historial de navegación.

Estos criterios corresponden a estrategias posibles de recomendación, pero no están acreditados por el documento de origen ni por el inventario de endpoints.

## 8. Persistencia y componentes Backend

| Componente | Responsabilidad |
|---|---|
| `ProductsModule` | Organiza el dominio de productos |
| `ProductsController` | Recibe la solicitud de productos relacionados |
| `ProductsService` | Implementa las consultas y reglas del catálogo |
| TypeORM | Permite realizar consultas sobre el modelo relacional |
| PostgreSQL | Almacena productos, categorías, productores y sus relaciones |
| DTOs de respuesta | Definen la información entregada a los consumidores de la API |

Las principales tablas involucradas en el catálogo son:

| Tabla | Información |
|---|---|
| `products` | Productos y referencias a categoría y productor |
| `categories` | Clasificación del catálogo |
| `producers` | Emprendimientos asociados a productos |
| `users` | Datos de la cuenta y estado del usuario productor |
| `product_images` | Asociaciones de imágenes de productos |
| `files` | Metadatos de archivos |

La participación concreta de cada tabla en **la consulta de productos relacionados** debe comprobarse en el código fuente. La tabla enumera entidades del modelo, no una lista verificada de `JOIN` usados por el método.

## 9. Flujo de la operación

```mermaid
flowchart TD
    A["Frontend / Mobile"] --> B["GET /products/:productId/related"]
    B --> C["ProductsController"]
    C --> D["Validar identificador"]
    D --> E["ProductsService"]
    E --> F["Consultar catálogo mediante TypeORM"]
    F --> G[("PostgreSQL")]
    G --> H["Aplicar reglas de selección de relacionados"]
    H --> I["Construir respuesta pública"]
    I --> J["Frontend / Mobile"]
```

El diagrama representa la **arquitectura general**, no un algoritmo SQL específico ni una secuencia comprobada de llamadas internas.

## 10. Modelo de datos

El Hito 3 establece la relación directa entre productos y categorías:

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : "clasifica"
    PRODUCERS ||--o{ PRODUCTS : "ofrece"

    CATEGORIES {
        integer id PK
        varchar name
    }

    PRODUCERS {
        integer id PK
        varchar business_name
    }

    PRODUCTS {
        integer id PK
        integer category_id FK
        integer producer_id FK
        varchar name
        integer price
        integer stock
        boolean is_active
    }
```

El esquema no incluye una tabla de subcategorías. Para su descripción detallada, consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

## 11. Ejemplos de consulta

### Consultar productos relacionados

```http
GET /products/65/related
```

Desde una terminal con el Backend local en ejecución:

```bash
curl -i http://localhost:3000/products/65/related
```

El identificador debe corresponder a un producto existente en la base de datos consultada.

### Consultar un identificador inválido

```bash
curl -i http://localhost:3000/products/abc/related
```

Esta prueba permite observar la validación del parámetro de ruta.

### Consultar un producto inexistente

```bash
curl -i http://localhost:3000/products/999999/related
```

Esta prueba permite verificar cómo se gestiona un producto que no existe en el entorno.

### Respuesta sin relacionados

En un endpoint que retorna una colección, la ausencia de productos relacionados puede representarse como:

```json
[]
```

El ejemplo es **conceptual**: el formato exacto de la respuesta —arreglo directo u objeto paginado— debe confirmarse en Swagger. Por ese motivo no se incluye una estructura JSON con propiedades que podrían no corresponder al DTO real.

## 12. Casos a comprobar en Swagger

| Prueba | Qué verificar |
|---|---|
| Producto existente con relacionados | Estructura HTTP y contrato de salida |
| Producto existente sin relacionados | Respuesta vacía y código HTTP |
| Identificador no numérico | Validación del parámetro |
| Identificador inexistente | Manejo de recurso no encontrado |
| Producto inactivo | Reglas de visibilidad pública |
| Producto asociado a productor inactivo | Reglas de visibilidad del catálogo |
| Producto con imágenes | Datos de imágenes expuestos en la respuesta |
| Parámetros de consulta | Si el endpoint admite límite, paginación u ordenamiento |

Esta tabla constituye una **guía de verificación**, no un registro de pruebas nuevas ejecutadas al actualizar esta página.

## 13. Relación con Detalle de Producto

La información principal y los productos relacionados se consultan mediante operaciones distintas:

| Endpoint | Responsabilidad |
|---|---|
| `GET /products/:productId` | Obtener el detalle del producto |
| `GET /products/:productId/related` | Consultar otros productos relacionados |
| `GET /products/:productId/green-footprint` | Consultar su información ambiental |
| `GET /products/:productId/reviews` | Consultar sus valoraciones públicas |

```mermaid
flowchart TD
    A["Detalle de Producto"] --> B["GET /products/:productId"]
    A --> C["GET /products/:productId/related"]
    A --> D["GET /products/:productId/green-footprint"]
    A --> E["GET /products/:productId/reviews"]
    B --> F["Información principal"]
    C --> G["Productos relacionados"]
    D --> H["Huella Verde"]
    E --> I["Valoraciones"]
```

La interfaz puede presentar estos contenidos conjuntamente sin que sea necesario integrarlos en una única operación REST.

## 14. Reglas y límites del alcance documentado

- La ruta pública implementada es `/products/:productId/related`.
- El producto consultado se identifica mediante `productId`.
- La API utiliza los componentes `ProductsController` y `ProductsService`.
- Los datos del catálogo se almacenan en PostgreSQL y se consultan mediante TypeORM.
- No existen subcategorías en el modelo del Hito 3.
- La operación de lectura no debe agregar productos al carrito, generar pedidos ni descontar stock.
- El contrato exacto de salida y el criterio de selección deben consultarse en Swagger y código fuente.
- No se debe presentar la antigua propiedad `ventasUltimoMes` como un criterio vigente sin evidencia.
- Frontend y Mobile son responsables de representar visualmente los productos relacionados.

## 15. Documentación relacionada

- [[Detalle de Producto]]
- [[Productos por Categoría]]
- [[Productos más Populares]]
- [[Productos más Populares por Categoría]]
- [[Búsqueda de Productos]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]

## 16. Código fuente

- [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/products/products.controller.ts)
- [ProductsService](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/products/products.service.ts)
- [Entidades TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/models)
