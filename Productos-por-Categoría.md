
# Productos por Categoría

## Funcionalidad

La funcionalidad Productos por Categoría permite consultar los productos pertenecientes a una categoría determinada del catálogo de BuenOrigen.

Durante el Hito 3 se eliminó el nivel de subcategorías, permitiendo consultar directamente los productos asociados a una categoría mediante su identificador.

La consulta reutiliza el endpoint general del catálogo de productos, incorporando filtros, paginación y ordenamiento.

---

## Objetivo

Proporcionar a Frontend y Mobile los productos asociados a una categoría, facilitando la navegación, búsqueda y exploración del catálogo.

---

## Responsabilidad del Backend

El Backend deberá:

1. Recibir el identificador de la categoría mediante un parámetro de consulta.
2. Validar los parámetros recibidos.
3. Consultar los productos asociados a la categoría.
4. Aplicar las condiciones de visibilidad del catálogo.
5. Aplicar otros filtros cuando sean proporcionados.
6. Ordenar y paginar los resultados.
7. Transformar los datos mediante los DTOs correspondientes.
8. Entregar la información a Frontend y Mobile.

---

## Contrato de API

**Endpoint asociado:**

`GET /products`

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Valor predeterminado |
|---|---|---|---|
| categoryId | number | No | No aplica |
| producerId | number | No | No aplica |
| search | string | No | No aplica |
| page | number | No | 0 |
| size | number | No | 20 |
| sortBy | string | No | id |
| sortDirection | string | No | ASC |

Aunque categoryId es opcional en el endpoint general, debe proporcionarse para consultar los productos de una categoría específica.

### Campos de ordenamiento disponibles

- `id`
- `name`
- `price`
- `finalPrice`
- `stock`
- `co2Avoided`
- `createdAt`

El campo finalPrice permite ordenar los productos considerando el precio efectivo, incluyendo las ofertas vigentes cuando corresponda.

### Ejemplos de consulta

**Productos de una categoría:**

```http
GET /products?categoryId=9
```

**Productos ordenados por precio efectivo:**

```http
GET /products?categoryId=9&sortBy=finalPrice&sortDirection=ASC
```

**Productos de una categoría mediante búsqueda por nombre:**

```http
GET /products?categoryId=9&search=miel
```

**Productos de una categoría asociados a un productor:**

```http
GET /products?categoryId=9&producerId=12
```

**Consulta paginada:**

```http
GET /products?categoryId=9&page=0&size=8
```

Los identificadores utilizados en estos ejemplos corresponden a valores ilustrativos del entorno de desarrollo.

---

## DTOs asociados

- `ProductQueryDto`
- `PaginationDto`
- `ProductSummaryDto`

La respuesta paginada incluye los siguientes atributos:

| Atributo | Descripción |
|---|---|
| content | Listado de productos. |
| page | Número de página consultada. |
| size | Cantidad máxima de registros por página. |
| totalElements | Cantidad total de productos asociados a la consulta. |
| totalPages | Cantidad total de páginas. |
| sortBy | Campo utilizado para el ordenamiento. |
| sortDirection | Dirección del ordenamiento. |

Los productos incluidos en content utilizan la estructura de ProductSummaryDto.

Consultar [[DTOs]] y [[OpenAPI y Swagger]] para conocer el contrato correspondiente.

---

## Reglas de negocio

- Cada producto pertenece a una única categoría.
- El identificador de categoría debe ser un número entero positivo.
- Solo se visualizarán productos activos.
- Solo se visualizarán productos asociados a productores activos.
- El usuario asociado al productor debe poseer el rol PRODUCER.
- Los productos sin stock pueden permanecer visibles en el catálogo, indicando su disponibilidad.
- Las ofertas se consideran únicamente durante su período de vigencia.
- Los filtros pueden combinarse dentro de una misma consulta.
- El número de página comienza en cero.
- La cantidad máxima de registros por página es 100.
- Solo se permiten los campos de ordenamiento definidos por el Backend.
- Cuando no existan productos que coincidan con los filtros, se retorna un listado vacío.

---

## Implementación Backend

| Componente | Archivo |
|---|---|
| Module | `src/products/products.module.ts` |
| Controller | `src/products/products.controller.ts` |
| Service | `src/products/products.service.ts` |
| Mapper | `src/products/product.mapper.ts` |
| Entity | `src/models/product.entity.ts` |
| DTO de consulta | `src/dto/product-query.dto.ts` |
| DTO de paginación | `src/dto/pagination.dto.ts` |
| DTO de respuesta | `src/dto/product-summary.dto.ts` |

La consulta se implementa mediante TypeORM y QueryBuilder, utilizando los registros almacenados en PostgreSQL.

El método findAll() de ProductsService aplica los filtros recibidos y reutiliza los métodos encargados de la paginación y transformación de resultados.

---

## Relación con la navegación del catálogo

```mermaid
flowchart TD
    A["GET /categories"] --> B["Seleccionar categoría"]
    B --> C["GET /products?categoryId=9"]
    C --> D["Consultar productos"]
    D --> E["Listado paginado"]
    E --> F["Aplicar filtros u ordenamiento"]
    F --> C
    E --> G["Seleccionar producto"]
    G --> H["GET /products/:productId"]
```

---

## Estado de implementación

**Implementado.**

La consulta de productos por categoría se encuentra disponible mediante el endpoint general del catálogo.

Los filtros adicionales por atributos de sustentabilidad se incorporarán conforme al desarrollo de las funcionalidades pendientes.

## Documentación relacionada

- [[Categorías Existentes]]
- [[Productos más Populares por Categoría]]
- [[Búsqueda de Productos]]
- [[Detalle de Producto]]
- [[Endpoints]]
- [[DTOs]]
