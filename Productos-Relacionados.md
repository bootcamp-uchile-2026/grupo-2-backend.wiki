# Productos Relacionados

La funcionalidad **Productos Relacionados** permite mostrar una selección de productos vinculados al producto que el comprador está consultando.

Esta información podrá ser presentada dentro del detalle del producto para facilitar el descubrimiento de otros productos que puedan ser de interés.

Desde la perspectiva Backend, esta funcionalidad consiste en identificar y proporcionar productos relacionados con el producto consultado.

---

## Objetivo

Proporcionar a Frontend y Mobile una selección de productos relacionados con el producto que se está visualizando.

---

## Responsabilidad Backend

El Backend deberá:

- Identificar el producto consultado.
- Verificar que el producto exista.
- Buscar otros productos pertenecientes a la misma subcategoría.
- Evitar incluir el mismo producto que se está consultando.
- Ordenar los productos relacionados según sus ventas.
- Limitar la cantidad de resultados solicitados.
- Entregar únicamente la información necesaria para representar los productos relacionados.

---

## Contrato de API

Los productos relacionados serán obtenidos mediante un endpoint asociado a un producto.

### Endpoint

```http
GET /productos/:productoId/relacionados?cantidad=4
```

### Parámetro de ruta

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | `number` | Sí | Identificador único del producto para el cual se desean obtener productos relacionados. |

### Parámetro Query

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | `number` | Sí | Cantidad máxima de productos relacionados que se desea obtener. |

### Respuesta

El endpoint devolverá una lista:

```text
ProductoRelacionadoDto[]
```

La definición general de los endpoints deberá mantenerse centralizada en [[Endpoints]].

La definición de los DTO deberá mantenerse centralizada en [[DTOs]].

---

## DTO asociado

Cada producto relacionado será representado mediante:

```text
ProductoRelacionadoDto
```

Conceptualmente:

```ts
export class ProductoRelacionadoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

El endpoint devolverá:

```ts
ProductoRelacionadoDto[]
```

---

## Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | `number` | Sí | Identificador único del producto. |
| `marca` | `string` | Sí | Marca del producto. |
| `nombre` | `string` | Sí | Nombre del producto. |
| `precio` | `number` | Sí | Precio actual del producto. |
| `imagenUrl` | `string` | Sí | URL de la imagen principal del producto. |

---

## Ejemplo de respuesta

```json
[
  {
    "id": 2,
    "marca": "EcoWear",
    "nombre": "Polera orgánica",
    "precio": 15990,
    "imagenUrl": "https://ejemplo.cl/productos/polera-organica.jpg"
  }
]
```

---

## Criterio de Relación

En esta primera implementación, dos productos serán considerados relacionados cuando pertenezcan a la misma subcategoría.

La relación se determinará mediante:

```ts
subcategoriaId
```

Conceptualmente:

```text
Producto consultado
        |
        | subcategoriaId = 1
        v
Buscar otros productos
        |
        | subcategoriaId = 1
        v
Productos relacionados
```

Por ejemplo:

```text
Producto 1
subcategoriaId = 1
        |
        +---- Producto 2
        |     subcategoriaId = 1
        |
        +---- Producto 3
              subcategoriaId = 2
              ↓
         No relacionado
```

El producto consultado deberá excluirse de los resultados.

---

## Orden de los Productos Relacionados

Los productos relacionados serán ordenados según:

```ts
ventasUltimoMes
```

de mayor a menor.

Conceptualmente:

```text
Producto A → 50 ventas
Producto B → 35 ventas
Producto C → 20 ventas
```

El orden será:

```text
Producto A
Producto B
Producto C
```

Esto permitirá mostrar primero los productos relacionados con mayor nivel de ventas.

---

## Cantidad de Resultados

La cantidad máxima de productos relacionados será indicada mediante el parámetro:

```text
cantidad
```

Ejemplo:

```http
GET /productos/1/relacionados?cantidad=4
```

Si existen más de cuatro productos relacionados, el Backend devolverá solamente los primeros cuatro después de aplicar el criterio de ordenamiento.

---

## Resultado sin Productos Relacionados

Si el producto existe pero no se encuentran otros productos pertenecientes a la misma subcategoría, el Backend deberá devolver una lista vacía:

```json
[]
```

La ausencia de productos relacionados no significa que el producto consultado no exista.

---

## Relación con Producto

Los productos relacionados se obtendrán utilizando la propiedad:

```ts
subcategoriaId: number;
```

existente en el modelo `Producto`.

No será necesario crear un modelo adicional para representar esta relación.

Conceptualmente:

```text
Producto
   |
   +---- id
   |
   +---- subcategoriaId
              |
              v
       buscar productos
       con el mismo
       subcategoriaId
```

---

## Flujo Backend

El flujo general será:

```text
Frontend / Mobile
       |
       | GET /productos/:productoId/relacionados?cantidad=4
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
       +---- Buscar misma subcategoría
       |
       +---- Excluir producto consultado
       |
       +---- Ordenar por ventas
       |
       +---- Limitar cantidad
       |
       +---- Transformar a DTO
       |
       v
ProductoRelacionadoDto[]
       |
       v
Frontend / Mobile
```

---

## Reglas de Negocio

La funcionalidad deberá considerar las siguientes reglas:

- El producto consultado deberá existir.
- Los productos relacionados deberán existir en el catálogo.
- Los productos relacionados deberán pertenecer a la misma subcategoría que el producto consultado.
- El producto consultado no deberá aparecer dentro de sus propios productos relacionados.
- Los productos relacionados serán ordenados según `ventasUltimoMes`, de mayor a menor.
- La cantidad de resultados estará determinada por el parámetro `cantidad`.
- Si no existen productos relacionados, el Backend deberá devolver `[]`.
- Si el producto consultado no existe, el Backend deberá responder con `404 Not Found`.

---

## Respuestas HTTP

### Producto encontrado con productos relacionados

```http
200 OK
```

Respuesta:

```text
ProductoRelacionadoDto[]
```

### Producto encontrado sin productos relacionados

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

Los productos relacionados corresponden a información ampliada asociada a [[Detalle de Producto]].

```text
Detalle de Producto
        |
        +-------------------------------+
        |                               |
        v                               v
Información principal        Productos Relacionados
                                      |
                                      +---- Producto 1
                                      |
                                      +---- Producto 2
                                      |
                                      +---- Producto 3
```

Los productos relacionados serán obtenidos mediante un endpoint independiente.

---

## Posibles ampliaciones futuras

En una etapa posterior podrán utilizarse criterios adicionales para determinar productos relacionados, por ejemplo:

- Misma categoría.
- Productos del mismo emprendedor.
- Productos complementarios.
- Productos con características similares.
- Historial de compras de los usuarios.
- Recomendaciones personalizadas.

Estas funcionalidades no forman parte del contrato actual.

---

## Estado

| Elemento | Estado |
|---|---|
| Funcionalidad identificada | Definida |
| Asociación con producto | Definida |
| Criterio de relación | Definido: misma subcategoría |
| Exclusión del producto consultado | Definida |
| Criterio de ordenamiento | Definido: `ventasUltimoMes` |
| Cantidad de resultados | Definida mediante `cantidad` |
| Endpoint específico | Definido: `GET /productos/:productoId/relacionados?cantidad={n}` |
| DTO específico | Definido: `ProductoRelacionadoDto` |
| Resultado sin relacionados | Definido: `[]` |
| Producto inexistente | Definido: `404 Not Found` |
| Criterios avanzados de recomendación | Posible ampliación futura |