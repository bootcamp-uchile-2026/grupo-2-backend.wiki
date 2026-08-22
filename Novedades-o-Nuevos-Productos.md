# Novedades o Nuevos Productos

La funcionalidad **Novedades o Nuevos Productos** permite mostrar en la página de inicio productos incorporados recientemente al catálogo de EcoTienda.

Desde la perspectiva Backend, esta funcionalidad consiste en identificar y proporcionar los productos que cumplen el criterio definido para ser considerados nuevos.

---

## Objetivo

Proporcionar a Frontend y Mobile una selección de productos recientemente incorporados al catálogo.

---

## Responsabilidad Backend

El Backend deberá:

- Consultar los productos del catálogo.
- Identificar los productos incorporados recientemente.
- Ordenar los resultados según su fecha de incorporación.
- Entregar la información necesaria para representar cada producto.
- Proporcionar los resultados requeridos por las aplicaciones cliente.

---

## Contrato de API

**Endpoint asociado:**

[GET /productos/nuevos](Endpoints#get-productosnuevos)

**DTO de salida:**

[ProductoResumenNuevosDto[]](DTOs#productoresumennuevosdto)

La definición completa del método HTTP, ruta y respuesta se encuentra centralizada en [[Endpoints]].

La estructura de los datos devueltos se encuentra centralizada en [[DTOs]].

---

## Reglas de Negocio

Los productos deberán cumplir el criterio establecido por EcoTienda para ser considerados nuevos.

Los resultados deberán ordenarse desde los productos incorporados más recientemente.

> **Pendiente de definición:** determinar si un producto será considerado nuevo según su fecha de incorporación, durante un período determinado o mediante una cantidad fija de los últimos productos registrados.

---

## Relación con la Página de Inicio

```text
Página de Inicio
      |
      v
Novedades o Nuevos Productos
      |
      v
GET /productos/nuevos
      |
      v
Backend
      |
      v
ProductoResumenNuevosDto[]
```