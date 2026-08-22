# Valoraciones de Producto

La funcionalidad **Valoraciones de Producto** permite mostrar opiniones y puntuaciones asociadas a un producto disponible en EcoTienda.

Esta información podrá ser presentada dentro del detalle del producto para ayudar al comprador a conocer la experiencia de otros usuarios.

Desde la perspectiva Backend, esta funcionalidad consiste en proporcionar la información de valoración asociada al producto consultado.

---

## Objetivo

Proporcionar a Frontend y Mobile información resumida sobre las valoraciones asociadas a un producto.

---

## Responsabilidad Backend

El Backend deberá:

- Identificar el producto consultado.
- Consultar las valoraciones asociadas al producto.
- Proporcionar la puntuación o valoración general del producto cuando corresponda.
- Entregar las opiniones o comentarios destinados a exposición pública.
- Mantener la relación entre cada valoración y el producto correspondiente.
- Proporcionar los resultados requeridos por las aplicaciones cliente.

---

## Contrato de API

La información de valoraciones estará asociada al detalle de un producto.

> **Pendiente de definición:** determinar si las valoraciones serán entregadas directamente como parte del detalle del producto o mediante un endpoint independiente.

Una posible operación futura podría ser:

```http
GET /productos/:productoId/valoraciones
```

Sin embargo, para Hito 1 esta decisión permanecerá pendiente hasta definir el contrato definitivo del detalle de producto.

La definición de los endpoints deberá mantenerse centralizada en [[Endpoints]].

Los DTO asociados deberán mantenerse centralizados en [[DTOs]].

---

## Información de Valoraciones

De acuerdo con el wireframe actual, esta sección deberá permitir representar inicialmente información relacionada con:

- Puntuación del producto.
- Opiniones o comentarios de compradores.
- Identificación pública del autor de la valoración cuando corresponda.

La estructura exacta de estos datos será definida posteriormente en el DTO correspondiente.

---

## Puntuación del Producto

El diseño contempla una puntuación asociada al producto.

Conceptualmente:

```text
Producto
   |
   v
Valoraciones
   |
   v
Puntuación
```

Esta puntuación podrá representar una valoración general calculada a partir de las opiniones recibidas.

> **Pendiente de definición:** establecer la escala utilizada para las puntuaciones.

> **Pendiente de definición:** establecer cómo se calculará la puntuación general del producto.

Por ejemplo, deberá definirse posteriormente si corresponde a:

- Promedio de valoraciones.
- Puntuación manual.
- Otro criterio definido por EcoTienda.

---

## Comentarios y Opiniones

La sección podrá mostrar opiniones asociadas al producto.

Cada opinión podrá incluir información como:

- Nombre o identificación pública del comprador.
- Comentario.
- Puntuación otorgada.

La estructura definitiva dependerá de las definiciones funcionales de EcoTienda.

> **Pendiente de definición:** establecer qué información del autor podrá mostrarse públicamente.

> **Pendiente de definición:** determinar si los comentarios requerirán moderación antes de ser publicados.

---

## Reglas de Negocio

La funcionalidad deberá considerar inicialmente las siguientes reglas:

- Las valoraciones deberán estar asociadas a un producto existente.
- Solo deberán mostrarse valoraciones habilitadas para exposición pública.
- La información proporcionada deberá corresponder al producto consultado.
- Un producto podrá no tener valoraciones registradas.

> **Pendiente de definición:** determinar quién podrá registrar una valoración.

> **Pendiente de definición:** establecer si será necesario haber comprado el producto antes de poder valorarlo.

> **Pendiente de definición:** determinar si un usuario podrá registrar más de una valoración sobre el mismo producto.

---

## Resultado sin Valoraciones

Si el producto todavía no posee valoraciones, la funcionalidad deberá permitir que Frontend y Mobile representen correctamente esta situación.

Conceptualmente:

```text
Producto
   |
   v
Valoraciones
   |
   v
¿Existen valoraciones?
   |
   +---- Sí ----> Mostrar puntuaciones y comentarios
   |
   +---- No ----> Mostrar producto sin valoraciones
```

La forma exacta de representar este caso corresponderá a Frontend y Mobile.

---

## Relación con Detalle de Producto

Las valoraciones forman parte de la información ampliada disponible desde [[Detalle de Producto]].

```text
Detalle de Producto
        |
        v
   Valoraciones
        |
        +---- Puntuación
        |
        +---- Comentarios
        |
        +---- Opiniones
```

---

## Estado

| Elemento | Estado |
|---|---|
| Funcionalidad identificada | Definida |
| Asociación con producto | Definida |
| Puntuación | Identificada |
| Comentarios y opiniones | Identificados |
| Endpoint específico | Pendiente de definición |
| DTO específico | Pendiente de definición |
| Escala de puntuación | Pendiente de definición |
| Reglas para registrar valoraciones | Pendientes de definición |