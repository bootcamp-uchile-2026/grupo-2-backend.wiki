# Categorías Existentes

## Funcionalidad

La funcionalidad **Categorías Existentes** permite consultar las categorías del catálogo de **BuenOrigen**, facilitando su presentación y la navegación por los productos desde Frontend y Mobile.

Durante el Hito 3 se simplificó el modelo de datos: **se eliminaron las subcategorías** y se estableció una relación directa entre cada producto y una categoría. La información se almacena en PostgreSQL y se consulta desde NestJS mediante TypeORM.

---

## Objetivo

Proporcionar un catálogo de categorías consultable mediante la API REST para que Frontend y Mobile puedan presentar opciones de navegación, consultar los datos de una categoría y filtrar productos por su categoría.

---

## Estado

**Implementado en Backend.**

Las operaciones públicas de consulta de categorías y detalle se encuentran documentadas para el Hito 3. También existe una operación administrativa independiente para cargar la imagen representativa de una categoría.

---

## Responsabilidad del Backend

1. Consultar las categorías persistidas en PostgreSQL.
2. Obtener una categoría por su identificador.
3. Validar los parámetros de ruta y consulta.
4. Aplicar paginación y ordenamiento al listado.
5. Entregar las respuestas según los DTOs definidos por la API.
6. Gestionar los errores de identificadores y parámetros inválidos.
7. Mantener separadas las consultas públicas de las operaciones administrativas protegidas.

---

## Categorías del catálogo

El catálogo contempla **ocho categorías**:

| N.º | Categoría |
| ---: | --- |
| 1 | Alimentos |
| 2 | Cuidado Personal |
| 3 | Huerto y Jardín |
| 4 | Limpieza del Hogar |
| 5 | Aromas y Bienestar |
| 6 | Ropa y Accesorios |
| 7 | Mascotas |
| 8 | Decoración y Artesanía |

Los números de la primera columna son **ordinales de esta tabla**, no los identificadores de base de datos. Para obtener el `categoryId` real debe consultarse la API; no debe asumirse que los IDs coinciden con este orden.

Cada categoría puede agrupar múltiples productos. Los atributos técnicos especializados dependen de las características de cada tipo de producto y no constituyen un nivel adicional de subcategorías.

---

## Contrato de API

| Método | Endpoint | Acceso | Descripción |
| --- | --- | --- | --- |
| `GET` | `/categories` | Público | Obtener el listado paginado de categorías. |
| `GET` | `/categories/:categoryId` | Público | Obtener el detalle de una categoría. |
| `POST` | `/categories/:categoryId/image` | Administrador | Cargar una imagen representativa de la categoría. |

El endpoint de imágenes corresponde a una responsabilidad administrativa y no es necesario para consultar el catálogo de categorías.

Consultar [[Endpoints]] para los contratos completos, permisos y respuestas HTTP.

### Listado de categorías

```http
GET /categories
```

Parámetros de consulta:

| Parámetro | Tipo | Obligatorio | Valor predeterminado |
| --- | --- | --- | --- |
| `page` | integer | No | `0` |
| `size` | integer | No | `20` |
| `sortBy` | string | No | `id` |
| `sortDirection` | string | No | `ASC` |

Ejemplo:

```http
GET /categories?page=0&size=20&sortBy=name&sortDirection=ASC
```

Prueba desde una terminal:

```bash
curl -i "http://localhost:3000/categories?page=0&size=20&sortBy=name&sortDirection=ASC"
```

El endpoint responde con una **estructura paginada**; no debe interpretarse como un arreglo simple sin metadatos. La forma exacta de la respuesta debe consultarse en Swagger y [[DTOs]].

### Detalle de categoría

```http
GET /categories/:categoryId
```

Ejemplo de consulta, utilizando un ID ilustrativo:

```http
GET /categories/9
```

```bash
curl -i "http://localhost:3000/categories/9"
```

El identificador del ejemplo no garantiza la existencia de una categoría con ID `9` en todos los ambientes. Se recomienda obtener primero un identificador real mediante `GET /categories`.

### DTOs asociados

- `PaginationDto`: parámetros de paginación y ordenamiento.
- `CategoryDto`: representación de una categoría.

Referencias: [[DTOs]] y [[OpenAPI y Swagger]].

---

## Validación de parámetros

La paginación sigue las siguientes reglas:

| Parámetro | Regla |
| --- | --- |
| `page` | Entero mayor o igual que `0`. |
| `size` | Entero entre `1` y `100`. |
| `sortDirection` | `ASC` o `DESC`. |
| `categoryId` | Identificador de categoría con formato válido. |

Un identificador o parámetro de consulta inválido debe producir una respuesta de validación, habitualmente `400 Bad Request`. Una categoría que no exista puede generar `404 Not Found` en la consulta individual. Las respuestas concretas se documentan en [[Endpoints]].

---

## Reglas de negocio

- Cada categoría dispone de un identificador único.
- Un producto pertenece a una categoría del catálogo.
- Una categoría puede estar asociada a múltiples productos.
- **No existen subcategorías** en el modelo vigente del Hito 3.
- Las categorías permiten organizar productos y sus atributos especializados.
- El listado admite paginación y ordenamiento.
- Consultar categorías no modifica productos ni inventario.
- Las consultas de categorías son públicas; la carga de imágenes está restringida al rol administrativo.

---

## Implementación Backend

| Componente | Ubicación |
| --- | --- |
| Módulo | `src/categories/categories.module.ts` |
| Controlador | `src/categories/categories.controller.ts` |
| Servicio | `src/categories/categories.service.ts` |
| Entidad | `src/models/category.entity.ts` |
| DTO de categoría | `src/dto/category.dto.ts` |
| DTO de paginación | `src/dto/pagination.dto.ts` |

La entidad de categorías se persiste en la tabla `categories` de PostgreSQL. El controlador recibe las solicitudes HTTP y delega la consulta al servicio correspondiente, que utiliza la capa de persistencia de TypeORM.

Código de referencia: [CategoriesController en GitHub](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/categories/categories.controller.ts).

---

## Relación con el modelo de datos

```mermaid
erDiagram
    CATEGORIES ||--o{ PRODUCTS : clasifica
    CATEGORIES {
        int id PK
        string name
    }
    PRODUCTS {
        int id PK
        int category_id FK
    }
```

El diagrama es **conceptual** y presenta únicamente los campos necesarios para explicar la relación; no reproduce todas las columnas ni restricciones de ambas tablas.

Para detalles sobre claves, atributos y relaciones, consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## Relación con la navegación del catálogo

```mermaid
flowchart TD
    A["Frontend / Mobile"] --> B["GET /categories"]
    B --> C["Listado de categorías"]
    C --> D["Seleccionar categoría"]
    D --> E["GET /categories/:categoryId"]
    D --> F["GET /products?categoryId=9"]
    E --> G["Información de la categoría"]
    F --> H["Productos filtrados por categoría"]
```

La ruta de productos utiliza `categoryId` como filtro. El valor `9` es ilustrativo: debe sustituirse por el ID real obtenido del catálogo.

La selección visual de categorías y el diseño de sus componentes corresponden a Frontend y Mobile. El Backend proporciona los datos necesarios para construir dichas interfaces.

---

## Ejemplos de comprobación

| Caso | Solicitud | Resultado esperado |
| --- | --- | --- |
| Listar categorías | `GET /categories` | `200 OK` con respuesta paginada. |
| Ordenar por nombre | `GET /categories?sortBy=name&sortDirection=ASC` | `200 OK` si los valores son admitidos. |
| Tamaño inválido | `GET /categories?size=0` | `400 Bad Request`. |
| Página inválida | `GET /categories?page=-1` | `400 Bad Request`. |
| Consultar categoría existente | `GET /categories/:categoryId` | `200 OK`. |
| Consultar categoría inexistente | `GET /categories/:categoryId` | `404 Not Found`, según contrato. |
| ID con formato inválido | `GET /categories/abc` | `400 Bad Request`. |

Los casos anteriores son una **guía de verificación**, no evidencias de nuevas ejecuciones de pruebas.

---

## Estado de implementación

| Elemento | Estado documentado |
| --- | --- |
| Persistencia de categorías en PostgreSQL | Implementado |
| Consulta pública paginada | Implementado |
| Consulta pública por identificador | Implementado |
| Paginación y ordenamiento | Implementado |
| Relación directa entre producto y categoría | Implementado |
| Eliminación de subcategorías | Implementado |
| Carga administrativa de imagen de categoría | Endpoint incluido en la API |
| Integración visual en Frontend y Mobile | Fuera del alcance de esta página |

---

## Documentación relacionada

- [[Productos por Categoría]]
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
