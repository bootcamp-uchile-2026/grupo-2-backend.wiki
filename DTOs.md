# DTOs

Esta página centraliza los Data Transfer Objects utilizados por la API Backend de EcoTienda.

Los DTO permiten definir de forma explícita la estructura de los datos que recibe y devuelve cada servicio, facilitando la integración entre Backend, Frontend y Mobile.

---

## DTOs de Productos

### ProductoResumenNuevosDto

DTO de salida utilizado para representar productos incorporados recientemente al catálogo de EcoTienda.

#### Utilizado por

`GET /productos/nuevos`

Página relacionada:

[[Novedades o Nuevos Productos]]

#### Tipo

DTO de salida.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del producto |
| `nombre` | string | Sí | Nombre del producto |
| `precio` | number | Sí | Precio normal del producto |
| `precioOferta` | number \| null | No | Precio con descuento cuando corresponda |
| `imagenUrl` | string | Sí | URL de la imagen principal del producto |

#### Representación conceptual en TypeScript

```typescript
export class ProductoResumenNuevosDto {
  id: number;
  nombre: string;
  precio: number;
  precioOferta: number | null;
  imagenUrl: string;
}
```

#### Ejemplo

```json
{
  "id": 103,
  "nombre": "Leche Entera 1 Litro",
  "precio": 1290,
  "precioOferta": null,
  "imagenUrl": "https://ejemplo.cl/imagenes/leche.jpg"
}
```

#### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoResumenNuevosDto[]
```

```
---
### ProductoFavoritoDto

DTO de salida utilizado para representar un producto almacenado en la lista de favoritos de un usuario de EcoTienda.

#### Utilizado por

`GET /favoritos`

Página relacionada:

[[Favoritos]]

#### Tipo

DTO de salida.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del producto |
| `marca` | string | Sí | Marca del producto |
| `nombreProducto` | string | Sí | Nombre del producto |
| `precio` | number | Sí | Precio actual del producto |
| `imagenUrl` | string | Sí | URL de la imagen del producto |

#### Representación conceptual en TypeScript

```typescript
export class ProductoFavoritoDto {
  id: number;
  marca: string;
  nombreProducto: string;
  precio: number;
  imagenUrl: string;
}

#### Ejemplo

```json
{
  "id": 103,
  "nombre": "Leche Entera 1 Litro",
  "precio": 1290,
  "precioOferta": null,
  "imagenUrl": "https://ejemplo.cl/imagenes/leche.jpg"
}
```

#### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoResumenNuevosDto[]
```

Ejemplo:

```json
[
  {
    "id": 103,
    "nombre": "Leche Entera 1 Litro",
    "precio": 1290,
    "precioOferta": null,
    "imagenUrl": "https://ejemplo.cl/imagenes/leche.jpg"
  }
]
```
---

### ProductoMasVendidoDto

DTO de salida utilizado para representar los productos más vendidos de EcoTienda.

#### Utilizado por

`GET /productos/mas-vendidos`

Página relacionada:

[[Productos más Populares]]

#### Tipo

DTO de salida.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del producto |
| `marca` | string | Sí | Marca del producto |
| `nombre` | string | Sí | Nombre del producto |
| `precio` | number | Sí | Precio actual del producto |
| `puntuacion` | number \| null | No | Puntuación o valoración promedio del producto |
| `imagenUrl` | string | Sí | URL de la imagen principal del producto |

#### Representación conceptual en TypeScript

```typescript
export class ProductoMasVendidoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  puntuacion: number | null;
  imagenUrl: string;
}
```

#### Ejemplo

```json
{
  "id": 25,
  "marca": "Totto",
  "nombre": "Maleta de Viaje Mediana Trip Negra",
  "precio": 62990,
  "puntuacion": 4.5,
  "imagenUrl": "https://ejemplo.cl/imagenes/maleta-trip-negra.jpg"
}
```

#### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoMasVendidoDto[]
```
---
### EmprendedorResumenDto

DTO de salida utilizado para representar de forma resumida la información pública de un emprendedor de EcoTienda.

#### Utilizado por

`GET /emprendedores?cantidad=4`

Página relacionada:

[[Nuestros Emprendedores]]

#### Tipo

DTO de salida.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del emprendedor |
| `nombre` | string | Sí | Nombre público del emprendedor |
| `descripcion` | string | Sí | Breve descripción del emprendedor o de su actividad |
| `imagenUrl` | string | Sí | URL de la imagen o fotografía del emprendedor |

#### Representación conceptual en TypeScript

```typescript
export class EmprendedorResumenDto {
  id: number;
  nombre: string;
  descripcion: string;
  imagenUrl: string;
}
```

#### Ejemplo

```json
{
  "id": 1,
  "nombre": "Nombre Apellido",
  "descripcion": "Emprendedora dedicada a la elaboración de productos sustentables.",
  "imagenUrl": "https://ejemplo.cl/imagenes/emprendedor-1.jpg"
}
```

#### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
EmprendedorResumenDto[]
```
---

### ProductoOfertaDto

DTO de salida utilizado para representar productos que poseen una oferta vigente en EcoTienda.

#### Utilizado por

`GET /productos/ofertas`

Página relacionada:

[[Carrusel de Ofertas]]

#### Tipo

DTO de salida.

#### Estructura

| Campo                 | Tipo    | Requerido | Descripción                                      |
| --------------------- | ------- | --------- | ------------------------------------------------ |
| `marca`               | string  | Sí        | Marca del producto                               |
| `nombreProducto`      | string  | Sí        | Nombre del producto                              |
| `destacado`           | boolean | Sí        | Indica si el producto se encuentra destacado     |
| `precioOriginal`      | number  | Sí        | Precio original del producto                     |
| `precioDescuento`     | number  | Sí        | Precio final del producto con descuento aplicado |
| `descuentoPorcentaje` | number  | Sí        | Porcentaje de descuento aplicado                 |
| `imagenUrl`           | string  | Sí        | URL de la imagen del producto                    |

#### Representación conceptual en TypeScript

```typescript
export class ProductoOfertaDto {
  marca: string;
  nombreProducto: string;
  destacado: boolean;
  precioOriginal: number;
  precioDescuento: number;
  descuentoPorcentaje: number;
  imagenUrl: string;
}
```

#### Ejemplo

```json
{
  "marca": "Totto",
  "nombreProducto": "Maleta de Viaje Mediana Trip Negra",
  "destacado": true,
  "precioOriginal": 62990,
  "precioDescuento": 28290,
  "descuentoPorcentaje": 55,
  "imagenUrl": "https://ejemplo.cl/imagenes/maleta-trip-negra.jpg"
}
```

#### Respuesta del servicio

El endpoint devuelve una lista de productos:

```typescript
ProductoOfertaDto[]
```

Ejemplo:

```json
[
  {
    "marca": "Totto",
    "nombreProducto": "Maleta de Viaje Mediana Trip Negra",
    "destacado": true,
    "precioOriginal": 62990,
    "precioDescuento": 28290,
    "descuentoPorcentaje": 55,
    "imagenUrl": "https://ejemplo.cl/imagenes/maleta-trip-negra.jpg"
  }
]
```

---

### ArticuloResumenDto

DTO de salida utilizado para representar de forma resumida un artículo publicado en el blog de EcoTienda.

#### Utilizado por

`GET /articulos?cantidad=3`

Página relacionada:

[[Artículos de nuestro Blog]]

#### Tipo

DTO de salida.

#### Estructura

| Campo       | Tipo   | Requerido | Descripción                                                     |
| ----------- | ------ | --------- | --------------------------------------------------------------- |
| `id`        | number | Sí        | Identificador único del artículo                                |
| `titulo`    | string | Sí        | Título del artículo                                             |
| `resumen`   | string | Sí        | Texto breve utilizado como vista previa                         |
| `imagenUrl` | string | Sí        | URL de la imagen asociada al artículo                           |
| `slug`      | string | Sí        | Identificador legible utilizado para acceder al detalle         |

#### Representación conceptual en TypeScript

```typescript
export class ArticuloResumenDto {
  id: number;
  titulo: string;
  resumen: string;
  imagenUrl: string;
  slug: string;
}
```

#### Ejemplo

```json
{
  "id": 15,
  "titulo": "Cómo reducir residuos en el hogar",
  "resumen": "Consejos prácticos para disminuir el uso de productos desechables.",
  "imagenUrl": "https://ejemplo.cl/imagenes/articulo-residuos.jpg",
  "slug": "como-reducir-residuos-en-el-hogar"
}
```

#### Respuesta del servicio

El endpoint devuelve una lista de artículos:

```typescript
ArticuloResumenDto[]
```

Ejemplo:

```json
[
  {
    "id": 15,
    "titulo": "Cómo reducir residuos en el hogar",
    "resumen": "Consejos prácticos para disminuir el uso de productos desechables.",
    "imagenUrl": "https://ejemplo.cl/imagenes/articulo-residuos.jpg",
    "slug": "como-reducir-residuos-en-el-hogar"
  }
]
```
### ProductoBusquedaDto

DTO de salida utilizado para representar los productos que coinciden con un término de búsqueda dentro del catálogo de EcoTienda.

#### Utilizado por

`GET /productos?buscar=termino`

Página relacionada:

[[Búsqueda de Productos]]

#### Tipo

DTO de salida.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del producto |
| `marca` | string | Sí | Marca del producto |
| `nombreProducto` | string | Sí | Nombre del producto |
| `precio` | number | Sí | Precio actual del producto |
| `imagenUrl` | string | Sí | URL de la imagen del producto |
| `disponible` | boolean | Sí | Indica si el producto se encuentra disponible para su visualización o compra |

#### Representación conceptual en TypeScript

```typescript
export class ProductoBusquedaDto {
  id: number;
  marca: string;
  nombreProducto: string;
  precio: number;
  imagenUrl: string;
  disponible: boolean;
}
```

#### Ejemplo

```json
{
  "id": 25,
  "marca": "EcoHome",
  "nombreProducto": "Bolsa Reutilizable de Algodón",
  "precio": 5990,
  "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg",
  "disponible": true
}
```

#### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoBusquedaDto[]
```

Ejemplo:

```json
[
  {
    "id": 25,
    "marca": "EcoHome",
    "nombreProducto": "Bolsa Reutilizable de Algodón",
    "precio": 5990,
    "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg",
    "disponible": true
  }
]
```
### `AgregarProductoCarritoDto`

```markdown
### AgregarProductoCarritoDto

DTO de entrada utilizado para agregar un producto al carrito de compras.

#### Utilizado por

`POST /carrito/items`

Página relacionada:

[[Carrito de Compras]]

#### Tipo

DTO de entrada.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | number | Sí | Identificador del producto que se desea agregar |
| `cantidad` | number | Sí | Cantidad de unidades solicitadas |

#### Representación conceptual en TypeScript

```typescript
export class AgregarProductoCarritoDto {
  productoId: number;
  cantidad: number;
}
### ActualizarCantidadCarritoDto

DTO de entrada utilizado para modificar la cantidad de un producto existente en el carrito.

#### Utilizado por

`PATCH /carrito/items/:productoId`

Página relacionada:

[[Carrito de Compras]]

#### Tipo

DTO de entrada.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | Sí | Nueva cantidad de unidades del producto |

#### Representación conceptual en TypeScript

```typescript
export class ActualizarCantidadCarritoDto {
  cantidad: number;
}
### CarritoResumenDto

DTO de salida utilizado para representar el estado actual del carrito de compras de un usuario.

#### Utilizado por

`GET /carrito`

Página relacionada:

[[Carrito de Compras]]

#### Tipo

DTO de salida.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `items` | CarritoItemDto[] | Sí | Productos incorporados al carrito |
| `cantidadItems` | number | Sí | Cantidad total de elementos del carrito |
| `total` | number | Sí | Valor total calculado del carrito |

#### Representación conceptual en TypeScript

```typescript
export class CarritoResumenDto {
  items: CarritoItemDto[];
  cantidadItems: number;
  total: number;
}