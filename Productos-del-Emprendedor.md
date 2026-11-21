# Productos del Emprendedor

## Funcionalidad y objetivo

Permite a Frontend y Mobile consultar los productos públicos asociados a un emprendimiento de **BuenOrigen**. En el Hito 3 la información procede de PostgreSQL mediante TypeORM, con rutas y DTOs en inglés. La interfaz decide cómo representar productos, filtros y navegación.

## Estado

**Implementado**. El dominio Producers dispone de una ruta pública específica para productos de un productor; el catálogo Products también permite filtrar por `producerId`.

## Responsabilidad del Backend

1. Recibir y validar el identificador del productor.
2. Consultar los productos asociados a ese productor.
3. Aplicar las reglas de visibilidad del catálogo público.
4. Excluir los registros que no estén disponibles para consulta pública según las reglas implementadas.
5. Transformar la información al DTO público de productos.
6. Gestionar los resultados vacíos y los errores de entrada o recursos inexistentes.
7. Ofrecer los parámetros de filtrado y paginación habilitados en el contrato utilizado.

## Contratos de API

### Consulta pública del productor

```http
GET /producers/:producerId/products
```

Ejemplo:

```http
GET /producers/2/products
```

Esta ruta está documentada en `ProducersController`. No debe confundirse con la administración privada de productos.

### Consulta mediante el catálogo general

```http
GET /products?producerId=2
```

El endpoint del catálogo permite combinar `producerId` con otros parámetros de `ProductQueryDto`:

| Parámetro | Función |
| --- | --- |
| `producerId` | Filtrar por productor. |
| `categoryId` | Restringir a una categoría. |
| `search` | Buscar por texto. |
| `page` / `size` | Paginar resultados. |
| `sortBy` / `sortDirection` | Ordenar los productos. |

Ejemplos:

```http
GET /products?producerId=2&page=0&size=8
```

```http
GET /products?producerId=2&categoryId=9&sortBy=finalPrice&sortDirection=ASC
```

**Precisión:** los dos endpoints tienen propósitos relacionados, pero no se debe asumir que tienen idéntico formato de respuesta, opciones de consulta o validación del productor sin revisar Swagger.

## Relación con el modelo de datos

Un productor puede ofrecer muchos productos y cada producto pertenece a un productor. La asociación se representa mediante la relación entre `producers` y `products`, en lugar del antiguo campo conceptual `emprendedorId` de los modelos en memoria.

```mermaid
flowchart TD
    A[Perfil publico de productor] --> B[Seleccionar productor]
    B --> C[GET /producers/:producerId/products]
    B --> D[GET /products?producerId=2]
    C --> E[Consulta de productos publicos]
    D --> E
    E --> F[(PostgreSQL)]
    F --> G[Aplicar filtros de visibilidad]
    G --> H[DTO de productos]
    H --> I[Frontend y Mobile]
```

## Visibilidad y stock

- El catálogo público presenta productos activos cuyos productores y usuarios asociados cumplen las condiciones de visibilidad.
- Un producto activo sin stock puede continuar visible; la posibilidad de comprarlo está sujeta a la validación de inventario.
- Las ofertas vigentes pueden modificar el precio efectivo, sin alterar los precios históricos de pedidos.
- Los productos desactivados siguen disponibles para administración privada del propietario, pero no deben mostrarse en el catálogo público.
- No existen subcategorías en el modelo del Hito 3.

## DTO y ejemplos

El catálogo general utiliza `ProductQueryDto`, `PaginationDto` y `ProductSummaryDto`. La consulta por productor devuelve la representación pública de productos prevista por su controlador y debe consultarse en [[DTOs]] y [[OpenAPI y Swagger]].

Consultar mediante `curl`:

```bash
curl -i 'http://localhost:3000/products?producerId=2&page=0&size=8'
```

Ejemplo conceptual de flujo con cero coincidencias: la consulta válida devuelve una colección sin productos; en un endpoint paginado puede representarse como `content: []` junto a metadatos de paginación, según su DTO.

No se conserva el antiguo `ProductoResumenDto[]` ni se inventa un cuerpo JSON exacto.

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Productos consultados correctamente, incluso cuando no existen coincidencias. |
| `400 Bad Request` | Parámetros inválidos. |
| `404 Not Found` | Recurso o productor inexistente cuando el endpoint específico aplica esa validación. |
| `500 Internal Server Error` | Error inesperado. |

## Consulta pública frente a administración privada

| Tipo | Endpoint | Acceso |
| --- | --- | --- |
| Productos públicos del productor | `GET /producers/:producerId/products` | Público |
| Filtro público del catálogo | `GET /products?producerId=2` | Público |
| Productos propios para administración | `GET /producers/:producerId/products/manage` | `PRODUCER` con JWT y propiedad |
| Detalle de producto propio | `GET /producers/:producerId/products/:productId` | `PRODUCER` con JWT y propiedad |

La administración privada se desarrolla en [[Mis Productos]].

## Implementación Backend

| Componente | Función |
| --- | --- |
| `ProducersController` / `ProducersService` | Exponer las operaciones asociadas al productor. |
| `ProductsController` / `ProductsService` | Consultar el catálogo público. |
| `ProductMapper` | Transformar la información comercial. |
| `ProductEntity` | Representar el producto persistido. |
| `ProductQueryDto` | Validar filtros del catálogo general. |
| PostgreSQL / TypeORM | Consultar relaciones y resultados. |

Código fuente: [ProducersController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/producers/producers.controller.ts) y [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts).

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta pública por productor | Implementado |
| Filtro `producerId` del catálogo | Implementado |
| Combinación de filtros y paginación del catálogo | Implementado |
| Persistencia PostgreSQL | Implementado |
| Control de visibilidad pública | Implementado |
| Administración privada separada | Implementado |

## Documentación relacionada

- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]
- [[Mis Productos]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
- [[Productos por Categoría]]
- [[Búsqueda de Productos]]
