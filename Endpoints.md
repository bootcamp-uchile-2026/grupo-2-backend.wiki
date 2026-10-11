# Endpoints

Esta página centraliza los endpoints identificados para la API Backend de BuenOrigen.

Cada endpoint representa una interfaz de comunicación entre el Backend y las aplicaciones Frontend y Mobile.

La descripción funcional y las reglas de negocio se encuentran documentadas en las páginas correspondientes de la Wiki.

Los contratos de datos utilizados por estas operaciones se encuentran centralizados en [[DTOs]]. Para las funcionalidades pendientes, los DTO son nombres de referencia propuestos y no necesariamente clases existentes en el código.

---

## Catálogo de Endpoints


- **Implementado:** el endpoint se encuentra actualmente disponible en el código Backend (en la rama `develop`).
- **Pendiente:** el endpoint se encuentra definido en la Wiki, pero todavía no ha sido implementado en el código.

| Método   | Endpoint                                          | Funcionalidad                                  | Estado          | Archivo de código |
| -------- | ------------------------------------------------- | ---------------------------------------------- | --------------- | ----------------- |
| `GET`    | `/productos/ofertas`                              | [[Carrusel de Ofertas]]                        |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/productos/mas-vendidos`                         | [[Productos más Populares]]                    |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/productos/nuevos`                               | [[Novedades o Nuevos Productos]]               |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/productos`                                      | [[Búsqueda de Productos]]                      |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/productos/:productoId`                          | [[Detalle de Producto]]                        |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/productos/:productoId/huella-verde`             | [[Huella Verde del Producto]]                  |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/productos/:productoId/valoraciones`             | [[Valoraciones de Producto]]                   |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/productos/:productoId/relacionados`             | [[Productos Relacionados]]                     |  Implementado | [productos.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/productos/productos.controller.ts) |
| `GET`    | `/categorias/:categoriaId/subcategorias`          | [[Subcategorías Existentes]]                   |  Implementado | [subcategorias.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/subcategorias/subcategorias.controller.ts) |
| `GET`    | `/subcategorias/:subcategoriaId/productos`        | [[Productos por Subcategoría]]                 |  Implementado | [subcategorias.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/subcategorias/subcategorias.controller.ts) |
| `GET`    | `/subcategorias/:subcategoriaId/productos/populares` | [[Productos más Populares por Subcategoría]] |  Implementado | [subcategorias.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/subcategorias/subcategorias.controller.ts) |
| `GET`    | `/emprendedores`                                  | [[Nuestros Emprendedores]]                     |  Implementado | [emprendedores.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/emprendedores/emprendedores.controller.ts) |
| `GET`    | `/emprendedores/:emprendedorId`                   | [[Perfil de Emprendedor]]                      |  Implementado | [emprendedores.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/emprendedores/emprendedores.controller.ts) |
| `GET`    | `/emprendedores/:emprendedorId/productos`         | [[Productos del Emprendedor]]                  |  Implementado | [emprendedores.controller.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/emprendedores/emprendedores.controller.ts) |
| `POST` | `/auth/login` | [[Autenticación]] | Pendiente | — |
| `POST` | `/usuario` | [[Registro de Usuario]] | Pendiente | — |
| `GET` | `/usuario/me` | [[Perfil de Usuario]] | Pendiente | — |
| `GET` | `/usuarios/me/direcciones` | [[Direcciones]] | Pendiente | — |
| `POST` | `/usuarios/me/direcciones` | [[Direcciones]] | Pendiente | — |
| `DELETE` | `/usuarios/me/direcciones/:direccionId` | [[Direcciones]] | Pendiente | — |
| `GET` | `/compras` | [[Mis Compras]] | Pendiente | — |
| `GET` | `/devoluciones` | [[Devoluciones]] | Pendiente | — |
| `GET` | `/puntos` | [[Puntos Verdes]] | Pendiente | — |
| `GET`    | `/articulos`                                      | [[Artículos de nuestro Blog]]                  | Pendiente    | — |
| `GET`    | `/favoritos`                                      | [[Favoritos]]                                  | Pendiente    | — |
| `POST`   | `/favoritos/:productoId`                         | [[Favoritos]]                                  | Pendiente    | — |
| `DELETE` | `/favoritos/:productoId`                         | [[Favoritos]]                                  | Pendiente    | — |
| `GET`    | `/carrito`                                        | [[Carrito de Compras]]                         | Pendiente    | — |
| `POST`   | `/carrito/items`                                  | [[Carrito de Compras]]                         | Pendiente    | — |
| `PATCH`  | `/carrito/items/:productoId`                     | [[Carrito de Compras]]                         | Pendiente    | — |
| `DELETE` | `/carrito/items/:productoId`                     | [[Carrito de Compras]]                         | Pendiente    | — |

---

**Nota de alcance:** «Implementado» indica que el endpoint existe en la rama `develop`; no implica que Frontend o Mobile ya lo consuman. Los contratos de endpoints pendientes son propuestas sujetas a definición e implementación. Las validaciones de `cantidad` desarrolladas en el PR #23 están pendientes de integración a `develop` al momento de esta revisión.

---

# Productos

## `GET /productos/ofertas`

Obtiene los productos que poseen un precio de oferta.

### Funcionalidad asociada

[[Carrusel de Ofertas]]

### Datos de entrada

No requiere body de entrada.

### DTO de salida

[ProductoOfertaDto\[\]](DTOs#productoofertadto)

### Respuesta esperada

```text
200 OK
```

---

## `GET /productos/mas-vendidos`

Obtiene una cantidad determinada de los productos más vendidos de BuenOrigen.

### Query Parameter

| Parámetro  | Tipo   | Requerido | Descripción                                             |
| ---------- | ------ | --------- | ------------------------------------------------------- |
| `cantidad` | number | Sí        |Cantidad de productos más vendidos que se desea obtener. Debe ser un número entero positivo. |

### Ejemplo

```http
GET /productos/mas-vendidos?cantidad=5
```

### Funcionalidad asociada

[[Productos más Populares]]

### DTO de salida

[ProductoMasVendidoDto\[\]](DTOs#productomasvendidodto)

### Respuesta esperada

```text
200 OK
```
En la implementación del PR #23 (pendiente de integración en `develop`), si el parámetro `cantidad` no corresponde a un número entero positivo o no se proporciona, el Backend responde:

`400 Bad Request`
---

## `GET /productos/nuevos`

Obtiene los productos recientemente incorporados al catálogo de BuenOrigen.

### Funcionalidad asociada

[[Novedades o Nuevos Productos]]

### Datos de entrada

No requiere body de entrada.

### DTO de salida

[ProductoResumenNuevosDto\[\]](DTOs#productoresumennuevosdto)

### Respuesta esperada

```text
200 OK
```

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

[ProductoBusquedaDto\[\]](DTOs#productobusquedadto)

### Respuesta esperada

```text
200 OK
```

Si no existen productos que coincidan con la búsqueda, el Backend devuelve:

```json
[]
```

---

## `GET /productos/:productoId`

Obtiene la información detallada de un producto específico.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                       |
| ------------ | ------ | --------- | ------------------------------------------------- |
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

```text
200 OK
```

Si el producto solicitado no existe:

```text
404 Not Found
```

---

## `GET /productos/:productoId/huella-verde`

Obtiene la información de sustentabilidad asociada a un producto específico.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                                     |
| ------------ | ------ | --------- | --------------------------------------------------------------- |
| `productoId` | number | Sí        | Identificador del producto cuya Huella Verde se desea consultar |

### Ejemplo

```http
GET /productos/1/huella-verde
```

### Funcionalidad asociada

[[Huella Verde del Producto]]

### Datos de entrada

No requiere body de entrada.

El producto se identifica mediante el parámetro `productoId` incluido en la ruta.

### DTO de salida

[HuellaVerdeProductoDto](DTOs#huellaverdeproductodto)

### Respuesta esperada

```text
200 OK
```

Ejemplo:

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

Si el producto existe pero todavía no posee información completa de Huella Verde, el Backend podrá responder:

```json
{
  "calificacionSustentable": null,
  "materiales": [],
  "elaboracion": null
}
```

Si el producto solicitado no existe:

```text
404 Not Found
```

---

## `GET /productos/:productoId/valoraciones`

Obtiene las valoraciones públicas asociadas a un producto específico.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                                       |
| ------------ | ------ | --------- | ----------------------------------------------------------------- |
| `productoId` | number | Sí        | Identificador del producto cuyas valoraciones se desean consultar |

### Ejemplo

```http
GET /productos/1/valoraciones
```

### Funcionalidad asociada

[[Valoraciones de Producto]]

### Datos de entrada

No requiere body de entrada.

El producto se identifica mediante el parámetro `productoId` incluido en la ruta.

### DTO de salida

[ValoracionDetalleDto\[\]](DTOs#valoraciondetalledto)

### Respuesta esperada

```text
200 OK
```

Ejemplo:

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

Si el producto existe pero no posee valoraciones públicas, el Backend deberá devolver:

```json
[]
```

Si el producto solicitado no existe:

```text
404 Not Found
```

---

## `GET /productos/:productoId/relacionados`

Obtiene productos relacionados con un producto específico.

En la implementación actual se consideran relacionados aquellos productos que pertenecen a la misma subcategoría que el producto consultado.

### Path Parameter

| Parámetro    | Tipo   | Requerido | Descripción                                                                      |
| ------------ | ------ | --------- | -------------------------------------------------------------------------------- |
| `productoId` | number | Sí        | Identificador del producto para el cual se desean obtener productos relacionados |

### Query Parameter

| Parámetro  | Tipo   | Requerido | Descripción                                                    |
| ---------- | ------ | --------- | -------------------------------------------------------------- |
| `cantidad` | number | Sí        | Cantidad máxima de productos relacionados que se desea obtener. Debe ser un número entero positivo. |

### Ejemplo

```http
GET /productos/1/relacionados?cantidad=4
```

### Funcionalidad asociada

[[Productos Relacionados]]

### Datos de entrada

No requiere body de entrada.

El producto se identifica mediante `productoId` y la cantidad máxima de resultados mediante el query parameter `cantidad`.

### DTO de salida

[ProductoRelacionadoDto\[\]](DTOs#productorelacionadodto)

### Respuesta esperada

```text
200 OK
```
En la implementación del PR #23 (pendiente de integración en `develop`), si el parámetro `cantidad` no corresponde a un número entero positivo o no se proporciona, el Backend responde:

`400 Bad Request`

Ejemplo:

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

Si el producto existe pero no posee productos relacionados, el Backend deberá devolver:

```json
[]
```

Si el producto solicitado no existe:

```text
404 Not Found
```

### Criterio actual de relación

Los productos relacionados deberán:

- Pertenecer a la misma subcategoría que el producto consultado.
- Ser distintos del producto consultado.
- Ordenarse por `ventasUltimoMes`, de mayor a menor.
- Limitarse según el parámetro `cantidad`.

---





# Subcategorías

## `GET /categorias/:categoriaId/subcategorias`

Obtiene las subcategorías asociadas a una categoría específica del catálogo, utilizadas para la navegación y filtrado de productos.

### Path Parameter

| Parámetro     | Tipo   | Requerido | Descripción                                                           |
| ------------- | ------ | --------- | --------------------------------------------------------------------- |
| `categoriaId` | number | Sí        | Identificador de la categoría cuyas subcategorías se desean consultar |

### Ejemplo

```http
GET /categorias/3/subcategorias
```

### Funcionalidad asociada

[[Subcategorías Existentes]]

### DTO de salida

[SubCategoriaDto\[\]](DTOs#subcategoriadto)

### Respuesta esperada

```text
200 OK
```

---

## `GET /subcategorias/:subcategoriaId/productos`

Obtiene los productos asociados a una subcategoría específica del catálogo, permitiendo mostrar los productos correspondientes a la subcategoría actualmente visualizada.

### Path Parameter

| Parámetro        | Tipo   | Requerido | Descripción                                                          |
| ---------------- | ------ | --------- | -------------------------------------------------------------------- |
| `subcategoriaId` | number | Sí        | Identificador de la subcategoría cuyos productos se desean consultar |

### Ejemplo

```http
GET /subcategorias/5/productos
```

### Funcionalidad asociada

[[Productos por Subcategoría]]

### DTO de salida

[ProductoSubCategoriaDto\[\]](DTOs#productosubcategoriadto)

### Respuesta esperada

```text
200 OK
```

### Consideraciones

Si la subcategoría indicada no existe, el Backend deberá responder con:

```text
404 Not Found
```

Si la subcategoría existe pero no posee productos asociados, deberá retornar:

```text
200 OK
```

con una lista vacía:

```json
[]
```

---

## `GET /subcategorias/:subcategoriaId/productos/populares`

Obtiene los productos populares asociados a una subcategoría específica del catálogo, permitiendo mostrar los productos más vendidos correspondientes a la subcategoría actualmente visualizada.

### Path Parameter

| Parámetro        | Tipo   | Requerido | Descripción                                                                  |
| ---------------- | ------ | --------- | ---------------------------------------------------------------------------- |
| `subcategoriaId` | number | Sí        | Identificador de la subcategoría cuyos productos populares se desean obtener |

### Query Parameter

| Parámetro  | Tipo   | Requerido | Descripción                                                         |
| ---------- | ------ | --------- | ------------------------------------------------------------------- |
| `cantidad` | number | No        | Cantidad máxima de productos populares a retornar. Por defecto es 4 |

### Ejemplo

```http
GET /subcategorias/12/productos/populares
```

### Funcionalidad asociada

[[Productos más Populares por Subcategoría]]

### DTO de salida

[PopularSubCategoriaDto\[\]](DTOs#popularsubcategoriadto)

### Respuesta esperada

```text
200 OK
```

Retorna un arreglo de objetos `PopularSubCategoriaDto` con los productos más populares de la subcategoría indicada.

### Consideraciones

Si la subcategoría indicada no existe, el Backend deberá responder con:

```text
404 Not Found
```

Si la subcategoría existe pero no posee productos asociados, deberá retornar:

```text
200 OK
```

con una lista vacía:

```json
[]
```
---





# Usuarios — contratos propuestos

> **Estado: Pendiente.** Los endpoints de esta sección son contratos preliminares identificados a partir de requerimientos funcionales. No están implementados en `develop`; sus rutas, DTO y códigos HTTP deberán validarse durante su desarrollo.


## `POST /auth/login`

Permite autenticar a un usuario registrado en BuenOrigen mediante sus credenciales de acceso.

El endpoint valida las credenciales proporcionadas y, si son correctas, permite obtener la información necesaria para mantener la sesión autenticada del usuario.

### Funcionalidad asociada

[[Autenticación]]

### Datos de entrada

Requiere un body con las credenciales del usuario.

### Body

| Campo      | Tipo   | Requerido | Descripción                         |
| ---------- | ------ | --------- | ----------------------------------- |
| `email`    | string | Sí        | Correo electrónico del usuario      |
| `password` | string | Sí        | Contraseña del usuario              |

### Ejemplo

```http
POST /auth/login
Content-Type: application/json
{
  "email": "usuario@ejemplo.cl",
  "password": "contraseña123"
}
```

### DTO de entrada

[LoginDto](DTOs#usuariologindto)

### DTO de salida

[LoginResponseDto](DTOs#usuariologinresponsedto)

### Respuesta esperada

```text
200 OK
```

junto con la información necesaria para identificar al usuario autenticado y mantener su sesión.

Si las credenciales son incorrectas, el Backend podrá devolver:

```text
401 Unauthorized
```
---


## `POST /usuario`

Registra un nuevo usuario en BuenOrigen a partir de la información proporcionada por el usuario.

### Funcionalidad asociada

[[Registro de Usuario]]

### Datos de entrada

Requiere un body con la información necesaria para registrar al usuario.

### Body

| Campo      | Tipo   | Requerido | Descripción                    |
| ---------- | ------ | --------- | ------------------------------ |
| `nombre`   | string | Sí        | Nombre del usuario             |
| `email`    | string | Sí        | Correo electrónico del usuario |
| `password` | string | Sí        | Contraseña del usuario         |

### Ejemplo

```http
POST /usuario
Content-Type: application/json
{
  "nombre": "Juan Pérez",
  "email": "juan@ejemplo.cl",
  "password": "123456"
}
```

### DTO de entrada

[RegistroUsuarioDto](DTOs#registrousuariodto)

### DTO de salida

[RegistroUsuarioResponseDto](DTOs#registrousuarioresponsedto)

### Respuesta esperada

```text
201 Created
```

Si la información proporcionada no es válida:

```text
400 Bad Request
```

---


## `GET /usuario/me`

Consulta la información del perfil del usuario autenticado en BuenOrigen.

### Funcionalidad asociada

[[Perfil de Usuario]]

### Datos de entrada

No requiere body de entrada. 

La identificación del usuario se obtiene mediante las credenciales de autenticación incluidas en la solicitud.

### Ejemplo

```http
GET /usuario/me
Authorization: Bearer <token>
```

### DTO de salida

[UsuarioPerfilDto](DTOs#usuarioperfildto)

### Respuesta esperada

```text
200 OK
```

Devuelve la información correspondiente al perfil del usuario autenticado.

Si el usuario no se encuentra autenticado:

```text
401 Unauthorized
```

---


## `GET /usuarios/me/direcciones`

Obtiene las direcciones asociadas al usuario autenticado en BuenOrigen.

### Funcionalidad asociada

[[Direcciones]]

### Datos de entrada

No requiere body de entrada.

La identificación del usuario se obtiene mediante las credenciales de autenticación incluidas en la solicitud.

### Ejemplo

```http
GET /usuarios/me/direcciones
Authorization: Bearer <token>
```

### DTO de salida

[DireccionDto[]](DTOs#direcciondto)

### Respuesta esperada

```text
200 OK
```

Devuelve un arreglo con las direcciones asociadas al usuario autenticado.

Si el usuario no posee direcciones registradas, el Backend deberá devolver:

```text
[]
```

Si el usuario no se encuentra autenticado:

```text
401 Unauthorized
```

---


## `POST /usuarios/me/direcciones`

Agrega una nueva dirección a la cuenta del usuario autenticado en BuenOrigen.

### Funcionalidad asociada

[[Direcciones]]

### Datos de entrada

Requiere un body con la información necesaria para registrar la nueva dirección.

### Body

Los datos enviados deben corresponder al DTO de entrada definido para la creación de una dirección.

### Ejemplo

```http
POST /usuarios/me/direcciones
Authorization: Bearer <token>
Content-Type: application/json

{
  "calle": "Av. Siempre Viva",
  "numero": 123,
  "comuna": "Santiago"
}
```
### DTO de entrada

[DireccionNuevaDto](DTOs#direccionnuevadto)

### DTO de salida

[DireccionDto[]](DTOs#direcciondto)

### Respuesta esperada

```text
201 Created
```

Devuelve las direcciones asociadas al usuario, incluyendo la nueva dirección registrada.

Si el usuario no se encuentra autenticado:

```text
401 Unauthorized
```

Si la información proporcionada no es válida:

```text
400 Bad Request
```

---


## `DELETE /usuarios/me/direcciones/:direccionId`

Elimina una dirección asociada al usuario autenticado en BuenOrigen.

### Funcionalidad asociada

[[Direcciones]]

### Path Parameter

| Parámetro     | Tipo   | Requerido | Descripción                                  |
| ------------- | ------ | --------- | -------------------------------------------- |
| `direccionId` | number | Sí        | Identificador de la dirección que se desea eliminar |

### Datos de entrada

No requiere body de entrada.

La dirección que se desea eliminar se identifica mediante el parámetro `direccionId` incluido en la ruta.

### Ejemplo

```http
DELETE /usuarios/me/direcciones/15
Authorization: Bearer <token>
```

### Respuesta esperada

```text
204 No Content
```

Si el usuario no se encuentra autenticado:

```text
401 Unauthorized
```

Si la dirección no existe o no está asociada al usuario autenticado:

```text
404 Not Found
```


---

## `GET /compras`

Obtiene las compras asociadas al usuario autenticado en BuenOrigen.

### Funcionalidad asociada

[[Mis Compras]]

### Datos de entrada

No requiere body de entrada.

La identificación del usuario se obtiene mediante las credenciales de autenticación incluidas en la solicitud.

### Ejemplo

```http
GET /compras
Authorization: Bearer <token>
```

### DTO de salida

[ComprasDto[]](DTOs#comprasdto)

### Respuesta esperada

```text
200 OK
```

Devuelve un arreglo con las compras asociadas al usuario autenticado.

Si el usuario no posee compras registradas, el Backend deberá devolver:

```text
[]
```

Si el usuario no se encuentra autenticado:

```text
401 Unauthorized
```

---

## `GET /devoluciones`

Obtiene las devoluciones asociadas al usuario autenticado en BuenOrigen.

### Funcionalidad asociada

[[Devoluciones]]

### Datos de entrada

No requiere body de entrada.

La identificación del usuario se obtiene mediante las credenciales de autenticación incluidas en la solicitud.

### Ejemplo

```http
GET /devoluciones
Authorization: Bearer <token>
```

### DTO de salida

[DevolucionDto[]](DTOs#devoluciondto)

### Respuesta esperada

```text
200 OK
```

Devuelve un arreglo con las devoluciones asociadas al usuario autenticado.

Si el usuario no posee devoluciones registradas, el Backend deberá devolver:

```text
[]
```

Si el usuario no se encuentra autenticado:

```text
401 Unauthorized
```

---

## `GET /puntos`

Obtiene los puntos asociados al usuario autenticado en BuenOrigen.

### Funcionalidad asociada

[[Puntos Verdes]]

### Datos de entrada

No requiere body de entrada.

La identificación del usuario se obtiene mediante las credenciales de autenticación incluidas en la solicitud.

### Ejemplo

```http
GET /puntos
Authorization: Bearer <token>
```

### DTO de salida

[PuntoDto[]](DTOs#puntodto)

### Respuesta esperada

```text
200 OK
```

Devuelve un arreglo con los puntos asociados al usuario autenticado.

Si el usuario no posee puntos registrados, el Backend deberá devolver:

```text
[]
```

Si el usuario no se encuentra autenticado:

```text
401 Unauthorized
```

---





# Emprendedores

## `GET /emprendedores`

Obtiene los emprendedores registrados en BuenOrigen.

El endpoint puede utilizarse para obtener el directorio de emprendedores o una cantidad limitada de resultados para secciones específicas de la plataforma, como la página de inicio.

### Query Parameter

| Parámetro  | Tipo   | Requerido | Descripción                                           |
| ---------- | ------ | --------- | ----------------------------------------------------- |
| `cantidad` | number | No        | Cantidad máxima de emprendedores que se desea obtener. Debe ser un número entero positivo. |

Si el parámetro `cantidad` no es enviado, el Backend podrá devolver todos los emprendedores disponibles.

### Ejemplos

Obtener el directorio de emprendedores:

```http
GET /emprendedores
```

Obtener una cantidad limitada:

```http
GET /emprendedores?cantidad=4
```

### Funcionalidad asociada

[[Nuestros Emprendedores]]

### Datos de entrada

No requiere body de entrada.

Opcionalmente puede recibir el query parameter `cantidad`.

### DTO de salida

[EmprendedorResumenDto\[\]](DTOs#emprendedorresumendto)

### Respuesta esperada

```text
200 OK
```
En la implementación del PR #23 (pendiente de integración en `develop`), si se proporciona el parámetro `cantidad` y este no corresponde a un número entero positivo, el Backend responde:

`400 Bad Request`

Si no existen emprendedores disponibles, el Backend podrá devolver:

```json
[]
```

---

## `GET /emprendedores/:emprendedorId`

Obtiene la información pública detallada de un emprendedor específico.

### Path Parameter

| Parámetro       | Tipo   | Requerido | Descripción                                            |
| --------------- | ------ | --------- | ------------------------------------------------------ |
| `emprendedorId` | number | Sí        | Identificador del emprendedor que se desea consultar   |

### Ejemplo

```http
GET /emprendedores/2
```

### Funcionalidad asociada

[[Perfil de Emprendedor]]

### Datos de entrada

No requiere body de entrada.

El emprendedor se identifica mediante el parámetro `emprendedorId` incluido en la ruta.

### DTO de salida

[EmprendedorDetalleDto](DTOs#emprendedordetalledto)

### Respuesta esperada

```text
200 OK
```

Ejemplo:

```json
{
  "id": 2,
  "nombre": "EcoRaíz",
  "descripcion": "Emprendimiento dedicado a la elaboración de productos sustentables para el hogar.",
  "imagenUrl": "https://ejemplo.cl/imagenes/emprendedores/ecoraiz.jpg",
  "historia": "EcoRaíz nació con el objetivo de crear alternativas sustentables para el uso cotidiano."
}
```

Si el emprendedor solicitado no existe:

```text
404 Not Found
```

### Consideraciones

La respuesta deberá contener únicamente información pública del emprendedor.

No deberán exponerse credenciales, información de autenticación, datos administrativos u otra información privada asociada a su cuenta.

---

## `GET /emprendedores/:emprendedorId/productos`

Obtiene los productos asociados a un emprendedor específico.

### Path Parameter

| Parámetro       | Tipo   | Requerido | Descripción                                                        |
| --------------- | ------ | --------- | ------------------------------------------------------------------ |
| `emprendedorId` | number | Sí        | Identificador del emprendedor cuyos productos se desean consultar  |

### Ejemplo

```http
GET /emprendedores/2/productos
```

### Funcionalidad asociada

[[Productos del Emprendedor]]

### Datos de entrada

No requiere body de entrada.

El emprendedor se identifica mediante el parámetro `emprendedorId` incluido en la ruta.

### DTO de salida

[ProductoResumenDto\[\]](DTOs#productoresumendto)

### Respuesta esperada

```text
200 OK
```

Ejemplo:

```json
[
  {
    "id": 10,
    "marca": "EcoRaíz",
    "nombre": "Bolsa Reutilizable de Algodón",
    "precio": 5990,
    "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
  },
  {
    "id": 15,
    "marca": "EcoRaíz",
    "nombre": "Set de Bolsas para Compras",
    "precio": 8990,
    "imagenUrl": "https://ejemplo.cl/imagenes/set-bolsas.jpg"
  }
]
```

Si el emprendedor existe pero no posee productos asociados, el Backend deberá devolver:

```json
[]
```

Si el emprendedor solicitado no existe:

```text
404 Not Found
```

### Relación con Producto

Cada producto deberá poder identificar al emprendedor al cual pertenece.

Conceptualmente:

```text
Emprendedor
     |
     | 1
     |
     | N
     v
Producto
```

La relación podrá establecerse mediante un identificador del emprendedor almacenado en el producto:

```text
Producto
    |
    v
emprendedorId
```

### Consideraciones

> **Pendiente de definición:** determinar si deberán excluirse productos desactivados, sin stock o no publicados.

> **Pendiente de definición:** determinar si este endpoint deberá admitir filtros, ordenamiento o paginación.

---

# Artículos — contrato propuesto

> **Estado: Pendiente.** El siguiente endpoint es una propuesta y aún no está implementado en `develop`.

## `GET /articulos`

Obtiene una selección de artículos publicados en el blog de BuenOrigen.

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

[ArticuloResumenDto\[\]](DTOs#articuloresumendto)

### Respuesta esperada

```text
200 OK
```

---

# Favoritos — contratos propuestos

> **Estado: Pendiente.** Los siguientes endpoints son propuestas y aún no están implementados en `develop`.

## `GET /favoritos`

Obtiene los productos guardados como favoritos por el comprador.

### Funcionalidad asociada

[[Favoritos]]

### Datos de entrada

No requiere body de entrada.

### DTO de salida

[ProductoFavoritoDto\[\]](DTOs#productofavoritodto)

### Respuesta esperada

```text
200 OK
```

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

```text
201 Created
```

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

```text
204 No Content
```

---

# Carrito — contratos propuestos

> **Estado: Pendiente.** Los siguientes endpoints son propuestas y aún no están implementados en `develop`.

## `GET /carrito`

Obtiene el estado actual del carrito de compras asociado al comprador o a su sesión.

### Funcionalidad asociada

[[Carrito de Compras]]

### Datos de entrada

No requiere body de entrada.

### DTO de salida

[CarritoResumenDto](DTOs#carritoresumendto)

### Respuesta esperada

```text
200 OK
```

---

## `POST /carrito/items`

Agrega un producto al carrito de compras.

### DTO de entrada

[AgregarProductoCarritoDto](DTOs#agregarproductocarritodto)

### Funcionalidad asociada

[[Carrito de Compras]]

### Respuesta esperada

```text
201 Created
```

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

```text
200 OK
```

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

```text
204 No Content
```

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

Cuando se solicite un recurso específico que no exista, el Backend podrá responder con:

```text
404 Not Found
```

Las operaciones de creación podrán utilizar:

```text
201 Created
```

Las operaciones de eliminación que no necesiten retornar contenido podrán utilizar:

```text
204 No Content
```

Otros códigos de error específicos podrán incorporarse de acuerdo con las reglas de negocio y la implementación de los servicios.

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

Para consultar información complementaria de un producto:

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
 obtenerHuellaVerde()
        |
        v
HuellaVerdeProductoDto
```

Para consultar valoraciones:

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
 obtenerValoraciones()
        |
        v
ValoracionDetalleDto[]
```

Para consultar productos relacionados:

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
obtenerProductosRelacionados()
        |
        v
ProductoRelacionadoDto[]
```

Para consultar el perfil público de un emprendedor:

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
obtenerEmprendedorPorId()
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
obtenerProductosPorEmprendedor()
        |
        v
ProductoResumenDto[]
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
- Huella Verde del Producto.
- Valoraciones de Producto.
- Productos Relacionados.
- Subcategorías.
- Productos por Subcategoría.
- Productos más Populares por Subcategoría.
- Directorio de Emprendedores.
- Perfil de Emprendedor.
- Productos del Emprendedor.
- Artículos.
- Favoritos.
- Carrito de compras.

Los contratos de entrada y salida asociados se encuentran centralizados en [[DTOs]].