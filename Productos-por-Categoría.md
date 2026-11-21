# Productos por Categoría

## Funcionalidad

La funcionalidad **Productos por Categoría** permite consultar los productos pertenecientes a una categoría determinada del catálogo de **BuenOrigen**.

Durante el Hito 3 se eliminó el nivel de subcategorías: cada producto se asocia directamente a una categoría. La funcionalidad reutiliza el endpoint público general del catálogo, aplicando filtros, paginación y ordenamiento mediante consultas a PostgreSQL con TypeORM.

---

## Objetivo

Proporcionar a Frontend y Mobile un listado de productos de una categoría, facilitando su navegación, búsqueda y exploración sin desarrollar un endpoint independiente para cada categoría.

---

## Estado

**Implementado en el Backend.** La consulta utiliza `GET /products` con el parámetro opcional `categoryId`. No requiere autenticación.

---

## Responsabilidad del Backend

1. Recibir `categoryId` como parámetro de consulta.
2. Validar los identificadores y demás parámetros proporcionados.
3. Consultar productos asociados a la categoría en PostgreSQL.
4. Aplicar las condiciones de visibilidad del catálogo público.
5. Combinar otros filtros cuando se indiquen.
6. Ordenar y paginar los registros coincidentes.
7. Transformar los resultados a los DTOs de respuesta.
8. Devolver una respuesta paginada, incluso cuando no existan coincidencias.

---

## Contrato de API

### Endpoint

```http
GET /products
```

Para consultar una categoría específica:

```http
GET /products?categoryId=9
```

`categoryId` es **opcional para el catálogo general**, pero necesario para restringir el resultado a una categoría determinada. Los identificadores de los ejemplos son ilustrativos.

### Parámetros principales

| Parámetro | Tipo | Obligatorio | Valor predeterminado / función |
| --- | --- | --- | --- |
| `categoryId` | integer | No | Filtrar por categoría. |
| `producerId` | integer | No | Filtrar por productor. |
| `search` | string | No | Buscar por nombre. |
| `page` | integer | No | `0`. |
| `size` | integer | No | `20`. |
| `sortBy` | string | No | `id`. |
| `sortDirection` | string | No | `ASC`. |

Los parámetros de paginación comienzan en la página **0**; `size` debe estar comprendido entre **1 y 100**.

### Campos de ordenamiento

- `id`
- `name`
- `price`
- `finalPrice`
- `stock`
- `co2Avoided`
- `createdAt`

`finalPrice` permite ordenar considerando el precio efectivo del producto, incluidas las ofertas vigentes cuando corresponda.

### Filtros adicionales del catálogo

El contrato general de `GET /products` también contempla:

| Parámetro | Función |
| --- | --- |
| `minPrice`, `maxPrice` | Delimitar el precio efectivo. |
| `available` | Filtrar según disponibilidad de stock. |
| `onSale` | Filtrar productos con ofertas vigentes. |
| `sustainabilityAttributeIds` | Filtrar por atributos de sustentabilidad; admite identificadores separados por comas. |

Además, el catálogo dispone de filtros especializados según las características de los productos, como peso, volumen, material, talla, color y otras propiedades de las categorías. Consultar [[Endpoints]] para su relación completa.

---

## Ejemplos de consulta

**Productos de una categoría:**

```http
GET /products?categoryId=9
```

**Ordenamiento por precio efectivo:**

```http
GET /products?categoryId=9&sortBy=finalPrice&sortDirection=ASC
```

**Búsqueda dentro de una categoría:**

```http
GET /products?categoryId=9&search=miel
```

**Productos de un productor en una categoría:**

```http
GET /products?categoryId=9&producerId=12
```

**Consulta paginada:**

```http
GET /products?categoryId=9&page=0&size=8
```

**Combinación con atributos de sustentabilidad:**

```http
GET /products?categoryId=9&sustainabilityAttributeIds=11,12
```

**Prueba con `curl`:**

```bash
curl -i "http://localhost:3000/products?categoryId=9&page=0&size=8"
```

El puerto `3000` corresponde al ejemplo local; en el ambiente de Oracle Cloud documentado, el puerto externo utilizado es `3004`.

---

## DTOs y respuesta paginada

| DTO | Responsabilidad |
| --- | --- |
| `ProductQueryDto` | Validar y representar los filtros del catálogo. |
| `PaginationDto` | Representar los parámetros compartidos de paginación y ordenamiento. |
| `ProductSummaryDto` | Entregar el resumen público de cada producto. |

La respuesta paginada contempla:

| Atributo | Descripción |
| --- | --- |
| `content` | Productos coincidentes con los filtros. |
| `page` | Página consultada, comenzando en 0. |
| `size` | Tamaño solicitado de la página. |
| `totalElements` | Cantidad total de productos coincidentes. |
| `totalPages` | Cantidad total de páginas. |
| `sortBy` | Campo de ordenamiento aplicado. |
| `sortDirection` | Dirección de ordenamiento aplicada. |

Cada elemento de `content` sigue el contrato documentado para `ProductSummaryDto`. Para evitar inconsistencias, la estructura exacta se mantiene centralizada en [[DTOs]].

Cuando no se encuentran productos, el resultado es una **página sin elementos** (`content: []`), no necesariamente el arreglo `[]` como respuesta completa.

---

## Reglas de negocio

- Cada producto pertenece a una categoría; no existen subcategorías en el modelo vigente.
- `categoryId`, cuando se proporciona, debe ser un entero positivo.
- El catálogo público presenta productos activos, asociados a productores activos y a usuarios con rol `PRODUCER`.
- Un producto sin stock puede seguir visible; la disponibilidad para compra se verifica por separado.
- Las ofertas solo afectan el precio efectivo durante su período de vigencia.
- Los filtros son combinables dentro de la misma consulta.
- La primera página es `0` y el tamaño de página permitido está entre `1` y `100`.
- Los campos y direcciones de ordenamiento deben estar entre los admitidos por el Backend.
- Una consulta válida sin coincidencias produce una respuesta paginada vacía.
- La consulta es de solo lectura: no modifica el catálogo ni el inventario.

---

## Implementación Backend

| Componente | Archivo |
| --- | --- |
| Módulo | `src/products/products.module.ts` |
| Controlador | `src/products/products.controller.ts` |
| Servicio | `src/products/products.service.ts` |
| Mapper | `src/products/product.mapper.ts` |
| Entidad | `src/models/product.entity.ts` |
| DTO de consulta | `src/dto/product-query.dto.ts` |
| DTO de paginación | `src/dto/pagination.dto.ts` |
| DTO de respuesta | `src/dto/product-summary.dto.ts` |

El método `findAll()` de `ProductsService` consulta los datos mediante **TypeORM y QueryBuilder**, aplica filtros y paginación, y utiliza los mecanismos de transformación del producto para construir las respuestas públicas. La información proviene de PostgreSQL; no se emplean arreglos de productos en memoria como fuente del catálogo.

La relación principal del modelo es:

```mermaid
 erDiagram
    CATEGORIES ||--o{ PRODUCTS : agrupa
    CATEGORIES {
        int id PK
        string name
    }
    PRODUCTS {
        int id PK
        int category_id FK
        string name
    }
```

El esquema detallado y los nombres completos de columnas se documentan en [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## Flujo funcional

```mermaid
flowchart TD
    A["Frontend / Mobile"] --> B["GET /categories"]
    B --> C["Seleccionar categoría"]
    C --> D["GET /products?categoryId=9"]
    D --> E["ProductsController"]
    E --> F["Validar ProductQueryDto"]
    F --> G["ProductsService.findAll()"]
    G --> H[("PostgreSQL")]
    H --> I["Filtrar productos visibles de la categoría"]
    I --> J["Aplicar otros filtros y ordenamiento"]
    J --> K["Paginar y transformar resultados"]
    K --> L["Respuesta paginada"]
    L --> M["Seleccionar producto"]
    M --> N["GET /products/:productId"]
```

---

## Validaciones y respuestas HTTP

| Resultado | Situación |
| --- | --- |
| `200 OK` | Consulta correctamente procesada. |
| `200 OK`, `content: []` | La consulta es válida, pero no se encontraron productos. |
| `400 Bad Request` | Parámetros inválidos, como un identificador no numérico, tamaño fuera de rango o valores de ordenamiento no permitidos. |

Para consultar la existencia o los datos de una categoría de forma independiente se utiliza `GET /categories/:categoryId`. La ausencia de productos en un listado filtrado no debe interpretarse automáticamente como un error `404`.

---

## Estado de implementación

**Implementado.** El filtro `categoryId` forma parte de la consulta general del catálogo, junto con paginación, ordenamiento y filtros adicionales, incluidos los atributos de sustentabilidad documentados para `ProductQueryDto`.

Esta descripción refleja el contrato consolidado del Hito 3; no representa una nueva ejecución de pruebas sobre el repositorio.

---

## Documentación relacionada

- [[Categorías Existentes]]
- [[Productos más Populares por Categoría]]
- [[Búsqueda de Productos]]
- [[Detalle de Producto]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
