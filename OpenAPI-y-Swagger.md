# OpenAPI y Swagger

El Backend de **BuenOrigen** utiliza OpenAPI y Swagger para documentar las interfaces de la API disponibles para las aplicaciones Frontend y Mobile.

La documentación permite conocer qué endpoints existen, qué métodos HTTP utilizan, qué parámetros reciben, qué información devuelven y cuáles son las posibles respuestas HTTP.

La documentación OpenAPI deberá mantenerse sincronizada con la implementación real del Backend y con las definiciones centralizadas en [[Endpoints]] y [[DTOs]].

**Alcance:** las secciones de endpoints implementados describen los módulos presentes en el backend. Las funcionalidades futuras se documentan como propuestas y no aparecen automáticamente en Swagger hasta que se implementen. Las validaciones adicionales de `cantidad` de la issue #19 están desarrolladas en el PR #23, pendiente de integración a `develop` al momento de esta revisión.

---

# OpenAPI

OpenAPI es una especificación utilizada para describir APIs HTTP de manera estructurada.

Permite documentar aspectos como:

- Endpoints disponibles.
- Métodos HTTP.
- Parámetros de ruta.
- Query Parameters.
- Datos enviados en las solicitudes.
- DTO de entrada.
- DTO de salida.
- Códigos de respuesta HTTP.
- Posibles errores.

En BuenOrigen, OpenAPI funciona como un contrato entre:

```text
Frontend / Mobile
        |
        v
      API
        |
        v
     Backend
```

De esta forma, los distintos equipos pueden conocer cómo deben comunicarse con la API.

---

# Swagger

Swagger se utiliza como interfaz visual para consultar y probar la documentación OpenAPI generada por el Backend.

Conceptualmente:

```text
Código NestJS
     |
     v
Controllers y DTOs
     |
     v
Decoradores OpenAPI
     |
     v
Documento OpenAPI
     |
     v
Swagger UI
```

Swagger permite visualizar y probar los endpoints implementados sin necesidad de utilizar inicialmente herramientas externas.

---

# Objetivo de la Documentación

La documentación de la API permite:

- Identificar los servicios disponibles.
- Conocer las rutas de acceso.
- Conocer los métodos HTTP utilizados.
- Identificar parámetros requeridos y opcionales.
- Conocer la estructura de los DTO.
- Identificar los códigos de respuesta HTTP.
- Facilitar la integración entre Backend, Frontend y Mobile.
- Mantener un contrato común entre los equipos.
- Permitir probar los endpoints durante el desarrollo.
- Mantener sincronizada la documentación con la implementación.

---

# Integración con NestJS

NestJS proporciona integración con OpenAPI mediante el paquete:

```text
@nestjs/swagger
```

La documentación se construye principalmente a partir de:

```text
Controllers
    |
    +--> Endpoints
    |
    +--> Parámetros
    |
    +--> Respuestas

DTOs
    |
    +--> Propiedades
    |
    +--> Tipos
    |
    +--> Ejemplos
```

Conceptualmente:

```text
Controller
    |
    | decoradores Swagger
    v
Endpoint documentado
    |
    v
DTO
    |
    | @ApiProperty()
    v
Schema OpenAPI
    |
    v
Swagger UI
```

---

# Decoradores OpenAPI Utilizados

NestJS permite complementar la documentación utilizando decoradores proporcionados por `@nestjs/swagger`.

Actualmente se utilizan decoradores como:

| Decorador | Uso |
| --- | --- |
| `@ApiTags()` | Agrupar endpoints por dominio dentro de Swagger |
| `@ApiOperation()` | Describir la operación realizada por un endpoint |
| `@ApiOkResponse()` | Documentar una respuesta `200 OK` |
| `@ApiNotFoundResponse()` | Documentar una respuesta `404 Not Found` |
| `@ApiBadRequestResponse()` | Documentar una respuesta `400 Bad Request` |
| `@ApiResponse()` | Documentar respuestas HTTP de forma general |
| `@ApiProperty()` | Documentar una propiedad de un DTO |
| `@ApiPropertyOptional()` | Documentar una propiedad opcional de un DTO |
| `@ApiParam()` | Documentar parámetros incluidos en la ruta |
| `@ApiQuery()` | Documentar parámetros de consulta |

---

# Swagger no Realiza Validación

Los decoradores de Swagger permiten documentar la API, pero no realizan validación de los datos recibidos.

Por ejemplo:

```typescript
@ApiProperty({
  example: 5990,
  description: 'Precio actual del producto',
})
precio: number;
```

indica a OpenAPI y Swagger que la propiedad `precio` corresponde a un número.

Sin embargo, `@ApiProperty()` no impide por sí solo que un cliente envíe un valor incorrecto.

Conceptualmente:

```text
@ApiProperty()
      |
      v
Documentación


@IsString()
@IsNumber()
@Min()
      |
      v
Validación
```

La validación de datos deberá realizarse mediante herramientas como:

```text
class-validator
ValidationPipe
Pipes de NestJS
```

cuando corresponda.

En los endpoints de `cantidad`, la documentación `@ApiQuery({ type: Number })` no valida el valor por sí misma: el Controller realiza las comprobaciones y puede lanzar `BadRequestException`. Las respuestas HTTP se documentan mediante `@ApiBadRequestResponse()`.

---

# Documentación de DTOs

Los DTO utilizados como contratos de salida se documentan mediante propiedades de Swagger.

Ejemplo:

```typescript
export class EmprendedorResumenDto {
  @ApiProperty({
    example: 1,
    description: 'Identificador único del emprendedor',
  })
  id: number;

  @ApiProperty({
    example: 'EcoRaíz',
    description: 'Nombre público del emprendimiento',
  })
  nombre: string;

  @ApiProperty({
    example: 'Emprendimiento dedicado a productos sustentables.',
    description: 'Breve descripción del emprendimiento',
  })
  descripcion: string;

  @ApiProperty({
    example: 'https://ejemplo.cl/emprendedores/ecoraiz.jpg',
    description: 'URL de la imagen del emprendedor',
  })
  imagenUrl: string;
}
```

Swagger utiliza esta información para construir el schema de:

```text
EmprendedorResumenDto
```

---

# Propiedades Opcionales

Cuando una propiedad puede no existir dentro de un DTO se puede utilizar:

```typescript
@ApiPropertyOptional()
```

Por ejemplo:

```typescript
@ApiPropertyOptional({
  type: [String],
  example: ['Negro', 'Blanco'],
  description: 'Colores disponibles para el producto',
})
colores?: string[];
```

Esto permite representar correctamente propiedades opcionales dentro del contrato OpenAPI.

---

# Valores Nullable

Una propiedad opcional y una propiedad que puede contener `null` representan situaciones distintas.

Por ejemplo:

```typescript
precioOferta: number | null;
```

significa que la propiedad existe en el contrato, pero puede contener:

```text
number
```

o:

```text
null
```

En Swagger puede documentarse mediante:

```typescript
@ApiProperty({
  example: 4990,
  nullable: true,
  description:
    'Precio de oferta del producto. Si no posee oferta, su valor es null.',
})
precioOferta: number | null;
```

---

# Parámetros de Ruta

Los parámetros incluidos dentro de la URL se documentan utilizando:

```typescript
@ApiParam()
```

Por ejemplo:

```typescript
@ApiParam({
  name: 'productoId',
  type: Number,
  example: 1,
  description: 'Identificador único del producto',
})
```

para el endpoint:

```http
GET /productos/:productoId
```

---

# Query Parameters

Los parámetros de consulta se documentan utilizando:

```typescript
@ApiQuery()
```

Por ejemplo:

```typescript
@ApiQuery({
  name: 'cantidad',
  type: Number,
  required: true,
  example: 4,
  description: 'Cantidad de productos más vendidos. Debe ser un número entero positivo.',
})
```

para:

```http
GET /productos/mas-vendidos?cantidad=4
```

También pueden definirse como opcionales:

```typescript
@ApiQuery({
  name: 'cantidad',
  type: Number,
  required: false,
  example: 4,
  description: 'Cantidad máxima de emprendedores. Si se proporciona, debe ser un número entero positivo.',
})
```

para:

```http
GET /emprendedores?cantidad=4
```

**Diferencia entre ambos endpoints:** `cantidad` es obligatorio en `GET /productos/mas-vendidos` y opcional en `GET /emprendedores`. También es obligatorio en `GET /productos/:productoId/relacionados`. En los tres casos, un valor suministrado que no sea un entero positivo provoca `400 Bad Request` según la implementación del PR #23. La omisión de un `cantidad` obligatorio también produce `400 Bad Request`.

---

# Respuestas HTTP

Swagger permite documentar las respuestas esperadas para cada operación.

Por ejemplo:

```typescript
@ApiOkResponse({
  description: 'Emprendedor obtenido correctamente.',
  type: EmprendedorDetalleDto,
})
```

representa:

```text
200 OK
```

Mientras que:

```typescript
@ApiNotFoundResponse({
  description: 'Emprendedor no encontrado.',
})
```

representa:

```text
404 Not Found
```

Para una validación de parámetros también puede documentarse:

```typescript
@ApiBadRequestResponse({
  description: 'El parámetro cantidad debe ser un número entero positivo.',
})
```

que describe una posible respuesta `400 Bad Request`. Este decorador solo documenta el error; la validación efectiva se realiza en el código.

---

# Organización en Swagger

Los endpoints se agrupan según su dominio mediante:

```typescript
@ApiTags()
```

Actualmente se utilizan categorías como:

```text
Productos
Subcategorías
Emprendedores
```

Conceptualmente:

```text
BuenOrigen API
│
├── Productos
│   ├── GET /productos
│   ├── GET /productos/ofertas
│   ├── GET /productos/mas-vendidos
│   ├── GET /productos/nuevos
│   ├── GET /productos/:productoId
│   ├── GET /productos/:productoId/huella-verde
│   ├── GET /productos/:productoId/valoraciones
│   └── GET /productos/:productoId/relacionados
│
├── Subcategorías
│   ├── GET /categorias/:categoriaId/subcategorias
│   ├── GET /subcategorias/:subcategoriaId/productos
│   └── GET /subcategorias/:subcategoriaId/productos/populares
│
└── Emprendedores
    ├── GET /emprendedores
    ├── GET /emprendedores/:emprendedorId
    └── GET /emprendedores/:emprendedorId/productos
```

---

# Interfaces Actualmente Implementadas

## Productos

| Endpoint | DTO principal | Swagger | Estado |
| --- | --- | --- | --- |
| `GET /productos` | `ProductoBusquedaDto[]` |  Documentado |  Implementado |
| `GET /productos/ofertas` | `ProductoOfertaDto[]` |  Documentado |  Implementado |
| `GET /productos/mas-vendidos` | `ProductoMasVendidoDto[]` |  Documentado |  Implementado |
| `GET /productos/nuevos` | `ProductoResumenNuevosDto[]` |  Documentado |  Implementado |
| `GET /productos/:productoId` | `ProductoDetalleDto` |  Documentado |  Implementado |
| `GET /productos/:productoId/huella-verde` | `HuellaVerdeProductoDto` |  Documentado |  Implementado |
| `GET /productos/:productoId/valoraciones` | `ValoracionDetalleDto[]` |  Documentado |  Implementado |
| `GET /productos/:productoId/relacionados` | `ProductoRelacionadoDto[]` |  Documentado |  Implementado |

---

## Subcategorías

Para los endpoints de productos por subcategoría y productos populares por subcategoría, se documenta `404 Not Found` cuando la subcategoría no existe. Una subcategoría existente sin productos puede devolver `200 OK` con `[]` (issue #20, integrada a `develop`).

| Endpoint | DTO principal | Swagger | Estado |
| --- | --- | --- | --- |
| `GET /categorias/:categoriaId/subcategorias` | `SubCategoriaDto[]` |  Documentado |  Implementado |
| `GET /subcategorias/:subcategoriaId/productos` | `ProductoSubCategoriaDto[]` |  Documentado |  Implementado |
| `GET /subcategorias/:subcategoriaId/productos/populares` | `PopularSubCategoriaDto[]` |  Documentado |  Implementado |

---

## Emprendedores

En `GET /emprendedores`, `cantidad` es opcional. Su validación específica de entero positivo se desarrolló en el PR #23.

| Endpoint | DTO principal | Swagger | Estado |
| --- | --- | --- | --- |
| `GET /emprendedores` | `EmprendedorResumenDto[]` |  Documentado |  Implementado |
| `GET /emprendedores/:emprendedorId` | `EmprendedorDetalleDto` |  Documentado |  Implementado |
| `GET /emprendedores/:emprendedorId/productos` | `ProductoResumenDto[]` |  Documentado |  Implementado |

---

# Ejemplo Completo de Documentación de un Endpoint

Ejemplo correspondiente al perfil público de un emprendedor:

```typescript
@Get(':emprendedorId')
@ApiOperation({
  summary: 'Obtener perfil de un emprendedor',
  description:
    'Obtiene la información pública detallada de un emprendedor específico.',
})
@ApiParam({
  name: 'emprendedorId',
  type: Number,
  example: 1,
  description: 'Identificador único del emprendedor',
})
@ApiOkResponse({
  description: 'Emprendedor obtenido correctamente.',
  type: EmprendedorDetalleDto,
})
@ApiNotFoundResponse({
  description: 'Emprendedor no encontrado.',
})
obtenerEmprendedorPorId(
  @Param('emprendedorId', ParseIntPipe) emprendedorId: number,
): EmprendedorDetalleDto {
  return this.emprendedoresService.obtenerEmprendedorPorId(
    emprendedorId,
  );
}
```

En este ejemplo:

```text
@Get(':emprendedorId')
        |
        v
Define la ruta GET con el parámetro emprendedorId


@ApiOperation()
        |
        v
Describe la operación


@ApiParam()
        |
        v
Documenta emprendedorId


@ApiOkResponse()
        |
        v
Documenta 200 OK


@ApiNotFoundResponse()
        |
        v
Documenta 404


EmprendedorDetalleDto
        |
        v
Define el contrato de respuesta
```

---

# Relación entre Swagger y los DTO

Los DTO permiten que Swagger conozca la estructura de los objetos retornados por la API.

Conceptualmente:

```text
Controller
    |
    | @ApiOkResponse
    v
DTO
    |
    | @ApiProperty
    v
OpenAPI Schema
    |
    v
Swagger UI
```

Por ejemplo:

```text
GET /emprendedores
        |
        v
EmprendedorResumenDto[]
        |
        v
Swagger muestra
        |
        v
id
nombre
descripcion
imagenUrl
```

---

# Relación entre Swagger y Pipes

Swagger documenta el tipo esperado, mientras que los Pipes pueden transformar o validar el valor recibido.

Ejemplo:

```typescript
@Param('productoId', ParseIntPipe) productoId: number
```

Conceptualmente:

```text
HTTP
"1"
 |
 v
ParseIntPipe
 |
 v
1
 |
 v
Controller
```

Mientras que:

```typescript
@ApiParam({
  name: 'productoId',
  type: Number,
})
```

documenta en Swagger que se espera un número.

Por lo tanto:

```text
@ApiParam()
→ documenta

ParseIntPipe
→ transforma / valida
```

---

# Ruta de Swagger

Durante el desarrollo local, Swagger se encuentra disponible en:

```text
/api
```

Por ejemplo:

```text
http://localhost:3000/api
```

Desde esta interfaz es posible visualizar y probar los endpoints documentados.

---

# Relación con la Wiki

La documentación OpenAPI deberá mantenerse sincronizada con:

- [[Endpoints]]
- [[DTOs]]
- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]

Conceptualmente:

```text
Funcionalidad
      |
      v
Endpoint
      |
      v
Controller
      |
      v
Swagger
      |
      v
DTO
```

La Wiki describe el contrato funcional y técnico, mientras que Swagger representa la documentación generada directamente desde el código. Por eso, una operación que figure como **pendiente** en la Wiki no debe presentarse como disponible en la interfaz Swagger.

---

# Estado Actual

Actualmente OpenAPI/Swagger se encuentra habilitado y utilizado en los dominios implementados de BuenOrigen.

## Implementado y documentado

```text
Productos          
Subcategorías      
Emprendedores      
```

## Pendiente de implementación

A medida que se desarrollen nuevos dominios deberán incorporarse también a Swagger.

Entre ellos:

```text
Favoritos
Usuarios
Carrito
Artículos
Cuenta de Emprendedor
```

---

# Criterio de Actualización

Cuando se implemente un nuevo endpoint, o se modifiquen sus validaciones y respuestas, deberán revisarse los siguientes elementos:

```text
Endpoint
   |
   +--> Decoradores del Controller
   |
   +--> Parámetros
   |
   +--> Respuestas HTTP (incluidos 400 y 404 cuando corresponda)
   |
   +--> DTO
   |
   +--> @ApiProperty()
   |
   +--> Wiki Endpoints
   |
   +--> Wiki DTOs
```

El objetivo es mantener sincronizados:

- El código Backend.
- El contrato OpenAPI.
- Swagger UI.
- La documentación de la Wiki.

De esta forma, OpenAPI y Swagger funcionan como parte activa de la documentación técnica del Backend de BuenOrigen.