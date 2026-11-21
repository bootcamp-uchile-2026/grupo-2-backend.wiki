# Perfil de Emprendedor

## Funcionalidad

La funcionalidad **Perfil de Emprendedor** permite consultar la información pública de un productor o emprendimiento registrado en **BuenOrigen**. La presentación visual y navegación corresponden a Frontend y Mobile; el Backend entrega datos públicos según el contrato del dominio `Producers`.

Esta página documenta el **perfil público del emprendimiento**, no la administración privada de la cuenta de productor.

## Objetivo

Proporcionar información sobre un productor seleccionado desde el directorio de emprendedores o desde un producto del catálogo, manteniendo separados los datos públicos y los recursos protegidos.

## Responsabilidad del Backend

1. Recibir y validar el identificador del productor.
2. Consultar su información persistida en PostgreSQL mediante TypeORM.
3. Aplicar las condiciones de visibilidad pública implementadas para el productor.
4. Entregar únicamente los datos previstos en el DTO de respuesta.
5. Responder con el estado HTTP correspondiente cuando el identificador sea inválido o no exista un recurso público disponible.
6. Permitir que los productos del productor se consulten por separado desde el catálogo.

## Contrato de API

La nomenclatura del Hito 3 utiliza rutas en inglés y el dominio **Producers**.

```http
GET /producers/:producerId
```

Ejemplo ilustrativo:

```http
GET /producers/2
```

| Elemento | Descripción |
| --- | --- |
| `producerId` | Identificador del productor, en la ruta |
| Autenticación | Consulta pública conforme a las reglas de visibilidad |
| Respuesta | DTO de consulta pública definido para Producers |

**Importante:** los nombres exactos de propiedades y el tipo DTO de salida deben consultarse en [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]]. No se conserva `EmprendedorDetalleDto` como si fuera un contrato vigente sin evidencia del código.

## Validación del identificador

Los identificadores de ruta deben tener un formato admitido por el Controller.

| Solicitud | Resultado esperado |
| --- | --- |
| `GET /producers/2` | Consulta del productor identificado |
| `GET /producers/abc` | `400 Bad Request` si se valida como entero |
| `GET /producers/999999` | `404 Not Found` si el productor no existe o no está disponible públicamente |

La distinción entre identificador mal formado y productor no encontrado evita presentar datos inexistentes o comportamientos ambiguos.

## Información pública

El perfil público puede incorporar, **según el DTO real**, información como el nombre del emprendimiento, su descripción, su presentación y una imagen asociada. Estos son **tipos de información ilustrativos**, no una lista confirmada de campos del contrato vigente.

No deben exponerse contraseñas, hashes, tokens, datos bancarios, información administrativa privada ni datos personales del propietario que no formen parte expresamente del contrato público.

### Modelo de datos y DTO

```mermaid
flowchart TD
    A[GET /producers/:producerId] --> B[ProducersController]
    B --> C[ProducersService]
    C --> D{Productor publico disponible}
    D -->|No| E[HTTP 404]
    D -->|Si| F[(PostgreSQL)]
    F --> G[Seleccionar campos publicos]
    G --> H[DTO de respuesta]
    H --> I[HTTP 200]
```

El diagrama representa la separación de responsabilidades, no reproduce línea por línea el código fuente.

## Relación con los productos del emprendimiento

Un productor puede mantener múltiples productos publicados. El Hito 3 permite consultar el catálogo con el filtro general `producerId`:

```http
GET /products?producerId=2
```

La consulta puede combinarse con paginación, ordenamiento y otros filtros habilitados en `ProductQueryDto`.

Esto reemplaza la antigua ruta documental `GET /emprendedores/:emprendedorId/productos`, que pertenecía al Hito 2 y no debe seguir presentándose como vigente.

```mermaid
flowchart TD
    A[Directorio de emprendedores] --> B[Seleccionar productor]
    B --> C[GET /producers/:producerId]
    C --> D[Mostrar perfil publico]
    D --> E[GET /products?producerId=2]
    E --> F[Productos paginados]
    F --> G[GET /products/:productId]
```

## Perfil público y administración privada

| Aspecto | Perfil público | Administración privada |
| --- | --- | --- |
| Propósito | Presentar el emprendimiento | Administrar los recursos del productor |
| Acceso | Público, sujeto a visibilidad | Requiere JWT y autorización |
| Información | Campos públicos del DTO | Datos y operaciones autorizados al propietario |
| Relación con productos | Consulta por `producerId` | Gestión mediante rutas protegidas de Producers |

Un usuario con rol `PRODUCER` no puede administrar automáticamente recursos de otro emprendimiento; las operaciones privadas incorporan verificaciones de autorización y propiedad.

## Reglas de negocio y seguridad

- El identificador debe superar las validaciones de entrada.
- Un recurso inexistente o excluido de consulta pública no debe exponerse.
- La respuesta utiliza campos públicos definidos en un DTO.
- Las credenciales, tokens y datos administrativos privados no se incluyen.
- La consulta del perfil no modifica al productor ni sus productos.
- La gestión de sus productos y pedidos requiere autenticación y permisos apropiados.
- No se documentan subcategorías: fueron eliminadas del modelo del Hito 3.

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Perfil público obtenido correctamente |
| `400 Bad Request` | Identificador inválido, de acuerdo con las validaciones del Controller |
| `404 Not Found` | Productor no encontrado o no disponible para consulta pública |
| `500 Internal Server Error` | Error inesperado |

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `ProducersModule` | Organización del dominio |
| `ProducersController` | Rutas de consulta y administración de productores |
| `ProducersService` | Consulta de información y reglas de negocio |
| `ProducerEntity` | Persistencia en PostgreSQL |
| DTOs de Producers | Contratos concretos de consulta y actualización |
| `ProductsService` | Consultas de productos por productor |
| `JwtAuthGuard`, `RolesGuard` | Seguridad de operaciones privadas |

## Estado de implementación

| Capacidad | Estado documentado |
| --- | --- |
| Dominio de productores con PostgreSQL y TypeORM | Implementado en Hito 3 |
| Consulta pública del perfil | Implementada según documentación del proyecto; verificar ruta exacta contra Swagger |
| Consulta del catálogo filtrado por `producerId` | Implementado |
| Administración de información privada mediante permisos | Implementada según los contratos de Producers |
| Rutas `/emprendedores/*` y DTOs en español | Referencias antiguas del Hito 2, no vigentes |

## Referencias

- [[Nuestros Emprendedores]]
- [[Productos del Emprendedor]]
- [[Mis Productos]]
- [[Detalle de Producto]]
- [[Productos por Categoría]]
- [[Autenticación]]
- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
