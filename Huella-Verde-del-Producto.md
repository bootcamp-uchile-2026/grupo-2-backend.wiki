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
- Verificar que el producto exista.
- Consultar la información de sustentabilidad asociada al producto.
- Entregar información relacionada con los materiales utilizados.
- Entregar información relacionada con la elaboración del producto.
- Proporcionar la calificación sustentable cuando corresponda.
- Entregar únicamente información destinada a exposición pública.
- Manejar correctamente el caso en que el producto todavía no posea información completa de Huella Verde.

---

## Contrato de API

La información de Huella Verde será obtenida mediante un endpoint independiente asociado a un producto.

### Endpoint

```http
GET /productos/:productoId/huella-verde
```

### Parámetro de ruta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | `number` | Sí | Identificador único del producto cuya información de Huella Verde se desea consultar. |

### Respuesta

El endpoint devolverá:

```text
HuellaVerdeProductoDto
```

La definición general de los endpoints deberá mantenerse centralizada en [[Endpoints]].

La definición de los DTO deberá mantenerse centralizada en [[DTOs]].

---

## DTO asociado

La respuesta será representada mediante:

```text
HuellaVerdeProductoDto
```

Conceptualmente:

```ts
export class HuellaVerdeProductoDto {
  calificacionSustentable: number | null;
  materiales: string[];
  elaboracion: string | null;
}
```

---

## Ejemplo de respuesta

```json
{
  "calificacionSustentable": 4.8,
  "materiales": [
    "Algodón orgánico",
    "Tintes naturales"
  ],
  "elaboracion": "Producto confeccionado utilizando algodón orgánico y procesos de bajo impacto ambiental."
}
```

Si el producto existe, pero todavía no dispone de información completa de Huella Verde, el Backend podrá responder:

```json
{
  "calificacionSustentable": null,
  "materiales": [],
  "elaboracion": null
}
```

---

## Información de Huella Verde

La información inicial de Huella Verde estará compuesta por:

- Calificación sustentable.
- Materiales utilizados.
- Elaboración del producto.

Conceptualmente:

```text
Huella Verde
    |
    +---- Calificación sustentable
    |
    +---- Materiales
    |
    +---- Elaboración
```

---

## Calificación Sustentable

La calificación sustentable representa una evaluación resumida del nivel de sustentabilidad asociado al producto.

Se utilizará una escala numérica de `1 a 5`, donde un valor mayor representa una mejor evaluación sustentable.

Ejemplo:

```text
Producto
   |
   v
Huella Verde
   |
   v
Calificación sustentable
   |
   v
4.8
```

La propiedad podrá tener valor `null` cuando el producto todavía no cuente con una evaluación sustentable.

> **Pendiente de definición:** establecer el mecanismo definitivo mediante el cual EcoTienda calculará o asignará esta calificación.

---

## Materiales

La propiedad `materiales` contendrá una lista de los principales materiales utilizados en el producto.

Ejemplo:

```json
[
  "Algodón orgánico",
  "Tintes naturales"
]
```

Conceptualmente:

```text
Materiales
   |
   +---- Algodón orgánico
   |
   +---- Tintes naturales
```

Los materiales serán representados mediante:

```ts
string[]
```

Si todavía no existe información de materiales para el producto, se podrá retornar una lista vacía:

```json
[]
```

---

## Elaboración

La propiedad `elaboracion` proporcionará una descripción resumida del proceso de elaboración del producto cuando exista información disponible.

Ejemplo:

```text
Producto confeccionado utilizando algodón orgánico y procesos de bajo impacto ambiental.
```

Será representada mediante:

```ts
string | null
```

Su valor podrá ser `null` cuando todavía no exista información registrada sobre el proceso de elaboración.

---

## Modelo Backend

La información de Huella Verde se mantendrá separada del modelo principal `Producto`.

Conceptualmente:

```text
Producto
   |
   | id
   |
   v
HuellaVerde
   |
   +---- productoId
   +---- calificacionSustentable
   +---- materiales
   +---- elaboracion
```

Una representación conceptual sería:

```ts
export class HuellaVerde {
  productoId: number;
  calificacionSustentable: number | null;
  materiales: string[];
  elaboracion: string | null;
}
```

La propiedad `productoId` permitirá asociar la información de Huella Verde con un producto específico.

---

## Flujo Backend

El flujo general de la funcionalidad será:

```text
Frontend / Mobile
       |
       | GET /productos/:productoId/huella-verde
       v
ProductosController
       |
       v
ProductosService
       |
       +---- Buscar producto
       |
       +---- Verificar existencia
       |
       +---- Buscar Huella Verde
       |
       v
HuellaVerdeProductoDto
       |
       v
Frontend / Mobile
```

---

## Reglas de Negocio

La funcionalidad deberá considerar las siguientes reglas:

- La información de Huella Verde deberá estar asociada a un producto existente.
- El `productoId` deberá corresponder a un producto válido.
- Solo deberá entregarse información destinada a exposición pública.
- La información proporcionada deberá corresponder al producto consultado.
- Un producto podrá no disponer todavía de información completa de Huella Verde.
- La ausencia de información de Huella Verde no implica que el producto no exista.
- Si el producto existe pero no posee información de Huella Verde, se podrán devolver valores `null` y una lista vacía de materiales.
- Si el producto consultado no existe, el Backend deberá responder con un error `404 Not Found`.
- La calificación sustentable utilizará una escala numérica de `1` a `5`.

> **Pendiente de definición:** establecer quién será responsable de registrar, validar o actualizar la información de Huella Verde.

> **Pendiente de definición:** establecer el mecanismo definitivo para calcular o asignar la calificación sustentable.

---

## Respuestas HTTP

### Producto encontrado

```http
200 OK
```

Respuesta:

```text
HuellaVerdeProductoDto
```

### Producto inexistente

```http
404 Not Found
```

El Backend deberá indicar que el producto solicitado no existe.

---

## Relación con Detalle de Producto

La Huella Verde corresponde a información ampliada asociada a [[Detalle de Producto]].

Sin embargo, será obtenida mediante un endpoint independiente.

```text
Detalle de Producto
        |
        +-----------------------------+
        |                             |
        v                             v
Información principal           Huella Verde
                                      |
                                      +---- Calificación sustentable
                                      |
                                      +---- Materiales
                                      |
                                      +---- Elaboración
```

Esto permite mantener separado el detalle principal del producto de la información específica de sustentabilidad.

---

## Estado

| Elemento | Estado |
|---|---|
| Funcionalidad identificada | Definida |
| Asociación con producto | Definida |
| Materiales | Definidos |
| Elaboración | Definida |
| Calificación sustentable | Definida |
| Escala de calificación | Definida: `1 a 5` |
| Endpoint específico | Definido: `GET /productos/:productoId/huella-verde` |
| DTO específico | Definido: `HuellaVerdeProductoDto` |
| Modelo Backend | Definido: `HuellaVerde` |
| Comportamiento sin información registrada | Definido |
| Producto inexistente | Definido: `404 Not Found` |
| Método de cálculo de calificación | Pendiente de definición |
| Responsable de registrar o validar información | Pendiente de definición |