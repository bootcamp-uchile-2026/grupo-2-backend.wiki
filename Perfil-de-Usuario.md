# Carrito de Compras

La funcionalidad **Carrito de Compras** permite que un usuario mantenga una selección temporal de productos que desea comprar.

Esta funcionalidad podrá ser utilizada desde distintas secciones del e-commerce y tendrá acceso directo desde el Header.

Desde la perspectiva Backend, consiste en mantener el carrito asociado al usuario y administrar los productos, cantidades y valores correspondientes.

---

## Objetivo

Permitir que Frontend y Mobile consulten y administren los productos que un usuario ha incorporado a su carrito de compras.

---

## Responsabilidad Backend

El Backend deberá:

- Consultar el carrito asociado al usuario.
- Permitir agregar productos al carrito.
- Permitir modificar la cantidad de un producto.
- Permitir eliminar productos del carrito.
- Verificar que el producto exista antes de agregarlo.
- Validar que las cantidades solicitadas sean válidas.
- Calcular los subtotales correspondientes.
- Calcular el total del carrito.
- Mantener la relación entre el usuario y su carrito.

---

## Contratos de API

La funcionalidad utilizará inicialmente las siguientes operaciones.

### Consultar Carrito

`GET /carrito`

Permite obtener el carrito actual del usuario.

Ver definición completa en [[Endpoints]].

**DTO de salida:**

[CarritoResumenDto](DTOs#carritoresumendto)

---

### Agregar Producto al Carrito

`POST /carrito/items`

Permite agregar un producto al carrito indicando el producto y la cantidad solicitada.

Ver definición completa en [[Endpoints]].

**DTO de entrada:**

[AgregarProductoCarritoDto](DTOs#agregarproductocarritodto)

---

### Actualizar Cantidad

`PATCH /carrito/items/:productoId`

Permite modificar la cantidad de un producto que ya se encuentra en el carrito.

Ver definición completa en [[Endpoints]].

**DTO de entrada:**

[ActualizarCantidadCarritoDto](DTOs#actualizarcantidadcarritodto)

---

### Eliminar Producto del Carrito

`DELETE /carrito/items/:productoId`

Permite eliminar un producto del carrito del usuario.

Ver definición completa en [[Endpoints]].

---

## Reglas de Negocio

La administración del carrito deberá considerar inicialmente las siguientes reglas:

- El producto deberá existir antes de ser agregado.
- La cantidad solicitada deberá ser mayor que cero.
- Un mismo producto no deberá generar elementos duplicados dentro del carrito.
- Si un producto ya existe en el carrito, deberá definirse si la nueva cantidad reemplaza o incrementa la cantidad anterior.
- El subtotal de cada elemento dependerá de su precio y cantidad.
- El total del carrito deberá calcularse a partir de sus elementos.
- Eliminar un elemento del carrito no deberá eliminar el producto del catálogo.
- Un usuario solo deberá administrar su propio carrito.

> **Pendiente de definición:** establecer cómo se manejará la disponibilidad de stock y qué ocurrirá cuando la cantidad solicitada sea superior al inventario disponible.

> **Pendiente de definición:** determinar cómo se identificará al usuario autenticado durante esta etapa del proyecto.

---

## Relación con el Header

```text
Header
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