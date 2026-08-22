
---

## 2. Productos más Populares

```markdown
# Productos más Populares

La funcionalidad **Productos más Populares** permite mostrar en la página de inicio una selección de los productos con mayor nivel de ventas en EcoTienda.

Desde la perspectiva Backend, esta funcionalidad consiste en obtener una cantidad determinada de productos ordenados según el criterio de ventas definido por el negocio.

---

## Objetivo

Proporcionar a Frontend y Mobile una selección de los productos más vendidos para ser presentada en la página de inicio.

---

## Responsabilidad Backend

El Backend deberá:

- Consultar la información necesaria para determinar los productos más vendidos.
- Ordenar los productos según el criterio de ventas definido.
- Limitar la cantidad de resultados solicitados.
- Proporcionar los resultados a las aplicaciones cliente.

---

## Contrato de API

**Endpoint asociado:**

[`GET /productos/mas-vendidos?cantidad=5`](Endpoints#get-productosmas-vendidoscantidad5)

**DTO de salida:**

[ProductoMasVendidoDto[]](DTOs#productomasvendidodto)

La definición del parámetro `cantidad` y del contrato HTTP se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos devueltos se encuentra centralizada en [[DTOs]].

---

## Reglas de Negocio

Los productos deberán ordenarse utilizando un criterio asociado a su nivel de ventas.

> **Pendiente de definición:** establecer el período utilizado para calcular los productos más vendidos, por ejemplo ventas históricas, últimos 30 días u otro período definido por el negocio.

---

## Relación con la Página de Inicio

```text
Página de Inicio
      |
      v
Productos más Populares
      |
      v
Consulta al Backend
      |
      v
Productos ordenados por ventas