# Módulos y Dominios

Esta página documenta la organización del Backend de **BuenOrigen** mediante dominios y módulos de NestJS.

La arquitectura evoluciona de acuerdo con las funcionalidades identificadas en la Wiki y con su implementación progresiva en el código Backend.

Actualmente existen dominios que ya cuentan con módulos implementados y otros que han sido identificados pero permanecen pendientes de desarrollo.

---

# Dominios Identificados

| Dominio | Módulo NestJS | Responsabilidad principal | Estado |
| --- | --- | --- | --- |
| Productos | `ProductosModule` | Gestionar las funcionalidades asociadas al catálogo de productos | ✅ Implementado |
| Subcategorías | `SubcategoriasModule` | Gestionar subcategorías y consultas de productos asociadas a ellas | ✅ Implementado |
| Emprendedores | `EmprendedoresModule` | Gestionar la información pública de los emprendedores y sus productos | ✅ Implementado |
| Favoritos | `FavoritosModule` | Gestionar los productos guardados como favoritos | ⬜ Pendiente |
| Usuarios | `UsuariosModule` | Gestionar usuarios, perfiles y funcionalidades asociadas a sus cuentas | ⬜ Pendiente |
| Carrito | `CarritoModule` | Gestionar los productos y cantidades incorporados al carrito | ⬜ Pendiente |
| Artículos | `ArticulosModule` | Gestionar los contenidos publicados en el blog | ⬜ Pendiente |

La estructura podrá continuar evolucionando a medida que se incorporen nuevas funcionalidades de BuenOrigen.

---

# Productos

## Módulo

`ProductosModule`

## Estado

✅ Implementado

## Responsabilidades

El módulo concentra las funcionalidades relacionadas con la consulta y representación de productos del catálogo de BuenOrigen.

Actualmente considera:

- [[Búsqueda de Productos]]
- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Novedades o Nuevos Productos]]
- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

También proporciona operaciones relacionadas con productos que pueden ser reutilizadas por otros dominios, como la obtención de productos asociados a un emprendedor.

## Estructura Actual

```text
ProductosModule
├── ProductosController
└── ProductosService
```

Los modelos y DTO utilizados por este módulo se encuentran centralizados en:

```text
src/model/
src/model/dtos/
```

## Operaciones Implementadas

Entre las principales operaciones implementadas en `ProductosService` se encuentran:

```typescript
buscarProductos()

obtenerProductosEnOferta()

obtenerProductosMasVendidos()

obtenerProductosNuevos()

obtenerProductoPorId()

obtenerHuellaVerde()

obtenerValoraciones()

obtenerProductosRelacionados()

obtenerProductosPorEmprendedor()
```

## Relación con otros módulos

`ProductosService` es exportado por `ProductosModule` para permitir su utilización desde otros módulos.

Actualmente:

```text
ProductosModule
       |
       | exports
       v
ProductosService
       |
       | utilizado por
       v
EmprendedoresModule
```

Esto permite reutilizar la lógica de productos sin duplicar los datos o las operaciones dentro de `EmprendedoresService`.

---

# Subcategorías

## Módulo

`SubcategoriasModule`

## Estado

✅ Implementado

## Responsabilidades

El módulo gestiona las funcionalidades relacionadas con las subcategorías del catálogo y la consulta de productos asociados a ellas.

Actualmente considera:

- [[Subcategorías Existentes]]
- [[Productos por Subcategoría]]
- [[Productos más Populares por Subcategoría]]

## Estructura Actual

```text
SubcategoriasModule
├── SubcategoriasController
└── SubcategoriasService
```

## Operaciones Implementadas

El módulo permite realizar las siguientes operaciones principales:

```text
Obtener las subcategorías asociadas a una categoría

Obtener los productos asociados a una subcategoría

Obtener los productos populares de una subcategoría
```

Los endpoints asociados se encuentran documentados en [[Endpoints]].

## Relación entre Categorías y Subcategorías

Actualmente la consulta de subcategorías pertenecientes a una categoría se gestiona mediante este módulo:

```http
GET /categorias/:categoriaId/subcategorias
```

Por lo tanto, aunque existe el concepto de `Categoria`, actualmente no se ha definido un `CategoriasModule` independiente.

La necesidad de crear un módulo específico para Categorías podrá evaluarse si aparecen nuevas responsabilidades propias de dicho dominio.

---

# Emprendedores

## Módulo

`EmprendedoresModule`

## Estado

✅ Implementado

## Responsabilidades

El módulo gestiona la información pública de los emprendedores registrados en BuenOrigen.

Actualmente considera:

- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]

## Estructura Actual

```text
EmprendedoresModule
├── EmprendedoresController
└── EmprendedoresService
```

Los modelos y DTO asociados se encuentran centralizados en:

```text
src/model/emprendedor.model.ts

src/model/dtos/EmprendedorResumen.dto.ts
src/model/dtos/EmprendedorDetalle.dto.ts
```

La representación resumida de productos reutiliza:

```text
src/model/dtos/ProductoResumen.dto.ts
```

## Operaciones Implementadas

```typescript
obtenerEmprendedores()

obtenerEmprendedorPorId()

obtenerProductosPorEmprendedor()
```

## Relación con Productos

Un emprendedor puede poseer múltiples productos.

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

Cada producto incorpora:

```typescript
emprendedorId: number;
```

para identificar al emprendedor al cual pertenece.

Para obtener sus productos, `EmprendedoresService` utiliza `ProductosService`.

```text
EmprendedoresController
          |
          v
EmprendedoresService
          |
          v
ProductosService
          |
          v
ProductoResumenDto[]
```

---

# Favoritos

## Módulo Propuesto

`FavoritosModule`

## Estado

⬜ Pendiente de implementación

## Responsabilidades

Gestionar la relación entre el usuario y los productos almacenados como favoritos.

Funcionalidad asociada:

[[Favoritos]]

Actualmente se han identificado las siguientes operaciones:

- Consultar favoritos.
- Agregar un producto a favoritos.
- Eliminar un producto de favoritos.

## Estructura Propuesta

```text
FavoritosModule
├── FavoritosController
└── FavoritosService
```

## Operaciones Identificadas

```typescript
obtenerFavoritos()

agregarFavorito()

eliminarFavorito()
```

Los contratos preliminares se encuentran documentados en [[Endpoints]] y [[DTOs]].

---

# Usuarios

## Módulo Propuesto

`UsuariosModule`

## Estado

⬜ Pendiente de implementación

## Responsabilidades

Gestionar la información asociada a los usuarios y sus cuentas dentro de BuenOrigen.

Entre las funcionalidades identificadas se encuentran:

- [[Perfil de Usuario]]
- [[Autenticación]]

A partir del sitemap también se han identificado futuras responsabilidades relacionadas con:

- Datos de cuenta.
- Direcciones.
- Compras.
- Devoluciones.
- Puntos Verdes.
- Roles de usuario.

## Estructura Propuesta

```text
UsuariosModule
├── UsuariosController
└── UsuariosService
```

> **Pendiente de definición:** determinar qué funcionalidades pertenecerán directamente a `UsuariosModule` y cuáles requerirán módulos independientes, por ejemplo Autenticación, Pedidos o Direcciones.

---

# Carrito

## Módulo Propuesto

`CarritoModule`

## Estado

⬜ Pendiente de implementación

## Responsabilidades

Gestionar el estado del carrito de compras y los productos incorporados durante el proceso de compra.

Funcionalidad asociada:

[[Carrito de Compras]]

Actualmente considera:

- Consultar el carrito.
- Agregar productos.
- Actualizar cantidades.
- Eliminar productos.

## Estructura Propuesta

```text
CarritoModule
├── CarritoController
└── CarritoService
```

## Operaciones Identificadas

```typescript
obtenerCarrito()

agregarProducto()

actualizarCantidad()

eliminarProducto()
```

Los DTO preliminares asociados al carrito se encuentran definidos en [[DTOs]].

---

# Artículos

## Módulo Propuesto

`ArticulosModule`

## Estado

⬜ Pendiente de implementación

## Responsabilidades

Gestionar los contenidos publicados en el blog de BuenOrigen.

Funcionalidad asociada:

[[Artículos de nuestro Blog]]

Actualmente se ha identificado inicialmente la operación:

```typescript
obtenerArticulos()
```

## Estructura Propuesta

```text
ArticulosModule
├── ArticulosController
└── ArticulosService
```

A partir del sitemap podrán incorporarse posteriormente funcionalidades relacionadas con:

- Noticias.
- Consejos o Tips.
- Ideas.
- Detalle de artículo.

---

# Organización General Actual

La estructura actual del Backend considera los siguientes módulos implementados:

```text
AppModule
│
├── ProductosModule
├── SubcategoriasModule
└── EmprendedoresModule
```

Los demás dominios identificados serán incorporados progresivamente.

Conceptualmente, la arquitectura proyectada podrá evolucionar hacia:

```text
AppModule
│
├── ProductosModule                  ✅
├── SubcategoriasModule              ✅
├── EmprendedoresModule              ✅
├── FavoritosModule                  ⬜
├── UsuariosModule                   ⬜
├── CarritoModule                    ⬜
└── ArticulosModule                  ⬜
```

---

# Organización de Modelos y DTOs

Actualmente los modelos de dominio y DTO se encuentran centralizados bajo:

```text
src/model/
```

La estructura utilizada es aproximadamente:

```text
src/
│
├── model/
│   ├── dtos/
│   │   ├── EmprendedorDetalle.dto.ts
│   │   ├── EmprendedorResumen.dto.ts
│   │   ├── ProductoResumen.dto.ts
│   │   └── ...
│   │
│   ├── categoria.model.ts
│   ├── emprendedor.model.ts
│   ├── huella-verde.model.ts
│   ├── producto.model.ts
│   ├── subcategoria.model.ts
│   └── valoracion.model.ts
│
├── productos/
│   ├── productos.module.ts
│   ├── productos.controller.ts
│   └── productos.service.ts
│
├── subcategorias/
│   ├── subcategorias.module.ts
│   ├── subcategorias.controller.ts
│   └── subcategorias.service.ts
│
├── emprendedores/
│   ├── emprendedores.module.ts
│   ├── emprendedores.controller.ts
│   └── emprendedores.service.ts
│
├── app.module.ts
└── main.ts
```

Esta estructura refleja la implementación actual y podrá evolucionar durante el desarrollo.

---

# Relación entre Funcionalidades y Módulos

| Funcionalidad | Dominio / Módulo | Estado |
| --- | --- | --- |
| [[Búsqueda de Productos]] | `ProductosModule` | ✅ Implementado |
| [[Carrusel de Ofertas]] | `ProductosModule` | ✅ Implementado |
| [[Productos más Populares]] | `ProductosModule` | ✅ Implementado |
| [[Novedades o Nuevos Productos]] | `ProductosModule` | ✅ Implementado |
| [[Detalle de Producto]] | `ProductosModule` | ✅ Implementado |
| [[Huella Verde del Producto]] | `ProductosModule` | ✅ Implementado |
| [[Valoraciones de Producto]] | `ProductosModule` | ✅ Implementado |
| [[Productos Relacionados]] | `ProductosModule` | ✅ Implementado |
| [[Subcategorías Existentes]] | `SubcategoriasModule` | ✅ Implementado |
| [[Productos por Subcategoría]] | `SubcategoriasModule` | ✅ Implementado |
| [[Productos más Populares por Subcategoría]] | `SubcategoriasModule` | ✅ Implementado |
| [[Nuestros Emprendedores]] | `EmprendedoresModule` | ✅ Implementado |
| [[Perfil de Emprendedor]] | `EmprendedoresModule` | ✅ Implementado |
| [[Productos del Emprendedor]] | `EmprendedoresModule` / `ProductosModule` | ✅ Implementado |
| [[Favoritos]] | `FavoritosModule` | ⬜ Pendiente |
| [[Perfil de Usuario]] | `UsuariosModule` | ⬜ Pendiente |
| [[Autenticación]] | Por definir | ⬜ Pendiente |
| [[Carrito de Compras]] | `CarritoModule` | ⬜ Pendiente |
| [[Artículos de nuestro Blog]] | `ArticulosModule` | ⬜ Pendiente |

---

# Relación entre Módulos

Los módulos pueden utilizar servicios proporcionados por otros módulos cuando una funcionalidad cruza responsabilidades de dominio.

Actualmente existe la siguiente relación:

```text
EmprendedoresModule
        |
        | imports
        v
ProductosModule
        |
        | exports
        v
ProductosService
```

Esto permite que:

```text
GET /emprendedores/:emprendedorId/productos
```

pueda ser recibido por `EmprendedoresController`, mientras que la lógica de búsqueda de productos permanece dentro de `ProductosService`.

De esta forma se evita duplicar responsabilidades entre servicios.

---

# Criterio para Crear un Módulo

Que una funcionalidad aparezca en el sitemap o en Frontend no implica automáticamente que deba existir un módulo Backend independiente.

La creación de un módulo deberá evaluarse principalmente según:

- Responsabilidad de negocio propia.
- Datos o modelos que administra.
- Reglas de negocio específicas.
- Operaciones que expone.
- Necesidad de encapsular servicios relacionados.

Por ejemplo:

```text
Productos
    |
    v
Muchas operaciones y reglas propias
    |
    v
ProductosModule
```

Mientras que una sección exclusivamente visual de Frontend podría no requerir un módulo Backend específico.

---

# Estado

| Dominio | Módulo | Estado |
| --- | --- | --- |
| Productos | `ProductosModule` | ✅ Implementado |
| Subcategorías | `SubcategoriasModule` | ✅ Implementado |
| Emprendedores | `EmprendedoresModule` | ✅ Implementado |
| Favoritos | `FavoritosModule` | ⬜ Pendiente |
| Usuarios | `UsuariosModule` | ⬜ Pendiente |
| Carrito | `CarritoModule` | ⬜ Pendiente |
| Artículos | `ArticulosModule` | ⬜ Pendiente |

El estado específico de los endpoints asociados a estos módulos se encuentra centralizado en [[Endpoints]].