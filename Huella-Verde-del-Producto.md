# Huella Verde del Producto

La funcionalidad **Huella Verde del Producto** permite mostrar información asociada al carácter sustentable de un producto disponible en EcoTienda.

Esta información será presentada dentro del detalle del producto y permitirá que Frontend y Mobile comuniquen al comprador aspectos relacionados con los materiales, la elaboración y la evaluación sustentable del producto.

Desde la perspectiva Backend, esta funcionalidad consiste en proporcionar la información de sustentabilidad asociada al producto consultado.

---

## Objetivo

Proporcionar a Frontend y Mobile información resumida sobre las características sustentables de un producto.

---

## Responsabilidad Backend

El Backend deberá:

- Identificar el producto consultado.
- Consultar la información de sustentabilidad asociada al producto.
- Entregar información relacionada con los materiales utilizados.
- Entregar información relacionada con la elaboración del producto.
- Proporcionar la calificación sustentable cuando corresponda.
- Entregar únicamente información destinada a exposición pública.

---

## Contrato de API

La información de Huella Verde estará asociada al detalle de un producto.

> **Pendiente de definición:** determinar si esta información será entregada directamente como parte del detalle del producto o mediante un endpoint independiente.

Una posible operación futura podría ser:

```http
GET /productos/:productoId/huella-verde
```

Sin embargo, para Hito 1 esta decisión permanecerá pendiente hasta definir el contrato del detalle de producto.

La definición definitiva de los endpoints deberá mantenerse centralizada en [[Endpoints]].

Los DTO asociados deberán mantenerse centralizados en [[DTOs]].

---

## Información de Huella Verde

De acuerdo con el wireframe actual, esta sección deberá permitir representar inicialmente información relacionada con:

- Calificación sustentable.
- Materiales utilizados.
- Elaboración del producto.

La estructura exacta de estos datos será definida posteriormente en el DTO correspondiente.

---

## Calificación Sustentable

El diseño contempla una calificación asociada al nivel de sustentabilidad del producto.

Conceptualmente:

```text
Producto
   |
   v
Huella Verde
   |
   v
Calificación sustentable
```

> **Pendiente de definición:** establecer cómo se calcula o asigna la calificación sustentable.

> **Pendiente de definición:** establecer la escala utilizada para representar esta calificación.

Por ejemplo, deberá definirse posteriormente si corresponde a:

- Una escala numérica.
- Una evaluación manual.
- Un conjunto de criterios de sustentabilidad.
- Otro mecanismo definido por EcoTienda.

---

## Materiales

La sección podrá informar los principales materiales utilizados en el producto.

Conceptualmente:

```text
Materiales
   |
   +---- Material 1
   |
   +---- Material 2
   |
   +---- Material 3
```

Los materiales concretos dependerán de la información registrada para cada producto.

> **Pendiente de definición:** establecer cómo se registrarán y representarán los materiales asociados a cada producto.

---

## Elaboración

La sección podrá proporcionar información resumida sobre la forma en que fue elaborado el producto.

Esta información podrá utilizarse para comunicar características relacionadas con la producción sustentable del producto.

> **Pendiente de definición:** establecer los datos exactos que deberán registrarse y mostrarse respecto del proceso de elaboración.

---

## Reglas de Negocio

La funcionalidad deberá considerar inicialmente las siguientes reglas:

- La información de Huella Verde deberá estar asociada a un producto existente.
- Solo deberá entregarse información destinada a exposición pública.
- La información proporcionada deberá corresponder al producto consultado.
- Un producto podrá no disponer todavía de información completa de Huella Verde.

> **Pendiente de definición:** determinar si todos los productos deberán contar obligatoriamente con información de Huella Verde.

> **Pendiente de definición:** establecer quién será responsable de registrar o validar esta información.

---

## Relación con Detalle de Producto

La Huella Verde forma parte de la información ampliada disponible desde [[Detalle de Producto]].

```text
Detalle de Producto
        |
        v
   Huella Verde
        |
        +---- Calificación sustentable
        |
        +---- Materiales
        |
        +---- Elaboración
```

---

## Estado

| Elemento | Estado |
|---|---|
| Funcionalidad identificada | Definida |
| Asociación con producto | Definida |
| Materiales | Identificado |
| Elaboración | Identificado |
| Calificación sustentable | Identificada |
| Endpoint específico | Pendiente de definición |
| DTO específico | Pendiente de definición |
| Método de cálculo de calificación | Pendiente de definición |