# Detalle de Producto

La funcionalidad **Detalle de Producto** permite que un comprador consulte información ampliada de un producto seleccionado desde el catálogo, la página de inicio, favoritos u otras secciones de EcoTienda.

Desde la perspectiva Backend, esta funcionalidad consiste en proporcionar la información necesaria para representar el producto seleccionado y permitir que Frontend y Mobile continúen con acciones relacionadas, como seleccionar opciones disponibles o agregar el producto al carrito.

---

## Objetivo

Permitir que Frontend y Mobile consulten la información detallada de un producto específico.

---

## Responsabilidad Backend

El Backend deberá:

- Recibir el identificador del producto solicitado.
- Verificar que el producto exista.
- Consultar la información asociada al producto.
- Entregar la información necesaria para representar su detalle.
- Proporcionar las opciones disponibles del producto cuando corresponda.
- Entregar la información necesaria para que el producto pueda ser agregado posteriormente al carrito.
- Evitar exponer información interna que no sea necesaria para las aplicaciones cliente.

---

## Contrato de API

> **Pendiente de incorporación en [[Endpoints]]:** definir formalmente el endpoint correspondiente al detalle de producto.

Inicialmente se propone la siguiente operación:

`GET /productos/:productoId`

El producto será identificado mediante el parámetro `productoId` incluido en la ruta.

> **Pendiente de incorporación en [[DTOs]]:** definir un DTO de salida simple para representar el detalle del producto.

La definición definitiva del método HTTP, parámetros y respuestas deberá mantenerse centralizada en [[Endpoints]].

La estructura definitiva de los datos de salida deberá mantenerse centralizada en [[DTOs]].

---

## Información del Producto

De acuerdo con el wireframe actual, el detalle de producto deberá permitir representar inicialmente información como:

- Nombre del producto.
- Precio.
- Descripción.
- Imágenes del producto.
- Opciones de color, cuando corresponda.
- Opciones de talla, cuando corresponda.
- Cantidad que el comprador desea agregar al carrito.

La estructura exacta de estos datos será definida posteriormente en el DTO correspondiente.

---

## Selección de Opciones

Algunos productos podrán presentar opciones que el comprador deberá seleccionar antes de agregarlos al carrito.

Actualmente el diseño considera:

- Color.
- Talla.
- Cantidad.

> **Pendiente de definición:** determinar cómo serán representadas las opciones disponibles de cada producto en el Backend.

> **Pendiente de definición:** establecer si color y talla corresponderán a atributos simples o a variantes específicas del producto.

Para Hito 1 no se definirá todavía un modelo complejo de variantes.

---

## Agregar al Carrito

Desde el detalle del producto, Frontend y Mobile podrán iniciar la acción de agregar el producto seleccionado al carrito.

Esta operación corresponde a la funcionalidad [[Carrito de Compras]].

**Endpoint asociado:**

[POST /carrito/items](Endpoints#post-carritoitems)

**DTO de entrada:**

[AgregarProductoCarritoDto](DTOs#agregarproductocarritodto)

La lógica del carrito no se duplicará en esta página.

---

## Huella Verde

El wireframe contempla una sección específica de **Huella Verde** asociada al producto.

Su funcionamiento y reglas se documentarán de manera independiente en:

[[Huella Verde del Producto]]

---

## Valoraciones

El diseño contempla información relacionada con la valoración del producto y opiniones de compradores.

Esta capacidad se documentará de manera independiente en:

[[Valoraciones de Producto]]

---

## Productos Relacionados

El diseño contempla una selección de productos relacionados con el producto actualmente consultado.

Esta capacidad se documentará de manera independiente en:

[[Productos Relacionados]]

---

## Reglas de Negocio

La consulta del detalle deberá considerar inicialmente las siguientes reglas:

- El producto solicitado deberá existir.
- El producto deberá estar habilitado para ser mostrado públicamente.
- Las opciones mostradas deberán corresponder al producto consultado.
- La cantidad seleccionada por el comprador deberá ser mayor que cero antes de agregar el producto al carrito.
- Consultar el detalle de un producto no deberá modificar su información ni su inventario.

> **Pendiente de definición:** establecer cómo se representará la disponibilidad de un producto.

> **Pendiente de definición:** establecer cómo se manejará el stock asociado a colores, tallas u otras variantes.

---

## Relación con otras Funcionalidades

```text
Catálogo / Inicio / Favoritos
            |
            v
     Detalle de Producto
            |
            +---- Información del producto
            |
            +---- Color / Talla / Cantidad
            |
            +---- [[Huella Verde del Producto]]
            |
            +---- [[Valoraciones de Producto]]
            |
            +---- [[Productos Relacionados]]
            |
            +---- Agregar al carrito
            |
            v
     [[Carrito de Compras]]