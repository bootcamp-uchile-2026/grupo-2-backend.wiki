# Novedades o Nuevos Productos

La funcionalidad **Novedades o Nuevos Productos** permite mostrar en la página de inicio productos incorporados recientemente al catálogo de **BuenOrigen**.

Desde la perspectiva Backend, esta funcionalidad consiste en ordenar los productos disponibles según su fecha de creación y devolver primero aquellos que fueron incorporados más recientemente.

---

# Objetivo

Proporcionar a Frontend y Mobile información sobre los productos incorporados recientemente al catálogo de BuenOrigen.

---

# Estado

**Implementado**

La funcionalidad se encuentra implementada mediante:

```text
ProductosModule
      |
      v
ProductosController
      |
      v
ProductosService
      |
      v
ProductoResumenNuevosDto[]
```

---

# Responsabilidad Backend

Actualmente el Backend debe:

- Consultar los productos disponibles en el catálogo.
- Utilizar la propiedad `fechaCreacion` para determinar su antigüedad.
- Ordenar los productos desde el más reciente al más antiguo.
- Transformar cada producto al DTO correspondiente.
- Entregar la información necesaria para representar cada producto.
- Retornar una lista vacía cuando no existan productos.

---

# Contrato de API

## Endpoint

```http
GET /productos/nuevos
```

## Datos de entrada

Actualmente la operación no requiere:

```text
Body
Parámetros de ruta
Query Parameters
```

## DTO de salida

```typescript
ProductoResumenNuevosDto[]
```

Página relacionada:

[[Novedades o Nuevos Productos]]

La definición general del endpoint se encuentra centralizada en:

[[Endpoints]]

La estructura completa del DTO se encuentra documentada en:

[[DTOs]]

---

# Criterio Actual para Determinar los Productos Nuevos

Actualmente cada producto posee:

```typescript
fechaCreacion: Date;
```

Esta propiedad representa la fecha en que el producto fue incorporado al catálogo.

La funcionalidad utiliza este dato para ordenar los productos.

Conceptualmente:

```text
Producto
   |
   v
fechaCreacion
   |
   v
Ordenar de más reciente
a más antiguo
```

---

# Ordenamiento

Los productos se ordenan de manera descendente según:

```text
fechaCreacion
```

Por ejemplo:

```text
Producto A → 10-08-2026
Producto B → 25-08-2026
Producto C → 18-08-2026
```

Después del ordenamiento:

```text
1. Producto B → 25-08-2026
2. Producto C → 18-08-2026
3. Producto A → 10-08-2026
```

Por lo tanto, los productos creados más recientemente aparecen primero.

---

# Significado de "Nuevo" en la Implementación Actual

Actualmente **no existe un período máximo** durante el cual un producto sea considerado nuevo.

Por ejemplo, todavía no existe una regla como:

```text
Producto creado durante los últimos 30 días
```

Tampoco existe actualmente una propiedad como:

```typescript
esNuevo: boolean;
```

El comportamiento actual consiste simplemente en:

```text
Todos los productos
        |
        v
Ordenar por fechaCreacion DESC
        |
        v
Productos más recientes primero
```

Por lo tanto, el endpoint representa principalmente un listado de productos ordenados por novedad.

---

# Flujo de la Operación

Conceptualmente:

```text
GET /productos/nuevos
          |
          v
 ProductosController
          |
          v
  ProductosService
          |
          | sort()
          v
Ordenar por fechaCreacion
          |
          | DESC
          v
Más recientes primero
          |
          | map()
          v
ProductoResumenNuevosDto[]
          |
          v
       200 OK
```

---

# Procesamiento en ProductosService

La lógica principal consiste conceptualmente en:

```text
this.productos
      |
      | ordenar
      v
productosOrdenados
      |
      | transformar
      v
ProductoResumenNuevosDto[]
```

La comparación entre fechas permite colocar primero aquellos productos cuya `fechaCreacion` sea más reciente.

---

# DTO de Salida

La operación utiliza:

```text
ProductoResumenNuevosDto
```

con la siguiente estructura:

```typescript
export class ProductoResumenNuevosDto {
  id: number;
  nombre: string;
  precio: number;
  precioOferta: number | null;
  imagenUrl: string;
}
```

El endpoint devuelve una lista:

```typescript
ProductoResumenNuevosDto[]
```

---

# Precio de Oferta

El DTO incluye:

```typescript
precioOferta: number | null;
```

Esto permite que un producto nuevo pueda encontrarse:

```text
sin oferta
```

o:

```text
con oferta
```

Por ejemplo:

```json
{
  "id": 103,
  "nombre": "Bolsa Reutilizable de Algodón",
  "precio": 5990,
  "precioOferta": null,
  "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
}
```

También puede existir:

```json
{
  "id": 104,
  "nombre": "Botella Reutilizable",
  "precio": 8990,
  "precioOferta": 6990,
  "imagenUrl": "https://ejemplo.cl/imagenes/botella.jpg"
}
```

Por lo tanto:

```text
ser nuevo
```

y:

```text
estar en oferta
```

son características independientes.

---

# Modelo vs DTO

El modelo `Producto` posee información adicional como:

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

Sin embargo, esta funcionalidad solo necesita devolver:

```text
id
nombre
precio
precioOferta
imagenUrl
```

Conceptualmente:

```text
Producto
   |
   | seleccionar información
   v
ProductoResumenNuevosDto
   |
   v
Frontend / Mobile
```

La propiedad:

```text
fechaCreacion
```

se utiliza internamente para determinar el orden, pero no necesita formar parte del DTO de respuesta.

---

# Ejemplo de Solicitud

```http
GET /productos/nuevos
```

---

# Ejemplo de Respuesta

```json
[
  {
    "id": 103,
    "nombre": "Bolsa Reutilizable de Algodón",
    "precio": 5990,
    "precioOferta": null,
    "imagenUrl": "https://ejemplo.cl/imagenes/bolsa-algodon.jpg"
  },
  {
    "id": 102,
    "nombre": "Shampoo Sólido Natural",
    "precio": 7990,
    "precioOferta": 6490,
    "imagenUrl": "https://ejemplo.cl/imagenes/shampoo-solido.jpg"
  }
]
```

Respuesta HTTP:

```text
200 OK
```

---

# Resultado sin Productos

Si el catálogo no contiene productos, el Backend devuelve:

```json
[]
```

con:

```text
200 OK
```

Esto corresponde a una respuesta válida y no a un error.

---

# Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Los productos fueron obtenidos correctamente |
| `200 OK` con `[]` | No existen productos en el catálogo |

---

# Regla de Negocio Actual

La regla actual puede resumirse como:

```text
Productos
    |
    v
Ordenar por fechaCreacion DESC
    |
    v
ProductoResumenNuevosDto[]
```

Por lo tanto:

```text
Más nuevo = mayor fechaCreacion
```

---

# Diferencia entre Criterio y DTO

La propiedad utilizada para determinar la novedad:

```typescript
fechaCreacion
```

no necesariamente debe aparecer en la respuesta.

Esto ocurre porque cumple una función interna:

```text
fechaCreacion
      |
      v
Criterio de ordenamiento
```

mientras que:

```text
ProductoResumenNuevosDto
```

define únicamente los datos que necesita Frontend o Mobile.

---

# Posibles Mejoras Futuras

Posteriormente podrá definirse una regla más específica para determinar cuándo un producto debe considerarse nuevo.

Por ejemplo:

```text
Producto creado durante los últimos 30 días
```

o:

```text
Mostrar únicamente los últimos 10 productos agregados
```

También podrían incorporarse:

- Query Parameter `cantidad`.
- Límite máximo de resultados.
- Paginación.
- Estado de publicación.
- Filtro por stock disponible.
- Filtro por categoría.
- Filtro por subcategoría.

Estas reglas deberán incorporarse únicamente cuando sean requeridas por las necesidades funcionales de BuenOrigen.

---

# Documentación Swagger

El endpoint se encuentra documentado mediante decoradores de `@nestjs/swagger`.

La respuesta exitosa corresponde a:

```typescript
ProductoResumenNuevosDto[]
```

Conceptualmente:

```text
@ApiOperation()
      |
      v
Descripción del endpoint


@ApiOkResponse()
      |
      v
200 OK
      |
      v
ProductoResumenNuevosDto[]
```

Para mayor información consultar:

[[OpenAPI y Swagger]]

---

# Relación con la Página de Inicio

```text
Página de Inicio
      |
      v
Novedades o Nuevos Productos
      |
      v
GET /productos/nuevos
      |
      v
ProductosController
      |
      v
ProductosService
      |
      v
ProductoResumenNuevosDto[]
      |
      v
Frontend / Mobile
```

---

# Relación con la Arquitectura

La funcionalidad pertenece al dominio:

```text
Productos
```

y utiliza:

```text
ProductosModule
      |
      v
ProductosController
      |
      v
ProductosService
      |
      v
ProductoResumenNuevosDto[]
```

Páginas relacionadas:

- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]