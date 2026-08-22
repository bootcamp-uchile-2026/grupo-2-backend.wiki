# Productos Relacionados

La funcionalidad **Productos Relacionados** permite mostrar una selección de productos vinculados al producto que el comprador está consultando.

Esta información podrá ser presentada dentro del detalle de producto para facilitar el descubrimiento de otros productos que puedan ser de interés.

Desde la perspectiva Backend, esta funcionalidad consiste en identificar y proporcionar productos relacionados con el producto consultado.

---

## Objetivo

Proporcionar a Frontend y Mobile una selección de productos relacionados con el producto que se está visualizando.

---

## Responsabilidad Backend

El Backend deberá:

- Identificar el producto consultado.
- Consultar productos relacionados con dicho producto.
- Aplicar el criterio de relación definido por el negocio.
- Evitar incluir el mismo producto que se está consultando.
- Limitar la cantidad de resultados cuando corresponda.
- Entregar la información necesaria para representar los productos relacionados.

---

## Contrato de API

La información de productos relacionados estará asociada al detalle de un producto.

> **Pendiente de definición:** determinar si los productos relacionados serán entregados directamente como parte del detalle del producto o mediante un endpoint independiente.

Una posible operación futura podría ser:

```http
GET /productos/:productoId/relacionados
```

Sin embargo, para Hito 1 esta decisión permanecerá pendiente hasta definir el contrato definitivo del detalle de producto.

La definición de los endpoints deberá mantenerse centralizada en [[Endpoints]].

Los DTO asociados deberán mantenerse centralizados en [[DTOs]].

---

## Criterio de Relación

Los productos relacionados deberán ser seleccionados utilizando un criterio definido por EcoTienda.

> **Pendiente de definición:** establecer qué criterio utilizará el Backend para determinar que dos productos están relacionados.

Por ejemplo, posteriormente podría considerarse:

- Misma categoría.
- Productos similares.
- Productos del mismo emprendedor.
- Productos complementarios.
- Otro criterio definido por el negocio.

---

## Reglas de Negocio

La funcionalidad deberá considerar inicialmente las siguientes reglas:

- El producto consultado deberá existir.
- Los productos relacionados deberán existir en el catálogo.
- El producto consultado no deberá aparecer dentro de sus propios productos relacionados.
- La cantidad de productos relacionados podrá limitarse según las necesidades de Frontend y Mobile.
- Solo deberán entregarse productos habilitados para ser mostrados públicamente.

> **Pendiente de definición:** establecer la cantidad máxima de productos relacionados que se mostrarán.

> **Pendiente de definición:** establecer el criterio definitivo utilizado para seleccionar y ordenar los productos relacionados.

---

## Resultado sin Productos Relacionados

Si no existen productos relacionados para el producto consultado, la operación podrá devolver una colección vacía.

Conceptualmente:

```text
Producto
   |
   v
Productos Relacionados
   |
   v
¿Existen productos relacionados?
   |
   +---- Sí ----> Mostrar productos relacionados
   |
   +---- No ----> Lista vacía
```

---

## Relación con Detalle de Producto

Los productos relacionados forman parte de la información ampliada disponible desde [[Detalle de Producto]].

```text
Detalle de Producto
        |
        v
Productos Relacionados
        |
        v
Selección de productos
```

---

## Estado

| Elemento | Estado |
|---|---|
| Funcionalidad identificada | Definida |
| Asociación con producto | Definida |
| Criterio de relación | Pendiente de definición |
| Cantidad de resultados | Pendiente de definición |
| Endpoint específico | Pendiente de definición |
| DTO específico | Pendiente de definición |
