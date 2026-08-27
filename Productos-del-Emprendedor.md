# Productos del Emprendedor

La funcionalidad **Productos del Emprendedor** permite que los usuarios de EcoTienda puedan consultar los productos asociados a un emprendedor determinado.

Desde la perspectiva Backend, esta funcionalidad consiste en identificar al emprendedor solicitado, consultar los productos asociados a dicho emprendimiento y entregar la información necesaria para que Frontend y Mobile puedan representarlos.

La presentación visual de los productos, tarjetas, filtros, paginación y navegación corresponden a Frontend y Mobile.

---

## Objetivo

Proporcionar a Frontend y Mobile el listado de productos pertenecientes a un emprendedor específico.

---

## Responsabilidad Backend

El Backend deberá:

- Recibir el identificador del emprendedor solicitado.
- Verificar que el emprendedor exista.
- Consultar los productos asociados al emprendedor.
- Excluir productos que no correspondan al emprendedor consultado.
- Entregar únicamente la información necesaria para representar cada producto.
- Informar cuando el emprendedor solicitado no exista.
- Entregar una lista vacía cuando el emprendedor exista, pero no posea productos asociados.

---

## Contrato de API

**Endpoint asociado:**

[GET /emprendedores/:emprendedorId/productos](Endpoints#get-emprendedoresemprendedoridproductos)

**DTO de salida:**

[ProductoEmprendedorDto\[\]](DTOs#productoemprendedordto)

La definición del método HTTP, ruta, parámetros y respuesta se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de salida se encuentra centralizada en [[DTOs]].

---

## Parámetro de Entrada

El endpoint recibe el identificador del emprendedor mediante un parámetro de ruta:

`emprendedorId`

Ejemplo:

```http
GET /emprendedores/2/productos
```

El Backend deberá utilizar este identificador para buscar al emprendedor y posteriormente consultar sus productos asociados.

---

## Información de los Productos

Cada producto podrá contener información como:

- Identificador del producto.
- Nombre del producto.
- Marca.
- Precio.
- Imagen principal.

La estructura exacta de los datos expuestos será definida mediante `ProductoEmprendedorDto`.

---

## Relación entre Emprendedor y Producto

Un emprendedor podrá tener uno o varios productos asociados.

La relación conceptual será:

```text
Emprendedor
     |
     | 1
     |
     | N
     v
Producto
```

Cada producto deberá identificar al emprendedor al cual pertenece.

Por ejemplo:

```text
Producto
    |
    v
emprendedorId
```

Esta relación permitirá al Backend obtener únicamente los productos correspondientes al emprendedor consultado.

---

## Reglas de Negocio

Para obtener los productos de un emprendedor deberán cumplirse las siguientes condiciones:

- El `emprendedorId` debe corresponder a un emprendedor existente.
- Cada producto deberá estar asociado a un emprendedor.
- Solo deberán retornarse productos pertenecientes al emprendedor consultado.
- Si el emprendedor existe y no posee productos asociados, el Backend deberá devolver una lista vacía.
- Si el emprendedor no existe, el Backend deberá responder con un error `404 Not Found`.

> **Pendiente de definición:** determinar si los productos deberán cumplir además condiciones como estado activo, publicación vigente, stock disponible u otras reglas de negocio antes de ser mostrados.

---

## Ejemplo de Respuesta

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

---

## Emprendedor sin Productos

Si el emprendedor existe, pero no posee productos asociados, el Backend deberá responder con una lista vacía:

```json
[]
```

Este caso no deberá considerarse un error.

---

## Manejo de Errores

Si el identificador recibido no corresponde a un emprendedor existente, el Backend deberá responder:

```http
404 Not Found
```

Ejemplo de respuesta:

```json
{
  "statusCode": 404,
  "message": "Emprendedor no encontrado",
  "error": "Not Found"
}
```

---

## Relación con el Perfil de Emprendedor

Desde el perfil público de un emprendedor, Frontend y Mobile podrán solicitar los productos asociados mediante este endpoint.

```text
Perfil de Emprendedor
          |
          v
GET /emprendedores/:emprendedorId/productos
          |
          v
Backend
          |
          v
ProductoEmprendedorDto[]
          |
          v
Listado de Productos
```

Ver [[Perfil de Emprendedor]].

---

## Relación con el Backend

```text
Frontend / Mobile
       |
       | GET /emprendedores/:emprendedorId/productos
       v
EmprendedoresController
       |
       v
EmprendedoresService
       |
       | verificar emprendedor
       v
Emprendedor
       |
       | buscar productos asociados
       v
Productos
       |
       | transformar información
       v
ProductoEmprendedorDto[]
       |
       v
Frontend / Mobile
```

---

## Consideraciones para Swagger

El endpoint deberá documentarse utilizando los decoradores de Swagger correspondientes.

Se deberá documentar:

- La descripción de la operación.
- El parámetro `emprendedorId`.
- El DTO de respuesta `ProductoEmprendedorDto`.
- Que la respuesta corresponde a un arreglo.
- La respuesta exitosa `200 OK`.
- La respuesta `404 Not Found` cuando el emprendedor no exista.

Decoradores esperados:

```text
@ApiOperation()
@ApiParam()
@ApiOkResponse()
@ApiNotFoundResponse()
```

---

## Pendientes de Definición


> **Pendiente de definición:** Se permitirá ordenar los productos por precio, popularidad, fecha de creación u otros criterios.

> **Pendiente de definición:** Se excluiran productos sin stock, desactivados o no publicados.

> **Pendiente de definición:** Se utilizará el mismo DTO en otras funcionalidades o si `ProductoEmprendedorDto` será exclusivo para este endpoint.