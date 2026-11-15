
# Productos más Populares por Categoría

## Funcionalidad

La funcionalidad Productos más Populares por Categoría permite mostrar una selección de los productos que presentan el mayor nivel de ventas dentro de una categoría del catálogo de BuenOrigen.

La popularidad se determina mediante las unidades netas vendidas durante los últimos 30 días, considerando los pedidos entregados y descontando las unidades correspondientes a devoluciones completadas.

Durante el Hito 3 se reemplazaron las estructuras de datos en memoria por consultas sobre los pedidos y devoluciones almacenados en PostgreSQL.

---

## Objetivo

Proporcionar a Frontend y Mobile una selección de los productos más vendidos de una categoría, utilizando información de ventas registrada en la plataforma.

La interfaz podrá solicitar cuatro productos para representar esta funcionalidad.

---

## Responsabilidad del Backend

El Backend deberá:

1. Recibir el identificador de la categoría consultada.
2. Recibir la cantidad máxima de productos solicitados.
3. Identificar los productos pertenecientes a la categoría.
4. Consultar las unidades vendidas durante los últimos 30 días.
5. Descontar las unidades correspondientes a devoluciones completadas.
6. Aplicar las condiciones de visibilidad del catálogo.
7. Ordenar los productos según su nivel de ventas netas.
8. Limitar la cantidad de resultados.
9. Entregar la información mediante los DTOs correspondientes.

---

## Contrato de API

### Endpoint actualmente implementado

`GET /products/best-sellers`

Permite consultar los productos más vendidos del catálogo general.

Ejemplo:

```http
GET /products/best-sellers?quantity=4
```

### Ampliación prevista

Se propone incorporar el parámetro opcional categoryId al endpoint existente, evitando duplicar servicios y operaciones.

```http
GET /products/best-sellers?quantity=4&categoryId=9
```

Este filtro por categoría todavía no se encuentra implementado.

### Parámetros de consulta

| Parámetro | Tipo | Obligatorio | Estado |
|---|---|---|---|
| quantity | number | Sí | Implementado |
| categoryId | number | No | Pendiente |

### DTO de respuesta

`BestSellingProductDto[]`

Cada producto incorpora la información del resumen del catálogo y el atributo unitsSold, correspondiente a las unidades netas vendidas.

Consultar [[DTOs]] y [[OpenAPI y Swagger]].

---

## Reglas de negocio

### Reglas implementadas

- La popularidad se determina por las unidades netas vendidas durante los últimos 30 días.
- Solo se consideran pedidos con estado DELIVERED.
- Las unidades correspondientes a devoluciones completadas se descuentan del cálculo.
- Solo se consideran productos activos.
- Solo se consideran productos asociados a productores activos.
- El usuario asociado al productor debe poseer el rol PRODUCER.
- Los productos deben registrar una cantidad neta de ventas superior a cero.
- Los resultados se ordenan de mayor a menor cantidad de unidades vendidas.
- En caso de empate, se utiliza el identificador del producto en orden ascendente.
- La cantidad solicitada debe ser un número entero entre 1 y 100.
- Si existen menos productos que la cantidad solicitada, se retornan únicamente los productos que cumplen las condiciones.
- Si no existen resultados, se retorna un listado vacío.

### Regla pendiente de implementación

Cuando se proporcione categoryId, los resultados deberán limitarse a los productos pertenecientes a dicha categoría.

---

## Implementación Backend

| Componente | Archivo |
|---|---|
| Module | `src/products/products.module.ts` |
| Controller | `src/products/products.controller.ts` |
| Service | `src/products/products.service.ts` |
| Mapper | `src/products/product.mapper.ts` |
| DTO de respuesta | `src/dto/best-selling-product.dto.ts` |

El cálculo de popularidad se encuentra implementado mediante el método findBestSellingProducts() de ProductsService.

Este método ejecuta una consulta SQL mediante TypeORM y utiliza información de las siguientes tablas:

- products
- producers
- users
- orders
- order_items
- returns
- return_items

La consulta agrupa los resultados por producto y calcula las unidades netas vendidas.

---

## Flujo funcional previsto

```mermaid
flowchart TD
    A["Seleccionar categoría"] --> B["Solicitar productos populares"]
    B --> C["Filtrar productos por categoría"]
    C --> D["Consultar pedidos entregados"]
    D --> E["Descontar devoluciones completadas"]
    E --> F["Calcular unidades netas vendidas"]
    F --> G["Ordenar resultados"]
    G --> H["Limitar cantidad"]
    H --> I["Retornar productos populares"]
```

El flujo representa el comportamiento esperado una vez incorporado el filtro por categoría.

---

## Estado de implementación

**Parcialmente implementado.**

El cálculo general de productos más vendidos se encuentra disponible en la API REST.

Se encuentra pendiente incorporar el filtro por categoría al endpoint existente.

Esta actividad forma parte del desarrollo de las funcionalidades pendientes del Hito 3.

## Documentación relacionada

- [[Categorías Existentes]]
- [[Productos por Categoría]]
- [[Productos más Populares]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
