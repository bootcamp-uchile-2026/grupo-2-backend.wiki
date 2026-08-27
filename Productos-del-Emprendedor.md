# Productos del Emprendedor

La funcionalidad **Productos del Emprendedor** permite que los usuarios de **BuenOrigen** consulten los productos asociados a un emprendedor determinado.

Desde la perspectiva Backend, esta funcionalidad consiste en identificar al emprendedor solicitado, verificar que exista y consultar los productos asociados mediante la relación `emprendedorId`.

La presentación visual de los productos, tarjetas, filtros, paginación y navegación corresponde a Frontend y Mobile.

---

# Objetivo

Proporcionar a Frontend y Mobile el listado de productos pertenecientes a un emprendedor específico.

---

# Estado

**Implementado**

La funcionalidad se encuentra implementada mediante:

```text
EmprendedoresModule
        |
        v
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

# Responsabilidad Backend

Actualmente el Backend debe:

- Recibir el identificador del emprendedor solicitado.
- Transformar el parámetro `emprendedorId` a número.
- Verificar que el emprendedor exista.
- Consultar los productos asociados al emprendedor.
- Seleccionar únicamente productos cuyo `emprendedorId` corresponda al emprendedor solicitado.
- Transformar los productos a `ProductoResumenDto`.
- Informar mediante `404 Not Found` cuando el emprendedor no exista.
- Entregar una lista vacía cuando el emprendedor exista pero no posea productos asociados.

---

# Contrato de API

## Endpoint

```http
GET /emprendedores/:emprendedorId/productos
```

Ejemplo:

```http
GET /emprendedores/2/productos
```

## Parámetro de Ruta

```text
emprendedorId
```

Tipo esperado:

```text
number
```

## DTO de salida

```typescript
ProductoResumenDto[]
```

La definición general del endpoint se encuentra centralizada en:

[[Endpoints]]

La estructura del DTO se encuentra documentada en:

[[DTOs]]

---

# Parámetro `emprendedorId`

El Controller recibe el identificador mediante:

```typescript
@Param('emprendedorId', ParseIntPipe) emprendedorId: number
```

Los parámetros de una URL llegan originalmente como texto.

Por ejemplo:

```http
GET /emprendedores/2/productos
```

entrega inicialmente:

```text
"2"
```

`ParseIntPipe` lo transforma en:

```typescript
2
```

Conceptualmente:

```text
HTTP
"2"
 |
 v
ParseIntPipe
 |
 v
2
 |
 v
EmprendedoresController
```

---

# Validación del Identificador

Si el parámetro no puede convertirse a un número entero:

```http
GET /emprendedores/abc/productos
```

`ParseIntPipe` genera:

```text
400 Bad Request
```

antes de que la solicitud llegue al Service.

Conceptualmente:

```text
emprendedorId
      |
      v
ParseIntPipe
      |
 +----+----+
 |         |
válido   inválido
 |         |
 v         v
number    400
 |       Bad Request
 v
Service
```

---

# Verificación del Emprendedor

Antes de buscar los productos, `EmprendedoresService` comprueba que el emprendedor exista.

Conceptualmente:

```typescript
const emprendedorEncontrado = this.emprendedores.find(
  (emprendedor) => emprendedor.id === emprendedorId,
);
```

Si no existe:

```typescript
if (!emprendedorEncontrado) {
  throw new NotFoundException('Emprendedor no encontrado');
}
```

Por lo tanto:

```text
emprendedorId
      |
      v
Buscar emprendedor
      |
 +----+----+
 |         |
Existe   No existe
 |         |
 v         v
Buscar    404
productos Not Found
```

---

# Relación entre Emprendedor y Producto

Un emprendedor puede tener múltiples productos asociados.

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

La relación se representa actualmente mediante:

```typescript
emprendedorId: number;
```

dentro del modelo `Producto`.

Por ejemplo:

```typescript
{
  id: 10,
  emprendedorId: 2,
  nombre: 'Bolsa Reutilizable'
}
```

indica que el producto pertenece al emprendedor:

```text
id = 2
```

---

# Búsqueda de Productos

La búsqueda de productos no se realiza directamente dentro de `EmprendedoresService`.

Después de verificar que el emprendedor exista, se utiliza:

```text
ProductosService
```

mediante:

```typescript
this.productosService.obtenerProductosPorEmprendedor(
  emprendedorId,
);
```

Conceptualmente:

```text
EmprendedoresService
        |
        | emprendedorId
        v
ProductosService
        |
        | filter()
        v
Producto.emprendedorId === emprendedorId
        |
        v
ProductoResumenDto[]
```

---

# Separación de Responsabilidades

La responsabilidad de comprobar que el emprendedor exista pertenece actualmente a:

```text
EmprendedoresService
```

Mientras que la lógica de consultar productos pertenece a:

```text
ProductosService
```

Conceptualmente:

```text
EmprendedoresService
        |
        | verifica
        v
    Emprendedor
        |
        | solicita productos
        v
ProductosService
        |
        | filtra
        v
    Producto[]
```

Esto evita duplicar lógica relacionada con productos dentro del dominio Emprendedores.

---

# Comunicación entre Módulos

Para que `EmprendedoresService` pueda utilizar `ProductosService`, existe una relación entre ambos módulos.

Conceptualmente:

```text
EmprendedoresModule
        |
        | imports
        v
ProductosModule
```

`ProductosModule` exporta:

```text
ProductosService
```

permitiendo que pueda ser utilizado desde `EmprendedoresService`.

La dependencia se recibe mediante inyección de dependencias:

```typescript
constructor(
  private readonly productosService: ProductosService,
) {}
```

---

# Filtrado por `emprendedorId`

Dentro de `ProductosService`, los productos se seleccionan mediante su relación con el emprendedor.

Conceptualmente:

```typescript
const productosEmprendedor = this.productos.filter(
  (producto) => producto.emprendedorId === emprendedorId,
);
```

Por ejemplo, si existen:

```text
Producto A → emprendedorId = 1
Producto B → emprendedorId = 2
Producto C → emprendedorId = 2
Producto D → emprendedorId = 3
```

y se consulta:

```http
GET /emprendedores/2/productos
```

se seleccionan:

```text
Producto B
Producto C
```

---

# DTO de Salida

La operación utiliza:

```text
ProductoResumenDto
```

con la siguiente estructura:

```typescript
export class ProductoResumenDto {
  id: number;
  marca: string;
  nombre: string;
  precio: number;
  imagenUrl: string;
}
```

Por lo tanto, la respuesta del endpoint corresponde a:

```typescript
ProductoResumenDto[]
```

---

# ProductoResumenDto como DTO Reutilizable

Esta funcionalidad inicialmente consideró la creación de:

```text
ProductoEmprendedorDto
```

Sin embargo, esa estructura duplicaba información que podía representarse mediante un DTO resumido reutilizable.

Por esta razón, actualmente se utiliza:

```text
ProductoResumenDto
```

Conceptualmente:

```text
ANTES

Productos del Emprendedor
        |
        v
ProductoEmprendedorDto[]


ACTUALMENTE

Productos del Emprendedor
        |
        v
ProductoResumenDto[]
```

Esto permite utilizar un contrato genérico para representar productos resumidos sin crear un DTO exclusivamente por el contexto donde aparece.

---

# Modelo vs DTO

El modelo `Producto` contiene más información que la necesaria para esta operación.

Por ejemplo:

```text
id
subcategoriaId
emprendedorId
marca
nombre
descripcion
precio
precioOferta
imagenUrl
imagenes
stock
puntuacion
ventasUltimoMes
fechaCreacion
colores
tallas
```

Sin embargo, la respuesta solamente necesita:

```text
id
marca
nombre
precio
imagenUrl
```

Conceptualmente:

```text
Producto
    |
    | filter por emprendedorId
    v
Productos del Emprendedor
    |
    | map()
    v
ProductoResumenDto[]
```

---

# Flujo Completo de la Operación

```text
GET /emprendedores/2/productos
              |
              v
        ParseIntPipe
              |
              v
   emprendedorId: number
              |
              v
 EmprendedoresController
              |
              v
  EmprendedoresService
              |
              | find()
              v
   ¿Existe emprendedor?
        |
   +----+----+
   |         |
  Sí         No
   |         |
   v         v
Productos   404
Service    Not Found
   |
   | filter()
   v
Productos con
emprendedorId = 2
   |
   | map()
   v
ProductoResumenDto[]
   |
   v
 200 OK
```

---

# Ejemplo de Solicitud

```http
GET /emprendedores/2/productos
```

---

# Ejemplo de Respuesta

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

Respuesta HTTP:

```text
200 OK
```

---

# Emprendedor sin Productos

Si el emprendedor existe pero ningún producto posee su `emprendedorId`, el resultado de:

```typescript
filter()
```

será:

```typescript
[]
```

Por lo tanto, el Backend responde:

```json
[]
```

con:

```text
200 OK
```

Esto no se considera un error.

Conceptualmente:

```text
Emprendedor existe
       |
       v
Buscar productos
       |
       v
0 coincidencias
       |
       v
[]
       |
       v
200 OK
```

---

# Manejo de Errores

## Identificador inválido

Ejemplo:

```http
GET /emprendedores/abc/productos
```

Respuesta:

```text
400 Bad Request
```

Gestionado por:

```text
ParseIntPipe
```

---

## Emprendedor inexistente

Ejemplo:

```http
GET /emprendedores/999/productos
```

Si el emprendedor no existe:

```text
404 Not Found
```

Ejemplo conceptual:

```json
{
  "statusCode": 404,
  "message": "Emprendedor no encontrado",
  "error": "Not Found"
}
```

---

# Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Productos obtenidos correctamente |
| `200 OK` con `[]` | El emprendedor existe pero no posee productos |
| `400 Bad Request` | `emprendedorId` no corresponde a un entero válido |
| `404 Not Found` | El emprendedor solicitado no existe |

---

# Relación con el Perfil de Emprendedor

Desde [[Perfil de Emprendedor]], Frontend y Mobile pueden solicitar los productos asociados mediante:

```http
GET /emprendedores/:emprendedorId/productos
```

Conceptualmente:

```text
Perfil de Emprendedor
          |
          v
GET /emprendedores/:emprendedorId
          |
          v
EmprendedorDetalleDto
```

y de manera independiente:

```text
Perfil de Emprendedor
          |
          v
GET /emprendedores/:emprendedorId/productos
          |
          v
ProductoResumenDto[]
```

De esta forma, el perfil y los productos utilizan contratos independientes.

---

# Documentación Swagger

El endpoint se encuentra documentado mediante:

```typescript
@ApiOperation()
@ApiParam()
@ApiOkResponse()
@ApiNotFoundResponse()
```

El parámetro:

```text
emprendedorId
```

se documenta como:

```text
Number
```

La respuesta exitosa corresponde a:

```typescript
ProductoResumenDto[]
```

y se documenta como arreglo mediante:

```typescript
@ApiOkResponse({
  type: ProductoResumenDto,
  isArray: true,
})
```

Para mayor información consultar:

[[OpenAPI y Swagger]]

---

# Reglas de Negocio Actuales

Actualmente las reglas pueden resumirse como:

```text
1. emprendedorId debe ser un entero válido.

2. El emprendedor debe existir.

3. Si no existe:
      404 Not Found.

4. Si existe:
      buscar productos mediante ProductosService.

5. Seleccionar productos cuyo:
      producto.emprendedorId === emprendedorId.

6. Transformarlos a:
      ProductoResumenDto[].

7. Si no existen productos:
      retornar [].
```

---

# Reglas que Actualmente no se Aplican

La implementación actual no filtra todavía productos según:

```text
stock
estadoActivo
estadoPublicacion
fechaPublicacion
disponibilidad
```

Por lo tanto, actualmente el criterio utilizado es:

```text
producto.emprendedorId === emprendedorId
```

---

# Posibles Mejoras Futuras

Posteriormente podrán evaluarse:

- Excluir productos sin stock.
- Incorporar estado activo o publicado.
- Incorporar paginación.
- Ordenar por precio.
- Ordenar por popularidad.
- Ordenar por fecha de creación.
- Incorporar filtros.
- Permitir búsqueda dentro de los productos del emprendedor.

Estas mejoras deberán incorporarse únicamente cuando sean requeridas por las reglas de negocio de BuenOrigen.

---

# Relación con la Arquitectura

La funcionalidad cruza dos dominios:

```text
Emprendedores
+
Productos
```

y utiliza:

```text
EmprendedoresModule
        |
        v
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

Páginas relacionadas:

- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]