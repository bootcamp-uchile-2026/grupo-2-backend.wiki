# Endpoints

Los endpoints representan las interfaces HTTP mediante las cuales las aplicaciones Frontend y Mobile podrán utilizar las capacidades proporcionadas por el Backend de EcoTienda.

Cada endpoint estará asociado a una operación del Backend y será implementado mediante los Controllers de NestJS.

Durante el Hito 1 se definirán inicialmente las rutas necesarias para soportar las funcionalidades identificadas, aunque no todas deberán encontrarse completamente implementadas.

## Estructura de un Endpoint

Un endpoint de la API está compuesto principalmente por un método HTTP y una ruta.

Por ejemplo:

`GET /productos/ofertas`

En este caso:

- `GET` indica que se desea obtener información.
- `productos` identifica el dominio o recurso principal.
- `ofertas` identifica la selección de productos solicitada.

Los Controllers de NestJS recibirán estas peticiones y delegarán la ejecución de la operación correspondiente al Service.

## Productos en Oferta

### Endpoint

`GET /productos/ofertas`

### Propósito

Obtener los productos que poseen una oferta vigente.

### Service

`ProductosService`

### Operación

`obtenerProductosEnOferta()`

### Entrada

No requiere body de entrada inicialmente.

### Salida

`ProductoResumenResponseDto[]`

### Respuesta esperada

`200 OK`

## Productos Populares

### Endpoint

`GET /productos/populares`

### Propósito

Obtener los productos considerados populares según el criterio definido por el negocio.

### Service

`ProductosService`

### Operación

`obtenerProductosPopulares()`

### Entrada

No requiere body de entrada inicialmente.

### Salida

`ProductoResumenResponseDto[]`

### Respuesta esperada

`200 OK`

> **Pendiente:** definir el criterio de popularidad utilizado por el Backend.

## Nuevos Productos

### Endpoint

`GET /productos/nuevos`

### Propósito

Obtener los productos incorporados recientemente al catálogo.

### Service

`ProductosService`

### Operación

`obtenerProductosNuevos()`

### Entrada

No requiere body de entrada inicialmente.

### Salida

`ProductoResumenResponseDto[]`

### Respuesta esperada

`200 OK`

> **Pendiente:** definir el criterio utilizado para determinar cuándo un producto es considerado nuevo.

## Matriz Inicial de Endpoints

| Método | Ruta | Operación | DTO Entrada | DTO Salida |
|---|---|---|---|---|
| `GET` | `/productos/ofertas` | `obtenerProductosEnOferta()` | No requiere | `ProductoResumenResponseDto[]` |
| `GET` | `/productos/populares` | `obtenerProductosPopulares()` | No requiere | `ProductoResumenResponseDto[]` |
| `GET` | `/productos/nuevos` | `obtenerProductosNuevos()` | No requiere | `ProductoResumenResponseDto[]` |

## Relación con NestJS

Los endpoints del dominio Productos serán administrados por `ProductosController`.

El Controller será responsable de recibir las solicitudes HTTP y delegar las operaciones correspondientes a `ProductosService`.

```text
GET /productos/ofertas
        |
        v
ProductosController
        |
        v
ProductosService
        |
        v
obtenerProductosEnOferta()