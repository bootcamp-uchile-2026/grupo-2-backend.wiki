# Funcionalidades Backend

Esta página documenta las funcionalidades de BuenOrigen que requieren soporte de la API REST, considerando los requerimientos de UX/UI, las reglas de negocio y la implementación desarrollada durante el Hito 3.

El Backend proporciona información, ejecuta reglas de negocio, administra la persistencia y expone servicios para las aplicaciones Frontend y Mobile.

---

# Estados de Implementación

| Estado | Descripción |
|---|---|
| Implementado | La funcionalidad dispone de servicios incorporados en develop. |
| Parcial | Existe soporte para una parte de la funcionalidad. |
| Desarrollado | La funcionalidad fue desarrollada, pero se encuentra pendiente de integración. |
| Pendiente | La funcionalidad requiere desarrollo. |

Los estados corresponden a la cobertura funcional del Backend y no necesariamente al estado completo de las interfaces Frontend y Mobile.

---

# Página de Inicio

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Carrusel de Ofertas]] | `GET /products/offers` | Implementado |
| [[Productos más Populares]] | `GET /products/best-sellers` | Implementado |
| [[Novedades o Nuevos Productos]] | `GET /products/new` | Implementado |
| [[Nuestros Emprendedores]] | `GET /producers` | Implementado |
| [[Artículos de nuestro Blog]] | Consulta pública de artículos | Implementado |

## Ofertas

Permite consultar productos que cuentan con una oferta vigente durante el período definido para esta.

El Backend calcula el precio efectivo y el porcentaje de descuento correspondiente.

## Productos más populares

Permite consultar los productos con mayor cantidad de unidades netas vendidas durante los últimos 30 días.

Se consideran los pedidos entregados y se descuentan las unidades correspondientes a devoluciones completadas.

## Novedades

Permite consultar productos recientes mediante consultas paginadas y ordenadas por fecha de creación, conforme a los parámetros correspondientes.

## Emprendedores

Permite consultar información pública de los productores registrados y activos.

## Artículos

Permite consultar los artículos publicados del blog de BuenOrigen.

---

# Catálogo de Productos

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Búsqueda de Productos]] | `GET /products` | Implementado |
| [[Categorías Existentes]] | `GET /categories` | Implementado |
| [[Categorías Existentes]] | `GET /categories/:categoryId` | Implementado |
| [[Productos por Categoría]] | `GET /products?categoryId=9` | Implementado |
| [[Productos más Populares por Categoría]] | Filtro por categoría de productos más vendidos | Parcial |
| Filtros por atributos de sustentabilidad | Ampliación de filtros del catálogo | Pendiente |

## Búsqueda y filtros

La consulta general del catálogo permite combinar filtros por:

- Nombre del producto.
- Categoría.
- Productor.

También permite aplicar paginación y ordenamiento.

Los filtros por atributos de sustentabilidad se incorporarán conforme a las actividades pendientes del Hito 3.

## Visibilidad del catálogo

Las consultas públicas consideran productos activos asociados a productores activos.

Los productos sin stock pueden continuar visibles, indicando su condición de disponibilidad.

Durante el Hito 3 se eliminó el nivel de subcategorías, permitiendo consultar directamente los productos asociados a una categoría.

---

# Detalle de Producto

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Detalle de Producto]] | `GET /products/:productId` | Implementado |
| [[Huella Verde del Producto]] | `GET /products/:productId/green-footprint` | Implementado |
| [[Valoraciones de Producto]] | `GET /products/:productId/reviews` | Implementado |
| [[Productos Relacionados]] | `GET /products/:productId/related` | Implementado |

## Información disponible

El detalle y las consultas asociadas permiten obtener información relacionada con:

- Identificación del producto.
- Productor y categoría.
- Descripción.
- Precio y ofertas.
- Stock y disponibilidad.
- Imágenes.
- Características especializadas.
- CO2 evitado.
- Puntos verdes asociados.
- Valoraciones.
- Atributos de sustentabilidad.

La información ambiental corresponde a los datos registrados en la plataforma.

## Valoraciones

Actualmente se encuentra implementada la consulta pública de valoraciones.

El registro de nuevas valoraciones por parte de clientes, la validación de compras previas y la acreditación de puntos verdes se encuentran pendientes.

## Productos relacionados

Permite consultar productos pertenecientes a la misma categoría, excluyendo el producto consultado.

---

# Emprendedores: Consultas Públicas

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| [[Nuestros Emprendedores]] | `GET /producers` | Implementado |
| [[Perfil de Emprendedor]] | `GET /producers/:producerId` | Implementado |
| [[Productos del Emprendedor]] | `GET /producers/:producerId/products` | Implementado |

Estas operaciones proporcionan información pública de los emprendimientos y sus productos.

El Backend reutiliza las consultas del catálogo para evitar duplicar reglas de negocio entre productores y productos.

La consulta pública de un emprendimiento se diferencia de las operaciones administrativas privadas que puede realizar su propietario.

---

# Favoritos

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Consultar favoritos | `GET /customers/:customerId/favorites` | Implementado |
| Agregar favorito | `POST /customers/:customerId/favorites` | Implementado |
| Eliminar favorito | `DELETE /customers/:customerId/favorites/:productId` | Implementado |

El Backend permite guardar productos favoritos asociados a un cliente y evita registros duplicados.

La información de los productos se obtiene mediante los servicios del catálogo.

Consultar [[Favoritos]].

La autorización individual mediante JWT se encuentra pendiente de integración.

---

# Carrito de Compras

| Funcionalidad | Operación de soporte | Estado |
|---|---|---|
| Consultar carrito | `GET /customers/:customerId/cart` | Desarrollado |
| Agregar producto | `POST /customers/:customerId/cart/items` | Desarrollado |
| Modificar cantidad | `PATCH /customers/:customerId/cart/items/:productId` | Desarrollado |
| Eliminar producto | `DELETE /customers/:customerId/cart/items/:productId` | Desarrollado |
| Vaciar carrito | `DELETE /customers/:customerId/cart/items` | Desarrollado |

La implementación se encuentra en feature/cart, pendiente de integración mediante Pull Request.

El carrito permite calcular:

- Cantidad de productos.
- Cantidad total de unidades.
- Subtotal.
- Descuentos por ofertas.
- CO2 evitado asociado a los productos.
- Puntos verdes asociados a los productos.

También incorpora validaciones de stock, disponibilidad y cantidad máxima por producto.

El carrito no representa una compra confirmada ni acredita beneficios ambientales al cliente.

Consultar [[Carrito de Compras]].

---

# Cuenta de Cliente

| Funcionalidad | Cobertura Backend | Estado |
|---|---|---|
| [[Registro de Usuario]] | Creación de usuarios con rol CUSTOMER y registro de clientes. | Implementado |
| [[Perfil de Usuario]] | Consulta y actualización de información de clientes. | Parcial |
| [[Autenticación]] | Inicio de sesión y autorización JWT. | Pendiente |
| [[Direcciones]] | Administración de direcciones de despacho. | Pendiente |
| [[Mis Compras]] | Consulta de historial y detalle de pedidos. | Pendiente |
| [[Devoluciones]] | Solicitud y seguimiento de devoluciones. | Pendiente |
| [[Puntos Verdes]] | Bienvenida y consulta de saldo. | Parcial |
| Dashboard del cliente | Indicadores de compras, puntos y CO2 evitado. | Pendiente |

## Registro del cliente

El registro de un cliente contempla:

1. Validar los datos recibidos.
2. Verificar la disponibilidad del correo electrónico.
3. Generar el hash de la contraseña.
4. Crear el usuario con rol CUSTOMER.
5. Crear el registro del cliente.
6. Crear su carrito de compras.
7. Registrar 80 puntos verdes de bienvenida.

Estas operaciones de persistencia se realizan mediante una transacción.

## Perfil del cliente

La implementación dispone de operaciones de consulta y actualización de clientes.

La disponibilidad de estas operaciones no equivale a una implementación completa del perfil privado autenticado.

## Puntos Verdes

El sistema incorpora un registro de movimientos de puntos verdes.

Actualmente se encuentra implementada la asignación de puntos de bienvenida y la consulta de saldo asociada al cliente.

Los movimientos derivados de compras, valoraciones, canjes y devoluciones deberán incorporarse en las funcionalidades correspondientes.

---

# Compra y Despacho

El modelo de datos contempla pedidos, productos asociados a pedidos, información de despacho y estados de pago.

La implementación de los servicios correspondientes se encuentra pendiente.

| Funcionalidad | Responsabilidad Backend | Estado |
|---|---|---|
| Direcciones de despacho | Administrar direcciones del cliente. | Pendiente |
| Checkout | Validar productos, cantidades, precios, stock y dirección. | Pendiente |
| Canje de puntos | Aplicar descuentos conforme a las reglas de negocio. | Pendiente |
| Creación de pedido | Registrar una compra y sus productos. | Pendiente |
| Pago | Registrar y simular el pago. | Pendiente |
| Preparación | Gestionar la preparación de productos. | Pendiente |
| Despacho | Gestionar estados de envío y entrega. | Pendiente |
| Cancelación | Gestionar la cancelación conforme al estado del pedido. | Pendiente |

---

# Cuenta de Emprendedor

| Funcionalidad | Responsabilidad Backend | Estado |
|---|---|---|
| Dashboard del Emprendedor | Consultar indicadores de ventas y actividad. | Pendiente |
| Perfil del Emprendedor | Administrar información privada del emprendimiento. | Pendiente |
| Mis Productos | Crear y administrar productos propios. | Pendiente |
| Mis Ventas | Consultar productos vendidos y pedidos asociados. | Pendiente |

Estas operaciones requieren mecanismos de autenticación y autorización que permitan limitar el acceso a la información correspondiente a cada productor.

---

# Administración de la Plataforma

| Funcionalidad | Responsabilidad Backend | Estado |
|---|---|---|
| Administración de clientes | Consulta y actualización de información. | Parcial |
| Administración de usuarios | Gestión de cuentas, roles y estados. | Pendiente |
| Administración de productores | Gestión y activación de productores. | Pendiente |
| Administración de pedidos | Control de estados, preparación y despacho. | Pendiente |
| Administración de devoluciones | Evaluación y procesamiento de solicitudes. | Pendiente |
| Administración de artículos | Crear, modificar y publicar artículos. | Pendiente |
| Gestión de archivos | Carga y consulta de imágenes y archivos. | Pendiente |

---

# Relación con las Reglas de Negocio

Las funcionalidades del Backend deben mantener coherencia con las reglas de negocio acordadas para BuenOrigen.

Entre los principales ámbitos se encuentran:

- Clasificación de productos.
- Visibilidad de productos y productores.
- Registro de clientes.
- Gestión del carrito.
- Disponibilidad y stock.
- Precios y descuentos.
- Pedidos y devoluciones.
- Puntos verdes.
- CO2 evitado.
- Valoraciones.
- Roles y permisos.

El modelo de datos contempla las estructuras necesarias para estas operaciones, pero su existencia no implica que todos los servicios estén implementados.

---

# Documentación Relacionada

- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Componentes Transversales]]

Los contratos específicos de las operaciones deben consultarse en Swagger y en el código fuente vigente.

**Actualización:** Hito 3 — 15 de noviembre de 2026.
