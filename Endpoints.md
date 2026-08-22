# Endpoints

Esta página centraliza los endpoints inicialmente identificados para la API Backend de EcoTienda.

Cada endpoint representa una interfaz de comunicación entre el Backend y las aplicaciones Frontend y Mobile.

La documentación detallada de cada operación se encuentra disponible en la página de la funcionalidad correspondiente.

---

## Catálogo de Endpoints

| Método | Endpoint | Funcionalidad | DTO de salida |
|---|---|---|---|
| `GET` | `/productos/ofertas` | [[Carrusel de Ofertas]] | [ProductoOfertaDto[]](DTOs#productoofertadto) |
| `GET` | `/productos/mas-vendidos?cantidad=5` | [[Productos más Populares]] | [ProductoMasVendidoDto[]](DTOs#productomasvendidodto) |
| `GET` | `/productos/nuevosProductos` | [[Novedades o Nuevos Productos]] | [ProductoResumenNuevosDto[]](DTOs#productoresumennuevosdto) |
| `GET` | `/emprendedores?cantidad=4` | [[Nuestros Emprendedores]] | [EmprendedorResumenDto[]](DTOs#emprendedorresumendto) |
| `GET` | `/articulos?cantidad=3` | [[Artículos de nuestro Blog]] | [ArticuloResumenDto[]](DTOs#articuloresumendto) |
| `GET` | `/productos?buscar=termino` | [[Búsqueda de Productos]] | [ProductoBusquedaDto[]](DTOs#productobusquedadto) |
| `GET` | `/favoritos` | [[Favoritos]] | [ProductoFavoritoDto[]](DTOs#productofavoritodto) |
| `POST` | `/favoritos/:productoId` | [[Favoritos]] | No aplica |
| `DELETE` | `/favoritos/:productoId` | [[Favoritos]] | No aplica |
| `GET` | `/carrito` | [[Carrito de Compras]] | [CarritoResumenDto](DTOs#carritoresumendto) |
| `POST` | `/carrito/items` | [[Carrito de Compras]] | No aplica |
| `PATCH` | `/carrito/items/:productoId` | [[Carrito de Compras]] | No aplica |
| `DELETE` | `/carrito/items/:productoId` | [[Carrito de Compras]] | No aplica |

---

# Productos

## `GET /productos/ofertas`

Obtiene los productos que poseen una oferta vigente.

### Funcionalidad asociada

[[Carrusel de Ofertas]]

### Datos de entrada

No requiere body de entrada.

### DTO de salida

[ProductoOfertaDto[]](DTOs#productoofertadto)

### Respuesta esperada

`200 OK`

---

## `GET /productos/mas-vendidos?cantidad=5`

Obtiene una cantidad determinada de los productos más vendidos de EcoTienda.

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | Sí | Cantidad de productos más vendidos que se desea obtener |

### Ejemplo

```http
GET /productos/mas-vendidos?cantidad=5
```

### Funcionalidad asociada

[[Productos más Populares]]

### DTO de salida

[ProductoMasVendidoDto[]](DTOs#productomasvendidodto)

### Respuesta esperada

`200 OK`

---

## `GET /productos/nuevosProductos`

Obtiene los productos recientemente incorporados al catálogo de EcoTienda.

### Funcionalidad asociada

[[Novedades o Nuevos Productos]]

### Datos de entrada

No requiere body de entrada.

### DTO de salida

[ProductoResumenNuevosDto[]](DTOs#productoresumennuevosdto)

### Respuesta esperada

`200 OK`

---

# Emprendedores

## `GET /emprendedores?cantidad=4`

Obtiene una selección de emprendedores registrados en EcoTienda.

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | No | Cantidad máxima de emprendedores que se desea obtener |

### Ejemplo

```http
GET /emprendedores?cantidad=4
```

### Funcionalidad asociada

[[Nuestros Emprendedores]]

### DTO de salida

[EmprendedorResumenDto[]](DTOs#emprendedorresumendto)

### Respuesta esperada

`200 OK`

---

# Artículos

## `GET /articulos?cantidad=3`

Obtiene una selección de artículos publicados en el blog de EcoTienda.

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | No | Cantidad máxima de artículos que se desea obtener |

### Ejemplo

```http
GET /articulos?cantidad=3
```

### Funcionalidad asociada

[[Artículos de nuestro Blog]]

### DTO de salida

[ArticuloResumenDto[]](DTOs#articuloresumendto)

### Respuesta esperada

`200 OK`

---

# Respuestas HTTP

Los endpoints definidos para la página de inicio utilizan inicialmente el método HTTP `GET`, ya que corresponden a operaciones de consulta.

Una solicitud procesada correctamente devolverá:

```text
200 OK
```

Cuando una consulta no encuentre elementos, podrá devolver una lista vacía:

```json
[]
```

Esto indica que la solicitud fue procesada correctamente, pero no existen elementos que cumplan con los criterios solicitados.

---

# Relación entre Endpoints y Backend

Los endpoints serán implementados mediante Controllers de NestJS.

Conceptualmente:

```text
Frontend / Mobile
        |
        | HTTP Request
        v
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
```

Por ejemplo:

```text
GET /productos/mas-vendidos?cantidad=5
                |
                v
       ProductosController
                |
                v
        ProductosService
                |
                v
   obtenerProductosMasVendidos()
                |
                v
     ProductoMasVendidoDto[]
```

---

# Resumen

Actualmente se han identificado los siguientes endpoints para soportar la página de inicio de EcoTienda:

```text
GET /productos/ofertas

GET /productos/mas-vendidos?cantidad=5

GET /productos/nuevosProductos

GET /emprendedores?cantidad=4

GET /articulos?cantidad=3
```

Los contratos de salida asociados se encuentran centralizados en la página [[DTOs]]:

- [ProductoOfertaDto](DTOs#productoofertadto)
- [ProductoMasVendidoDto](DTOs#productomasvendidodto)
- [ProductoResumenNuevosDto](DTOs#productoresumennuevosdto)
- [EmprendedorResumenDto](DTOs#emprendedorresumendto)
- [ArticuloResumenDto](DTOs#articuloresumendto)

Estos contratos serán documentados posteriormente mediante OpenAPI/Swagger y podrán evolucionar de acuerdo con las definiciones del producto y los siguientes hitos.

## `GET /productos?buscar=termino`

Obtiene productos del catálogo que coinciden con un término de búsqueda.

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `buscar` | string | Sí | Texto utilizado para buscar productos dentro del catálogo |

### Ejemplo

```http
GET /productos?buscar=bolsa
# Favoritos

## `GET /favoritos`

Obtiene los productos favoritos asociados al usuario.

### Funcionalidad asociada

[[Favoritos]]

### DTO de salida

[ProductoFavoritoDto[]](DTOs#productofavoritodto)

### Respuesta esperada

`200 OK`

---

## `POST /favoritos/:productoId`

Agrega un producto a la lista de favoritos del usuario.

### Path Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | number | Sí | Identificador del producto que se desea agregar |

### Funcionalidad asociada

[[Favoritos]]

### Respuesta esperada

`201 Created`

---

## `DELETE /favoritos/:productoId`

Elimina un producto de la lista de favoritos del usuario.

### Path Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | number | Sí | Identificador del producto que se desea eliminar |

### Funcionalidad asociada

[[Favoritos]]

### Respuesta esperada

`204 No Content`
# Carrito

## `GET /carrito`

Obtiene el carrito de compras asociado al usuario.

### Funcionalidad asociada

[[Carrito de Compras]]

### DTO de salida

[CarritoResumenDto](DTOs#carritoresumendto)

### Respuesta esperada

`200 OK`

---

## `POST /carrito/items`

Agrega un producto al carrito de compras.

### DTO de entrada

[AgregarProductoCarritoDto](DTOs#agregarproductocarritodto)

### Funcionalidad asociada

[[Carrito de Compras]]

### Respuesta esperada

`201 Created`

---

## `PATCH /carrito/items/:productoId`

Actualiza la cantidad de un producto existente en el carrito.

### Path Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | number | Sí | Identificador del producto que se desea actualizar |

### DTO de entrada

[ActualizarCantidadCarritoDto](DTOs#actualizarcantidadcarritodto)

### Funcionalidad asociada

[[Carrito de Compras]]

### Respuesta esperada

`200 OK`

---

## `DELETE /carrito/items/:productoId`

Elimina un producto del carrito.

### Path Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `productoId` | number | Sí | Identificador del producto que se desea eliminar |

### Funcionalidad asociada

[[Carrito de Compras]]

### Respuesta esperada

`204 No Content`