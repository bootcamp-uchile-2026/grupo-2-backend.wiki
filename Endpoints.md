# Endpoints

Esta página centraliza los endpoints inicialmente identificados para la API Backend de EcoTienda.

Cada endpoint representa una interfaz de comunicación entre el Backend y las aplicaciones Frontend y Mobile.

La descripción funcional y las reglas de negocio se encuentran documentadas en las páginas correspondientes de la Wiki.

Los contratos de datos utilizados por estas operaciones se encuentran centralizados en [[DTOs]].

---

## Catálogo de Endpoints

| Método   | Endpoint                     | Funcionalidad                    | DTO de entrada                                                    | DTO de salida                                                 |
| -------- | ---------------------------- | -------------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------- |
| `GET`    | `/productos/ofertas`         | [[Carrusel de Ofertas]]          | No requiere                                                       | [ProductoOfertaDto[]](DTOs#productoofertadto)                 |
| `GET`    | `/productos/mas-vendidos`    | [[Productos más Populares]]      | No requiere                                                       | [ProductoMasVendidoDto[]](DTOs#productomasvendidodto)         |
| `GET`    | `/productos/nuevos`          | [[Novedades o Nuevos Productos]] | No requiere                                                       | [ProductoResumenNuevosDto[]](DTOs#productoresumennuevosdto)   |
| `GET`    | `/productos`                 | [[Búsqueda de Productos]]        | No requiere                                                       | [ProductoBusquedaDto[]](DTOs#productobusquedadto)             |
| `GET`    | `/productos/:productoId`     | [[Detalle de Producto]]          | No requiere                                                       | [ProductoDetalleDto](DTOs#productodetalledto)                 |
| `GET`    | `/emprendedores`             | [[Nuestros Emprendedores]]       | No requiere                                                       | [EmprendedorResumenDto[]](DTOs#emprendedorresumendto)         |
| `GET`    | `/articulos`                 | [[Artículos de nuestro Blog]]    | No requiere                                                       | [ArticuloResumenDto[]](DTOs#articuloresumendto)               |
| `GET`    | `/favoritos`                 | [[Favoritos]]                    | No requiere                                                       | [ProductoFavoritoDto[]](DTOs#productofavoritodto)             |
| `POST`   | `/favoritos/:productoId`     | [[Favoritos]]                    | No requiere                                                       | No definido                                                   |
| `DELETE` | `/favoritos/:productoId`     | [[Favoritos]]                    | No requiere                                                       | No requiere                                                   |
| `GET`    | `/carrito`                   | [[Carrito de Compras]]           | No requiere                                                       | [CarritoResumenDto](DTOs#carritoresumendto)                   |
| `POST`   | `/carrito/items`             | [[Carrito de Compras]]           | [AgregarProductoCarritoDto](DTOs#agregarproductocarritodto)       | No definido                                                   |
| `PATCH`  | `/carrito/items/:productoId` | [[Carrito de Compras]]           | [ActualizarCantidadCarritoDto](DTOs#actualizarcantidadcarritodto) | No definido                                                   |
| `DELETE` | `/carrito/items/:productoId` | [[Carrito de Compras]]           | No requiere                                                       | No requiere                                                   |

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

## `GET /productos/mas-vendidos`

Obtiene una cantidad determinada de los productos más vendidos de EcoTienda.

### Query Parameter

| Parámetro  | Tipo   | Requerido | Descripción                                             |
| ---------- | ------ | --------- | ------------------------------------------------------- |
| `cantidad` | number | Sí        | Cantidad de productos más vendidos que se desea obtener |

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

## `GET /productos/nuevos`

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

## `GET /productos`

Obtiene productos del catálogo que coinciden con un término de búsqueda.

### Query Parameter

| Parámetro | Tipo   | Requerido | Descripción                                               |
| --------- | ------ | --------- | --------------------------------------------------------- |
| `buscar`  | string | Sí        | Texto utilizado para buscar productos dentro del catálogo |

### Ejemplo

```http
GET /productos?buscar=bolsa
```

### Funcionalidad asociada

[[Búsqueda de Productos]]

### DTO de salida

[ProductoBusquedaDto[]](DTOs#productobusquedadto)

### Respuesta esperada

`200 OK`

---

## `GET /productos/:productoId`

Obtiene la información detallada de un producto específico.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                      |
| ------------ | ------ | --------- | ------------------------------------------------ |
| `productoId` | number | Sí        | Identificador del producto que se desea consultar |

### Ejemplo

```http
GET /productos/25
```

### Funcionalidad asociada

[[Detalle de Producto]]

### Datos de entrada

No requiere body de entrada.

El producto se identifica mediante el parámetro `productoId` incluido en la ruta.

### DTO de salida

[ProductoDetalleDto](DTOs#productodetalledto)

### Respuesta esperada

`200 OK`

> **Pendiente de definición:** establecer los códigos de error correspondientes cuando el producto solicitado no exista o no pueda ser mostrado públicamente.

---





# Sub Categorías

## `GET /categorias/{categoriaId}/subcategorias`

Obtiene las subcategorías asociadas a una categoría específica del catálogo, utilizadas para la navegación y filtrado de productos. 
 
### Path Parameter

| Parámetro | Tipo | Requerido | Descripción | 
| :--- | :--- | :--- | :--- | 
| categoriaId | number | Sí | Identificador de la categoría cuyas subcategorías se desean consultar. |

### Ejemplo

```http
GET /categorias/3/subcategorias
```

### Funcionalidad asociada

[[Subcategorías existentes]]

### DTO de salida
[[SubCategoriaDto[]]](DTOs#subcategoriadto)

### Respuesta esperada

`200 OK`

---



## `GET/subcategorias/{subcategoriaId}/productos`

Obtiene los productos asociados a una subcategoría específica del catálogo, permitiendo mostrar los productos correspondientes a la subcategoría actualmente visualizada.

### Path Parameter

| Parámetro | Tipo | Requerido | Descripción | 
| :--- | :--- | :--- | :--- | 
| subcategoriaId | number | Sí | Identificador de la subcategoría cuyos productos se desean consultar. |

### Ejemplo

```http
GET /subcategorias/5/productos
```

### Funcionalidad asociada

[[Productos por subcategoría]]

### DTO de salida
[[ProductoSubCategoriaDto[]]](DTOs#productosubcategoriadto)

### Respuesta esperada

`200 OK`

### Consideraciones 

Si la subcategoría indicada no existe, el backend deberá responder con:

`404 Not Found`

Si la subcategoría existe pero no posee productos asociados, puede retornar:

`200 OK`

---



## `GET/subcategorias/{subcategoriaId}/productos/populares`

Obtiene los productos populares asociados a una subcategoría específica del catálogo, permitiendo mostrar los productos más vendidos correspondientes a la subcategoría actualmente visualizada.

### Path Parameter

| Parámetro | Tipo | Requerido | Descripción | 
| :--- | :--- | :--- | :--- | 
| subcategoriaId | number | Sí | Identificador de la subcategoría cuyos productos populares se desean obtener. |

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción | 
| :--- | :--- | :--- | :--- | 
| cantidad | number | No | Cantidad máxima de productos populares a retornar. Por defecto es 4. El Backend no retornará más de 4 productos. |

### Ejemplo

```http
GET /subcategorias/12/productos/populares
```

### Funcionalidad asociada

[[[Productos más Populares por Subcategoría]]]

### DTO de salida
[[PopularSubCategoriaDto[]]](DTOs#popularsubcategoriadto)

### Respuesta esperada

`200 OK`

Retorna un arreglo de objetos PopularSubCategoriaDto con los productos más populares de la subcategoría indicada.

### Consideraciones 

Si la subcategoría indicada no existe, el backend deberá responder con:

`404 Not Found`

Si la subcategoría existe pero no posee productos asociados, puede retornar:

`200 OK`

---





# Emprendedores

## `GET /emprendedores`

Obtiene una selección de emprendedores registrados en EcoTienda.

### Query Parameter

| Parámetro  | Tipo   | Requerido | Descripción                                           |
| ---------- | ------ | --------- | ----------------------------------------------------- |
| `cantidad` | number | No        | Cantidad máxima de emprendedores que se desea obtener |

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

## `GET /articulos`

Obtiene una selección de artículos publicados en el blog de EcoTienda.

### Query Parameter

| Parámetro  | Tipo   | Requerido | Descripción                                       |
| ---------- | ------ | --------- | ------------------------------------------------- |
| `cantidad` | number | No        | Cantidad máxima de artículos que se desea obtener |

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

# Favoritos

## `GET /favoritos`

Obtiene los productos guardados como favoritos por el comprador.

### Funcionalidad asociada

[[Favoritos]]

### Datos de entrada

No requiere body de entrada.

### DTO de salida

[ProductoFavoritoDto[]](DTOs#productofavoritodto)

### Respuesta esperada

`200 OK`

---

## `POST /favoritos/:productoId`

Agrega un producto a la lista de favoritos.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                     |
| ------------ | ------ | --------- | ----------------------------------------------- |
| `productoId` | number | Sí        | Identificador del producto que se desea agregar |

### Datos de entrada

No requiere body de entrada.

El producto se identifica mediante el parámetro `productoId` incluido en la ruta.

### Funcionalidad asociada

[[Favoritos]]

### Respuesta esperada

`201 Created`

---

## `DELETE /favoritos/:productoId`

Elimina un producto de la lista de favoritos.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                      |
| ------------ | ------ | --------- | ------------------------------------------------ |
| `productoId` | number | Sí        | Identificador del producto que se desea eliminar |

### Funcionalidad asociada

[[Favoritos]]

### Respuesta esperada

`204 No Content`

---

# Carrito

## `GET /carrito`

Obtiene el estado actual del carrito de compras asociado al comprador o a su sesión.

### Funcionalidad asociada

[[Carrito de Compras]]

### Datos de entrada

No requiere body de entrada.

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

| Parámetro    | Tipo   | Requerido | Descripción                                                  |
| ------------ | ------ | --------- | ------------------------------------------------------------ |
| `productoId` | number | Sí        | Identificador del producto cuya cantidad se desea actualizar |

### DTO de entrada

[ActualizarCantidadCarritoDto](DTOs#actualizarcantidadcarritodto)

### Funcionalidad asociada

[[Carrito de Compras]]

### Respuesta esperada

`200 OK`

---

## `DELETE /carrito/items/:productoId`

Elimina un producto del carrito de compras.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                      |
| ------------ | ------ | --------- | ------------------------------------------------ |
| `productoId` | number | Sí        | Identificador del producto que se desea eliminar |

### Funcionalidad asociada

[[Carrito de Compras]]

### Respuesta esperada

`204 No Content`

---

# Respuestas HTTP

Los endpoints de consulta utilizan principalmente el método HTTP `GET`.

Una solicitud de consulta procesada correctamente devolverá normalmente:

```text
200 OK
```

Cuando una consulta de listado no encuentre elementos, podrá devolver una lista vacía:

```json
[]
```

Esto indica que la solicitud fue procesada correctamente, pero no existen elementos que cumplan con los criterios solicitados.

Las operaciones de creación podrán utilizar:

```text
201 Created
```

Las operaciones de eliminación que no necesiten retornar contenido podrán utilizar:

```text
204 No Content
```

Los códigos de error específicos serán definidos posteriormente junto con las reglas de negocio y la implementación de los servicios.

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

Para consultar un producto específico:

```text
GET /productos/25
        |
        v
ProductosController
        |
        v
 ProductosService
        |
        v
 obtenerProductoPorId()
        |
        v
 ProductoDetalleDto
```

En operaciones que reciben información desde Frontend o Mobile, el flujo incorpora además un DTO de entrada:

```text
Frontend / Mobile
        |
        | HTTP Request
        v
 DTO de entrada
        |
        v
    Controller
        |
        v
      Service
```

---

# Resumen

Actualmente se han identificado endpoints para las siguientes áreas:

- Productos.
- Búsqueda de productos.
- Detalle de producto.
- Emprendedores.
- Artículos.
- Favoritos.
- Carrito de compras.

Los contratos de entrada y salida asociados se encuentran centralizados en [[DTOs]].

Por ahora, las funcionalidades [[Huella Verde del Producto]], [[Valoraciones de Producto]] y [[Productos Relacionados]] permanecen identificadas funcionalmente, pero sus endpoints y DTO específicos se mantienen pendientes de definición.

Estos contratos serán documentados mediante OpenAPI/Swagger y podrán evolucionar de acuerdo con las definiciones funcionales del producto y los siguientes hitos.