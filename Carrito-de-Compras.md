# Carrito de Compras

La funcionalidad **Carrito de Compras** permite que un usuario mantenga una selección temporal de productos que desea adquirir.

Esta funcionalidad podrá ser utilizada desde distintas secciones de EcoTienda y tendrá acceso directo desde el Header.

Desde la perspectiva Backend, consiste en mantener el carrito asociado al usuario y administrar los productos y cantidades incorporadas.

---

## Objetivo

Permitir que Frontend y Mobile consulten y administren los productos incorporados al carrito de compras de un usuario.

---

## Responsabilidad Backend

El Backend deberá:

- Consultar el carrito asociado al usuario.
- Permitir agregar productos al carrito.
- Permitir modificar la cantidad de un producto.
- Permitir eliminar productos del carrito.
- Verificar que el producto exista antes de incorporarlo.
- Validar las cantidades solicitadas.
- Calcular los subtotales correspondientes.
- Calcular el total del carrito.
- Mantener la relación entre el usuario y su carrito.

---

## Contratos de API

### Consultar Carrito

**Endpoint asociado:**

[`GET /carrito`](Endpoints#get-carrito)

**DTO de salida:**

[CarritoResumenDto](DTOs#carritoresumendto)

---

### Agregar Producto al Carrito

**Endpoint asociado:**

[`POST /carrito/items`](Endpoints#post-carritoitems)

**DTO de entrada:**

[AgregarProductoCarritoDto](DTOs#agregarproductocarritodto)

---

### Actualizar Cantidad

**Endpoint asociado:**

[`PATCH /carrito/items/:productoId`](Endpoints#patch-carritoitemsproductoid)

**DTO de entrada:**

[ActualizarCantidadCarritoDto](DTOs#actualizarcantidadcarritodto)

---

### Eliminar Producto del Carrito

**Endpoint asociado:**

[`DELETE /carrito/items/:productoId`](Endpoints#delete-carritoitemsproductoid)

La definición completa de métodos HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura de los datos de entrada y salida se encuentra centralizada en [[DTOs]].

---

## Reglas de Negocio

La administración del carrito deberá considerar inicialmente las siguientes reglas:

- El producto deberá existir antes de ser agregado.
- La cantidad solicitada deberá ser mayor que cero.
- Un mismo producto no deberá generar elementos duplicados dentro del carrito.
- Si un producto ya existe en el carrito, deberá definirse si la nueva cantidad reemplaza o incrementa la cantidad anterior.
- El subtotal de cada elemento dependerá de su precio unitario y cantidad.
- El total del carrito deberá calcularse a partir de los elementos incorporados.
- Eliminar un elemento del carrito no deberá eliminar el producto del catálogo.
- Un usuario solo deberá administrar su propio carrito.

> **Pendiente de definición:** establecer cómo se manejará la disponibilidad de stock cuando la cantidad solicitada sea superior al inventario disponible.

> **Pendiente de definición:** determinar cómo se identificará al usuario autenticado durante esta etapa del proyecto.

---

## Flujo General

```text
Usuario
  |
  v
Carrito de Compras
  |
  +---- Consultar carrito
  |
  +---- Agregar producto
  |
  +---- Actualizar cantidad
  |
  +---- Eliminar producto
  |
  v
Backend
  |
  v
Estado actualizado del carrito