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
- Entregar la información necesaria para representar los productos guardados.

---

## Contratos de API

La funcionalidad utilizará inicialmente las siguientes operaciones:

### Consultar Favoritos

**Endpoint asociado:**

[GET /favoritos](Endpoints#get-favoritos)

Permite obtener los productos favoritos asociados al usuario.

**DTO de salida:**

[ProductoFavoritoDto[]](DTOs#productofavoritodto)

---

### Agregar Producto a Favoritos

**Endpoint asociado:**

[POST /favoritos/:productoId](Endpoints#post-favoritosproductoid)

Permite asociar un producto a la lista de favoritos del usuario.

El producto se identifica mediante el parámetro `productoId` incluido en la ruta.

No requiere DTO de entrada.

---

### Eliminar Producto de Favoritos

**Endpoint asociado:**

[DELETE /favoritos/:productoId](Endpoints#delete-favoritosproductoid)

Permite eliminar un producto de la lista de favoritos del usuario.

El producto se identifica mediante el parámetro `productoId` incluido en la ruta.

No requiere DTO de entrada.

---

La definición completa de los métodos HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura de los datos devueltos se encuentra centralizada en [[DTOs]].

---

## Reglas de Negocio

La gestión de favoritos deberá considerar inicialmente las siguientes reglas:

- Un usuario no deberá agregar dos veces el mismo producto a favoritos.
- El producto deberá existir antes de ser asociado.
- Un usuario solo podrá administrar sus propios favoritos.
- La eliminación de un favorito no deberá eliminar el producto del catálogo.

> **Pendiente de definición:** establecer el mecanismo mediante el cual el Backend identificará al usuario autenticado que realiza las operaciones sobre favoritos.

---

## Relación con el Header

```text
Header
   |
   v
Favoritos
   |
   +---- GET /favoritos
   |
   +---- POST /favoritos/:productoId
   |
   +---- DELETE /favoritos/:productoId
   |
   v
Backend
```