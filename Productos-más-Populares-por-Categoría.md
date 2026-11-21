# Productos más Populares por Categoría

## Introducción

La funcionalidad **Productos más Populares por Categoría** permite que Frontend y Mobile muestren una selección de los productos con mayor número de unidades netas vendidas dentro de una categoría del catálogo de **BuenOrigen**.

Durante el Hito 3, el Backend reemplazó el modelo en memoria del Hito 2 por una consulta sobre información persistida en PostgreSQL, mediante TypeORM. La consulta se integra al endpoint general de productos más vendidos; **no requiere una ruta independiente**.

La presentación de los resultados en tarjetas, carruseles u otras interfaces corresponde a Frontend y Mobile.

---

## 1. Objetivo y estado

**Estado: implementado en Backend**, de acuerdo con el contrato documentado en [[Endpoints]] y el DTO de consulta descrito para el Hito 3.

El objetivo es proporcionar una lista de los productos más vendidos de una categoría, aplicando los criterios de ventas, visibilidad y cantidad máxima definidos por el Backend.

Por ejemplo, la página de inicio puede solicitar **cuatro productos** de una categoría determinada, sin que ese número sea un límite fijo de la API.

---

## 2. Responsabilidad del Backend

La operación se encarga de:

1. Recibir la cantidad solicitada mediante `quantity`.
2. Recibir opcionalmente el identificador de categoría mediante `categoryId`.
3. Validar el tipo y rango de los parámetros.
4. Restringir la selección a la categoría indicada, cuando corresponda.
5. Consultar los productos y las operaciones de venta registradas en PostgreSQL.
6. Calcular las unidades netas vendidas conforme a las reglas del servicio.
7. Aplicar las condiciones de visibilidad del catálogo.
8. Ordenar los resultados por ventas netas y limitar su cantidad.
9. Construir la respuesta mediante los DTOs correspondientes.

El Backend no decide la ubicación visual, el diseño ni la interacción del componente que mostrará los productos.

---

## 3. Contrato REST

### Endpoint

```http
GET /products/best-sellers
```

**Acceso:** público; no requiere token JWT.

El mismo endpoint permite consultar los productos más vendidos del catálogo completo o de una categoría específica.

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Validación | Función |
|---|---|---|---|---|
| `quantity` | Integer | Sí | Entre 1 y 100 | Cantidad máxima de productos a devolver. |
| `categoryId` | Integer | No | Entero positivo | Limitar los resultados a una categoría. |

Estos parámetros están definidos en `BestSellingProductsQueryDto`.

### Consulta general

```http
GET /products/best-sellers?quantity=4
```

### Consulta por categoría

```http
GET /products/best-sellers?quantity=4&categoryId=1
```

El valor `1` es ilustrativo: debe reemplazarse por el identificador real de una categoría existente.

La información concreta de la respuesta se documenta en Swagger; el DTO específico de productos más vendidos es `BestSellingProductDto`, que incluye `unitsSold` además de la información utilizada para representar cada producto.

Consultar [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]].

---

## 4. Criterio de popularidad

La documentación funcional del Hito 3 establece que la popularidad se mide mediante las **unidades netas vendidas durante los últimos 30 días**.

Para ese cálculo se consideran las ventas correspondientes a pedidos entregados y se descuentan las unidades asociadas a devoluciones completadas.

### Reglas de negocio documentadas

- Considerar pedidos con estado `DELIVERED` dentro del período definido.
- Descontar las unidades de devoluciones con estado `COMPLETED`.
- Considerar solamente productos activos.
- Considerar productores activos y usuarios asociados que tengan el rol `PRODUCER`.
- Incluir únicamente productos con ventas netas superiores a cero.
- Ordenar por unidades netas vendidas, de mayor a menor.
- Resolver empates mediante el identificador de producto en orden ascendente.
- Aplicar `categoryId` antes de limitar los resultados, cuando el parámetro esté presente.
- Devolver hasta `quantity` productos que cumplan las condiciones.

Estas reglas proceden de la especificación funcional de esta página. La descripción del cálculo no reproduce una consulta SQL literal ni pretende sustituir su revisión en `ProductsService`.

### Ejemplo conceptual del cálculo

| Producto | Unidades de pedidos entregados | Unidades devueltas y completadas | Unidades netas |
|---|---:|---:|---:|
| Producto A | 18 | 3 | 15 |
| Producto B | 12 | 0 | 12 |
| Producto C | 10 | 4 | 6 |

Los valores de la tabla son ficticios y sirven únicamente para explicar el criterio.

```text
Unidades netas = unidades vendidas consideradas − unidades devueltas consideradas
```

La calificación de un producto, su número de favoritos y las visitas a su ficha no sustituyen el criterio de ventas netas.

---

## 5. Filtro por categoría

El parámetro opcional `categoryId` permite restringir la consulta a productos de la categoría indicada.

| Solicitud | Resultado esperado |
|---|---|
| `?quantity=4` | Hasta cuatro productos más vendidos del catálogo general. |
| `?quantity=4&categoryId=1` | Hasta cuatro productos más vendidos de la categoría `1`. |
| `?quantity=4&categoryId=2` | Hasta cuatro productos más vendidos de la categoría `2`. |

La consulta no utiliza subcategorías, dado que el modelo del Hito 3 mantiene una relación directa entre productos y categorías.

La selección de una categoría en la interfaz no implica que Frontend o Mobile deban descargar todos los productos y ordenarlos localmente: el filtrado y el ordenamiento corresponden al Backend.

Consultar [[Categorías Existentes]] y [[Productos por Categoría]].

---

## 6. Implementación Backend

| Componente | Ubicación |
|---|---|
| Módulo | `src/products/products.module.ts` |
| Controller | `src/products/products.controller.ts` |
| Service | `src/products/products.service.ts` |
| Mapper | `src/products/product.mapper.ts` |
| DTO de consulta | `BestSellingProductsQueryDto`, en `src/dto/` |
| DTO de respuesta | `BestSellingProductDto`, en `src/dto/` |

La operación de consulta general se describe mediante el método `findBestSellingProducts()` de `ProductsService`.

La especificación original identifica las siguientes tablas como fuentes de información para el cálculo:

| Tabla | Participación en la consulta |
|---|---|
| `products` | Datos, categoría y estado del producto. |
| `producers` | Relación del producto con su emprendimiento. |
| `users` | Estado y rol del usuario productor. |
| `orders` | Pedidos y estados de entrega. |
| `order_items` | Cantidades vendidas por producto. |
| `returns` | Solicitudes y estados de devolución. |
| `return_items` | Cantidades devueltas. |

La consulta agrega información por producto y permite obtener las unidades netas vendidas. Este procedimiento se realiza sobre los datos persistidos, no sobre un arreglo `this.productos` en memoria.

Para conocer la implementación exacta, consultar el código fuente de `ProductsService` y la documentación [[Servicios de la API]].

---

## 7. Flujo de la operación

```mermaid
flowchart TD
    A["Frontend / Mobile"] -->|"GET /products/best-sellers?quantity=4&categoryId=1"| B["ProductsController"]
    B --> C["BestSellingProductsQueryDto"]
    C --> D{"¿Parámetros válidos?"}
    D -->|"No"| E["400 Bad Request"]
    D -->|"Sí"| F["ProductsService"]
    F --> G["Filtrar productos por categoría y visibilidad"]
    G --> H["Consultar pedidos entregados y devoluciones completadas"]
    H --> I["Calcular unidades netas vendidas"]
    I --> J["Ordenar y limitar resultados"]
    J --> K["Construir DTOs de respuesta"]
    K --> L["200 OK"]
```

El diagrama muestra el flujo lógico de la operación; no representa la secuencia exacta de instrucciones SQL ni los nombres de todos los métodos internos.

---

## 8. Ejemplos de consumo

### Solicitud HTTP

```http
GET /products/best-sellers?quantity=4&categoryId=1
```

### Solicitud mediante curl

```bash
curl -i "http://localhost:3000/products/best-sellers?quantity=4&categoryId=1"
```

**Resultado esperado:** HTTP `200 OK`, con la estructura de respuesta definida por Swagger y productos que cumplan el filtro.

### Ejemplo conceptual de datos obtenidos

```json
[
  {
    "id": 12,
    "name": "Producto A",
    "unitsSold": 15
  },
  {
    "id": 18,
    "name": "Producto B",
    "unitsSold": 12
  }
]
```

**Nota:** es un ejemplo parcial e ilustrativo, no el cuerpo JSON completo del DTO real. Las propiedades, campos adicionales y valores exactos deben consultarse en `BestSellingProductDto` y Swagger.

---

## 9. Validaciones y respuestas HTTP

| Situación | Resultado esperado |
|---|---|
| `quantity` válido y categoría con resultados | `200 OK`, con los productos correspondientes. |
| Cantidad de coincidencias menor que `quantity` | `200 OK`, con los productos disponibles que cumplan las reglas. |
| Categoría sin productos que cumplan el criterio | `200 OK`, con una lista vacía. |
| `quantity` ausente o fuera del rango 1 a 100 | `400 Bad Request`. |
| `categoryId` con formato inválido o no positivo | `400 Bad Request`. |

El comportamiento específico para una categoría inexistente debe contrastarse con el servicio y Swagger; no se establece aquí un código de respuesta distinto sin esa comprobación.

### Solicitudes de comprobación

```http
GET /products/best-sellers?quantity=4&categoryId=1
GET /products/best-sellers?quantity=0&categoryId=1
GET /products/best-sellers?quantity=101&categoryId=1
GET /products/best-sellers?quantity=4&categoryId=abc
```

Las tres últimas solicitudes permiten revisar las validaciones de los DTOs y la configuración global del `ValidationPipe`.

---

## 10. Integración con Frontend y Mobile

Las aplicaciones consumidoras pueden solicitar cuatro resultados de una categoría para representar una sección como **Productos más Populares por Categoría**.

```mermaid
flowchart LR
    A["Seleccionar categoría"] --> B["Obtener categoryId"]
    B --> C["GET /products/best-sellers?quantity=4&categoryId=..."]
    C --> D["API BuenOrigen"]
    D --> E["Productos ordenados por ventas"]
    E --> F["Carrusel o tarjetas en Frontend / Mobile"]
```

La selección de categoría y la construcción visual pertenecen a Frontend y Mobile. El endpoint proporciona la información para que dichas interfaces la utilicen; esta documentación no constituye evidencia de que una pantalla concreta esté integrada o publicada.

---

## 11. Diferencias respecto del Hito 2

| Elemento | Modelo anterior | Implementación documentada en Hito 3 |
|---|---|---|
| Endpoint | `/productos/mas-vendidos` | `/products/best-sellers` |
| Parámetro de cantidad | `cantidad` | `quantity` |
| Categoría | Sin filtro en el contrato antiguo | `categoryId` opcional |
| Fuente de popularidad | Valor almacenado en memoria, `ventasUltimoMes` | Datos de pedidos y devoluciones en PostgreSQL |
| Persistencia | Arreglos en memoria | TypeORM y PostgreSQL |
| Criterio documentado | Ordenar un valor precalculado | Unidades netas vendidas en el período definido |

No corresponde presentar el filtro por categoría como una funcionalidad pendiente cuando ya forma parte del contrato documentado para el Hito 3.

---

## 12. Documentación relacionada

- [[Productos más Populares]]
- [[Categorías Existentes]]
- [[Productos por Categoría]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]

## Código fuente

- [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts)
- [ProductsService](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.service.ts)
- [DTOs](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/dto)
