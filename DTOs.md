# DTOs

Los **DTO (Data Transfer Object)** definen la estructura de los datos que entran o salen de la API de **BuenOrigen**.

**Alcance:** las estructuras marcadas como implementadas corresponden a contratos documentados para el backend actual. Los DTO de funcionalidades pendientes son **propuestas de contrato**, no clases necesariamente existentes ni endpoints disponibles. Los nombres y campos propuestos deberán confirmarse al implementar cada módulo.

Su objetivo es separar los datos internos de la aplicación de los contratos utilizados por Frontend y Mobile.

Conceptualmente:

```text
Modelo interno
      |
      v
     DTO
      |
      v
Contrato de API
      |
      v
Frontend / Mobile
```

---

# Modelo vs DTO

Un modelo representa información utilizada internamente por el Backend.

Por ejemplo:

```typescript
export class Producto {
  id: number;
  subcategoriaId: number;
  emprendedorId: number;
  marca: string;
  nombre: string;
  descripcion: string;
  precio: number;
  precioOferta: number | null;
  imagenUrl: string;
  imagenes: string[];
  stock: number;
  puntuacion: number | null;
  ventasUltimoMes: number;
  fechaCreacion: Date;
  colores?: string[];
  tallas?: string[];
}
```

Sin embargo, un endpoint puede necesitar devolver solamente una parte de esa información.

Por ejemplo:

```typescript
export class ProductoResumenDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

Por lo tanto:

```text
Producto
   |
   +---- ProductoDetalleDto
   |
   +---- ProductoResumenDto
   |
   +---- ProductoOfertaDto
   |
   +---- ProductoMasVendidoDto
   |
   +---- ProductoRelacionadoDto
```

Un mismo modelo puede utilizar distintos DTO según la funcionalidad.

---

# DTOs de Productos

---

## ProductoResumenDto

DTO reutilizable para representar información resumida de un producto.

Actualmente se utiliza, entre otros casos, para:

```http
GET /emprendedores/:emprendedorId/productos
```

### Estructura

```typescript
export class ProductoResumenDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Ejemplo

```json
{
  "id": 10,
  "marca": "EcoRaíz",
  "nombre": "Bolsa Reutilizable de Algodón",
  "precio": 5990,
  "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
}
```

### Estado

 Implementado

---

## ProductoResumenNuevosDto

Utilizado por:

```http
GET /productos/nuevos
```

### Estructura

```typescript
export class ProductoResumenNuevosDto {
  id: number;
  nombre: string;
  precio: number;
  precioOferta: number | null;
  imagenUrl: string;
}
```

### Estado

 Implementado

---

## ProductoMasVendidoDto

Utilizado por:

```http
GET /productos/mas-vendidos?cantidad={n}
```

### Estructura

```typescript
export class ProductoMasVendidoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  puntuacion: number | null;
  imagenUrl: string;
}
```

### Estado

 Implementado

---

## ProductoOfertaDto

Utilizado por:

```http
GET /productos/ofertas
```

### Estructura

```typescript
export class ProductoOfertaDto {
  id: number;
  marca: string;
  nombre: string;
  precioOriginal: number;
  precioDescuento: number;
  descuentoPorcentaje: number;
  imagenUrl: string;
}
```

### Estado

 Implementado

---

## ProductoBusquedaDto

Utilizado por:

```http
GET /productos?buscar={texto}
```

### Estructura

```typescript
export class ProductoBusquedaDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Estado

 Implementado

---

## ProductoDetalleDto

Utilizado por:

```http
GET /productos/:productoId
```

### Estructura

```typescript
export class ProductoDetalleDto {
  id: number;
  nombre: string;
  precio: number;
  descripcion: string;
  imagenes: string[];
  colores?: string[];
  tallas?: string[];
}
```

### Estado

 Implementado

---

## HuellaVerdeProductoDto

Utilizado por:

```http
GET /productos/:productoId/huella-verde
```

### Estructura

```typescript
export class HuellaVerdeProductoDto {
  calificacionSustentable: number | null;
  materiales: string[];
  elaboracion: string | null;
}
```

### Estado

 Implementado

---

## ValoracionDetalleDto

**Archivo de referencia:** `src/model/dtos/ValoracionDetalleProducto.dto.ts`. El nombre exportado de la clase es `ValoracionDetalleDto`.

Utilizado por:

```http
GET /productos/:productoId/valoraciones
```

### Estructura

```typescript
export class ValoracionDetalleDto {
  id: number;
  autor: string;
  comentario: string;
  puntuacion: number;
}
```

El endpoint devuelve:

```typescript
ValoracionDetalleDto[]
```

### Estado

 Implementado

---

## ProductoRelacionadoDto

Utilizado por:

```http
GET /productos/:productoId/relacionados?cantidad={n}
```

### Estructura

```typescript
export class ProductoRelacionadoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Estado

 Implementado

---

# DTOs de Subcategorías

---

## SubCategoriaDto

**Archivo de referencia:** `src/model/dtos/subcategoria.dto.ts`.

Utilizado por:

```http
GET /categorias/:categoriaId/subcategorias
```

Representa una subcategoría destinada a exposición pública.

### Estado

 Implementado

---

## ProductoSubCategoriaDto

**Archivo de referencia:** `src/model/dtos/producto-subcategoria.dto.ts`.

Utilizado para representar productos pertenecientes a una subcategoría.

Relacionado con:

```http
GET /subcategorias/:subcategoriaId/productos
```

### Estado

 Implementado

---

## PopularSubCategoriaDto

**Archivo de referencia:** `src/model/dtos/popular-subcategoria.dto.ts`.

Utilizado para representar productos populares dentro de una subcategoría.

Relacionado con:

```http
GET /subcategorias/:subcategoriaId/productos/populares
```

### Estado

 Implementado

---

# DTOs de Emprendedores

---

## EmprendedorResumenDto

Utilizado por:

```http
GET /emprendedores
```

### Estructura

```typescript
export class EmprendedorResumenDto {
  id: number;
  nombre: string;
  descripcion: string;
  imagenUrl: string;
}
```

### Estado

 Implementado

---

## EmprendedorDetalleDto

Utilizado por:

```http
GET /emprendedores/:emprendedorId
```

### Estructura

```typescript
export class EmprendedorDetalleDto {
  id: number;
  nombre: string;
  descripcion: string;
  imagenUrl: string;
  historia: string;
}
```

### Estado

 Implementado
---

## Productos de un Emprendedor

El endpoint:

```http
GET /emprendedores/:emprendedorId/productos
```

utiliza:

```typescript
ProductoResumenDto[]
```

No se utiliza actualmente:

```text
ProductoEmprendedorDto
```

porque la información requerida puede representarse mediante el DTO reutilizable:

```text
ProductoResumenDto
```

Conceptualmente:

```text
Emprendedor
     |
     v
ProductosService
     |
     v
ProductoResumenDto[]
```

---

# DTOs de Favoritos

---

## ProductoFavoritoDto

DTO documentado para representar un producto guardado como favorito. El archivo `src/model/dtos/ProductoFavorito.dto.ts` existe en el repositorio, **aunque los endpoints de Favoritos permanecen pendientes de implementación**.

Relacionado con:

```http
GET /favoritos
```

### Estructura

```typescript
export class ProductoFavoritoDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

### Estado

 Archivo DTO existente; funcionalidad de Favoritos pendiente de implementación

---

# DTOs de Artículos

---

## ArticuloResumenDto

DTO previsto para representar información resumida de un artículo del Blog.

Relacionado con:

```http
GET /articulos?cantidad={n}
```

### Estructura

```typescript
export class ArticuloResumenDto {
  id: number;
  titulo: string;
  resumen: string;
  imagenUrl: string;
  slug: string;
}
```

### Estado

 Funcionalidad pendiente de implementación

---

# DTOs de Carrito

La funcionalidad Carrito todavía se encuentra pendiente de implementación.

---

## AgregarProductoCarritoDto

DTO de entrada previsto para agregar un producto al carrito.

### Estructura

```typescript
export class AgregarProductoCarritoDto {
  productoId: number;
  cantidad: number;
}
```

### Tipo

```text
DTO de entrada
```

### Estado

 Pendiente de implementación

---

## ActualizarCantidadCarritoDto

DTO de entrada previsto para modificar la cantidad de un producto existente en el carrito.

### Estructura

```typescript
export class ActualizarCantidadCarritoDto {
  cantidad: number;
}
```

### Tipo

```text
DTO de entrada
```

### Estado

 Pendiente de implementación

---

## CarritoItemDto

Representará un producto dentro del carrito.

### Estructura

```typescript
export class CarritoItemDto {
  productoId: number;
  nombre: string;
  precioUnitario: number;
  cantidad: number;
  subtotal: number;
}
```

### Tipo

```text
DTO de salida
```

### Estado

 Pendiente de implementación

---

## CarritoResumenDto

Representará el estado general del carrito.

### Estructura

```typescript
export class CarritoResumenDto {
  items: CarritoItemDto[];
  cantidadTotalProductos: number;
  total: number;
}
```

### Tipo

```text
DTO de salida
```

### Estado

 Pendiente de implementación

---

# DTOs de Autenticación

La autenticación corresponde actualmente a una funcionalidad identificada pero pendiente de implementación. Las clases mostradas a continuación son propuestas, no archivos confirmados en el backend.

---

## LoginDto

DTO de entrada propuesto para recibir las credenciales de inicio de sesión.

Relacionado con:

```http
POST /auth/login
```

### Tipo

```text
DTO de entrada
```

### Estado

 Contrato preliminar

### Estructura conceptual

```typescript
export class LoginDto {
  email: string;
  password: string;
}
```

### Ejemplo

```json
{
  "email": "usuario@ejemplo.cl",
  "password": "contraseña"
}
```

Cuando sea implementado podrá utilizar validadores como:

```typescript
@IsEmail()
email: string;

@IsString()
password: string;
```

junto con:

```text
ValidationPipe
```

---

## DTO de respuesta de autenticación

La estructura de salida de:

```http
POST /auth/login
```

todavía permanece pendiente de definición.

Dependerá del mecanismo definitivo de autenticación.

Por lo tanto, actualmente no se define formalmente:

```text
AuthResponseDto
```

---

## Corrección de AutentificarUsuarioDto

No se utilizará:

```text
AutentificarUsuarioDto[]
```

como contrato del login.

Una operación:

```http
POST /auth/login
```

recibe un único conjunto de credenciales y devuelve un único resultado de autenticación.

Conceptualmente:

```text
LoginDto
   |
   | ENTRA
   v
POST /auth/login
   |
   v
Resultado de autenticación
```

---

# DTOs de Usuarios

---

## UsuarioNuevoDto

DTO de entrada **propuesto** para registrar una nueva cuenta; su nombre y estructura aún no son un contrato implementado.

Relacionado con:

```http
POST /usuario
```

### Tipo

```text
DTO de entrada
```

### Estado

 Contrato preliminar

### Estructura conceptual

```typescript
export class UsuarioNuevoDto {
  rut: string;
  nombre: string;
  email: string;
  password: string;
}
```

### Ejemplo

```json
{
  "rut": "12345678-9",
  "nombre": "María González",
  "email": "maria@ejemplo.cl",
  "password": "contraseña"
}
```

---

## UsuarioDto

DTO de salida **propuesto** para representar la información segura de una cuenta.

Relacionado con:

```http
POST /usuario
```

### Tipo

```text
DTO de salida
```

### Estado

 Contrato preliminar

### Estructura conceptual

```typescript
export class UsuarioDto {
  id: number;
  rut: string;
  nombre: string;
  email: string;
}
```

La contraseña no deberá formar parte de este DTO.

---

# UsuarioNuevoDto vs UsuarioDto

Conceptualmente:

```text
UsuarioNuevoDto
      |
      | ENTRA
      v
POST /usuarios
      |
      v
Crear Usuario
      |
      | SALE
      v
UsuarioDto
```

Por ejemplo:

```text
UsuarioNuevoDto
├── rut
├── nombre
├── email
└── password
```

mientras que:

```text
UsuarioDto
├── id
├── rut
├── nombre
└── email
```

---

# Contratos de Usuario pendientes de definición

La página [[Endpoints]] también identifica futuras operaciones de registro, perfil, direcciones, compras, devoluciones y puntos. **No hay una estructura definitiva verificada en el código para sus DTO**. Se mantienen las siguientes referencias únicamente para que la documentación funcional pueda navegarse y para dejar explícito qué falta por definir.

## UsuarioLoginDto

Referencia documental propuesta para la entrada de `POST /auth/login`. El contrato preliminar explicado en esta página se denomina `LoginDto`; **no debe interpretarse `UsuarioLoginDto` como una clase implementada**.

## UsuarioLoginResponseDto

Referencia documental para la respuesta de `POST /auth/login`. **Estructura pendiente de definición**. No se ha decidido el mecanismo de autenticación ni sus campos de salida.

## RegistroUsuarioDto

Referencia documental para la entrada de `POST /usuario`. Corresponde a la necesidad conceptual descrita en `UsuarioNuevoDto`; **el nombre definitivo y los campos no están confirmados**.

## RegistroUsuarioResponseDto

Referencia documental para la respuesta de `POST /usuario`. Podría reutilizar un contrato seguro como el `UsuarioDto` propuesto, pero **esto todavía debe decidirse**.

## UsuarioPerfilDto

Referencia documental del futuro `GET /usuario/me`. **Estructura pendiente de definición**.

## DireccionDto

Referencia documental de las direcciones devueltas por `GET /usuarios/me/direcciones` y las operaciones asociadas. **Estructura pendiente de definición**.

## DireccionNuevaDto

Referencia documental de la entrada para `POST /usuarios/me/direcciones`. **Estructura y reglas de validación pendientes de definición**.

## ComprasDto

Referencia documental de la salida de `GET /compras`. **Estructura pendiente de definición**.

## DevolucionDto

Referencia documental de la salida de `GET /devoluciones`. **Estructura pendiente de definición**.

## PuntoDto

Referencia documental de la salida de `GET /puntos`. **Estructura pendiente de definición**.

> **Consistencia documental pendiente:** la página [[Endpoints]] utiliza algunas denominaciones de DTO distintas a las propuestas aquí (por ejemplo, `RegistroUsuarioDto` frente a `UsuarioNuevoDto`). Antes de implementar Usuarios y Autenticación se debe escoger una sola denominación y actualizar ambos documentos. Además, debe estandarizarse la ruta de registro (`/usuario` o `/usuarios`).

---

# DTO de Entrada vs DTO de Salida

Los DTO pueden cumplir distintos propósitos.

## DTO de entrada

Representan información enviada desde el cliente hacia el Backend.

Ejemplos:

```text
LoginDto
UsuarioNuevoDto
AgregarProductoCarritoDto
ActualizarCantidadCarritoDto
```

Conceptualmente:

```text
Frontend
   |
   v
DTO de entrada
   |
   v
Controller
```

---

## DTO de salida

Representan información que el Backend entrega al cliente.

Ejemplos:

```text
ProductoDetalleDto
ProductoResumenDto
ProductoOfertaDto
EmprendedorDetalleDto
HuellaVerdeProductoDto
UsuarioDto
```

Conceptualmente:

```text
Service
   |
   v
DTO de salida
   |
   v
Frontend
```

---

# DTOs y Swagger

Los DTO implementados pueden utilizar decoradores de:

```text
@nestjs/swagger
```

como:

```typescript
@ApiProperty()
```

o:

```typescript
@ApiPropertyOptional()
```

Estos decoradores permiten documentar los campos en Swagger/OpenAPI.

Por ejemplo:

```typescript
export class ProductoResumenDto {
  @ApiProperty()
  id: number;

  @ApiProperty()
  marca: string;
}
```

---

# Swagger vs Validación

Es importante mantener separadas ambas responsabilidades.

```text
@ApiProperty()
       |
       v
Documentación
```

Mientras que:

```text
@IsString()
@IsNumber()
@IsEmail()
@Min()
       |
       v
Validación
```

Por lo tanto:

```text
Swagger
       |
       v
Describe el contrato
```

mientras que:

```text
class-validator
+
ValidationPipe
       |
       v
Validan datos durante la ejecución
```

---

# Resumen de DTOs Implementados

| Dominio | DTO | Estado |
| --- | --- | --- |
| Productos | `ProductoResumenDto` |  Implementado |
| Productos | `ProductoResumenNuevosDto` | Implementado |
| Productos | `ProductoMasVendidoDto` |  Implementado |
| Productos | `ProductoOfertaDto` |  Implementado |
| Productos | `ProductoBusquedaDto` |  Implementado |
| Productos | `ProductoDetalleDto` |  Implementado |
| Productos | `HuellaVerdeProductoDto` |  Implementado |
| Productos | `ValoracionDetalleDto` |  Implementado |
| Productos | `ProductoRelacionadoDto` |  Implementado |
| Subcategorías | `SubCategoriaDto` |  Implementado |
| Subcategorías | `ProductoSubCategoriaDto` |  Implementado |
| Subcategorías | `PopularSubCategoriaDto` |  Implementado |
| Emprendedores | `EmprendedorResumenDto` |  Implementado |
| Emprendedores | `EmprendedorDetalleDto` |  Implementado |

---

# DTOs asociados a funcionalidades pendientes

| Dominio | DTO | Estado |
| --- | --- | --- |
| Favoritos | `ProductoFavoritoDto` | Archivo existente; endpoint pendiente |
| Artículos | `ArticuloResumenDto` |  Pendiente |
| Carrito | `AgregarProductoCarritoDto` |  Pendiente |
| Carrito | `ActualizarCantidadCarritoDto` |  Pendiente |
| Carrito | `CarritoItemDto` |  Pendiente |
| Carrito | `CarritoResumenDto` |  Pendiente |
| Autenticación | `LoginDto` |  Contrato preliminar |
| Autenticación | DTO de respuesta | Pendiente de definición |
| Usuarios | `UsuarioNuevoDto` |  Contrato preliminar |
| Usuarios | `UsuarioDto` |  Contrato preliminar |

---

# Decisión sobre ProductoEmprendedorDto

Anteriormente se evaluó crear:

```text
ProductoEmprendedorDto
```

Sin embargo, actualmente no se utiliza.

El endpoint:

```http
GET /emprendedores/:emprendedorId/productos
```

puede reutilizar:

```text
ProductoResumenDto[]
```

porque el contrato requerido coincide con una representación resumida de Producto.

Conceptualmente:

```text
Producto
    |
    v
ProductoResumenDto
    |
    +--> listado reutilizable
    |
    +--> productos del emprendedor
```

Esto permite reducir DTOs innecesariamente duplicados.

---

# Principio General

La decisión utilizada en BuenOrigen puede resumirse como:

```text
Modelo
  |
  | contiene los datos internos
  v

DTO
  |
  | selecciona la información necesaria
  v

Contrato de API
  |
  v
Frontend / Mobile
```

Por ejemplo:

```text
Producto
   |
   +---- ProductoDetalleDto
   |
   +---- ProductoResumenDto
   |
   +---- ProductoOfertaDto
```




Páginas relacionadas:

- [[Endpoints]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Detalle de Producto]]
- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]
- [[Favoritos]]
- [[Autenticación]]
- [[Registro de Usuario]]
- [[Carrito de Compras]]