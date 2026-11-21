# Productos más Populares

## Introducción

La funcionalidad **Productos más Populares** permite que BuenOrigen presente una selección de los productos más vendidos del catálogo. Desde el Backend, corresponde a una consulta REST que obtiene y ordena información de ventas registrada en PostgreSQL y entrega una cantidad limitada de resultados a Frontend y Mobile.

La construcción visual del carrusel, las tarjetas de productos, las animaciones y la navegación pertenecen a las aplicaciones consumidoras. Esta página documenta el contrato y la responsabilidad del Backend.

---

## 1. Objetivo y estado

**Estado: implementado en Backend.**

Proporcionar una consulta pública para recuperar los productos más vendidos, indicando cuántos resultados se requieren y, opcionalmente, restringiendo la selección a una categoría.

La implementación del Hito 3 utiliza componentes en inglés, entidades TypeORM y datos persistidos en PostgreSQL. No utiliza el arreglo `this.productos` ni la propiedad precalculada `ventasUltimoMes` del modelo en memoria del Hito 2.

```mermaid
flowchart TD
    A["Frontend / Mobile"] -->|"GET /products/best-sellers"| B["ProductsController"]
    B --> C["BestSellingProductsQueryDto"]
    C --> D["ProductsService"]
    D --> E["TypeORM / PostgreSQL"]
    E --> D
    D --> F["Respuesta de productos"]
    F --> A
```

---

## 2. Responsabilidad del Backend

- Recibir y validar el parámetro obligatorio `quantity`.
- Aceptar opcionalmente `categoryId` para consultar los productos más vendidos de una categoría.
- Consultar los datos del catálogo y la información de ventas persistida mediante TypeORM.
- Aplicar el criterio de ordenamiento por ventas definido en el servicio.
- Limitar la cantidad de resultados al valor solicitado.
- Devolver productos mediante el contrato de respuesta utilizado por la API, sin exponer directamente las entidades completas de persistencia.
- Responder sin error de validación cuando la consulta sea válida pero no existan productos que cumplan el criterio.

El Backend proporciona los datos, pero **no determina la apariencia del componente visual** que los presenta.

---

## 3. Contrato REST

### Endpoint

```http
GET /products/best-sellers
```

**Acceso:** público; no requiere JWT.

**Controller:** `ProductsController`.

**Service:** `ProductsService`.

**DTO de consulta:** `BestSellingProductsQueryDto`.

No requiere cuerpo (`body`) ni parámetros en la ruta. Sus parámetros se envían en la cadena de consulta.

| Parámetro | Tipo | Obligatorio | Restricción | Propósito |
|---|---|---|---|---|
| `quantity` | Entero | Sí | De 1 a 100 | Cantidad máxima de productos solicitados. |
| `categoryId` | Entero | No | Positivo | Restringir la consulta a una categoría. |

Ejemplo general:

```http
GET /products/best-sellers?quantity=5
```

Ejemplo filtrado por categoría:

```http
GET /products/best-sellers?quantity=5&categoryId=1
```

El valor de `categoryId` debe corresponder a una categoría existente para obtener resultados de esa categoría. Los identificadores de ejemplo no garantizan la existencia de registros en todas las bases de datos.

Consultar [[Endpoints]] y [[DTOs]].

---

## 4. Validación de parámetros

En el Hito 3, la validación se define a través del DTO `BestSellingProductsQueryDto` y los mecanismos de validación y transformación de NestJS.

### Cantidad de resultados

El parámetro `quantity` es obligatorio y admite números enteros de **1 a 100**. Por lo tanto, no se mantiene la limitación del Hito 2, en la que solo se comprobaba la conversión del parámetro mediante `ParseIntPipe`.

| Solicitud | Resultado esperado |
|---|---|
| `?quantity=5` | Consulta válida. |
| `?quantity=1` | Consulta válida. |
| `?quantity=100` | Consulta válida. |
| `?quantity=0` | `400 Bad Request` por valor fuera de rango. |
| `?quantity=-1` | `400 Bad Request` por valor fuera de rango. |
| `?quantity=101` | `400 Bad Request` por valor fuera de rango. |
| `?quantity=abc` | `400 Bad Request` por tipo inválido. |
| Sin `quantity` | `400 Bad Request` por parámetro obligatorio ausente. |

El formato preciso del cuerpo de error depende de las validaciones y del tratamiento de excepciones configurados por la aplicación.

### Categoría opcional

`categoryId` permite limitar el resultado a productos de una categoría específica. Cuando se proporciona, debe ser un entero positivo. Cuando se omite, se realiza la consulta general del catálogo.

Consultar [[Componentes Transversales]] para la configuración global de `ValidationPipe`.

---

## 5. Criterio de popularidad

**Productos más populares** se interpreta, en esta funcionalidad, como **productos más vendidos**. No debe confundirse con los productos mejor valorados, con más favoritos o más nuevos.

En el Hito 2 se utilizaba un atributo fijo del modelo en memoria:

```typescript
// Referencia histórica del Hito 2; no corresponde al modelo actual.
ventasUltimoMes: number;
```

En el Hito 3 los pedidos y sus líneas se almacenan en PostgreSQL mediante las tablas `orders` y `order_items`, relacionadas con `products`. Esto permite consultar ventas a partir de registros persistidos en lugar de depender de una cifra fija definida dentro de cada producto.

**Precisión documental:** el material disponible confirma la ruta, el DTO y el uso del modelo persistente, pero no acredita aquí la expresión SQL exacta ni un intervalo temporal específico de agregación. Por esa razón, esta página no afirma que el servicio compute exclusivamente «el último mes», ni que cuente todos los estados de pedido de la misma manera. Para conocer el criterio exacto de ventas y desempate se debe revisar `ProductsService` en el código fuente.

```mermaid
flowchart TD
    A["Productos del catálogo"] --> B["Consulta de ventas persistidas"]
    B --> C["Ordenamiento por ventas"]
    C --> D["Filtro opcional por categoría"]
    D --> E["Límite quantity: 1 a 100"]
    E --> F["Productos más vendidos"]
```

El diagrama representa el flujo lógico, no una transcripción literal del orden de operaciones de una consulta SQL.

---

## 6. Límite de resultados

El parámetro `quantity` indica la **cantidad máxima** de productos que se solicitan.

Por ejemplo:

```http
GET /products/best-sellers?quantity=3
```

Solicita hasta tres productos ordenados según el criterio de ventas del servicio.

Si existen menos productos que cumplan las condiciones de la consulta, la respuesta puede contener menos elementos. Solicitar `quantity=100` **no obliga a que existan cien productos**.

Cuando se envía `categoryId`, el límite se aplica a los productos que cumplen ese filtro.

---

## 7. Contrato de respuesta

La API utiliza DTOs de salida para entregar información del catálogo sin exponer las entidades TypeORM completas.

En contraste con el Hito 2, **no corresponde documentar como contrato vigente** la siguiente clase antigua:

```typescript
// DTO histórico del Hito 2; no utilizar como contrato del Hito 3.
export class ProductoMasVendidoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  puntuacion: number | null;
  imagenUrl: string;
}
```

El contrato exacto de respuesta del endpoint del Hito 3 debe consultarse en Swagger o en su declaración dentro de `ProductsController`. La documentación general del proyecto utiliza DTOs de productos, como `ProductSummaryDto`, para las respuestas del catálogo; no se debe suponer que todas las operaciones contienen idénticos campos o el mismo envoltorio de paginación.

### Ejemplo conceptual

Una representación simplificada de los productos podría incluir:

```json
[
  {
    "id": 1,
    "name": "Polera de algodón orgánico",
    "price": 12990
  },
  {
    "id": 2,
    "name": "Bolsa reutilizable",
    "price": 5990
  }
]
```

**Este JSON es ilustrativo, no un contrato exacto ni una evidencia de ejecución.** Los campos, objetos adicionales y estructura definitiva deben verificarse en `GET /products/best-sellers` mediante Swagger.

Consultar [[DTOs]] y [[OpenAPI y Swagger]].

---

## 8. Ejemplos de solicitudes

### Consultar los cinco productos más vendidos

```http
GET /products/best-sellers?quantity=5
```

```bash
curl -i "http://localhost:3000/products/best-sellers?quantity=5"
```

### Consultar los diez productos más vendidos

```http
GET /products/best-sellers?quantity=10
```

```bash
curl -i "http://localhost:3000/products/best-sellers?quantity=10"
```

### Consultar los cinco más vendidos de una categoría

```http
GET /products/best-sellers?quantity=5&categoryId=1
```

```bash
curl -i "http://localhost:3000/products/best-sellers?quantity=5&categoryId=1"
```

### Probar un valor inválido

```http
GET /products/best-sellers?quantity=0
```

Resultado esperado: `400 Bad Request`.

Para las consultas válidas, el resultado esperado es `200 OK`, siempre que la aplicación esté operativa. Los ejemplos no requieren JWT ni un cuerpo JSON.

---

## 9. Resultados sin coincidencias

Si no hay productos que cumplan los criterios de la consulta, el servicio debe representar un conjunto sin resultados conforme al contrato de salida implementado.

La ausencia de productos **no debe confundirse** con un parámetro inválido. Una consulta válida sin resultados no constituye, por sí misma, un error de autenticación o de validación.

El formato concreto de la respuesta vacía debe consultarse en Swagger o probarse contra la aplicación; podría depender de si el endpoint responde con una lista directa o un objeto estructurado.

---

## 10. Respuestas HTTP

| Código | Situación |
|---|---|
| `200 OK` | Consulta válida procesada correctamente. |
| `400 Bad Request` | `quantity` ausente, fuera de rango o con formato inválido; `categoryId` inválido. |
| `500 Internal Server Error` | Error interno no controlado durante el procesamiento. |

La operación es pública, por lo que no necesita autenticación JWT para una consulta normal. Los códigos y esquemas documentados por operación pueden revisarse en [[OpenAPI y Swagger]].

---

## 11. Documentación en Swagger

Con el Backend ejecutándose en el puerto local predeterminado:

- Swagger UI: `http://localhost:3000/api`
- Especificación OpenAPI JSON: `http://localhost:3000/api-json`

Para comprobar el contrato:

1. Abrir Swagger UI.
2. Buscar `GET /products/best-sellers` en el grupo de productos.
3. Seleccionar **Try it out**.
4. Ingresar `quantity`, por ejemplo `5`.
5. Opcionalmente, ingresar `categoryId`.
6. Ejecutar y revisar el código HTTP y el cuerpo real de respuesta.

Estas pruebas también permiten confirmar los campos de salida y el tratamiento de resultados vacíos sin recurrir al DTO antiguo del Hito 2.

---

## 12. Relación con la página de inicio

La página de inicio de Frontend o Mobile puede consumir el endpoint para construir un bloque de productos destacados por ventas.

```mermaid
sequenceDiagram
    participant UI as Frontend / Mobile
    participant API as ProductsController
    participant S as ProductsService
    participant DB as PostgreSQL

    UI->>API: GET /products/best-sellers?quantity=5
    API->>API: Validar parámetros del DTO
    API->>S: Solicitar productos más vendidos
    S->>DB: Consultar catálogo y datos de ventas
    DB-->>S: Resultados
    S-->>API: Datos de productos
    API-->>UI: HTTP 200 + respuesta
    Note over UI: Renderizar tarjetas o carrusel
```

La existencia y el diseño del carrusel en las aplicaciones cliente son independientes de la implementación del endpoint Backend.

---

## 13. Diferencias respecto del Hito 2

| Elemento | Hito 2 | Hito 3 |
|---|---|---|
| Endpoint | `/productos/mas-vendidos` | `/products/best-sellers` |
| Parámetro | `cantidad` | `quantity` |
| Validación | Conversión con `ParseIntPipe` | DTO con entero obligatorio de 1 a 100 |
| Filtro por categoría | No documentado | `categoryId` opcional |
| Controller | `ProductosController` | `ProductsController` |
| Service | `ProductosService` | `ProductsService` |
| Fuente de datos | Arreglo en memoria | PostgreSQL mediante TypeORM |
| Criterio antiguo | `ventasUltimoMes` fijo | Consulta de ventas implementada sobre datos persistidos |
| DTO antiguo | `ProductoMasVendidoDto` | Contrato vigente definido por el endpoint y Swagger |

La existencia de ventas persistidas no autoriza, por sí sola, afirmar que se utiliza un período de treinta días. Ese aspecto requiere revisar el criterio exacto implementado en el servicio.

---

## 14. Posibles evoluciones

La funcionalidad ya dispone de un parámetro acotado para la cantidad y de un filtro opcional por categoría. Como mejoras futuras, sujetas a los requerimientos del proyecto, podrían evaluarse:

- Permitir períodos de análisis configurables (semana, mes o histórico).
- Incorporar criterios alternativos de popularidad, como valoraciones o favoritos, diferenciándolos de las ventas.
- Agregar una estrategia explícita de desempate cuando distintos productos registren iguales ventas.
- Ampliar las opciones de presentación sin modificar innecesariamente el contrato de negocio.

Estas propuestas **no se presentan como funcionalidades implementadas ni como tareas pendientes del Hito 3**.

---

## 15. Documentación relacionada

- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
- [[Modelo de Datos]]
- [[Productos más Populares por Categoría]]

**Código fuente:** [ProductsController y módulo de productos](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/products)
