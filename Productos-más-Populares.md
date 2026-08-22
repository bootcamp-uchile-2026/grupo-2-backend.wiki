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
- Entregar la información necesaria para representar cada producto.
- Proporcionar los resultados a las aplicaciones cliente.

---

## Contrato de API

**Endpoint asociado:**

[GET /productos/mas-vendidos](Endpoints#get-productosmas-vendidos)

**Query Parameter asociado:**

`cantidad`

**DTO de salida:**

[ProductoMasVendidoDto[]](DTOs#productomasvendidodto)

La definición del parámetro `cantidad`, método HTTP, ruta y respuesta se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos devueltos se encuentra centralizada en [[DTOs]].

---

## Reglas de Negocio

Los productos deberán ordenarse utilizando un criterio asociado a su nivel de ventas.

La cantidad máxima de productos devueltos será determinada mediante el parámetro `cantidad`.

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
GET /productos/mas-vendidos
      |
      v
Backend
      |
      v
ProductoMasVendidoDto[]
```