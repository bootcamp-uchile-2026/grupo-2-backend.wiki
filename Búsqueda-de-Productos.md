# Búsqueda de Productos

La funcionalidad **Búsqueda de Productos** permite que los usuarios encuentren productos del catálogo de EcoTienda utilizando un término de búsqueda.

Esta funcionalidad podrá ser utilizada desde el Header y desde otras secciones de la aplicación que necesiten consultar el catálogo.

Desde la perspectiva Backend, consiste en recibir un criterio de búsqueda, consultar los productos del catálogo y devolver aquellos que coincidan con dicho criterio.

---

## Objetivo

Permitir que Frontend y Mobile consulten productos del catálogo utilizando un texto de búsqueda ingresado por el usuario.

---

## Responsabilidad Backend

El Backend deberá:

- Recibir el término de búsqueda enviado por las aplicaciones cliente.
- Consultar los productos del catálogo.
- Comparar el término de búsqueda con los campos definidos para la búsqueda.
- Aplicar las reglas definidas para determinar qué productos pueden ser mostrados públicamente.
- Devolver los productos que coincidan con el criterio solicitado.
- Entregar la información necesaria para representar cada producto encontrado.

---

## Contrato de API

**Endpoint asociado:**

[GET /productos](Endpoints#get-productos)

**Query Parameter asociado:**

`buscar`

**DTO de salida:**

[ProductoBusquedaDto[]](DTOs#productobusquedadto)

La definición completa del método HTTP, query parameters y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos devueltos se encuentra centralizada en [[DTOs]].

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
GET /productos?buscar=termino
            |
            v
          Backend
            |
            v
¿Existen coincidencias?
            |
     +------+------+
     |             |
    Sí             No
     |             |
     v             v
ProductoBusquedaDto[]   []
```