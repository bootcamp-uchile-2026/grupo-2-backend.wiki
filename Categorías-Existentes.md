
# Categorías Existentes

## Funcionalidad

La funcionalidad Categorías Existentes permite consultar las categorías disponibles en el catálogo de BuenOrigen, facilitando la organización y navegación de los productos.

Durante el Hito 3 se simplificó el modelo de datos, eliminando las subcategorías y estableciendo una relación directa entre cada producto y su categoría.

---

## Objetivo

Proporcionar a Frontend y Mobile la información de las categorías existentes, permitiendo presentar opciones de navegación y clasificación del catálogo.

---

## Responsabilidad del Backend

El Backend deberá:

1. Consultar las categorías almacenadas en PostgreSQL.
2. Permitir la consulta individual de una categoría.
3. Validar los parámetros recibidos.
4. Aplicar paginación y ordenamiento al listado.
5. Entregar la información mediante los DTOs correspondientes.
6. Gestionar los errores asociados a identificadores y parámetros inválidos.

---

## Categorías del catálogo

El modelo de datos contempla las siguientes ocho categorías:

| Categoría |
|---|
| Alimentos |
| Cuidado personal |
| Huerto y jardín |
| Limpieza del hogar |
| Aromas y bienestar |
| Ropa y accesorios |
| Mascotas |
| Decoración y artesanía |

Cada categoría permite organizar productos que comparten características y atributos específicos.

---

## Contrato de API

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/categories` | Obtener categorías paginadas. |
| GET | `/categories/:categoryId` | Obtener el detalle de una categoría. |

### Listado de categorías

`GET /categories`

Parámetros de consulta:

| Parámetro | Tipo | Obligatorio | Valor predeterminado |
|---|---|---|---|
| page | number | No | 0 |
| size | number | No | 20 |
| sortBy | string | No | id |
| sortDirection | string | No | ASC |

Ejemplo:

```http
GET /categories?page=0&size=20&sortBy=name&sortDirection=ASC
```

### Detalle de categoría

`GET /categories/:categoryId`

Ejemplo:

```http
GET /categories/9
```

### DTOs asociados

- `PaginationDto`
- `CategoryDto`

El listado utiliza una estructura de respuesta paginada.

La definición de los contratos y códigos de respuesta se encuentra disponible en [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]].

---

## Reglas de negocio

- Cada categoría posee un identificador único.
- Cada producto pertenece a una categoría.
- Una categoría puede estar asociada a múltiples productos.
- No existen niveles de subcategorías en el modelo de datos vigente.
- Las categorías permiten organizar las características especializadas de los productos.
- El número de página debe ser mayor o igual a cero.
- La cantidad de registros por página debe estar comprendida entre 1 y 100.
- La dirección de ordenamiento debe ser ASC o DESC.

---

## Implementación Backend

| Componente | Archivo |
|---|---|
| Module | `src/categories/categories.module.ts` |
| Controller | `src/categories/categories.controller.ts` |
| Service | `src/categories/categories.service.ts` |
| Entity | `src/models/category.entity.ts` |
| DTO | `src/dto/category.dto.ts` |
| DTO de paginación | `src/dto/pagination.dto.ts` |

Las categorías se encuentran almacenadas en la tabla `categories` de PostgreSQL y se consultan mediante TypeORM.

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
    F --> H["Productos de la categoría"]
```

---

## Estado de implementación

**Implementado.**

La consulta de categorías y su detalle se encuentran disponibles en la API REST.

## Documentación relacionada

- [[Productos por Categoría]]
- [[Productos más Populares por Categoría]]
- [[Modelo de Datos]]
- [[Módulos y Dominios]]
- [[Endpoints]]
