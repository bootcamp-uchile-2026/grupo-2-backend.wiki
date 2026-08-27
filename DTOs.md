# DTOs

Esta página centraliza los Data Transfer Objects utilizados por la API Backend de EcoTienda.

Los DTO permiten definir de forma explícita la estructura de los datos que recibe y devuelve cada servicio, facilitando la integración entre Backend, Frontend y Mobile.

---

# DTOs de Productos

## ProductoResumenNuevosDto

DTO de salida utilizado para representar productos incorporados recientemente al catálogo de EcoTienda.

### Utilizado por

`GET /productos/nuevos`

Página relacionada:

[[Novedades o Nuevos Productos]]

### Tipo

DTO de salida.

### Estructura

| Campo          | Tipo           | Requerido            | Descripción                                                                      |
| -------------- | -------------- | -------------------- | -------------------------------------------------------------------------------- |
| `id`           | number         | Sí                   | Identificador único del producto                                                 |
| `nombre`       | string         | Sí                   | Nombre del producto                                                              |
| `precio`       | number         | Sí                   | Precio normal del producto                                                       |
| `precioOferta` | number \| null | Sí, puede ser `null` | Precio con descuento cuando corresponda. Si no existe oferta, su valor es `null` |
| `imagenUrl`    | string         | Sí                   | URL de la imagen principal del producto                                          |

### Representación conceptual en TypeScript

```typescript
export class ProductoResumenNuevosDto {
  id: number;
  nombre: string;
  precio: number;
  precioOferta: number | null;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 103,
  "nombre": "Bolsa Reutilizable de Algodón",
  "precio": 5990,
  "precioOferta": null,
  "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoResumenNuevosDto[]
```

---

## ProductoMasVendidoDto

DTO de salida utilizado para representar los productos más vendidos de EcoTienda.

### Utilizado por

`GET /productos/mas-vendidos`

Página relacionada:

[[Productos más Populares]]

### Tipo

DTO de salida.

### Estructura

| Campo        | Tipo           | Requerido            | Descripción                                                                                    |
| ------------ | -------------- | -------------------- | ---------------------------------------------------------------------------------------------- |
| `id`         | number         | Sí                   | Identificador único del producto                                                               |
| `marca`      | string         | Sí                   | Marca del producto                                                                             |
| `nombre`     | string         | Sí                   | Nombre del producto                                                                            |
| `precio`     | number         | Sí                   | Precio actual del producto                                                                     |
| `puntuacion` | number \| null | Sí, puede ser `null` | Puntuación o valoración promedio del producto. Puede ser `null` si todavía no posee valoración |
| `imagenUrl`  | string         | Sí                   | URL de la imagen principal del producto                                                        |

### Representación conceptual en TypeScript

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

### Ejemplo

```json
{
  "id": 25,
  "marca": "EcoWear",
  "nombre": "Polera de Algodón Orgánico",
  "precio": 12990,
  "puntuacion": 4.5,
  "imagenUrl": "https://ejemplo.cl/imagenes/productos/polera.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoMasVendidoDto[]
```

---

## ProductoOfertaDto

DTO de salida utilizado para representar productos que poseen una oferta vigente en EcoTienda.

### Utilizado por

`GET /productos/ofertas`

Página relacionada:

[[Carrusel de Ofertas]]

### Tipo

DTO de salida.

### Estructura

| Campo                 | Tipo   | Requerido | Descripción                                    |
| --------------------- | ------ | --------- | ---------------------------------------------- |
| `id`                  | number | Sí        | Identificador único del producto               |
| `marca`               | string | Sí        | Marca del producto                             |
| `nombre`              | string | Sí        | Nombre del producto                            |
| `precioOriginal`      | number | Sí        | Precio normal del producto antes del descuento |
| `precioDescuento`     | number | Sí        | Precio final con descuento aplicado            |
| `descuentoPorcentaje` | number | Sí        | Porcentaje de descuento aplicado               |
| `imagenUrl`           | string | Sí        | URL de la imagen principal del producto        |

### Representación conceptual en TypeScript

```typescript
export class ProductoOfertaDto {
  id: number;
  marca: string;
  nombre: string;
  precioOriginal: number;
  precioDescuento: number;
  descuentoPorcentaje: number;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 1,
  "marca": "EcoWear",
  "nombre": "Polera de algodón",
  "precioOriginal": 12990,
  "precioDescuento": 9990,
  "descuentoPorcentaje": 23,
  "imagenUrl": "https://ejemplo.cl/imagenes/productos/polera.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoOfertaDto[]
```

---

## ProductoBusquedaDto

DTO de salida utilizado para representar productos encontrados mediante una búsqueda en el catálogo de EcoTienda.

### Utilizado por

`GET /productos`

Página relacionada:

[[Búsqueda de Productos]]

### Tipo

DTO de salida.

### Estructura

| Campo       | Tipo   | Requerido | Descripción                             |
| ----------- | ------ | --------- | --------------------------------------- |
| `id`        | number | Sí        | Identificador único del producto        |
| `marca`     | string | Sí        | Marca del producto                      |
| `nombre`    | string | Sí        | Nombre del producto                     |
| `precio`    | number | Sí        | Precio actual del producto              |
| `imagenUrl` | string | Sí        | URL de la imagen principal del producto |

### Representación conceptual en TypeScript

```typescript
export class ProductoBusquedaDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 25,
  "marca": "EcoHome",
  "nombre": "Bolsa Reutilizable de Algodón",
  "precio": 5990,
  "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoBusquedaDto[]
```

---

## ProductoFavoritoDto

DTO de salida utilizado para representar un producto guardado en la lista de favoritos del comprador.

### Utilizado por

`GET /favoritos`

Página relacionada:

[[Favoritos]]

### Tipo

DTO de salida.

### Estructura

| Campo       | Tipo   | Requerido | Descripción                             |
| ----------- | ------ | --------- | --------------------------------------- |
| `id`        | number | Sí        | Identificador único del producto        |
| `marca`     | string | Sí        | Marca del producto                      |
| `nombre`    | string | Sí        | Nombre del producto                     |
| `precio`    | number | Sí        | Precio actual del producto              |
| `imagenUrl` | string | Sí        | URL de la imagen principal del producto |

### Representación conceptual en TypeScript

```typescript
export class ProductoFavoritoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 25,
  "marca": "EcoHome",
  "nombre": "Bolsa Reutilizable de Algodón",
  "precio": 5990,
  "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoFavoritoDto[]
```

---

## ProductoDetalleDto

DTO de salida utilizado para representar la información principal de un producto en su vista de detalle.

### Utilizado por

`GET /productos/:productoId`

Página relacionada:

[[Detalle de Producto]]

### Tipo

DTO de salida.

### Estructura

| Campo         | Tipo     | Requerido | Descripción                            |
| ------------- | -------- | --------- | -------------------------------------- |
| `id`          | number   | Sí        | Identificador único del producto       |
| `nombre`      | string   | Sí        | Nombre del producto                    |
| `precio`      | number   | Sí        | Precio actual del producto             |
| `descripcion` | string   | Sí        | Descripción del producto               |
| `imagenes`    | string[] | Sí        | Imágenes asociadas al producto         |
| `colores`     | string[] | No        | Colores disponibles cuando corresponda |
| `tallas`      | string[] | No        | Tallas disponibles cuando corresponda  |

### Representación conceptual en TypeScript

```typescript
export class ProductoDetalleDto {
  id: number;
  nombre: string;
  precio: number;
  descripcion: string;
  imagenes: string[];
  colores?: string[];
  tallas?: string[];
}
```

### Ejemplo

```json
{
  "id": 25,
  "nombre": "Polera Sustentable",
  "precio": 18990,
  "descripcion": "Polera confeccionada con materiales de origen sustentable.",
  "imagenes": [
    "https://ejemplo.cl/imagenes/polera-1.jpg",
    "https://ejemplo.cl/imagenes/polera-2.jpg"
  ],
  "colores": [
    "Negro",
    "Blanco"
  ],
  "tallas": [
    "S",
    "M",
    "L"
  ]
}
```

### Respuesta del servicio

El endpoint devuelve un producto:

```typescript
ProductoDetalleDto
```

---

## HuellaVerdeProductoDto

DTO de salida utilizado para representar la información de sustentabilidad asociada a un producto de EcoTienda.

### Utilizado por

`GET /productos/:productoId/huella-verde`

Página relacionada:

[[Huella Verde del Producto]]

### Tipo

DTO de salida.

### Estructura

| Campo                     | Tipo           | Requerido            | Descripción                                                   |
| ------------------------- | -------------- | -------------------- | ------------------------------------------------------------- |
| `calificacionSustentable` | number \| null | Sí, puede ser `null` | Calificación sustentable del producto en una escala de 1 a 5  |
| `materiales`              | string[]       | Sí                   | Lista de materiales utilizados en la elaboración del producto |
| `elaboracion`             | string \| null | Sí, puede ser `null` | Descripción resumida del proceso de elaboración del producto  |

### Representación conceptual en TypeScript

```typescript
export class HuellaVerdeProductoDto {
  calificacionSustentable: number | null;
  materiales: string[];
  elaboracion: string | null;
}
```

### Ejemplo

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

### Respuesta del servicio

El endpoint devuelve:

```typescript
HuellaVerdeProductoDto
```

Si el producto existe pero todavía no posee información completa de Huella Verde, podrá devolver:

```json
{
  "calificacionSustentable": null,
  "materiales": [],
  "elaboracion": null
}
```

---

## ValoracionDetalleDto

DTO de salida utilizado para representar una valoración pública asociada a un producto de EcoTienda.

### Utilizado por

`GET /productos/:productoId/valoraciones`

Página relacionada:

[[Valoraciones de Producto]]

### Tipo

DTO de salida.

### Estructura

| Campo        | Tipo   | Requerido | Descripción                                            |
| ------------ | ------ | --------- | ------------------------------------------------------ |
| `id`         | number | Sí        | Identificador único de la valoración                   |
| `autor`      | string | Sí        | Nombre público del autor de la valoración              |
| `comentario` | string | Sí        | Comentario realizado sobre el producto                 |
| `puntuacion` | number | Sí        | Puntuación otorgada al producto en una escala de 1 a 5 |

### Representación conceptual en TypeScript

```typescript
export class ValoracionDetalleDto {
  id: number;
  autor: string;
  comentario: string;
  puntuacion: number;
}
```

### Ejemplo

```json
{
  "id": 1,
  "autor": "María",
  "comentario": "Muy buen producto y excelente calidad.",
  "puntuacion": 5
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ValoracionDetalleDto[]
```

Si el producto existe pero no posee valoraciones públicas, devuelve:

```json
[]
```

---

## ProductoRelacionadoDto

DTO de salida utilizado para representar productos relacionados con el producto que se encuentra consultando el comprador.

### Utilizado por

`GET /productos/:productoId/relacionados`

Página relacionada:

[[Productos Relacionados]]

### Tipo

DTO de salida.

### Estructura

| Campo       | Tipo   | Requerido | Descripción                             |
| ----------- | ------ | --------- | --------------------------------------- |
| `id`        | number | Sí        | Identificador único del producto        |
| `marca`     | string | Sí        | Marca del producto                      |
| `nombre`    | string | Sí        | Nombre del producto                     |
| `precio`    | number | Sí        | Precio actual del producto              |
| `imagenUrl` | string | Sí        | URL de la imagen principal del producto |

### Representación conceptual en TypeScript

```typescript
export class ProductoRelacionadoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 2,
  "marca": "EcoWear",
  "nombre": "Polera orgánica",
  "precio": 15990,
  "imagenUrl": "https://ejemplo.cl/productos/polera-organica.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoRelacionadoDto[]
```

Si el producto existe pero no posee productos relacionados, devuelve:

```json
[]
```

---

# DTOs de Sub Categorías

## SubCategoriaDto

DTO de salida utilizado para representar las subcategorías disponibles dentro de una categoría del catálogo de EcoTienda.

### Utilizado por

`GET /categorias/{categoriaId}/subcategorias`

Página relacionada:

[[Subcategorías Existentes]]

### Tipo

DTO de salida.

### Estructura

| Campo       | Tipo   | Requerido | Descripción                                                         |
| ----------- | ------ | --------- | ------------------------------------------------------------------- |
| `id`        | number | Sí        | Identificador único de la subcategoría                              |
| `nombre`    | string | Sí        | Nombre visible de la subcategoría, por ejemplo: "Poleras"           |
| `slug`      | string | Sí        | Identificador de texto amigable para la URL, por ejemplo: "poleras" |
| `imagenUrl` | string | No        | URL de la imagen representativa de la subcategoría                  |

### Representación conceptual en TypeScript

```typescript
export class SubCategoriaDto {
  id: number;
  nombre: string;
  slug: string;
  imagenUrl?: string;
}
```

### Ejemplo

```json
{
  "id": 1,
  "nombre": "Poleras",
  "slug": "poleras",
  "imagenUrl": "https://ejemplo.cl/imagenes/categorias/poleras.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
SubCategoriaDto[]
```

---

## ProductoSubCategoriaDto

DTO de salida utilizado para representar los productos asociados a una subcategoría del catálogo de EcoTienda.

### Utilizado por

`GET /subcategorias/{subcategoriaId}/productos`

Página relacionada:

[[Productos por Subcategoría]]

### Tipo

DTO de salida.

### Estructura

| Campo         | Tipo   | Requerido | Descripción                                  |
| ------------- | ------ | --------- | -------------------------------------------- |
| `id`          | number | Sí        | Identificador único del producto             |
| `nombre`      | string | Sí        | Nombre visible del producto                  |
| `descripcion` | string | Sí        | Descripción del producto                     |
| `precio`      | number | Sí        | Precio actual del producto                   |
| `imagenUrl`   | string | No        | URL de la imagen representativa del producto |
| `stock`       | number | Sí        | Cantidad disponible del producto             |

### Representación conceptual en TypeScript

```typescript
export class ProductoSubCategoriaDto {
  id: number;
  nombre: string;
  descripcion: string;
  precio: number;
  imagenUrl?: string;
  stock: number;
}
```

### Ejemplo

```json
{
  "id": 15,
  "nombre": "Polera de algodón orgánico",
  "descripcion": "Polera confeccionada con algodón orgánico.",
  "precio": 12990,
  "imagenUrl": "https://ejemplo.cl/imagenes/productos/polera-algodon.jpg",
  "stock": 25
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoSubCategoriaDto[]
```

---

## PopularSubCategoriaDto

DTO de salida utilizado para representar productos populares pertenecientes a una subcategoría específica.

### Utilizado por

`GET /subcategorias/{subcategoriaId}/productos/populares`

Página relacionada:

[[Productos más Populares por Subcategoría]]

### Tipo

DTO de salida.

### Estructura

| Campo       | Tipo   | Requerido | Descripción                             |
| ----------- | ------ | --------- | --------------------------------------- |
| `id`        | number | Sí        | Identificador único del producto        |
| `nombre`    | string | Sí        | Nombre visible del producto             |
| `precio`    | number | Sí        | Precio actual del producto              |
| `imagenUrl` | string | No        | URL de la imagen principal del producto |

### Representación conceptual en TypeScript

```typescript
export class PopularSubCategoriaDto {
  id: number;
  nombre: string;
  precio: number;
  imagenUrl?: string;
}
```

### Ejemplo

```json
{
  "id": 15,
  "nombre": "Polera de algodón orgánico",
  "precio": 12990,
  "imagenUrl": "https://ejemplo.cl/imagenes/productos/polera-algodon.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
PopularSubCategoriaDto[]
```

---

# DTOs de Emprendedores

## EmprendedorResumenDto

DTO de salida utilizado para representar de forma resumida la información pública de un emprendedor de EcoTienda.

### Utilizado por

`GET /emprendedores`

Página relacionada:

[[Nuestros Emprendedores]]

### Tipo

DTO de salida.

### Estructura

| Campo         | Tipo   | Requerido | Descripción                                         |
| ------------- | ------ | --------- | --------------------------------------------------- |
| `id`          | number | Sí        | Identificador único del emprendedor                 |
| `nombre`      | string | Sí        | Nombre público del emprendedor                      |
| `descripcion` | string | Sí        | Breve descripción del emprendedor o de su actividad |
| `imagenUrl`   | string | Sí        | URL de la imagen o fotografía del emprendedor       |

### Representación conceptual en TypeScript

```typescript
export class EmprendedorResumenDto {
  id: number;
  nombre: string;
  descripcion: string;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 1,
  "nombre": "EcoRaíz",
  "descripcion": "Emprendimiento dedicado a la elaboración de productos sustentables.",
  "imagenUrl": "https://ejemplo.cl/imagenes/emprendedores/ecoraiz.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
EmprendedorResumenDto[]
```

---

## EmprendedorDetalleDto

DTO de salida utilizado para representar la información pública detallada de un emprendedor de EcoTienda.

### Utilizado por

`GET /emprendedores/:emprendedorId`

Página relacionada:

[[Perfil de Emprendedor]]

### Tipo

DTO de salida.

### Estructura

| Campo         | Tipo   | Requerido | Descripción                                                 |
| ------------- | ------ | --------- | ----------------------------------------------------------- |
| `id`          | number | Sí        | Identificador único del emprendedor                         |
| `nombre`      | string | Sí        | Nombre público del emprendimiento                           |
| `descripcion` | string | Sí        | Descripción general del emprendimiento                      |
| `imagenUrl`   | string | Sí        | URL de la imagen principal o representativa del emprendedor |
| `historia`    | string | Sí        | Historia o presentación detallada del emprendimiento        |

### Representación conceptual en TypeScript

```typescript
export class EmprendedorDetalleDto {
  id: number;
  nombre: string;
  descripcion: string;
  imagenUrl: string;
  historia: string;
}
```

### Ejemplo

```json
{
  "id": 2,
  "nombre": "EcoRaíz",
  "descripcion": "Emprendimiento dedicado a la elaboración de productos sustentables para el hogar.",
  "imagenUrl": "https://ejemplo.cl/imagenes/emprendedores/ecoraiz.jpg",
  "historia": "EcoRaíz nació con el objetivo de crear alternativas sustentables para el uso cotidiano."
}
```

### Respuesta del servicio

El endpoint devuelve:

```typescript
EmprendedorDetalleDto
```

Si el emprendedor solicitado no existe, el Backend deberá responder:

```text
404 Not Found
```

---

## ProductoEmprendedorDto

DTO de salida utilizado para representar de forma resumida un producto asociado a un emprendedor de EcoTienda.

### Utilizado por

`GET /emprendedores/:emprendedorId/productos`

Página relacionada:

[[Productos del Emprendedor]]

### Tipo

DTO de salida.

### Estructura

| Campo       | Tipo   | Requerido | Descripción                             |
| ----------- | ------ | --------- | --------------------------------------- |
| `id`        | number | Sí        | Identificador único del producto        |
| `marca`     | string | Sí        | Marca del producto                      |
| `nombre`    | string | Sí        | Nombre del producto                     |
| `precio`    | number | Sí        | Precio actual del producto              |
| `imagenUrl` | string | Sí        | URL de la imagen principal del producto |

### Representación conceptual en TypeScript

```typescript
export class ProductoEmprendedorDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 10,
  "marca": "EcoRaíz",
  "nombre": "Bolsa Reutilizable de Algodón",
  "precio": 5990,
  "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoEmprendedorDto[]
```

Si el emprendedor existe pero no posee productos asociados, devuelve:

```json
[]
```

Si el emprendedor solicitado no existe, el Backend deberá responder:

```text
404 Not Found
```

---

# DTOs de Artículos

## ArticuloResumenDto

DTO de salida utilizado para representar de forma resumida un artículo publicado en el blog de EcoTienda.

### Utilizado por

`GET /articulos`

Página relacionada:

[[Artículos de nuestro Blog]]

### Tipo

DTO de salida.

### Estructura

| Campo       | Tipo   | Requerido | Descripción                                             |
| ----------- | ------ | --------- | ------------------------------------------------------- |
| `id`        | number | Sí        | Identificador único del artículo                        |
| `titulo`    | string | Sí        | Título del artículo                                     |
| `resumen`   | string | Sí        | Texto breve utilizado como vista previa                 |
| `imagenUrl` | string | Sí        | URL de la imagen asociada al artículo                   |
| `slug`      | string | Sí        | Identificador legible utilizado para acceder al detalle |

### Representación conceptual en TypeScript

```typescript
export class ArticuloResumenDto {
  id: number;
  titulo: string;
  resumen: string;
  imagenUrl: string;
  slug: string;
}
```

### Ejemplo

```json
{
  "id": 15,
  "titulo": "Cómo reducir residuos en el hogar",
  "resumen": "Consejos prácticos para disminuir el uso de productos desechables.",
  "imagenUrl": "https://ejemplo.cl/imagenes/articulo-residuos.jpg",
  "slug": "como-reducir-residuos-en-el-hogar"
}
```

### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ArticuloResumenDto[]
```

---

# DTOs de Carrito

## AgregarProductoCarritoDto

DTO de entrada utilizado para agregar un producto al carrito de compras.

### Utilizado por

`POST /carrito/items`

Página relacionada:

[[Carrito de Compras]]

### Tipo

DTO de entrada.

### Estructura

| Campo        | Tipo   | Requerido | Descripción                                     |
| ------------ | ------ | --------- | ----------------------------------------------- |
| `productoId` | number | Sí        | Identificador del producto que se desea agregar |
| `cantidad`   | number | Sí        | Cantidad de unidades solicitadas                |

### Representación conceptual en TypeScript

```typescript
export class AgregarProductoCarritoDto {
  productoId: number;
  cantidad: number;
}
```

### Ejemplo

```json
{
  "productoId": 25,
  "cantidad": 2
}
```

---

## ActualizarCantidadCarritoDto

DTO de entrada utilizado para modificar la cantidad de un producto existente en el carrito.

### Utilizado por

`PATCH /carrito/items/:productoId`

Página relacionada:

[[Carrito de Compras]]

### Tipo

DTO de entrada.

### Estructura

| Campo      | Tipo   | Requerido | Descripción                             |
| ---------- | ------ | --------- | --------------------------------------- |
| `cantidad` | number | Sí        | Nueva cantidad de unidades del producto |

### Representación conceptual en TypeScript

```typescript
export class ActualizarCantidadCarritoDto {
  cantidad: number;
}
```

### Ejemplo

```json
{
  "cantidad": 3
}
```

---

## CarritoItemDto

DTO utilizado para representar cada producto incorporado al carrito de compras.

### Tipo

DTO de salida.

### Estructura

| Campo            | Tipo   | Requerido | Descripción                               |
| ---------------- | ------ | --------- | ----------------------------------------- |
| `productoId`     | number | Sí        | Identificador único del producto          |
| `nombre`         | string | Sí        | Nombre del producto                       |
| `precioUnitario` | number | Sí        | Precio aplicado a una unidad del producto |
| `cantidad`       | number | Sí        | Cantidad de unidades incorporadas         |
| `subtotal`       | number | Sí        | Subtotal correspondiente al producto      |

### Representación conceptual en TypeScript

```typescript
export class CarritoItemDto {
  productoId: number;
  nombre: string;
  precioUnitario: number;
  cantidad: number;
  subtotal: number;
}
```

### Ejemplo

```json
{
  "productoId": 25,
  "nombre": "Bolsa Reutilizable de Algodón",
  "precioUnitario": 5990,
  "cantidad": 2,
  "subtotal": 11980
}
```

---

## CarritoResumenDto

DTO de salida utilizado para representar el estado actual del carrito de compras.

### Utilizado por

`GET /carrito`

Página relacionada:

[[Carrito de Compras]]

### Tipo

DTO de salida.

### Estructura

| Campo                    | Tipo             | Requerido | Descripción                                    |
| ------------------------ | ---------------- | --------- | ---------------------------------------------- |
| `items`                  | CarritoItemDto[] | Sí        | Productos incorporados al carrito              |
| `cantidadTotalProductos` | number           | Sí        | Suma total de unidades incorporadas al carrito |
| `total`                  | number           | Sí        | Valor total calculado del carrito              |

### Representación conceptual en TypeScript

```typescript
export class CarritoResumenDto {
  items: CarritoItemDto[];
  cantidadTotalProductos: number;
  total: number;
}
```

### Ejemplo

```json
{
  "items": [
    {
      "productoId": 25,
      "nombre": "Bolsa Reutilizable de Algodón",
      "precioUnitario": 5990,
      "cantidad": 2,
      "subtotal": 11980
    },
    {
      "productoId": 32,
      "nombre": "Shampoo Sólido",
      "precioUnitario": 4990,
      "cantidad": 1,
      "subtotal": 4990
    }
  ],
  "cantidadTotalProductos": 3,
  "total": 16970
}
```

---

# Relación entre DTOs y Endpoints

Los DTO definidos en esta página representan los contratos de datos utilizados por los endpoints documentados en [[Endpoints]].

Conceptualmente:

```text
Endpoint
   |
   v
Controller
   |
   v
Service
   |
   v
DTO de salida
   |
   v
Frontend / Mobile
```

Por ejemplo:

```text
GET /productos/1/valoraciones
        |
        v
ProductosController
        |
        v
ProductosService
        |
        v
ValoracionDetalleDto[]
```

Otro ejemplo:

```text
GET /productos/1/huella-verde
        |
        v
ProductosController
        |
        v
ProductosService
        |
        v
HuellaVerdeProductoDto
```

Y para productos relacionados:

```text
GET /productos/1/relacionados?cantidad=4
        |
        v
ProductosController
        |
        v
ProductosService
        |
        v
ProductoRelacionadoDto[]
```

Para consultar el perfil de un emprendedor:

```text
GET /emprendedores/2
        |
        v
EmprendedoresController
        |
        v
EmprendedoresService
        |
        v
EmprendedorDetalleDto
```

Para consultar los productos de un emprendedor:

```text
GET /emprendedores/2/productos
        |
        v
EmprendedoresController
        |
        v
EmprendedoresService
        |
        v
ProductoEmprendedorDto[]
```

---

# Resumen

Actualmente se encuentran definidos DTO para las siguientes áreas:

- Productos nuevos.
- Productos más vendidos.
- Productos en oferta.
- Búsqueda de productos.
- Productos favoritos.
- Detalle de producto.
- Huella Verde del Producto.
- Valoraciones de Producto.
- Productos Relacionados.
- Subcategorías.
- Productos por Subcategoría.
- Productos populares por Subcategoría.
- Resumen de emprendedores.
- Detalle de emprendedor.
- Productos del emprendedor.
- Artículos.
- Carrito de compras.

Los contratos definidos en esta página deberán mantenerse sincronizados con [[Endpoints]] y con la documentación OpenAPI/Swagger de la API.