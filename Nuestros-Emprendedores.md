# Nuestros Emprendedores

## Funcionalidad y objetivo

**Nuestros Emprendedores** permite presentar un directorio público de productores y emprendimientos registrados en BuenOrigen. Frontend y Mobile pueden utilizar la información para mostrar tarjetas, listados o una selección en la página de inicio. El Backend entrega los datos; la presentación visual y las interacciones corresponden a los clientes de la API.

Durante el Hito 3, la consulta dejó de depender de colecciones en memoria y se organiza en el dominio **Producers**, con persistencia en PostgreSQL y TypeORM.

## Estado

**Implementado** para la consulta pública del directorio. No equivale a un mecanismo de selección editorial de productores destacados.

## Responsabilidad del Backend

1. Recibir la solicitud al directorio público.
2. Consultar los productores registrados que cumplen las condiciones de visibilidad pública.
3. Entregar únicamente los datos públicos del contrato de respuesta.
4. Mantener separadas las consultas públicas y las operaciones administrativas de productores.
5. Gestionar las validaciones, la paginación y el tratamiento de resultados según el contrato vigente.

## Contrato de API

| Método | Endpoint | Acceso | Finalidad |
| --- | --- | --- | --- |
| `GET` | `/producers` | Público | Consultar el directorio de productores. |
| `GET` | `/producers/:producerId` | Público | Consultar un perfil público concreto. |
| `GET` | `/producers/:producerId/products` | Público | Consultar los productos públicos del productor. |

Ejemplo:

```http
GET /producers
```

La estructura de cada productor se describe mediante el DTO público correspondiente. La documentación de DTOs identifica **`ProducerSummaryDto`** para el resumen público; la forma concreta de la respuesta, su envoltorio y sus parámetros admitidos deben contrastarse con [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]].

**No debe utilizarse** el endpoint antiguo `GET /emprendedores` ni el parámetro `cantidad` heredado del Hito 2 como si continuaran formando parte del contrato. Tampoco corresponde afirmar que el límite se aplica mediante `Number()` y `slice()` sobre una colección `this.emprendedores`.

## Directorio frente a perfil público

| Operación | Propósito |
| --- | --- |
| `GET /producers` | Consultar la colección pública de emprendedores. |
| `GET /producers/:producerId` | Obtener información pública de un productor seleccionado. |
| `GET /producers/:producerId/products` | Consultar sus productos visibles en el catálogo. |

La gestión de cuentas y la administración de productos son operaciones protegidas y se documentan por separado.

## Información pública y seguridad

La API debe limitarse a los datos publicados mediante su contrato. No se deben mostrar hashes de contraseña, credenciales, tokens, datos bancarios ni información administrativa privada de los titulares.

El hecho de que un productor exista en PostgreSQL no implica por sí solo que todos sus datos puedan publicarse; se aplican los criterios de visibilidad definidos por el Backend. Un directorio vacío no debe interpretarse como una excepción técnica: la forma exacta de representar esa colección depende del contrato de paginación y respuesta.

## Modelo de datos

```mermaid
flowchart TD
    A[Frontend o Mobile] --> B[GET /producers]
    B --> C[ProducersController]
    C --> D[ProducersService]
    D --> E[(PostgreSQL)]
    E --> F[Aplicar visibilidad publica]
    F --> G[Transformar a DTO publico]
    G --> H[Directorio de emprendedores]
    H --> I[GET /producers/:producerId]
```

El diagrama resume las responsabilidades conceptuales. No representa instrucciones literales de TypeORM.

## Ejemplos de uso

Consultar el directorio:

```bash
curl -i http://localhost:3000/producers
```

Consultar el perfil público de un productor:

```bash
curl -i http://localhost:3000/producers/2
```

Los identificadores son ilustrativos; el resultado depende de los datos del entorno.

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Consulta pública realizada correctamente. |
| `400 Bad Request` | Parámetros inválidos, cuando corresponda. |
| `404 Not Found` | Perfil específico inexistente o no disponible públicamente. |
| `500 Internal Server Error` | Error inesperado. |

## Implementación Backend

| Componente | Responsabilidad |
| --- | --- |
| `ProducersModule` | Organizar el dominio de productores. |
| `ProducersController` | Exponer las consultas públicas. |
| `ProducersService` | Aplicar las consultas y reglas de negocio. |
| `ProducerSummaryDto` | Representar información pública resumida. |
| PostgreSQL / TypeORM | Persistir y consultar los registros. |

Código fuente: [ProducersController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/producers/producers.controller.ts).

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta pública de productores | Implementado |
| Consulta de perfil público | Implementado |
| Consulta de productos públicos del productor | Implementado |
| Persistencia PostgreSQL / TypeORM | Implementado |
| Autorización de operaciones privadas por separado | Implementado |
| Selección editorial de destacados | No acreditada en la documentación revisada |

## Documentación relacionada

- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]
- [[Mis Productos]]
- [[Modelo de Datos]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
