# Subcategorías Existentes

## Funcionalidad 
La funcionalidad de Subcategorías Existentes permite al usuario visualizar los diferentes conjuntos de objetos que ofrece la categoría seleccionada. Desde la perspectiva del backend, consiste en entregar la opción de conocer la cantidad de áreas en las que está dividida cada categoría de productos.

---

## Objetivo
Permitir a los equipos de frontend y mobile conocer la cantidad de subcategorías que contiene una categoría seleccionada.

---

## Responsabilidad del Backend

El backend deberá:
1. Recibir la categoría seleccionada.
2. Confirmar la existencia de subcategorías.
3. Identificar las subcategorías asociadas.
4. Entregar las subcategorías identificadas.

---

## Contrato de API

**Endpoint asociado:**

[GET /categorias/{categoriaId}/subcategorias](Endpoints#get-categoriascategoriaIdsubcategorias)

**DTO de salida:**

[SubCategoriaDto[]](DTOs#subcategoriadto)

La definición completa del método HTTP, query parameters y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos devueltos se encuentra centralizada en [[DTOs]].

---
