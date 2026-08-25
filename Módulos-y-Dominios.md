# Módulos y Dominios

Esta página describe cómo se organiza conceptualmente el Backend de EcoTienda y cómo esa organización se representa mediante módulos de NestJS.

La arquitectura se orienta por dominios del negocio y no por componentes visuales de Frontend o Mobile.

---

## Diferencia entre Dominio y Módulo

Un **dominio** representa una parte del problema o negocio que la aplicación debe resolver.

Por ejemplo:

```text
Productos
Carrito
Favoritos
Usuarios
```

Cada dominio contiene conceptos, reglas de negocio y operaciones relacionadas.

Un **módulo**, en cambio, corresponde a la forma en que NestJS organiza técnicamente el código asociado a una responsabilidad determinada.

Conceptualmente:

```text
Dominio
   |
   v
Problema o responsabilidad del negocio
   |
   v
Módulo NestJS
   |
   +---- Controller
   |
   +---- Service
   |
   +---- DTOs
```

De forma resumida:

```text
Dominio = qué parte del negocio estamos resolviendo.

Módulo = cómo organizamos técnicamente esa parte del negocio en NestJS.
```

---

## Funcionalidad, Dominio y Módulo

Una funcionalidad no corresponde necesariamente a un módulo independiente.

Por ejemplo:

```text
Funcionalidad:
Obtener productos más vendidos

Dominio:
Productos

Módulo NestJS:
ProductosModule
```

Otro ejemplo:

```text
Funcionalidad:
Consultar detalle de producto

Dominio:
Productos

Módulo NestJS:
ProductosModule
```

Por esta razón, EcoTienda no utilizará inicialmente módulos como:

```text
CarruselOfertasModule
ProductosPopularesModule
NuevosProductosModule
DetalleProductoModule
```

Estas funcionalidades pertenecen al dominio de Productos y podrán ser gestionadas desde un mismo módulo.

---

# Dominios Iniciales de EcoTienda

Para el Hito 1 se identifican inicialmente los siguientes dominios:

| Dominio | Módulo NestJS | Responsabilidad principal |
|---|---|---|
| Productos | `ProductosModule` | Gestionar consultas y funcionalidades asociadas al catálogo de productos |
| Carrito | `CarritoModule` | Gestionar los productos incorporados al carrito de compras |
| Favoritos | `FavoritosModule` | Gestionar los productos guardados como favoritos |
| Usuarios | `UsuariosModule` | Gestionar información asociada a los usuarios |
| Emprendedores | `EmprendedoresModule` | Gestionar información pública de los emprendedores |
| Artículos | `ArticulosModule` | Gestionar contenidos publicados en el blog |

Esta estructura podrá evolucionar de acuerdo con las necesidades de los siguientes hitos.

---

# Productos

## Dominio

El dominio **Productos** concentra las funcionalidades relacionadas con la consulta y representación de productos del catálogo de EcoTienda.

Actualmente incluye funcionalidades como:

- [[Búsqueda de Productos]]
- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Novedades o Nuevos Productos]]
- [[Detalle de Producto]]
- [[Productos Relacionados]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]

---

## Módulo NestJS

El dominio será representado inicialmente mediante:

```text
ProductosModule
```

Conceptualmente:

```text
ProductosModule
│
├── ProductosController
│
├── ProductosService
│
└── DTOs
```

El Controller será responsable de recibir las solicitudes HTTP asociadas a productos.

El Service concentrará la lógica necesaria para consultar y procesar la información correspondiente.

---

## Operaciones Iniciales

Algunas operaciones conceptuales del dominio serán:

```typescript
buscarProductos()

obtenerProductosEnOferta()

obtenerProductosMasVendidos()

obtenerProductosNuevos()

obtenerProductoPorId()
```

Las funcionalidades de Huella Verde, Valoraciones y Productos Relacionados se encuentran identificadas, pero su organización interna podrá definirse posteriormente si aumenta su complejidad.

---

# Carrito

## Dominio

El dominio **Carrito** representa la selección temporal de productos que un comprador desea adquirir.

Actualmente considera:

- Consultar carrito.
- Agregar productos.
- Actualizar cantidades.
- Eliminar productos.

Página relacionada:

[[Carrito de Compras]]

---

## Módulo NestJS

```text
CarritoModule
│
├── CarritoController
│
├── CarritoService
│
└── DTOs
```

Operaciones conceptuales:

```typescript
obtenerCarrito()

agregarProducto()

actualizarCantidad()

eliminarProducto()
```

---

# Favoritos

## Dominio

El dominio **Favoritos** administra la relación entre un usuario y los productos que desea guardar para consultar posteriormente.

Página relacionada:

[[Favoritos]]

---

## Módulo NestJS

```text
FavoritosModule
│
├── FavoritosController
│
├── FavoritosService
│
└── DTOs
```

Operaciones conceptuales:

```typescript
obtenerFavoritos()

agregarFavorito()

eliminarFavorito()
```

---

# Usuarios

## Dominio

El dominio **Usuarios** concentrará la información y operaciones asociadas a los usuarios de EcoTienda.

Actualmente se encuentra identificada la funcionalidad:

[[Perfil de Usuario]]

El contrato definitivo del perfil y las reglas de autenticación todavía se encuentran pendientes de definición.

---

## Módulo NestJS

Inicialmente se considera:

```text
UsuariosModule
│
├── UsuariosController
│
└── UsuariosService
```

> **Pendiente de definición:** determinar si las funcionalidades de autenticación serán incorporadas dentro de este módulo o mediante un módulo independiente como `AuthModule`.

---

# Emprendedores

## Dominio

El dominio **Emprendedores** administra la información pública correspondiente a los emprendedores asociados a EcoTienda.

Actualmente soporta:

[[Nuestros Emprendedores]]

---

## Módulo NestJS

```text
EmprendedoresModule
│
├── EmprendedoresController
│
└── EmprendedoresService
```

Operación conceptual inicial:

```typescript
obtenerEmprendedores()
```

---

# Artículos

## Dominio

El dominio **Artículos** administra los contenidos publicados en el blog de EcoTienda.

Actualmente soporta:

[[Artículos de nuestro Blog]]

---

## Módulo NestJS

```text
ArticulosModule
│
├── ArticulosController
│
└── ArticulosService
```

Operación conceptual inicial:

```typescript
obtenerArticulos()
```

---

# Organización General del Backend

Conceptualmente, la aplicación podrá organizarse de la siguiente manera:

```text
AppModule
│
├── ProductosModule
│
│   ├── ProductosController
│   ├── ProductosService
│   └── DTOs
│
├── CarritoModule
│   ├── CarritoController
│   ├── CarritoService
│   └── DTOs
│
├── FavoritosModule
│   ├── FavoritosController
│   ├── FavoritosService
│   └── DTOs
│
├── UsuariosModule
│   ├── UsuariosController
│   └── UsuariosService
│
├── EmprendedoresModule
│   ├── EmprendedoresController
│   └── EmprendedoresService
│
└── ArticulosModule
    ├── ArticulosController
    └── ArticulosService
```

---

# Posible Estructura de Carpetas

Una posible organización inicial del proyecto NestJS será:

```text
src/
│
├── productos/
│   ├── productos.module.ts
│   ├── productos.controller.ts
│   ├── productos.service.ts
│   └── dto/
│
├── carrito/
│   ├── carrito.module.ts
│   ├── carrito.controller.ts
│   ├── carrito.service.ts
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

Esta estructura es referencial y podrá evolucionar durante la implementación.

---

# Relación entre Dominio y Flujo Backend

Conceptualmente:

```text
Funcionalidad
      |
      v
Dominio
      |
      v
Módulo NestJS
      |
      v
Controller
      |
      v
Service
      |
      v
DTO
```

Ejemplo:

```text
Productos más Populares
        |
        v
     Productos
        |
        v
 ProductosModule
        |
        v
ProductosController
        |
        v
 ProductosService
        |
        v
ProductoMasVendidoDto[]
```

Otro ejemplo:

```text
Agregar Producto al Carrito
        |
        v
      Carrito
        |
        v
   CarritoModule
        |
        v
 CarritoController
        |
        v
  CarritoService
        |
        v
AgregarProductoCarritoDto
```

---

# Criterio para Crear Nuevos Módulos

No se creará un módulo independiente por cada elemento visual o funcionalidad de la interfaz.

Una nueva funcionalidad podrá mantenerse dentro de un módulo existente mientras pertenezca al mismo dominio y comparta responsabilidades relacionadas.

Podrá evaluarse la creación de nuevos módulos cuando:

- La funcionalidad represente una responsabilidad claramente diferente.
- El dominio aumente considerablemente su complejidad.
- Existan múltiples operaciones propias de esa responsabilidad.
- La separación permita mejorar la organización y mantenibilidad del Backend.

---

# Estado

| Dominio | Módulo | Estado |
|---|---|---|
| Productos | `ProductosModule` | Identificado |
| Carrito | `CarritoModule` | Identificado |
| Favoritos | `FavoritosModule` | Identificado |
| Usuarios | `UsuariosModule` | Identificado |
| Emprendedores | `EmprendedoresModule` | Identificado |
| Artículos | `ArticulosModule` | Identificado |

La implementación completa de los módulos podrá realizarse progresivamente de acuerdo con el alcance definido para el Hito 1 y los siguientes hitos.