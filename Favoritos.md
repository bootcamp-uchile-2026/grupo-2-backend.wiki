# Favoritos

La funcionalidad **Favoritos** permite que un usuario guarde productos de su interés para consultarlos posteriormente.

Esta funcionalidad podrá ser utilizada desde el Header y desde distintas secciones del e-commerce, como el catálogo o el detalle de un producto.

Desde la perspectiva Backend, consiste en mantener la relación entre un usuario y los productos que dicho usuario ha marcado como favoritos.

---

## Objetivo

Permitir que Frontend y Mobile consulten y administren los productos favoritos asociados a un usuario.

---

## Responsabilidad Backend

El Backend deberá:

- Consultar los productos favoritos asociados al usuario.
- Permitir agregar un producto a favoritos.
- Permitir eliminar un producto de favoritos.
- Evitar relaciones duplicadas entre un usuario y un mismo producto.
- Verificar que el producto exista antes de agregarlo.
- Mantener la relación entre el usuario y sus productos favoritos.

---

## Contratos de API

La funcionalidad utilizará inicialmente las siguientes operaciones:

### Consultar Favoritos

`GET /favoritos`

Permite obtener los productos favoritos asociados al usuario.

Ver definición completa en [[Endpoints]].

**DTO de salida:**

[ProductoFavoritoDto[]](DTOs#productofavoritodto)

---

### Agregar Producto a Favoritos

`POST /favoritos/:productoId`

Permite asociar un producto a la lista de favoritos del usuario.

Ver definición completa en [[Endpoints]].

---

### Eliminar Producto de Favoritos

`DELETE /favoritos/:productoId`

Permite eliminar un producto de la lista de favoritos del usuario.

Ver definición completa en [[Endpoints]].

---

## Reglas de Negocio

La gestión de favoritos deberá considerar inicialmente las siguientes reglas:

- Un usuario no deberá agregar dos veces el mismo producto a favoritos.
- El producto deberá existir antes de ser asociado.
- Un usuario solo podrá administrar sus propios favoritos.
- La eliminación de un favorito no deberá eliminar el producto del catálogo.

> **Pendiente de definición:** determinar cómo se identificará al usuario autenticado en esta etapa del proyecto.

---

## Relación con el Header

```text
Header
   |
   v
Favoritos
   |
   +---- Consultar favoritos
   |
   +---- Agregar producto
   |
   +---- Eliminar producto
   |
   v
Backend