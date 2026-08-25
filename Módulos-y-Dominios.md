# Módulos y Dominios

Esta página documenta la organización inicial del Backend de EcoTienda por dominios y módulos de NestJS.

Para el Hito 1 se consideran únicamente los dominios asociados a las funcionalidades actualmente identificadas en la Wiki.

---

## Dominios Iniciales

| Dominio | Módulo NestJS | Responsabilidad principal |
|---|---|---|
| Productos | `ProductosModule` | Gestionar las funcionalidades asociadas al catálogo de productos |
| Favoritos | `FavoritosModule` | Gestionar los productos guardados como favoritos |
| Usuarios | `UsuariosModule` | Gestionar la información asociada al perfil de usuario |
| Carrito | `CarritoModule` | Gestionar los productos y cantidades incorporados al carrito |
| Emprendedores | `EmprendedoresModule` | Gestionar la información pública de los emprendedores |
| Artículos | `ArticulosModule` | Gestionar los contenidos publicados en el blog |

La estructura podrá evolucionar a medida que se incorporen nuevas funcionalidades al proyecto.

---

# Productos

## Módulo

`ProductosModule`

## Responsabilidades

El módulo concentrará las funcionalidades relacionadas con la consulta y representación de productos del catálogo.

Actualmente considera:

- [[Búsqueda de Productos]]
- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Novedades o Nuevos Productos]]
- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

## Estructura Inicial

```text
ProductosModule
├── ProductosController
├── ProductosService
└── DTOs
```

## Operaciones Identificadas

```typescript
buscarProductos()

obtenerProductosEnOferta()

obtenerProductosMasVendidos()

obtenerProductosNuevos()

obtenerProductoPorId()
```

Las operaciones específicas de Huella Verde, Valoraciones y Productos Relacionados permanecerán pendientes hasta definir sus contratos de API.

---

# Favoritos

## Módulo

`FavoritosModule`

## Responsabilidades

Gestionar la relación entre el usuario y los productos almacenados como favoritos.

Funcionalidad asociada:

[[Favoritos]]

Actualmente considera:

- Consultar favoritos.
- Agregar un producto a favoritos.
- Eliminar un producto de favoritos.

## Estructura Inicial

```text
FavoritosModule
├── FavoritosController
├── FavoritosService
└── DTOs
```

## Operaciones Identificadas

```typescript
obtenerFavoritos()

agregarFavorito()

eliminarFavorito()
```

---

# Usuarios

## Módulo

`UsuariosModule`

## Responsabilidades

Gestionar la información asociada a los usuarios de EcoTienda.

Funcionalidad actualmente identificada:

[[Perfil de Usuario]]

## Estructura Inicial

```text
UsuariosModule
├── UsuariosController
└── UsuariosService
```

> **Pendiente de definición:** establecer las operaciones y contratos asociados al perfil de usuario.

---

# Carrito

## Módulo

`CarritoModule`

## Responsabilidades

Gestionar el estado del carrito de compras y los productos incorporados durante el proceso de compra.

Funcionalidad asociada:

[[Carrito de Compras]]

Actualmente considera:

- Consultar el carrito.
- Agregar productos.
- Actualizar cantidades.
- Eliminar productos.

## Estructura Inicial

```text
CarritoModule
├── CarritoController
├── CarritoService
└── DTOs
```

## Operaciones Identificadas

```typescript
obtenerCarrito()

agregarProducto()

actualizarCantidad()

eliminarProducto()
```

---

# Emprendedores

## Módulo

`EmprendedoresModule`

## Responsabilidades

Gestionar la información pública de los emprendedores asociados a EcoTienda.

Funcionalidad asociada:

[[Nuestros Emprendedores]]

## Estructura Inicial

```text
EmprendedoresModule
├── EmprendedoresController
└── EmprendedoresService
```

## Operación Identificada

```typescript
obtenerEmprendedores()
```

---

# Artículos

## Módulo

`ArticulosModule`

## Responsabilidades

Gestionar los contenidos publicados en el blog de EcoTienda.

Funcionalidad asociada:

[[Artículos de nuestro Blog]]

## Estructura Inicial

```text
ArticulosModule
├── ArticulosController
└── ArticulosService
```

## Operación Identificada

```typescript
obtenerArticulos()
```

---

# Organización General

La estructura inicial del Backend considera los siguientes módulos:

```text
AppModule
│
├── ProductosModule
├── FavoritosModule
├── UsuariosModule
├── CarritoModule
├── EmprendedoresModule
└── ArticulosModule
```

Cada módulo podrá contener su Controller, Service y DTOs según las necesidades de las funcionalidades asociadas.

---

# Estructura de Carpetas Propuesta

```text
src/
│
├── productos/
│   ├── productos.module.ts
│   ├── productos.controller.ts
│   ├── productos.service.ts
│   └── dto/
│
├── favoritos/
│   ├── favoritos.module.ts
│   ├── favoritos.controller.ts
│   ├── favoritos.service.ts
│   └── dto/
│
├── usuarios/
│   ├── usuarios.module.ts
│   ├── usuarios.controller.ts
│   └── usuarios.service.ts
│
├── carrito/
│   ├── carrito.module.ts
│   ├── carrito.controller.ts
│   ├── carrito.service.ts
│   └── dto/
│
├── emprendedores/
│   ├── emprendedores.module.ts
│   ├── emprendedores.controller.ts
│   └── emprendedores.service.ts
│
├── articulos/
│   ├── articulos.module.ts
│   ├── articulos.controller.ts
│   └── articulos.service.ts
│
├── app.module.ts
└── main.ts
```

La estructura es referencial y podrá ajustarse durante la implementación.

---

# Relación con las Funcionalidades de la Wiki

| Funcionalidad | Dominio / Módulo |
|---|---|
| [[Búsqueda de Productos]] | `ProductosModule` |
| [[Carrusel de Ofertas]] | `ProductosModule` |
| [[Productos más Populares]] | `ProductosModule` |
| [[Novedades o Nuevos Productos]] | `ProductosModule` |
| [[Detalle de Producto]] | `ProductosModule` |
| [[Huella Verde del Producto]] | `ProductosModule` |
| [[Valoraciones de Producto]] | `ProductosModule` |
| [[Productos Relacionados]] | `ProductosModule` |
| [[Favoritos]] | `FavoritosModule` |
| [[Perfil de Usuario]] | `UsuariosModule` |
| [[Carrito de Compras]] | `CarritoModule` |
| [[Nuestros Emprendedores]] | `EmprendedoresModule` |
| [[Artículos de nuestro Blog]] | `ArticulosModule` |

---

# Estado

| Dominio | Módulo | Estado |
|---|---|---|
| Productos | `ProductosModule` | Identificado |
| Favoritos | `FavoritosModule` | Identificado |
| Usuarios | `UsuariosModule` | Identificado |
| Carrito | `CarritoModule` | Identificado |
| Emprendedores | `EmprendedoresModule` | Identificado |
| Artículos | `ArticulosModule` | Identificado |

La implementación de los módulos se realizará progresivamente de acuerdo con el alcance del Hito 1.