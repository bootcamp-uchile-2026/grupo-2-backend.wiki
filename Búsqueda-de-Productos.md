# Búsqueda de Productos

La funcionalidad **Búsqueda de Productos** permite que los usuarios encuentren productos del catálogo de EcoTienda utilizando un término de búsqueda.

Esta funcionalidad podrá ser utilizada desde el Header y desde otras secciones de la aplicación que necesiten consultar el catálogo.

Desde la perspectiva Backend, consiste en recibir un criterio de búsqueda, consultar los productos disponibles y devolver aquellos que coincidan con dicho criterio.

---

## Objetivo

Permitir que Frontend y Mobile consulten productos del catálogo utilizando un texto de búsqueda ingresado por el usuario.

---

## Responsabilidad Backend

El Backend deberá:

- Recibir el término de búsqueda enviado por las aplicaciones cliente.
- Consultar los productos disponibles en el catálogo.
- Comparar el término de búsqueda con los campos definidos para la búsqueda.
- Excluir productos que no se encuentren disponibles públicamente.
- Devolver los productos que coincidan con el criterio solicitado.

---

## Contrato de API

**Endpoint asociado:**

`GET /productos?buscar=termino`

La definición completa del método HTTP, parámetros y respuestas deberá mantenerse centralizada en [[Endpoints]].

**DTO de salida:**

`ProductoBusquedaDto[]`

La estructura completa del DTO deberá mantenerse centralizada en [[DTOs]].

---

## Criterios de Búsqueda

Inicialmente, la búsqueda podrá considerar información asociada al producto.

> **Pendiente de definición:** establecer exactamente qué campos serán utilizados por el Backend para determinar una coincidencia.

Por ejemplo:

- Nombre del producto.
- Marca.
- Categoría.
- Descripción.
- Palabras clave.

También deberá definirse si la búsqueda:

- Distinguirá entre mayúsculas y minúsculas.
- Permitirá coincidencias parciales.
- Ignorará tildes.
- Utilizará uno o varios campos simultáneamente.

---

## Resultado sin Coincidencias

Si no existen productos que coincidan con el término solicitado, la operación deberá retornar una colección vacía.

Conceptualmente:

```text
Búsqueda
   |
   v
¿Existen coincidencias?
   |
   +---- Sí ----> Productos encontrados
   |
   +---- No ----> Lista vacía