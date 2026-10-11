# Servicios de la API

Esta página documenta los principales Services utilizados por el Backend de **BuenOrigen**.

En NestJS, los Services concentran principalmente la lógica de negocio y las operaciones necesarias para procesar la información de la aplicación.

Los Controllers reciben las solicitudes HTTP y delegan el procesamiento de la información a los Services correspondientes.

Conceptualmente:

```text
Frontend / Mobile
        |
        | HTTP Request
        v
    Controller
        |
        | llama
        v
      Service
        |
        | lógica de negocio
        v
 Modelos / Datos
        |
        v
       DTO
        |
        v
Frontend / Mobile
```

---

# Objetivo

Los Services permiten separar las responsabilidades de la aplicación.

El Controller se encarga principalmente de:

- Recibir solicitudes HTTP.
- Obtener parámetros de ruta.
- Obtener Query Parameters.
- Recibir información enviada por el cliente.
- Utilizar Pipes cuando corresponda.
- Delegar las operaciones al Service.
- Retornar la respuesta HTTP.

El Service se encarga principalmente de:

- Procesar la información.
- Aplicar reglas de negocio.
- Buscar información en los datos disponibles.
- Filtrar resultados.
- Ordenar resultados.
- Validar la existencia de recursos cuando corresponda.
- Lanzar excepciones de negocio.
- Construir la información que será retornada mediante DTO.
- Coordinar operaciones con otros Services cuando sea necesario.

---

# Estado de los Services

| Dominio | Service | Estado |
| --- | --- | --- |
| Productos | `ProductosService` |  Implementado |
| Subcategorías | `SubcategoriasService` |  Implementado |
| Emprendedores | `EmprendedoresService` |  Implementado |
| Favoritos | `FavoritosService` |  Pendiente |
| Usuarios | `UsuariosService` |  Pendiente |
| Carrito | `CarritoService` |  Pendiente |
| Artículos | `ArticulosService` |  Pendiente |

El estado específico de los endpoints relacionados se encuentra centralizado en [[Endpoints]].

---

# ProductosService

## Dominio

Productos.

## Módulo

`ProductosModule`

## Estado

 Implementado

## Responsabilidad

`ProductosService` concentra la lógica relacionada con la consulta y procesamiento de productos del catálogo de BuenOrigen.

Actualmente permite realizar operaciones relacionadas con:

- Búsqueda de productos.
- Productos en oferta.
- Productos más vendidos.
- Productos nuevos.
- Detalle de producto.
- Huella Verde.
- Valoraciones.
- Productos relacionados.
- Productos asociados a un emprendedor.

---

## Operaciones Implementadas

### buscarProductos()

Permite buscar productos del catálogo utilizando un término de búsqueda.

Utilizado por:

```http
GET /productos?buscar=...
```

La operación busca coincidencias dentro de los productos disponibles y transforma los resultados al DTO correspondiente.

---

### obtenerProductosEnOferta()

Permite obtener los productos que poseen un precio de oferta.

Utilizado por:

```http
GET /productos/ofertas
```

La operación:

```text
Productos
    |
    | filtrar productos con precioOferta
    v
Productos en Oferta
    |
    | calcular porcentaje de descuento
    v
ProductoOfertaDto[]
```

---

### obtenerProductosMasVendidos()

Permite obtener una cantidad determinada de productos ordenados según sus ventas.

Utilizado por:

```http
GET /productos/mas-vendidos?cantidad=...
```

Actualmente utiliza:

```text
ventasUltimoMes
```

como criterio para ordenar los productos.

### Validación del parámetro `cantidad`

El endpoint `GET /productos/mas-vendidos` requiere el parámetro de consulta `cantidad`.

El Controller valida que su valor sea un número entero positivo antes de delegar la operación a `ProductosService`.

- Si `cantidad` es válida, el Service utiliza su valor para limitar los resultados.
- Si `cantidad` es inválida, la API responde con `400 Bad Request`.

Por ejemplo:

`GET /productos/mas-vendidos?cantidad=5`

En este caso, se solicitan como máximo cinco productos.

---

### obtenerProductosNuevos()

Permite obtener productos ordenados según su fecha de creación.

Utilizado por:

```http
GET /productos/nuevos
```

Actualmente utiliza:

```text
fechaCreacion
```

como criterio para determinar cuáles productos son más recientes.

---

### obtenerProductoPorId()

Permite obtener el detalle de un producto específico.

Utilizado por:

```http
GET /productos/:productoId
```

La operación busca el producto mediante su identificador.

Si el producto no existe, el Service responde mediante una excepción:

```text
NotFoundException
```

---

### obtenerHuellaVerde()

Permite obtener la información de sustentabilidad asociada a un producto.

Utilizado por:

```http
GET /productos/:productoId/huella-verde
```

La operación:

1. Verifica que el producto exista.
2. Busca la información de Huella Verde asociada.
3. Construye `HuellaVerdeProductoDto`.
4. Si el producto no posee información de Huella Verde, puede retornar valores vacíos o `null` según el contrato definido.

---

### obtenerValoraciones()

Permite obtener las valoraciones públicas asociadas a un producto.

Utilizado por:

```http
GET /productos/:productoId/valoraciones
```

Actualmente la operación:

- Verifica que el producto exista.
- Busca valoraciones asociadas mediante `productoId`.
- Considera únicamente valoraciones públicas.
- Transforma los resultados a `ValoracionDetalleDto`.

---

### obtenerProductosRelacionados()

Permite obtener productos relacionados con un producto determinado.

Utilizado por:

```http
GET /productos/:productoId/relacionados?cantidad=...
```

Actualmente los productos relacionados deben:

- Pertenecer a la misma subcategoría.
- Ser distintos del producto consultado.
- Ordenarse por `ventasUltimoMes`.
- Limitarse según el parámetro `cantidad`.

### Validación del parámetro `cantidad`

El endpoint `GET /productos/:productoId/relacionados` requiere el parámetro de consulta `cantidad`.

El Controller utiliza `ParseIntPipe` para validar que el parámetro sea un número entero y comprueba que su valor sea mayor que cero.

- Si `cantidad` es válida, el Service utiliza su valor para limitar los productos relacionados.
- Si `cantidad` es inválida, la API responde con `400 Bad Request`.

Por ejemplo:

`GET /productos/10/relacionados?cantidad=4`

En este caso, se solicitan como máximo cuatro productos relacionados con el producto identificado por `10`.

---

### obtenerProductosPorEmprendedor()

Permite obtener productos pertenecientes a un emprendedor determinado.

Esta operación es utilizada actualmente por `EmprendedoresService`.

La relación se realiza mediante:

```typescript
emprendedorId
```

presente en el modelo `Producto`.

Conceptualmente:

```text
Producto[]
    |
    | filter por emprendedorId
    v
Productos del Emprendedor
    |
    | map
    v
ProductoResumenDto[]
```

---

# SubcategoriasService

## Dominio

Subcategorías.

## Módulo

`SubcategoriasModule`

## Estado

 Implementado

## Responsabilidad

`SubcategoriasService` gestiona las operaciones relacionadas con las subcategorías del catálogo y la consulta de productos asociados.

Actualmente permite:

- Obtener las subcategorías pertenecientes a una categoría.
- Obtener productos de una subcategoría.
- Obtener productos populares de una subcategoría.

---

## Operaciones Implementadas

### Obtener Subcategorías de una Categoría

Utilizado por:

```http
GET /categorias/:categoriaId/subcategorias
```

La operación permite consultar las subcategorías asociadas a una categoría determinada.

---

### Obtener Productos por Subcategoría

Utilizado por:

```http
GET /subcategorias/:subcategoriaId/productos
```

La operación:

1. Verifica que la subcategoría solicitada exista.
2. Si la subcategoría no existe, lanza `NotFoundException`, que produce una respuesta HTTP `404 Not Found`.
3. Si existe, busca los productos asociados mediante `subcategoriaId`.
4. Devuelve los productos correspondientes.

Cuando la subcategoría existe, pero no tiene productos asociados, retorna un arreglo vacío (`[]`) con respuesta HTTP `200 OK`.

Esta distinción permite diferenciar un recurso inexistente de una consulta válida sin resultados.

### Obtener Productos Populares por Subcategoría

Utilizado por:

```http
GET /subcategorias/:subcategoriaId/productos/populares
```

La operación permite obtener los productos más populares pertenecientes a una subcategoría.

Actualmente los productos pueden ser ordenados utilizando información relacionada con sus ventas.

La operación verifica previamente que la subcategoría solicitada exista.

- Si la subcategoría no existe, lanza `NotFoundException`, que produce una respuesta HTTP `404 Not Found`.
- Si la subcategoría existe, pero no tiene productos populares asociados, retorna un arreglo vacío (`[]`) con respuesta HTTP `200 OK`.
- Si existen productos populares asociados, retorna los resultados correspondientes.

---

# EmprendedoresService

## Dominio

Emprendedores.

## Módulo

`EmprendedoresModule`

## Estado

 Implementado

## Responsabilidad

`EmprendedoresService` gestiona las operaciones relacionadas con la información pública de los emprendedores registrados en BuenOrigen.

Actualmente permite:

- Obtener el listado de emprendedores.
- Obtener el perfil público de un emprendedor.
- Obtener los productos asociados a un emprendedor.

---

## Operaciones Implementadas

### obtenerEmprendedores()

Permite obtener los emprendedores disponibles en BuenOrigen.

Utilizado por:

```http
GET /emprendedores
```

Opcionalmente puede recibir:

```text
cantidad
```

para limitar el número de resultados.

Ejemplo:

```http
GET /emprendedores?cantidad=4
```

### Validación del parámetro `cantidad`

El endpoint `GET /emprendedores` permite utilizar opcionalmente el parámetro de consulta `cantidad`.

- Si se omite `cantidad`, la API devuelve el listado de emprendedores sin aplicar ese límite.
- Si se proporciona, el Controller comprueba que sea un número entero positivo.
- Si el valor es inválido, la API responde con `400 Bad Request`.
- Si es válido, el Controller entrega el valor numérico a `EmprendedoresService`, que limita la cantidad de resultados.

Por ejemplo:

`GET /emprendedores?cantidad=4`

En este caso, se solicitan como máximo cuatro emprendedores.

Conceptualmente:

```text
Emprendedores
     |
     | cantidad opcional
     v
Emprendedores seleccionados
     |
     | map
     v
EmprendedorResumenDto[]
```

---

### obtenerEmprendedorPorId()

Permite obtener la información pública detallada de un emprendedor.

Utilizado por:

```http
GET /emprendedores/:emprendedorId
```

La operación:

1. Busca al emprendedor mediante su identificador.
2. Verifica que exista.
3. Construye `EmprendedorDetalleDto`.
4. Si no existe, lanza `NotFoundException`.

---

### obtenerProductosPorEmprendedor()

Permite obtener los productos asociados a un emprendedor determinado.

Utilizado por:

```http
GET /emprendedores/:emprendedorId/productos
```

La operación primero verifica que el emprendedor exista.

Posteriormente delega la búsqueda de productos a:

```text
ProductosService
```

Conceptualmente:

```text
EmprendedoresController
          |
          v
EmprendedoresService
          |
          | verificar emprendedor
          v
ProductosService
          |
          | buscar por emprendedorId
          v
ProductoResumenDto[]
```

---

# Comunicación entre Services

En BuenOrigen, un Service puede utilizar otro Service cuando una funcionalidad necesita información perteneciente a otro dominio.

Actualmente existe la siguiente relación:

```text
EmprendedoresService
        |
        | utiliza
        v
ProductosService
```

Esto ocurre en:

```typescript
obtenerProductosPorEmprendedor()
```

El objetivo es evitar duplicar la lógica de productos dentro de `EmprendedoresService`.

---

## Inyección de Dependencias

Para que `EmprendedoresService` pueda utilizar `ProductosService`, `ProductosModule` debe exportarlo.

Conceptualmente:

```typescript
@Module({
  providers: [ProductosService],
  exports: [ProductosService],
})
export class ProductosModule {}
```

Posteriormente:

```text
EmprendedoresModule
        |
        | imports
        v
ProductosModule
```

y finalmente:

```typescript
constructor(
  private readonly productosService: ProductosService,
) {}
```

dentro de `EmprendedoresService`.

---

# FavoritosService

## Dominio

Favoritos.

## Módulo Propuesto

`FavoritosModule`

## Estado

 Pendiente de implementación

## Responsabilidad

Gestionar los productos guardados como favoritos por un usuario.

Actualmente se encuentran identificadas las siguientes operaciones:

```typescript
obtenerFavoritos()

agregarFavorito()

eliminarFavorito()
```

Endpoints relacionados:

```http
GET /favoritos

POST /favoritos/:productoId

DELETE /favoritos/:productoId
```

Funcionalidad relacionada:

[[Favoritos]]

> **Pendiente de definición:** establecer cómo se relacionarán los favoritos con el usuario autenticado.

---

# UsuariosService

## Dominio

Usuarios.

## Módulo Propuesto

`UsuariosModule`

## Estado

 Pendiente de implementación

## Responsabilidad

Gestionar la información asociada a las cuentas de usuario de BuenOrigen.

Entre las responsabilidades identificadas se encuentran:

- Consultar información del perfil.
- Actualizar información del perfil.
- Gestionar información relacionada con la cuenta.
- Diferenciar tipos o roles de usuario.

Funcionalidades relacionadas:

- [[Perfil de Usuario]]
- [[Autenticación]]

> **Pendiente de definición:** determinar las operaciones específicas de `UsuariosService` y la separación entre Usuarios y Autenticación.

---

# CarritoService

## Dominio

Carrito.

## Módulo Propuesto

`CarritoModule`

## Estado

 Pendiente de implementación

## Responsabilidad

Gestionar los productos incorporados al carrito de compras.

Operaciones actualmente identificadas:

```typescript
obtenerCarrito()

agregarProducto()

actualizarCantidad()

eliminarProducto()
```

Endpoints relacionados:

```http
GET /carrito

POST /carrito/items

PATCH /carrito/items/:productoId

DELETE /carrito/items/:productoId
```

Funcionalidad relacionada:

[[Carrito de Compras]]

---

# ArticulosService

## Dominio

Artículos.

## Módulo Propuesto

`ArticulosModule`

## Estado

 Pendiente de implementación

## Responsabilidad

Gestionar los contenidos publicados en el blog de BuenOrigen.

Actualmente se encuentra identificada inicialmente la operación:

```typescript
obtenerArticulos()
```

Endpoint relacionado:

```http
GET /articulos
```

Funcionalidad relacionada:

[[Artículos de nuestro Blog]]

A partir del sitemap podrán incorporarse posteriormente operaciones relacionadas con:

- Noticias.
- Consejos o Tips.
- Ideas.
- Detalle de artículo.

---

# Relación entre Endpoints y Services

| Endpoint | Service responsable | Estado |
| --- | --- | --- |
| `GET /productos` | `ProductosService` |  Implementado |
| `GET /productos/ofertas` | `ProductosService` |  Implementado |
| `GET /productos/mas-vendidos` | `ProductosService` |  Implementado |
| `GET /productos/nuevos` | `ProductosService` |  Implementado |
| `GET /productos/:productoId` | `ProductosService` | Implementado |
| `GET /productos/:productoId/huella-verde` | `ProductosService` |  Implementado |
| `GET /productos/:productoId/valoraciones` | `ProductosService` |  Implementado |
| `GET /productos/:productoId/relacionados` | `ProductosService` |  Implementado |
| `GET /categorias/:categoriaId/subcategorias` | `SubcategoriasService` |  Implementado |
| `GET /subcategorias/:subcategoriaId/productos` | `SubcategoriasService` |  Implementado |
| `GET /subcategorias/:subcategoriaId/productos/populares` | `SubcategoriasService` |  Implementado |
| `GET /emprendedores` | `EmprendedoresService` |  Implementado |
| `GET /emprendedores/:emprendedorId` | `EmprendedoresService` |  Implementado |
| `GET /emprendedores/:emprendedorId/productos` | `EmprendedoresService` + `ProductosService` |  Implementado |
| `GET /favoritos` | `FavoritosService` |  Pendiente |
| `POST /favoritos/:productoId` | `FavoritosService` |  Pendiente |
| `DELETE /favoritos/:productoId` | `FavoritosService` |  Pendiente |
| `GET /carrito` | `CarritoService` |  Pendiente |
| `POST /carrito/items` | `CarritoService` |  Pendiente |
| `PATCH /carrito/items/:productoId` | `CarritoService` |  Pendiente |
| `DELETE /carrito/items/:productoId` | `CarritoService` |  Pendiente |
| `GET /articulos` | `ArticulosService` |  Pendiente |

---

# Controller vs Service

Una de las principales separaciones de responsabilidades utilizadas en BuenOrigen es:

```text
Controller
    |
    | recibe HTTP
    v
Service
    |
    | aplica lógica
    v
Datos
```

Por ejemplo:

```typescript
@Get(':emprendedorId')
obtenerEmprendedorPorId(
  @Param('emprendedorId', ParseIntPipe) emprendedorId: number,
): EmprendedorDetalleDto {
  return this.emprendedoresService.obtenerEmprendedorPorId(
    emprendedorId,
  );
}
```

El Controller:

- Recibe `emprendedorId`.
- Utiliza `ParseIntPipe`.
- Llama al Service.

Mientras que el Service:

```text
Busca el emprendedor
        |
        v
Verifica existencia
        |
        v
Aplica reglas
        |
        v
Construye DTO
        |
        v
Retorna resultado
```

---

# Criterio para Crear un Service

No se debe crear necesariamente un Service por cada pantalla de Frontend.

Un Service debería responder principalmente a una responsabilidad de negocio.

Por ejemplo:

```text
Página de Inicio
├── Carrusel de Ofertas
├── Productos Populares
└── Productos Nuevos
```

Estas son tres secciones visuales distintas, pero todas trabajan sobre el mismo dominio:

```text
Productos
```

Por lo tanto, pueden utilizar:

```text
ProductosService
```

en lugar de crear:

```text
OfertasService
PopularesService
NuevosService
```

De esta forma se mantiene la lógica agrupada según el dominio al que pertenece.

---

# Principio de Reutilización

Cuando una operación pertenece claramente a otro dominio, se deberá evaluar reutilizar el Service correspondiente en lugar de duplicar la lógica.

Ejemplo actual:

```text
EmprendedoresService
        |
        | necesita productos
        v
ProductosService
```

En lugar de mantener un segundo arreglo independiente de productos dentro de `EmprendedoresService`.

Esto permite:

- Reducir duplicación.
- Mantener una única fuente de lógica.
- Separar responsabilidades.
- Facilitar cambios futuros.
- Mantener mayor coherencia entre módulos.

---

# Estado General

## Services Implementados

```text
ProductosService          
SubcategoriasService      
EmprendedoresService      
```

## Services Identificados y Pendientes

```text
FavoritosService          
UsuariosService           
CarritoService            
ArticulosService          
```

Nuevos Services podrán incorporarse a medida que se definan funcionalidades adicionales del sitemap y las reglas de negocio de BuenOrigen.

---

# Relación con otras páginas de la Wiki

La documentación de Services debe mantenerse sincronizada con:

- [[Módulos y Dominios]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

Conceptualmente:

```text
Funcionalidad
      |
      v
Dominio / Módulo
      |
      v
Service
      |
      v
Endpoint
      |
      v
DTO
      |
      v
OpenAPI / Swagger
```

El objetivo es que la Wiki refleje tanto el diseño funcional como la implementación real del Backend de BuenOrigen.