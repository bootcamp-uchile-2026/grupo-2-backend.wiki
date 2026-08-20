# OpenAPI y Swagger

El Backend de EcoTienda utilizará OpenAPI y Swagger para documentar las interfaces de la API disponibles para las aplicaciones Frontend y Mobile.

La documentación permitirá conocer qué endpoints existen, qué métodos HTTP utilizan, qué información reciben y qué información devuelven.

Durante el Hito 1, el objetivo será definir y documentar las interfaces iniciales de integración, aunque algunas funcionalidades todavía no se encuentren completamente implementadas.

---

## OpenAPI

OpenAPI es una especificación utilizada para describir APIs HTTP de manera estructurada.

Permite documentar aspectos como:

- Endpoints disponibles.
- Métodos HTTP.
- Parámetros.
- Datos enviados en las solicitudes.
- DTO de entrada.
- DTO de salida.
- Códigos de respuesta HTTP.
- Posibles errores.

En EcoTienda, OpenAPI funcionará como un contrato entre:

```text
Frontend / Mobile
        |
        v
      API
        |
        v
     Backend
```

De esta forma, los distintos equipos podrán conocer previamente cómo deben comunicarse con la API.

---

## Swagger

Swagger será utilizado como interfaz visual para consultar la documentación OpenAPI generada por el Backend.

Swagger permitirá visualizar y probar los endpoints expuestos por la API.

Conceptualmente:

```text
Código NestJS
     |
     v
Controllers y DTOs
     |
     v
OpenAPI
     |
     v
Swagger UI
```

---

## Objetivo de la Documentación

La documentación de la API permitirá:

- Identificar los servicios disponibles.
- Conocer las rutas de acceso.
- Conocer los métodos HTTP utilizados.
- Identificar los parámetros requeridos.
- Conocer la estructura de los DTO.
- Conocer las respuestas esperadas.
- Facilitar la integración entre Backend, Frontend y Mobile.
- Mantener un contrato común entre los equipos.

---

## Interfaces Iniciales

A partir de las funcionalidades identificadas para la página de inicio, se proponen inicialmente las siguientes interfaces.

| Método | Endpoint | Descripción | DTO de salida |
|---|---|---|---|
| `GET` | `/productos/ofertas` | Obtener productos con ofertas vigentes | `ProductoResumenResponseDto[]` |
| `GET` | `/productos/populares` | Obtener productos considerados populares | `ProductoResumenResponseDto[]` |
| `GET` | `/productos/nuevos` | Obtener productos recientemente incorporados | `ProductoResumenResponseDto[]` |

Estas interfaces deberán incorporarse progresivamente a la documentación OpenAPI de la aplicación.

---

## Documentación de Productos en Oferta

### Endpoint

`GET /productos/ofertas`

### Descripción

Obtiene una lista de productos que poseen una oferta vigente.

### Datos de entrada

No requiere body de entrada en la definición inicial.

### Respuesta exitosa

`200 OK`

### DTO de salida

`ProductoResumenResponseDto[]`

### Ejemplo de respuesta

```json
[
  {
    "id": 1,
    "nombre": "Bolsa reutilizable",
    "precio": 7990,
    "precioOferta": 5990,
    "imagenUrl": "https://ejemplo.cl/imagenes/bolsa.jpg"
  }
]
```

---

## Documentación de Productos Populares

### Endpoint

`GET /productos/populares`

### Descripción

Obtiene una lista de productos considerados populares según el criterio definido por el negocio.

### Datos de entrada

No requiere body de entrada en la definición inicial.

### Respuesta exitosa

`200 OK`

### DTO de salida

`ProductoResumenResponseDto[]`

> **Pendiente:** definir el criterio utilizado para determinar la popularidad de un producto.

---

## Documentación de Nuevos Productos

### Endpoint

`GET /productos/nuevos`

### Descripción

Obtiene una lista de productos incorporados recientemente al catálogo.

### Datos de entrada

No requiere body de entrada en la definición inicial.

### Respuesta exitosa

`200 OK`

### DTO de salida

`ProductoResumenResponseDto[]`

> **Pendiente:** definir el criterio utilizado para determinar cuándo un producto será considerado nuevo.

---

## Modelo ProductoResumenResponseDto

Los endpoints de productos definidos para la página de inicio utilizarán inicialmente el siguiente DTO de respuesta.

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del producto |
| `nombre` | string | Sí | Nombre del producto |
| `precio` | number | Sí | Precio normal del producto |
| `precioOferta` | number | No | Precio de oferta cuando exista una oferta vigente |
| `imagenUrl` | string | Sí | URL de la imagen del producto |

Los campos definitivos deberán ser validados de acuerdo con las necesidades de Frontend y Mobile.

---

## Integración con NestJS

NestJS proporciona integración con OpenAPI mediante el paquete:

```text
@nestjs/swagger
```

La documentación se genera a partir de la estructura de la aplicación, incluyendo Controllers, endpoints y DTOs.

Conceptualmente:

```text
ProductosController
        |
        +---- GET /productos/ofertas
        |
        +---- GET /productos/populares
        |
        +---- GET /productos/nuevos
        |
        v
SwaggerModule
        |
        v
Documento OpenAPI
        |
        v
Swagger UI
```

---

## Decoradores OpenAPI

NestJS permite complementar la documentación de la API utilizando decoradores proporcionados por `@nestjs/swagger`.

Algunos de los principales decoradores que podrán utilizarse son:

| Decorador | Uso |
|---|---|
| `@ApiTags()` | Agrupar endpoints en Swagger |
| `@ApiOperation()` | Describir una operación |
| `@ApiResponse()` | Documentar una respuesta HTTP |
| `@ApiOkResponse()` | Documentar una respuesta `200 OK` |
| `@ApiProperty()` | Documentar una propiedad de un DTO |
| `@ApiPropertyOptional()` | Documentar una propiedad opcional |
| `@ApiParam()` | Documentar parámetros de ruta |
| `@ApiQuery()` | Documentar parámetros de consulta |

---

## Organización en Swagger

Los endpoints relacionados con productos deberán agruparse bajo una categoría común.

Ejemplo conceptual:

```text
EcoTienda API

Productos
|
+-- GET /productos/ofertas
|
+-- GET /productos/populares
|
+-- GET /productos/nuevos
```

Esto permitirá que los consumidores de la API puedan identificar fácilmente las operaciones disponibles para cada dominio.

---

## Ruta de Swagger

Durante el desarrollo local se propone publicar la interfaz Swagger en:

```text
/api
```

Por ejemplo:

```text
http://localhost:3000/api
```

La ruta definitiva podrá modificarse posteriormente según la configuración de los ambientes del proyecto.

---

## Estado de las Interfaces

| Interface | Endpoint definido | DTO definido | OpenAPI | Implementación |
|---|---|---|---|---|
| Productos en oferta | Sí | Sí | Por documentar en código | Pendiente |
| Productos populares | Sí | Sí | Por documentar en código | Pendiente |
| Nuevos productos | Sí | Sí | Por documentar en código | Pendiente |

El Hito 1 se centra principalmente en la identificación y definición de estas interfaces. Su implementación podrá completarse progresivamente durante los siguientes hitos.