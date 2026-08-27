# Funcionalidades Backend

Esta página identifica las principales funcionalidades que deberá soportar la API Backend de **BuenOrigen**.

Las funcionalidades se determinan a partir de los requerimientos del producto, el backlog, el sitemap, la arquitectura funcional y los flujos definidos por UX/UI.

El Backend no es responsable de la representación visual de estas funcionalidades, sino de proporcionar los datos, aplicar las reglas de negocio y ejecutar las operaciones necesarias para que las aplicaciones Frontend y Mobile puedan implementarlas.

---

# Objetivo

Identificar las necesidades funcionales que requieren soporte Backend y relacionarlas con:

- Los dominios de negocio.
- Los módulos de NestJS.
- Los Services responsables.
- Los endpoints de la API.
- Los DTO utilizados para comunicar información.
- El estado actual de implementación.

La definición detallada de los contratos HTTP se encuentra centralizada en [[Endpoints]].

La estructura de los datos utilizados por estos contratos se encuentra centralizada en [[DTOs]].

---

# Estados

Para representar el avance de cada funcionalidad se utilizarán los siguientes estados:

- **Implementada:** existe actualmente soporte Backend para la funcionalidad.
- **Pendiente:** la funcionalidad ha sido identificada, pero todavía no ha sido implementada.
- **Parcial / por definir:** existe parte de la funcionalidad o todavía existen reglas de negocio pendientes de definición.

---

# Funcionalidades de la Página de Inicio

La página de inicio de BuenOrigen consume información proveniente de distintos dominios Backend.

Actualmente se identifican las siguientes funcionalidades.

---

## Productos en Oferta

Funcionalidad relacionada:

[[Carrusel de Ofertas]]

### Necesidad Backend

La aplicación deberá poder obtener los productos que poseen una oferta.

El Backend deberá:

- Consultar los productos del catálogo.
- Identificar los productos que poseen precio de oferta.
- Entregar el precio normal.
- Entregar el precio de oferta.
- Calcular el porcentaje de descuento.
- Entregar la información necesaria para representar cada producto.

### Dominio

Productos.

### Módulo

`ProductosModule`

### Service

`ProductosService`

### Endpoint

```http
GET /productos/ofertas
```

### Estado

 Implementada.

> **Pendiente de evolución:** incorporar reglas temporales de vigencia de oferta si posteriormente se agregan fechas de inicio y término.

---

## Productos más Populares

Funcionalidad relacionada:

[[Productos más Populares]]

### Necesidad Backend

La aplicación deberá poder obtener una selección de los productos más vendidos o populares de BuenOrigen.

El Backend deberá:

- Consultar los productos disponibles.
- Ordenarlos según el criterio de popularidad definido.
- Limitar los resultados según la cantidad solicitada.
- Entregar información resumida de cada producto.

### Criterio actual

Actualmente se utiliza:

```text
ventasUltimoMes
```

como criterio para ordenar los productos.

### Dominio

Productos.

### Módulo

`ProductosModule`

### Service

`ProductosService`

### Endpoint

```http
GET /productos/mas-vendidos?cantidad=5
```

### Estado

 Implementada.

---

## Nuevos Productos

Funcionalidad relacionada:

[[Novedades o Nuevos Productos]]

### Necesidad Backend

La aplicación deberá permitir mostrar los productos incorporados recientemente al catálogo de BuenOrigen.

El Backend deberá:

- Consultar los productos.
- Ordenarlos por fecha de creación.
- Presentar primero los productos más recientes.
- Entregar información resumida de cada producto.

### Criterio actual

Actualmente se utiliza:

```text
fechaCreacion
```

para determinar el orden de los productos.

### Dominio

Productos.

### Módulo

`ProductosModule`

### Service

`ProductosService`

### Endpoint

```http
GET /productos/nuevos
```

### Estado

 Implementada.

---

## Nuestros Emprendedores

Funcionalidad relacionada:

[[Nuestros Emprendedores]]

### Necesidad Backend

La página de inicio deberá poder mostrar una selección de emprendedores disponibles en BuenOrigen.

El Backend deberá:

- Consultar los emprendedores registrados.
- Entregar información resumida.
- Permitir limitar la cantidad de resultados cuando corresponda.

### Dominio

Emprendedores.

### Módulo

`EmprendedoresModule`

### Service

`EmprendedoresService`

### Endpoint

```http
GET /emprendedores
```

Opcionalmente:

```http
GET /emprendedores?cantidad=4
```

### Estado

 Implementada.

---

## Artículos del Blog

Funcionalidad relacionada:

[[Artículos de nuestro Blog]]

### Necesidad Backend

La página de inicio deberá poder obtener una selección de artículos publicados en el blog de BuenOrigen.

El Backend deberá:

- Consultar los artículos publicados.
- Entregar información resumida.
- Permitir limitar la cantidad de resultados cuando corresponda.

### Dominio

Artículos.

### Módulo Propuesto

`ArticulosModule`

### Service Propuesto

`ArticulosService`

### Endpoint identificado

```http
GET /articulos
```

### Estado

 Pendiente.

---

# Funcionalidades de Productos

---

## Búsqueda de Productos

Funcionalidad relacionada:

[[Búsqueda de Productos]]

### Necesidad Backend

Permitir buscar productos del catálogo mediante un término proporcionado por el usuario.

El Backend deberá:

- Recibir el término de búsqueda.
- Compararlo con la información disponible de los productos.
- Entregar los productos coincidentes.
- Retornar una lista vacía cuando no existan coincidencias.

### Dominio

Productos.

### Endpoint

```http
GET /productos?buscar=bolsa
```

### Estado

 Implementada.

---

## Detalle de Producto

Funcionalidad relacionada:

[[Detalle de Producto]]

### Necesidad Backend

Permitir consultar la información detallada de un producto específico.

El Backend deberá:

- Recibir el identificador del producto.
- Verificar que el producto exista.
- Obtener su información detallada.
- Informar mediante `404 Not Found` cuando no exista.

### Endpoint

```http
GET /productos/:productoId
```

### Estado

 Implementada.

---

## Huella Verde del Producto

Funcionalidad relacionada:

[[Huella Verde del Producto]]

### Necesidad Backend

Permitir consultar información relacionada con la sustentabilidad de un producto.

Actualmente considera:

- Calificación sustentable.
- Materiales.
- Información sobre elaboración.

### Endpoint

```http
GET /productos/:productoId/huella-verde
```

### Estado

 Implementada.

---

## Valoraciones de Producto

Funcionalidad relacionada:

[[Valoraciones de Producto]]

### Necesidad Backend

Permitir consultar las valoraciones públicas asociadas a un producto.

El Backend deberá:

- Verificar que el producto exista.
- Consultar sus valoraciones.
- Considerar únicamente valoraciones públicas.
- Entregar una lista vacía si el producto no posee valoraciones públicas.

### Endpoint

```http
GET /productos/:productoId/valoraciones
```

### Estado

 Implementada.

---

## Productos Relacionados

Funcionalidad relacionada:

[[Productos Relacionados]]

### Necesidad Backend

Permitir obtener productos relacionados con el producto actualmente consultado.

### Criterio actual

Los productos relacionados deberán:

- Pertenecer a la misma subcategoría.
- Ser distintos del producto consultado.
- Ordenarse mediante `ventasUltimoMes`.
- Limitarse según la cantidad solicitada.

### Endpoint

```http
GET /productos/:productoId/relacionados?cantidad=4
```

### Estado

 Implementada.

---

# Funcionalidades de Subcategorías

---

## Subcategorías Existentes

Funcionalidad relacionada:

[[Subcategorías Existentes]]

### Necesidad Backend

Permitir obtener las subcategorías pertenecientes a una categoría determinada.

### Dominio

Subcategorías.

### Módulo

`SubcategoriasModule`

### Service

`SubcategoriasService`

### Endpoint

```http
GET /categorias/:categoriaId/subcategorias
```

### Estado

 Implementada.

---

## Productos por Subcategoría

Funcionalidad relacionada:

[[Productos por Subcategoría]]

### Necesidad Backend

Permitir consultar los productos pertenecientes a una subcategoría específica.

El Backend deberá:

- Verificar la subcategoría.
- Consultar productos mediante `subcategoriaId`.
- Retornar una lista vacía cuando la subcategoría exista pero no tenga productos.

### Endpoint

```http
GET /subcategorias/:subcategoriaId/productos
```

### Estado

 Implementada.

---

## Productos Populares por Subcategoría

Funcionalidad relacionada:

[[Productos más Populares por Subcategoría]]

### Necesidad Backend

Permitir consultar los productos más populares pertenecientes a una subcategoría.

### Endpoint

```http
GET /subcategorias/:subcategoriaId/productos/populares
```

### Estado

 Implementada.

---

# Funcionalidades Públicas de Emprendedores

---

## Directorio de Emprendedores

Funcionalidad relacionada:

[[Nuestros Emprendedores]]

### Necesidad Backend

Permitir obtener los emprendedores disponibles en BuenOrigen.

Puede utilizarse tanto para:

- El directorio general.
- Una selección limitada para la página de inicio.

### Endpoint

```http
GET /emprendedores
```

### Estado

 Implementada.

---

## Perfil de Emprendedor

Funcionalidad relacionada:

[[Perfil de Emprendedor]]

### Necesidad Backend

Permitir consultar el perfil público de un emprendedor determinado.

El Backend deberá:

- Recibir `emprendedorId`.
- Verificar que el emprendedor exista.
- Entregar únicamente información pública.
- Evitar exponer información privada de su cuenta.

### Endpoint

```http
GET /emprendedores/:emprendedorId
```

### Estado

 Implementada.

---

## Productos del Emprendedor

Funcionalidad relacionada:

[[Productos del Emprendedor]]

### Necesidad Backend

Permitir consultar los productos asociados a un emprendedor.

La relación se establece mediante:

```typescript
emprendedorId
```

presente en el modelo `Producto`.

### Endpoint

```http
GET /emprendedores/:emprendedorId/productos
```

### Services involucrados

```text
EmprendedoresService
        |
        v
ProductosService
```

### Estado

 Implementada.

---

# Funcionalidades de Favoritos

Funcionalidad relacionada:

[[Favoritos]]

### Necesidad Backend

Permitir que un usuario pueda administrar una lista de productos favoritos.

Se han identificado las siguientes operaciones:

- Consultar favoritos.
- Agregar un producto a favoritos.
- Eliminar un producto de favoritos.

### Endpoints identificados

```http
GET /favoritos

POST /favoritos/:productoId

DELETE /favoritos/:productoId
```

### Dominio

Favoritos.

### Módulo Propuesto

`FavoritosModule`

### Estado

 Pendiente.

> **Pendiente de definición:** determinar cómo se identificará al usuario propietario de la lista de favoritos.

---

# Funcionalidades de Carrito de Compras

Funcionalidad relacionada:

[[Carrito de Compras]]

### Necesidad Backend

Permitir administrar los productos que un comprador incorpora a su carrito.

Se han identificado las siguientes operaciones:

- Consultar carrito.
- Agregar producto.
- Modificar cantidad.
- Eliminar producto.
- Calcular subtotales.
- Calcular total.

### Endpoints identificados

```http
GET /carrito

POST /carrito/items

PATCH /carrito/items/:productoId

DELETE /carrito/items/:productoId
```

### Dominio

Carrito.

### Módulo Propuesto

`CarritoModule`

### Estado

 Pendiente.

---

# Funcionalidades de Usuarios

Las funcionalidades asociadas a usuarios representan información privada de las cuentas registradas en BuenOrigen.

Actualmente se encuentran identificadas inicialmente:

- [[Autenticación]]
- [[Perfil de Usuario]]

A partir del sitemap también se identificaron necesidades relacionadas con:

- Registro.
- Datos de cuenta.
- Direcciones.
- Métodos de pago.
- Compras.
- Devoluciones.
- Puntos Verdes.
- Roles.

### Dominio

Usuarios.

### Módulo Propuesto

`UsuariosModule`

### Estado

 Pendiente.

> **Pendiente de definición:** determinar qué responsabilidades permanecerán en `UsuariosModule` y cuáles deberán pertenecer a dominios independientes.

---

# Funcionalidades de Cuenta de Emprendedor

La cuenta de emprendedor corresponde a funcionalidades privadas utilizadas para administrar un emprendimiento.

Estas funcionalidades son distintas del perfil público documentado en [[Perfil de Emprendedor]].

Actualmente el sitemap identifica:

- [[Dashboard del Emprendedor]]
- [[Perfil del Emprendedor]]
- [[Mis Productos]]
- [[Mis Ventas]]

Además, se han identificado funcionalidades futuras relacionadas con:

- Métricas.
- Reseñas.
- Facturación.
- Devoluciones y reembolsos.
- Inbox.

### Estado

 Pendiente de definición e implementación.

---

# Matriz General de Funcionalidades

| Funcionalidad | Dominio | Estado |
| --- | --- | --- |
| Carrusel de Ofertas | Productos |  Implementada |
| Productos más Populares | Productos |  Implementada |
| Nuevos Productos | Productos |  Implementada |
| Búsqueda de Productos | Productos |  Implementada |
| Detalle de Producto | Productos |  Implementada |
| Huella Verde del Producto | Productos |  Implementada |
| Valoraciones de Producto | Productos |  Implementada |
| Productos Relacionados | Productos |  Implementada |
| Subcategorías Existentes | Subcategorías |  Implementada |
| Productos por Subcategoría | Subcategorías |  Implementada |
| Productos Populares por Subcategoría | Subcategorías |  Implementada |
| Nuestros Emprendedores | Emprendedores |  Implementada |
| Perfil de Emprendedor | Emprendedores |  Implementada |
| Productos del Emprendedor | Emprendedores / Productos |  Implementada |
| Artículos del Blog | Artículos |  Pendiente |
| Favoritos | Favoritos |  Pendiente |
| Carrito de Compras | Carrito |  Pendiente |
| Autenticación | Usuarios / Por definir |  Pendiente |
| Perfil de Usuario | Usuarios |  Pendiente |
| Dashboard del Emprendedor | Por definir |  Pendiente |
| Perfil del Emprendedor | Emprendedores / Usuarios |  Pendiente |
| Mis Productos | Productos / Emprendedores |  Pendiente |
| Mis Ventas | Por definir |  Pendiente |

---

# Relación entre Funcionalidad y Backend

Una funcionalidad visual no corresponde necesariamente a un módulo o Service independiente.

Por ejemplo:

```text
Página de Inicio
│
├── Carrusel de Ofertas
├── Productos más Populares
└── Nuevos Productos
```

Aunque Frontend las representa como tres componentes distintos, todas pertenecen al mismo dominio:

```text
Productos
```

y pueden utilizar:

```text
ProductosModule
        |
        v
ProductosService
```

Esto permite organizar el Backend según responsabilidades de negocio y no según la estructura visual del Frontend.

---

# Flujo General de una Funcionalidad

Conceptualmente:

```text
Necesidad UX/UI
      |
      v
Funcionalidad Backend
      |
      v
Dominio
      |
      v
Módulo
      |
      v
Controller
      |
      v
Service
      |
      v
Reglas de Negocio
      |
      v
DTO
      |
      v
Frontend / Mobile
```

---

# Relación con otras páginas

La definición de funcionalidades deberá mantenerse sincronizada con:

- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

El estado detallado de implementación de cada endpoint se encuentra disponible en [[Endpoints]].