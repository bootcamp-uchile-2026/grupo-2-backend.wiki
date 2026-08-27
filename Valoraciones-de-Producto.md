# Valoraciones de Producto

La funcionalidad **Valoraciones de Producto** permite mostrar las evaluaciones realizadas sobre un producto disponible en EcoTienda.

Esta información será presentada dentro del detalle del producto y permitirá que Frontend y Mobile comuniquen al comprador la puntuación promedio del producto y los comentarios públicos realizados por otros usuarios.

Desde la perspectiva Backend, esta funcionalidad consiste en proporcionar las valoraciones públicas asociadas al producto consultado.

---

## Objetivo

Proporcionar a Frontend y Mobile información sobre la evaluación de un producto mediante una puntuación promedio y las valoraciones públicas asociadas.

---

## Responsabilidad Backend

El Backend deberá:

- Identificar el producto consultado.
- Verificar que el producto exista.
- Consultar las valoraciones asociadas al producto.
- Entregar únicamente valoraciones habilitadas para exposición pública.
- Calcular la puntuación promedio del producto.
- Informar la cantidad total de valoraciones públicas.
- Entregar los comentarios públicos asociados al producto.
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

El endpoint devolverá:

```text
ValoracionesProductoDto
```

La definición general de los endpoints deberá mantenerse centralizada en [[Endpoints]].

La definición de los DTO deberá mantenerse centralizada en [[DTOs]].

---

## DTO asociados

Para representar la respuesta se utilizarán dos DTO.

### ValoracionDetalleDto

Representa una valoración individual de un producto.

Conceptualmente:

```ts
export class ValoracionDetalleDto {
  id: number;
  autor: string;
  comentario: string;
  puntuacion: number;
}
```

### ValoracionesProductoDto

Representa el resumen general de las valoraciones de un producto.

Conceptualmente:

```ts
export class ValoracionesProductoDto {
  puntuacionPromedio: number | null;
  totalValoraciones: number;
  valoraciones: ValoracionDetalleDto[];
}
```

---

## Ejemplo de respuesta

```json
{
  "puntuacionPromedio": 4.5,
  "totalValoraciones": 2,
  "valoraciones": [
    {
      "id": 1,
      "autor": "María",
      "comentario": "Muy buen producto y excelente calidad.",
      "puntuacion": 5
    },
    {
      "id": 2,
      "autor": "Carlos",
      "comentario": "Cómodo y los materiales se sienten de buena calidad.",
      "puntuacion": 4
    }
  ]
}
```

---

## Producto sin valoraciones

Si el producto existe pero todavía no posee valoraciones públicas, el Backend deberá responder:

```json
{
  "puntuacionPromedio": null,
  "totalValoraciones": 0,
  "valoraciones": []
}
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

La propiedad:

```ts
puntuacion: number;
```

representará la puntuación asignada por el usuario en una valoración individual.

---

## Puntuación Promedio

La puntuación general del producto será calculada utilizando las valoraciones públicas disponibles.

Conceptualmente:

```text
Valoración 1 → 5
Valoración 2 → 4
                  |
                  v
             Promedio
                  |
                  v
                 4.5
```

La propiedad será:

```ts
puntuacionPromedio: number | null;
```

Si el producto todavía no posee valoraciones públicas, su valor será:

```ts
null
```

---

## Total de Valoraciones

La respuesta deberá indicar la cantidad total de valoraciones públicas asociadas al producto.

Ejemplo:

```json
{
  "totalValoraciones": 2
}
```

Esta cantidad deberá considerar solamente las valoraciones habilitadas para exposición pública.

---

## Comentarios

Cada valoración podrá contener un comentario realizado por el usuario.

Ejemplo:

```text
Muy buen producto y excelente calidad.
```

El comentario será entregado mediante:

```ts
comentario: string;
```

---

## Autor

Cada valoración pública deberá identificar al autor mediante un nombre destinado a exposición pública.

Ejemplo:

```json
{
  "autor": "María"
}
```

La información expuesta no deberá incluir datos privados del usuario.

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

permitirá asociar cada valoración con un producto.

La propiedad:

```ts
publicada: boolean;
```

permitirá determinar si la valoración puede ser mostrada públicamente.

---

## Valoraciones Públicas

Solo se entregarán valoraciones cuya propiedad:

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
        +---- Valoración 1 → publicada: true  → se muestra
        |
        +---- Valoración 2 → publicada: true  → se muestra
        |
        +---- Valoración 3 → publicada: false → no se muestra
```

La puntuación promedio también deberá calcularse utilizando únicamente las valoraciones públicas.

---

## Flujo Backend

El flujo general de la funcionalidad será:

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
       +---- Filtrar valoraciones públicas
       |
       +---- Calcular promedio
       |
       +---- Construir DTO
       |
       v
ValoracionesProductoDto
       |
       v
Frontend / Mobile
```

---

## Reglas de Negocio

La funcionalidad deberá considerar las siguientes reglas:

- Las valoraciones deberán estar asociadas a un producto existente.
- El `productoId` deberá corresponder a un producto válido.
- La puntuación de una valoración utilizará una escala de `1` a `5`.
- Solo deberán exponerse públicamente las valoraciones habilitadas.
- La puntuación promedio deberá calcularse únicamente con valoraciones públicas.
- El total de valoraciones deberá considerar únicamente las valoraciones públicas.
- Un producto podrá existir sin tener valoraciones.
- Si el producto existe pero no posee valoraciones públicas, deberá entregarse una lista vacía.
- Si no existen valoraciones públicas, `puntuacionPromedio` deberá ser `null`.
- Si el producto consultado no existe, el Backend deberá responder con `404 Not Found`.
- No deberán exponerse datos privados del autor de una valoración.

---

## Respuestas HTTP

### Producto encontrado con valoraciones

```http
200 OK
```

Respuesta:

```text
ValoracionesProductoDto
```

### Producto encontrado sin valoraciones

```http
200 OK
```

Ejemplo:

```json
{
  "puntuacionPromedio": null,
  "totalValoraciones": 0,
  "valoraciones": []
}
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
        +-------------------------------+
        |                               |
        v                               v
Información principal             Valoraciones
                                       |
                                       +---- Puntuación promedio
                                       |
                                       +---- Total de valoraciones
                                       |
                                       +---- Comentarios
```

Las valoraciones serán obtenidas mediante un endpoint independiente.

---

## Registro de nuevas valoraciones

En esta primera implementación se definirá únicamente la consulta de valoraciones públicas.

La creación de nuevas valoraciones será definida posteriormente.

> **Pendiente de definición:** establecer si solamente los compradores que hayan adquirido el producto podrán realizar una valoración.

> **Pendiente de definición:** establecer el mecanismo de autenticación necesario para registrar una valoración.

> **Pendiente de definición:** establecer si las nuevas valoraciones deberán pasar por un proceso de moderación antes de ser publicadas.

> **Pendiente de definición:** establecer si un usuario podrá realizar más de una valoración sobre el mismo producto.

Por lo tanto, todavía no se define un endpoint `POST` para esta funcionalidad.

---

## Estado

| Elemento | Estado |
|---|---|
| Funcionalidad identificada | Definida |
| Asociación con producto | Definida |
| Endpoint de consulta | Definido: `GET /productos/:productoId/valoraciones` |
| DTO de valoración individual | Definido: `ValoracionDetalleDto` |
| DTO de respuesta | Definido: `ValoracionesProductoDto` |
| Modelo Backend | Definido: `Valoracion` |
| Escala de puntuación | Definida: `1 a 5` |
| Puntuación promedio | Definida |
| Total de valoraciones | Definido |
| Exposición de valoraciones públicas | Definida |
| Producto sin valoraciones | Definido |
| Producto inexistente | Definido: `404 Not Found` |
| Endpoint para crear valoración | Pendiente de definición |
| Autenticación para valorar | Pendiente de definición |
| Moderación de valoraciones | Pendiente de definición |
| Restricción por compra realizada | Pendiente de definición |