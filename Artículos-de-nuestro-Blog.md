# Artículos de nuestro Blog

## Funcionalidad

La funcionalidad **Artículos de nuestro Blog** permite presentar en la página de inicio una selección de contenidos del blog de **BuenOrigen**.

Desde el Backend, se proporcionan datos de artículos almacenados en PostgreSQL para que Frontend y Mobile construyan tarjetas, listados y enlaces hacia su contenido completo. El diseño y la navegación visual corresponden a las aplicaciones cliente.

---

## Objetivo

Proporcionar información pública de artículos del blog, reutilizable en la página de inicio y en otras vistas de contenido de BuenOrigen, sin exponer artículos que no deban publicarse ni datos administrativos internos.

---

## Responsabilidad del Backend

1. Consultar los artículos persistidos en PostgreSQL mediante TypeORM.
2. Entregar los artículos habilitados para consulta pública según las reglas implementadas en el módulo Articles.
3. Proporcionar los campos públicos que necesitan Frontend y Mobile.
4. Facilitar la consulta del artículo específico mediante su identificador.
5. Aplicar los parámetros de consulta y ordenamiento que estén definidos en el contrato vigente.
6. Mantener separados los recursos públicos de las operaciones privadas de administración de artículos.
7. Informar apropiadamente los errores de parámetros y artículos inexistentes.

---

## Contrato de API

El dominio utiliza rutas en inglés, de acuerdo con la normalización realizada durante el Hito 3.

| Operación | Ruta de referencia | Propósito |
| --- | --- | --- |
| Listar artículos | `GET /articles` | Obtener artículos disponibles para consulta pública. |
| Consultar artículo | `GET /articles/:articleId` | Consultar el contenido de un artículo específico. |

> **Precisión del contrato:** los parámetros de paginación, filtro, ordenamiento y la forma exacta del DTO de salida deben consultarse en [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]]. El parámetro `cantidad` y el DTO `ArticuloResumenDto[]` pertenecían a la documentación del Hito 2 y no se deben presentar como contrato vigente sin verificar el código.

### Ejemplo de solicitud

```http
GET /articles
```

La operación de consulta no requiere cuerpo JSON. El resultado exacto depende de los artículos registrados y del contrato del controlador.

---

## Selección de artículos para la página de inicio

La sección visual puede requerir menos artículos que el listado general. La cantidad y el orden de presentación deben respetar los parámetros que admita efectivamente la API.

No se debe asumir que existe una selección automática de destacados, una clasificación por popularidad o un parámetro `cantidad` si no están documentados en el endpoint del Hito 3.

### Criterios editoriales

El contenido que se muestra públicamente debe ajustarse a las reglas de publicación aplicadas por ArticlesService. Una interfaz de inicio puede presentar los artículos devueltos en tarjetas y permitir que el usuario seleccione uno para abrir su detalle.

---

## Persistencia y arquitectura

BuenOrigen utiliza **NestJS, TypeORM y PostgreSQL**. El dominio de artículos se organiza mediante `ArticlesModule`, `ArticlesController` y `ArticlesService`, junto con las entidades y DTOs correspondientes.

```mermaid
flowchart TD
    A[Frontend y Mobile] --> B[GET /articles]
    B --> C[ArticlesController]
    C --> D[ArticlesService]
    D --> E[(PostgreSQL)]
    E --> D
    D --> F[Respuesta pública de artículos]
    F --> A
    A --> G[Seleccionar artículo]
    G --> H[GET /articles/:articleId]
```

Los artículos no deben administrarse mediante arreglos en memoria del Hito 2. Las imágenes asociadas al contenido deben respetar el mecanismo de archivos implementado en BuenOrigen.

---

## Separación entre Backend y aplicaciones cliente

| Backend | Frontend / Mobile |
| --- | --- |
| Consultar los artículos y validar su acceso. | Diseñar las tarjetas y la sección del blog. |
| Devolver información mediante DTOs. | Presentar título, resumen e imagen cuando estén disponibles. |
| Resolver la consulta de un artículo. | Implementar navegación hacia el detalle. |
| Aplicar filtros y paginación admitidos por la API. | Solicitar los resultados que necesita la vista. |

---

## Reglas de negocio

- Los artículos deben obtenerse desde la persistencia del Backend.
- Solo debe mostrarse públicamente la información autorizada por las reglas de visibilidad del módulo Articles.
- Las respuestas públicas no deben exponer credenciales ni datos administrativos sensibles.
- La navegación hacia un artículo debe utilizar el identificador o referencia prevista por el contrato vigente.
- El uso de artículos en la página de inicio no requiere crear una entidad o módulo independiente para el carrusel o las tarjetas.
- El contrato publicado en Swagger es la referencia para parámetros, DTOs y códigos HTTP concretos.

---

## Estado de implementación

| Componente o capacidad | Estado documental |
| --- | --- |
| Dominio Articles en NestJS | Integrado en el desarrollo del Hito 3. |
| Persistencia de artículos en PostgreSQL | Integrada en el Hito 3. |
| Consulta pública de artículos | Parte de la funcionalidad documentada; verificar contrato en Swagger. |
| Selección editorial de destacados para Inicio | No confirmada como algoritmo independiente. |
| Parámetro `cantidad` del Hito 2 | No debe darse por vigente sin verificación. |
| Administración de artículos | Documentar sus rutas privadas en [[Endpoints]]; no confundir con esta página pública. |

---

## Referencias

- [[Home]]
- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Componentes Transversales]]
