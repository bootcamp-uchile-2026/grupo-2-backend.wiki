# Novedades o Nuevos Productos

## 1. Introducción

La funcionalidad **Novedades o Nuevos Productos** permite consultar los productos incorporados recientemente al catálogo de **BuenOrigen**, de manera que Frontend y Mobile puedan presentarlos en la página de inicio o en otras secciones de la plataforma.

Durante el Hito 3, la implementación utiliza **NestJS, TypeORM y PostgreSQL**. Los productos se consultan desde la base de datos y se ordenan de acuerdo con su fecha de creación, en lugar de utilizar arreglos almacenados en memoria.

La presentación visual, el diseño de las tarjetas, la navegación y el comportamiento de los carruseles corresponden a Frontend y Mobile.

---

## 2. Objetivo

Proporcionar a las aplicaciones consumidoras una consulta paginada de productos recientes, utilizando un contrato REST documentado mediante OpenAPI y Swagger.

---

## 3. Estado de implementación

**Implementado en Backend.**

La operación forma parte del dominio de productos:

```text
ProductsModule
    |
    v
ProductsController
    |
    v
ProductsService
    |
    v
TypeORM / PostgreSQL
    |
    v
Respuesta del catálogo
```

El Backend proporciona los datos. La existencia de la operación no constituye, por sí sola, una verificación de su presentación en las aplicaciones Frontend y Mobile.

---

## 4. Responsabilidades del Backend

- Recibir una solicitud HTTP pública para consultar productos nuevos.
- Interpretar los parámetros de paginación y ordenamiento definidos en el DTO.
- Consultar los productos persistidos en PostgreSQL mediante TypeORM.
- Aplicar las condiciones de visibilidad definidas para el catálogo público.
- Ordenar los resultados por fecha de creación, mostrando primero los más recientes de manera predeterminada.
- Aplicar la paginación correspondiente.
- Construir una respuesta de catálogo sin exponer directamente toda la entidad persistida.
- Devolver una respuesta exitosa incluso cuando la consulta no encuentre productos.

---

## 5. Contrato de API

### Endpoint

```http
GET /products/new
```

**Acceso:** público. No requiere token JWT.

**Datos de entrada:** no requiere cuerpo HTTP ni parámetros de ruta. Admite los parámetros de consulta definidos por `NewProductsQueryDto`.

### Ejemplo de solicitud

```http
GET /products/new
```

### Ejemplo con paginación

```http
GET /products/new?page=0&size=5
```

### Ejemplo mediante curl

```bash
curl -i "http://localhost:3000/products/new?page=0&size=5"
```

Los nombres y valores exactos de los campos de respuesta deben consultarse en el esquema del endpoint publicado mediante Swagger. No debe asumirse que la respuesta conserva la estructura del antiguo `ProductoResumenNuevosDto[]` del Hito 2.

Consultar [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]].

---

## 6. Parámetros de consulta

La operación utiliza `NewProductsQueryDto`, que especializa las opciones de paginación y ordenamiento.

| Parámetro | Tipo | Valor predeterminado documentado | Descripción |
|---|---|---|---|
| `page` | Integer | `0` | Índice de página, comenzando desde cero. |
| `size` | Integer | `20` | Cantidad de registros por página. |
| `sortBy` | String | `createdAt` | Campo utilizado para ordenar los productos. |
| `sortDirection` | String | `DESC` | Dirección predeterminada del ordenamiento. |

De acuerdo con la configuración de paginación documentada para el proyecto, `page` es un entero mayor o igual que cero y `size` se encuentra entre 1 y 100.

Los DTOs específicos determinan qué valores adicionales de ordenamiento son aceptados. Para evitar solicitudes incompatibles, se recomienda utilizar los valores documentados en Swagger.

### Ejemplos

Primera página con cinco productos:

```http
GET /products/new?page=0&size=5
```

Segunda página con cinco productos:

```http
GET /products/new?page=1&size=5
```

Ordenamiento explícito por fecha de creación:

```http
GET /products/new?sortBy=createdAt&sortDirection=DESC
```

---

## 7. Criterio de novedad

La novedad se determina a partir de la **fecha de creación del producto**, representada en la entidad y el contrato de consulta mediante el atributo `createdAt`.

El ordenamiento predeterminado es:

```text
createdAt DESC
```

Esto significa que los registros incorporados más recientemente se presentan antes que los más antiguos.

### Ejemplo conceptual

| Producto | Fecha de creación |
|---|---|
| Producto A | 10-08-2026 |
| Producto B | 25-08-2026 |
| Producto C | 18-08-2026 |

Ordenados por `createdAt DESC`:

1. Producto B.
2. Producto C.
3. Producto A.

**Importante:** «nuevo» describe aquí un **criterio de ordenamiento por fecha de incorporación**, no necesariamente una etiqueta que expire después de un período fijo. La documentación disponible no establece para esta operación un límite temporal obligatorio —por ejemplo, «últimos 30 días»— ni un atributo persistido `isNew`.

---

## 8. Procesamiento de la solicitud

El procesamiento puede resumirse de la siguiente forma:

```mermaid
flowchart TD
    A["Frontend / Mobile"] --> B["GET /products/new"]
    B --> C["ProductsController"]
    C --> D["Validación y transformación de parámetros"]
    D --> E["ProductsService"]
    E --> F["Consulta TypeORM a PostgreSQL"]
    F --> G["Condiciones de visibilidad del catálogo"]
    G --> H["Ordenamiento por createdAt DESC"]
    H --> I["Paginación"]
    I --> J["Construcción de la respuesta"]
    J --> K["HTTP 200 OK"]
```

El diagrama es una representación funcional de la operación, no una transcripción literal del código interno del servicio.

La consulta se realiza sobre registros persistidos en PostgreSQL y no mediante métodos de ordenamiento aplicados a un arreglo fijo de productos definido en memoria.

---

## 9. Relación con las ofertas

El criterio de novedad y la existencia de una oferta son independientes:

- **Novedad:** depende de la fecha de creación del producto.
- **Oferta:** depende de las condiciones de precio y vigencia definidas para el producto.

Por lo tanto, un producto incorporado recientemente puede encontrarse con o sin una oferta vigente.

En el modelo relacional, los productos contemplan campos como `price`, `offer_price`, `offer_start_at` y `offer_end_at`. Los servicios determinan cómo presentar o utilizar el precio efectivo según las reglas del catálogo.

La consulta específica de ofertas se documenta en [[Carrusel de Ofertas]].

---

## 10. Modelo de datos y DTOs

En el Hito 3, la entidad `products` almacena información como:

| Campo | Responsabilidad |
|---|---|
| `id` | Identificador del producto. |
| `producer_id` | Referencia al productor. |
| `category_id` | Referencia a la categoría. |
| `name` | Nombre del producto. |
| `description` | Descripción del producto. |
| `price` | Precio base en pesos chilenos. |
| `offer_price` | Precio de oferta, cuando corresponde. |
| `stock` | Disponibilidad registrada. |
| `is_active` | Estado del producto. |
| `created_at` | Fecha de creación en PostgreSQL. |
| `updated_at` | Fecha de actualización. |

Las convenciones del esquema SQL (`snake_case`) y los nombres utilizados en TypeScript (`camelCase`) pueden diferir.

Para esta consulta, `NewProductsQueryDto` define los parámetros de entrada, mientras que los DTOs de salida y los mappers del dominio de productos construyen la información devuelta a los consumidores.

No se utiliza el antiguo `ProductoResumenNuevosDto` como contrato vigente del Hito 3, ni se deben recuperar atributos eliminados del modelo, como las subcategorías.

Consultar [[Modelo de Datos]], [[DTOs]] y [[Servicios de la API]].

---

## 11. Ejemplos y respuestas HTTP

### Consulta exitosa

```http
GET /products/new?page=0&size=5
```

**Resultado esperado:** `200 OK`, con la estructura de resultados establecida por el contrato OpenAPI del endpoint.

Los productos se ordenan por fecha de creación descendente de manera predeterminada.

### Sin productos disponibles

Cuando no existen registros que satisfagan las condiciones del catálogo, la consulta no representa por sí misma un error de negocio. La colección de resultados queda vacía, respetando el formato de respuesta documentado en Swagger (que podría incorporar metadatos de paginación).

### Parámetros inválidos

Una solicitud con parámetros incompatibles con las validaciones del DTO puede generar una respuesta `400 Bad Request`.

Ejemplo de comprobación de un tamaño fuera de rango:

```http
GET /products/new?page=0&size=101
```

El comportamiento preciso y el cuerpo de error deben contrastarse con la configuración del DTO y el `ValidationPipe` de la versión ejecutada.

| Código | Situación |
|---|---|
| `200 OK` | Consulta procesada correctamente. |
| `400 Bad Request` | Parámetros rechazados por las validaciones aplicables. |
| `500 Internal Server Error` | Error interno no controlado de la aplicación. |

---

## 12. Pruebas recomendadas

Para comprobar el endpoint en el entorno local:

1. Iniciar PostgreSQL y ejecutar las migraciones necesarias.
2. Iniciar NestJS y abrir Swagger en `http://localhost:3000/api`.
3. Ejecutar `GET /products/new` sin parámetros y revisar el orden de creación.
4. Repetir la consulta con `page=0&size=5` y `page=1&size=5` para comprobar la paginación.
5. Probar `sortBy=createdAt&sortDirection=DESC`.
6. Probar parámetros inválidos y revisar el código HTTP.
7. Contrastar los resultados con los registros de `products` en PostgreSQL, cuando sea necesario.

Estas son **comprobaciones sugeridas** para reproducir la funcionalidad; no constituyen un registro nuevo de pruebas ejecutadas.

---

## 13. Integración con la página de inicio

```mermaid
flowchart LR
    A["Página de inicio"] --> B["Sección Novedades"]
    B --> C["GET /products/new"]
    C --> D["ProductsController"]
    D --> E["ProductsService"]
    E --> F[("PostgreSQL")]
    F --> E
    E --> G["Respuesta del catálogo"]
    G --> H["Frontend / Mobile"]
```

La aplicación consumidora decide cuántos productos presentar, cómo distribuir las tarjetas y cómo gestionar la navegación. El Backend proporciona la información mediante su contrato REST.

---

## 14. Documentación relacionada

- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
- [[Modelo de Datos]]
- [[Carrusel de Ofertas]]
- [[Búsqueda de Productos]]

## Código fuente

- [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts)
- [ProductsService](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.service.ts)
- [DTOs del proyecto](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/dto)
