# Valoraciones de Producto

La funcionalidad **Valoraciones de Producto** permite mostrar las evaluaciones públicas asociadas a un producto disponible en EcoTienda.

Esta información será presentada dentro del detalle del producto y permitirá que Frontend y Mobile muestren los comentarios y puntuaciones realizados por otros usuarios.

Desde la perspectiva Backend, esta funcionalidad consiste en obtener las valoraciones públicas asociadas al producto consultado.

---

## Objetivo

Proporcionar a Frontend y Mobile las valoraciones públicas asociadas a un producto.

---

## Responsabilidad Backend

El Backend deberá:

- Identificar el producto consultado.
- Verificar que el producto exista.
- Consultar las valoraciones asociadas al producto.
- Entregar únicamente las valoraciones habilitadas para exposición pública.
- Entregar el autor público de la valoración.
- Entregar el comentario asociado.
- Entregar la puntuación asignada al producto.
- Manejar correctamente el caso en que un producto todavía no tenga valoraciones.

---

## Contrato de API

Las valoraciones serán obtenidas mediante un endpoint asociado a un producto.

### Endpoint

```http
GET /productos/:productoId/valoraciones
```

### Parámetro de ruta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | `number` | Sí | Identificador único del producto cuyas valoraciones se desean consultar. |

### Respuesta

El endpoint devolverá una lista:

```text
ValoracionDetalleDto[]
```

La definición general de los endpoints deberá mantenerse centralizada en [[Endpoints]].

La definición de los DTO deberá mantenerse centralizada en [[DTOs]].

---

## DTO asociado

Cada valoración será representada mediante:

```text
ValoracionDetalleDto
```

Conceptualmente:

```ts
export class ValoracionDetalleDto {
  id: number;
  autor: string;
  comentario: string;
  puntuacion: number;
}
```

El endpoint devolverá:

```ts
ValoracionDetalleDto[]
```

---

## Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | `number` | Sí | Identificador único de la valoración. |
| `autor` | `string` | Sí | Nombre público del autor de la valoración. |
| `comentario` | `string` | Sí | Comentario realizado sobre el producto. |
| `puntuacion` | `number` | Sí | Puntuación otorgada al producto en una escala de 1 a 5. |

---

## Ejemplo de respuesta

```json
[
  {
    "id": 1,
    "autor": "María",
    "comentario": "Muy buen producto y excelente calidad.",
    "puntuacion": 5
  },
  {
    "id": 2,
    "autor": "Carlos",
    "comentario": "Buena calidad y materiales.",
    "puntuacion": 4
  }
]
```

---

## Producto sin valoraciones

Si el producto existe pero todavía no posee valoraciones públicas, el Backend deberá responder con una lista vacía:

```json
[]
```

La ausencia de valoraciones no significa que el producto no exista.

---

## Puntuación

Cada valoración utilizará una escala numérica de:

```text
1 a 5
```

donde:

```text
1 → Evaluación mínima
2
3
4
5 → Evaluación máxima
```

La puntuación será representada mediante:

```ts
puntuacion: number;
```

---

## Comentario

Cada valoración contendrá un comentario asociado al producto.

Ejemplo:

```text
Muy buen producto y excelente calidad.
```

La propiedad será representada mediante:

```ts
comentario: string;
```

---

## Autor

Cada valoración deberá identificar al autor mediante un nombre destinado a exposición pública.

Ejemplo:

```json
{
  "autor": "María"
}
```

La API no deberá exponer información privada del usuario.

---

## Modelo Backend

Las valoraciones se mantendrán separadas del modelo principal `Producto`.

Conceptualmente:

```text
Producto
   |
   | id
   |
   v
Valoracion
   |
   +---- id
   +---- productoId
   +---- autor
   +---- comentario
   +---- puntuacion
   +---- publicada
```

Una representación conceptual será:

```ts
export class Valoracion {
  id: number;
  productoId: number;
  autor: string;
  comentario: string;
  puntuacion: number;
  publicada: boolean;
}
```

La propiedad:

```ts
productoId: number;
```

permitirá asociar cada valoración con un producto específico.

La propiedad:

```ts
publicada: boolean;
```

permitirá determinar si la valoración puede ser mostrada públicamente.

---

## Relación con Producto

Un producto podrá tener múltiples valoraciones.

Conceptualmente:

```text
Producto
   |
   | id = 1
   |
   +---- Valoración 1 → productoId = 1
   |
   +---- Valoración 2 → productoId = 1
   |
   +---- Valoración 3 → productoId = 1
```

La relación será:

```text
Producto 1 -------- N Valoraciones
```

Cada valoración pertenecerá a un único producto mediante `productoId`.

---

## Valoraciones Públicas

Solo deberán entregarse valoraciones cuya propiedad:

```ts
publicada
```

sea:

```ts
true
```

Ejemplo conceptual:

```text
Valoraciones del producto
        |
        +---- Valoración 1
        |       publicada: true
        |       ↓
        |     mostrar
        |
        +---- Valoración 2
        |       publicada: true
        |       ↓
        |     mostrar
        |
        +---- Valoración 3
                publicada: false
                ↓
              no mostrar
```

---

## Flujo Backend

El flujo general será:

```text
Frontend / Mobile
       |
       | GET /productos/:productoId/valoraciones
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
       +---- Buscar valoraciones
       |
       +---- Filtrar por productoId
       |
       +---- Filtrar valoraciones públicas
       |
       +---- Transformar a DTO
       |
       v
ValoracionDetalleDto[]
       |
       v
Frontend / Mobile
```

---

## Reglas de Negocio

La funcionalidad deberá considerar las siguientes reglas:

- Cada valoración deberá estar asociada a un producto existente.
- El `productoId` deberá corresponder a un producto válido.
- Cada valoración pertenecerá a un único producto.
- Un producto podrá tener múltiples valoraciones.
- La puntuación utilizará una escala numérica de `1` a `5`.
- Solo deberán exponerse valoraciones cuya propiedad `publicada` sea `true`.
- No deberán exponerse datos privados del autor.
- Un producto podrá existir sin tener valoraciones.
- Si el producto existe pero no posee valoraciones públicas, el Backend deberá devolver `[]`.
- Si el producto consultado no existe, el Backend deberá responder con `404 Not Found`.

---

## Respuestas HTTP

### Producto encontrado con valoraciones

```http
200 OK
```

Respuesta:

```text
ValoracionDetalleDto[]
```

### Producto encontrado sin valoraciones

```http
200 OK
```

Respuesta:

```json
[]
```

### Producto inexistente

```http
404 Not Found
```

El Backend deberá indicar que el producto solicitado no existe.

---

## Relación con Detalle de Producto

Las valoraciones corresponden a información ampliada asociada a [[Detalle de Producto]].

```text
Detalle de Producto
        |
        +------------------------------+
        |                              |
        v                              v
Información principal            Valoraciones
                                      |
                                      +---- Autor
                                      |
                                      +---- Comentario
                                      |
                                      +---- Puntuación
```

Las valoraciones serán obtenidas mediante un endpoint independiente.

---

## Registro de nuevas valoraciones

En esta primera implementación se desarrollará únicamente la **consulta de valoraciones públicas**.

La creación de nuevas valoraciones será definida posteriormente.

> **Pendiente de definición:** establecer si solamente los compradores que hayan adquirido el producto podrán realizar una valoración.

> **Pendiente de definición:** establecer el mecanismo de autenticación necesario para registrar una valoración.

> **Pendiente de definición:** establecer si las nuevas valoraciones deberán pasar por un proceso de moderación antes de ser publicadas.

> **Pendiente de definición:** establecer si un usuario podrá realizar más de una valoración sobre el mismo producto.

Por lo tanto, todavía no se define un endpoint `POST` para esta funcionalidad.

---

## Posibles ampliaciones futuras

En una etapa posterior se podrá ampliar la respuesta para incluir información resumida como:

- Puntuación promedio.
- Cantidad total de valoraciones.
- Distribución de puntuaciones.
- Fecha de publicación.
- Identificación del usuario autenticado.
- Información sobre compra verificada.

Estas funcionalidades no forman parte del contrato actual.

---

## Estado

| Elemento | Estado |
|---|---|
| Funcionalidad identificada | Definida |
| Asociación con producto | Definida |
| Endpoint de consulta | Definido: `GET /productos/:productoId/valoraciones` |
| DTO específico | Definido: `ValoracionDetalleDto` |
| Respuesta | Definida: `ValoracionDetalleDto[]` |
| Modelo Backend | Definido: `Valoracion` |
| Relación Producto–Valoración | Definida: `1:N` |
| Escala de puntuación | Definida: `1 a 5` |
| Exposición de valoraciones públicas | Definida |
| Producto sin valoraciones | Definido: `[]` |
| Producto inexistente | Definido: `404 Not Found` |
| Puntuación promedio | No incluida en la versión actual |
| Total de valoraciones | No incluido en la versión actual |
| Endpoint para crear valoración | Pendiente de definición |
| Autenticación para valorar | Pendiente de definición |
| Moderación de nuevas valoraciones | Pendiente de definición |
| Restricción por compra realizada | Pendiente de definición |