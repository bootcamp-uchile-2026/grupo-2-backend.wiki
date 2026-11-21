# Búsqueda de Productos

## Introducción

La funcionalidad **Búsqueda de Productos** permite que las aplicaciones Frontend y Mobile consulten el catálogo de **BuenOrigen** mediante un término de búsqueda. Puede utilizarse desde el encabezado (*Header*), una pantalla de resultados o cualquier otra sección que necesite localizar productos.

Durante el Hito 3, esta funcionalidad se integró con el catálogo persistido en **PostgreSQL**, utilizando **NestJS** y **TypeORM**. El contrato de la API utiliza nombres en inglés y admite combinar la búsqueda con otros filtros, paginación y ordenamiento.

El propósito de esta página es documentar la búsqueda textual. Las opciones completas de filtrado del catálogo se describen en [[Endpoints]] y [[Servicios de la API]].

---

## 1. Objetivo

Permitir que Frontend y Mobile recuperen productos del catálogo a partir de un texto ingresado por el usuario, utilizando un contrato HTTP común y devolviendo información apta para mostrar resultados.

---

## 2. Estado de implementación

**Implementado en el Backend.**

La búsqueda forma parte del dominio de productos y se encuentra integrada con la persistencia relacional. No utiliza el arreglo de productos en memoria ni las clases en español que se empleaban durante el Hito 2.

| Elemento | Implementación actual |
|---|---|
| Método HTTP | `GET` |
| Ruta | `/products` |
| Parámetro de búsqueda | `search` |
| DTO de consulta | `ProductQueryDto` |
| Controller | `ProductsController` |
| Service | `ProductsService` |
| Persistencia | PostgreSQL mediante TypeORM |
| Acceso | Público |

La funcionalidad puede utilizarse sin JWT para consultar el catálogo público.

---

## 3. Responsabilidad del Backend

El Backend se encarga de:

- Recibir el término mediante el parámetro opcional `search`.
- Validar y transformar los parámetros de consulta mediante los DTOs y pipes configurados.
- Consultar los productos persistidos en PostgreSQL.
- Aplicar el criterio de búsqueda textual sobre el nombre de los productos.
- Combinar la búsqueda con los filtros compatibles del catálogo cuando se proporcionan.
- Aplicar paginación y ordenamiento conforme al contrato de consulta.
- Construir la respuesta pública con los datos de los productos que correspondan.
- Devolver una respuesta satisfactoria aun cuando no existan resultados, utilizando la estructura de respuesta definida por el servicio.

La validación de los datos de entrada corresponde a los DTOs y pipes; la consulta y las reglas de disponibilidad y visibilidad del catálogo se gestionan mediante el servicio.

---

## 4. Contrato de API

### Endpoint

```http
GET /products
```

### Parámetro de búsqueda

| Parámetro | Tipo | Obligatorio | Propósito |
|---|---|---|---|
| `search` | String | No | Buscar productos por nombre. |

La búsqueda textual es una modalidad de consulta del catálogo; **no es obligatorio enviar `search`** para consultar productos.

### Ejemplos de solicitudes

Búsqueda por texto:

```http
GET /products?search=bolsa
```

Búsqueda con paginación:

```http
GET /products?search=bolsa&page=0&size=10
```

Búsqueda acotada a una categoría:

```http
GET /products?search=bolsa&categoryId=1
```

Búsqueda con disponibilidad:

```http
GET /products?search=bolsa&available=true
```

Los identificadores de categoría deben corresponder a registros existentes en la base de datos utilizada.

### Acceso y respuesta

El endpoint es **público**. Una consulta válida responde normalmente con **HTTP 200 OK** y la estructura de resultados definida por los DTOs de la API. La composición exacta del cuerpo de respuesta, incluida la paginación, debe consultarse en [[OpenAPI y Swagger]].

No se debe utilizar el antiguo `ProductoBusquedaDto[]` como contrato de esta operación: corresponde a la implementación previa, no a la interfaz actual del catálogo.

---

## 5. Flujo de la operación

```mermaid
flowchart TD
    A["Frontend / Mobile"] -->|"GET /products?search=bolsa"| B["ProductsController"]
    B --> C["ProductQueryDto y ValidationPipe"]
    C --> D["ProductsService"]
    D --> E["Consulta mediante TypeORM"]
    E --> F[("PostgreSQL")]
    F --> E
    E --> G["Productos coincidentes, filtros y paginación"]
    G --> H["Construcción de la respuesta de la API"]
    H -->|"HTTP 200"| A
```

El diagrama representa el flujo lógico. Los nombres específicos de métodos de servicio y los detalles de construcción de la consulta deben verificarse en el código de la revisión utilizada.

---

## 6. Criterio de búsqueda

La documentación del catálogo identifica el **nombre del producto** como campo del filtro `search`.

Una búsqueda como:

```http
GET /products?search=algodón
```

puede recuperar productos cuyos nombres coincidan con el criterio implementado por el servicio, siempre que cumplan las demás condiciones del catálogo y los filtros aplicados.

### Coincidencias parciales y mayúsculas

La búsqueda se orienta a localizar coincidencias textuales dentro del catálogo. A diferencia de la implementación anterior, el procesamiento no debe describirse como un `filter()` sobre `this.productos`, porque ahora los datos se consultan en PostgreSQL.

El comportamiento exacto frente a mayúsculas, minúsculas, espacios, caracteres especiales y tildes depende de la consulta TypeORM/SQL y de su configuración. Esta página **no garantiza** equivalencia entre `algodon` y `algodón` ni un comportamiento de normalización que no esté documentado en el contrato.

### Búsqueda sin resultados

La ausencia de coincidencias no constituye por sí misma un error. El Backend devuelve una consulta válida sin productos coincidentes, respetando la estructura de paginación o colección definida para `/products`.

Por ello, no corresponde asegurar que la respuesta actual sea literalmente `[]`: esa forma pertenecía a la implementación anterior y debe distinguirse del contrato vigente.

---

## 7. Búsqueda combinada con filtros

`ProductQueryDto` permite utilizar `search` junto con otros parámetros del catálogo.

| Parámetro | Propósito |
|---|---|
| `search` | Texto de búsqueda por nombre. |
| `categoryId` | Filtrar por categoría. |
| `producerId` | Filtrar por productor. |
| `minPrice` | Precio efectivo mínimo. |
| `maxPrice` | Precio efectivo máximo. |
| `available` | Filtrar por disponibilidad de stock. |
| `onSale` | Filtrar por ofertas vigentes. |
| `sustainabilityAttributeIds` | Filtrar por atributos de sustentabilidad. |

También existen filtros especializados para determinadas características de productos, como material, talla, color, peso, volumen o tipo de mascota.

Ejemplo de consulta combinada:

```http
GET /products?search=bolsa&available=true&minPrice=3000&maxPrice=15000&page=0&size=10
```

Los filtros y los resultados deben interpretarse conforme a las validaciones y reglas del servicio. Consultar [[Endpoints]] para el inventario completo de parámetros.

---

## 8. Paginación y ordenamiento

La consulta del catálogo admite los parámetros generales de paginación.

| Parámetro | Valor de referencia | Descripción |
|---|---|---|
| `page` | `0` | Número de página; la numeración comienza en cero. |
| `size` | `20` | Cantidad de elementos por página; se valida dentro del intervalo permitido. |
| `sortBy` | Según el DTO | Campo de ordenamiento. |
| `sortDirection` | Según el DTO | Dirección de ordenamiento. |

Las restricciones y valores predeterminados exactos deben tomarse de `PaginationDto`, `ProductQueryDto` y Swagger.

Ejemplo:

```http
GET /products?search=bolsa&page=0&size=5
```

Esto facilita mostrar los resultados por páginas en Frontend y Mobile, sin solicitar el catálogo completo en cada consulta.

---

## 9. DTOs y contratos de respuesta

Los DTOs establecen una separación entre las consultas HTTP y las entidades TypeORM.

| Componente | Responsabilidad |
|---|---|
| `ProductQueryDto` | Recibir y validar búsqueda, filtros y parámetros de consulta. |
| `PaginationDto` | Proporcionar parámetros generales de paginación y ordenamiento. |
| `ProductSummaryDto` | Representar información resumida de productos. |
| `ProductsService` | Ejecutar la consulta y construir la respuesta pública. |
| Entidades TypeORM | Representar los registros y relaciones persistidos en PostgreSQL. |

Los nombres de campos y el envoltorio exacto de la respuesta deben obtenerse de [[DTOs]] y [[OpenAPI y Swagger]], en lugar de reutilizar las propiedades antiguas `marca`, `nombre`, `precio` e `imagenUrl` de `ProductoBusquedaDto`.

---

## 10. Respuestas HTTP y validaciones

| Código | Situación general |
|---|---|
| `200 OK` | Consulta válida, con o sin coincidencias. |
| `400 Bad Request` | Parámetros que incumplen las restricciones de validación del DTO. |
| `500 Internal Server Error` | Error interno no controlado durante el procesamiento. |

**Diferencia respecto del Hito 2:** no enviar `search` ya no implica automáticamente un error `400`, porque `GET /products` también permite consultar el catálogo sin término textual.

Los errores específicos de cada parámetro se encuentran documentados mediante los DTOs y Swagger.

---

## 11. Pruebas funcionales

Las siguientes solicitudes permiten comprobar el contrato público del catálogo mediante Swagger o `curl`, con el Backend iniciado y PostgreSQL disponible.

### Consultar el catálogo sin búsqueda

```bash
curl -i "http://localhost:3000/products?page=0&size=5"
```

**Resultado esperado:** HTTP `200 OK`.

### Buscar por nombre

```bash
curl -i "http://localhost:3000/products?search=bolsa"
```

**Resultado esperado:** HTTP `200 OK`, con resultados sujetos a los datos presentes en PostgreSQL.

### Combinar búsqueda y filtros

```bash
curl -i "http://localhost:3000/products?search=bolsa&available=true&page=0&size=5"
```

**Resultado esperado:** HTTP `200 OK` si los parámetros son válidos.

### Verificar ausencia de coincidencias

```bash
curl -i "http://localhost:3000/products?search=termino-sin-coincidencias-xyz"
```

**Resultado esperado:** HTTP `200 OK`, sin productos coincidentes en la estructura de respuesta utilizada por el endpoint.

Los ejemplos son **procedimientos de prueba**, no resultados de una ejecución nueva. Los datos y los nombres de productos pueden variar entre ambientes.

---

## 12. Documentación Swagger

El contrato de búsqueda se puede consultar y ejecutar desde Swagger UI:

```text
http://localhost:3000/api
```

Seleccionar la operación:

```http
GET /products
```

En ella se pueden revisar los parámetros de consulta, sus restricciones y la estructura de la respuesta. La especificación OpenAPI también se encuentra disponible en:

```text
http://localhost:3000/api-json
```

Consultar [[OpenAPI y Swagger]].

---

## 13. Diferencias respecto de la implementación anterior

| Aspecto | Implementación anterior (Hito 2) | Implementación actual (Hito 3) |
|---|---|---|
| Ruta | `GET /productos` | `GET /products` |
| Parámetro | `buscar` obligatorio | `search` opcional |
| Controller | `ProductosController` | `ProductsController` |
| Service | `ProductosService` | `ProductsService` |
| Datos | Arreglo en memoria | PostgreSQL / TypeORM |
| Salida | `ProductoBusquedaDto[]` | Contrato público del catálogo documentado en Swagger |
| Filtros | Búsqueda simple | Búsqueda combinable con filtros especializados |
| Paginación | No incluida en la descripción anterior | Integrada en la consulta |

La antigua lógica con `this.productos.filter()` y `map()` describe una versión anterior; no debe presentarse como el código actualmente ejecutado por la API.

---

## 14. Alcance y evolución

La búsqueda textual por nombre y los filtros del catálogo forman parte del Backend implementado. Otras capacidades, como la búsqueda semántica, la corrección ortográfica o la normalización avanzada de tildes, no deben considerarse implementadas sin evidencia específica del código.

Asimismo, esta página documenta la funcionalidad Backend. Su integración y presentación visual concreta en Frontend y Mobile corresponden a los respectivos equipos.

---

## Documentación relacionada

- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
- [[Modelo de Datos]]
- [[Productos por Categoría]]

## Código fuente

- [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts)
- [ProductsService](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.service.ts)
- [Directorio de DTOs](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/dto)
