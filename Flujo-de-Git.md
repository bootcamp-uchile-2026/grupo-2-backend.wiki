# Flujo de Git

## 1. Propósito

Esta página documenta la metodología de trabajo colaborativo utilizada en **BuenOrigen Backend**, basada en GitFlow y acordada entre los equipos de Backend, Frontend y Mobile.

Su propósito es organizar el desarrollo, facilitar la revisión de cambios, mantener versiones publicables de la aplicación y asegurar la trazabilidad de las actividades del proyecto.

## 2. Repositorio y herramientas de colaboración

| Elemento | Configuración |
|---|---|
| Control de versiones | Git |
| Plataforma de colaboración | GitHub |
| Repositorio | `bootcamp-uchile-2026/grupo-2-backend` |
| Tablero del proyecto | GitHub Projects `grupo-2` |
| Metodología de referencia | GitFlow |
| Versionado | Semantic Versioning |
| Registro de imágenes | Docker Hub |

## 3. Estrategia de ramas

La metodología GitFlow utiliza dos ramas principales y ramas de apoyo para funcionalidades, preparación de versiones y correcciones.

| Rama | Propósito |
|---|---|
| `main` | Contener las entregas publicadas y sus tags. |
| `develop` | Integrar los cambios desarrollados por el equipo. |
| `feature/*` | Desarrollar nuevas funcionalidades. |
| `release/*` | Preparar y validar una entrega. |
| `hotfix/*` | Corregir problemas urgentes de una versión publicada. |

Como convención general, las ramas `feature/*` parten desde `develop` y las ramas `hotfix/*` parten desde `main`. Las ramas `release/*` forman parte del flujo de referencia y pueden utilizarse durante la preparación de entregas.

### 3.1. Flujo general

```mermaid
flowchart LR
    A["feature/*"] -->|"Pull Request"| B["develop"]
    B -->|"Preparación de entrega"| C["release/*"]
    C -->|"Revisión y aprobación"| D["main"]
    C -->|"Reintegración de correcciones"| B
```

El diagrama describe el **flujo GitFlow de referencia**. No implica que todas las entregas del proyecto hayan utilizado necesariamente una rama `release/*` ni que todas las verificaciones hayan sido realizadas por un equipo independiente de QA.

## 4. Administración de issues y backlog

Las actividades del Backend se gestionan mediante GitHub Issues y GitHub Projects.

Para cada actividad corresponde:

1. Revisar las issues existentes y el tablero del proyecto.
2. Crear una issue cuando no exista una que cubra el requerimiento.
3. Definir su alcance y criterios de aceptación.
4. Mantener actualizado su estado durante el desarrollo.
5. Relacionar el Pull Request con la issue correspondiente.
6. Verificar los criterios de aceptación antes de cerrar la issue.

```mermaid
flowchart LR
    A["Issue"] --> B["Backlog"]
    B --> C["Rama de trabajo"]
    C --> D["Desarrollo y pruebas"]
    D --> E["Pull Request"]
    E --> F["Revisión e integración"]
    F --> G["Cierre de la issue"]
```

El estado **Done** en un tablero y el estado **Closed** de una issue son elementos distintos; conviene mantenerlos coherentes y respaldarlos con la verificación correspondiente.

## 5. Convenciones de trabajo

### 5.1. Nombres de ramas

| Tipo | Ejemplo |
|---|---|
| Nueva funcionalidad | `feature/catalogo-productos` |
| Corrección | `fix/validaciones-carrito` |
| Refactorización | `refactor/servicio-productos` |
| Documentación | `docs/actualizar-wiki` |
| Pruebas | `test/checkout` |
| Preparación de entrega | `release/3.0.0` |
| Corrección urgente | `hotfix/error-carrito` |

El nombre debe describir claramente el objetivo. La relación con la issue puede establecerse mediante la descripción del Pull Request, independientemente de que el identificador de la issue aparezca en el nombre de la rama.

### 5.2. Commits

Los mensajes de commit se redactan en español y describen brevemente el cambio realizado.

Ejemplos:

```text
Implementar carrito de compras
Corregir validaciones
Reorganizar servicio de productos
Actualizar documentación de la API
Agregar pruebas de validación
```

También pueden utilizarse prefijos descriptivos (`feat:`, `fix:`, `docs:`), pero el criterio principal es mantener mensajes claros y comprensibles para el equipo.

### 5.3. Nombres técnicos

Las clases, entidades, interfaces, DTO, propiedades, métodos y demás identificadores del código se escriben en inglés.

Las descripciones de actividades y la documentación se redactan principalmente en español.

Las modificaciones de los contratos de la API deben coordinarse con Frontend y Mobile.

## 6. Secuencia de trabajo

### 6.1. Crear una rama de trabajo

Actualizar `develop` y crear una rama para la actividad:

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/descripcion
```

### 6.2. Desarrollar y probar

Implementar el cambio y comprobar su funcionamiento antes de publicarlo.

Según el alcance, las verificaciones pueden incluir:

- Compilación de NestJS.
- Validaciones y pruebas de endpoints en Swagger.
- Pruebas de autenticación y autorización.
- Consultas y comprobaciones en PostgreSQL.
- Revisión de migraciones y persistencia.
- Pruebas automatizadas cuando correspondan.
- Actualización de documentación.

### 6.3. Crear el Pull Request

Publicar la rama:

```bash
git push -u origin feature/descripcion
```

Crear un Pull Request hacia `develop`, describiendo el propósito, los cambios y las verificaciones realizadas. Resolver las observaciones antes de integrarlo.

### 6.4. Preparar una entrega

Cuando `develop` está preparado, revisar los cambios incluidos y establecer la estrategia de integración hacia `main`.

El flujo GitFlow tradicional contempla una rama `release/*`, por ejemplo:

```text
release/3.0.0
```

Esta etapa también debe contemplar la comprobación de que la documentación, la configuración de despliegue y la versión de la aplicación correspondan al código que se publicará.

### 6.5. Validar y corregir

Antes de la entrega, comprobar las funcionalidades comprometidas y corregir los hallazgos.

La integración con Frontend y Mobile se documenta según las verificaciones efectivamente realizadas por cada equipo; disponer de endpoints funcionales no equivale por sí solo a certificar todos los flujos de ambas aplicaciones.

### 6.6. Publicar en `main`

Integrar los cambios aprobados en `main` mediante Pull Request y crear el tag correspondiente sobre el commit de entrega.

### 6.7. Sincronizar `develop`

Después de publicar cambios o correcciones desde la rama de entrega, comprobar que `develop` contenga los ajustes necesarios. La igualdad de contenido entre ramas no implica necesariamente que sus historiales de commits sean idénticos, especialmente cuando se utilizan *squash merges*.

### 6.8. Actualizar el backlog

Registrar los resultados y respaldos, actualizar la documentación y cerrar formalmente las issues cuyos criterios de aceptación estén cumplidos.

## 7. Correcciones urgentes

Para corregir un problema crítico en una entrega publicada, GitFlow contempla una rama `hotfix/*` creada desde `main`.

```mermaid
flowchart LR
    A["main"] --> B["hotfix/*"]
    B --> C["main"]
    B --> D["develop"]
```

Las correcciones deben verificarse y quedar disponibles tanto para la versión publicada como para el desarrollo posterior.

## 8. Versionado semántico

BuenOrigen Backend utiliza el esquema de versionado:

```text
MAJOR.MINOR.PATCH
```

| Componente | Propósito |
|---|---|
| MAJOR | Cambios incompatibles. |
| MINOR | Funcionalidades compatibles con la versión anterior. |
| PATCH | Correcciones compatibles de errores. |

Las versiones de la aplicación se registran en `package.json`; los puntos de entrega del repositorio se identifican mediante tags Git.

### Referencias de entrega

| Entrega | Identificador de referencia |
|---|---|
| Hito 1 | `1.0.0` |
| Hito 2 | `2.0.0` |
| Hito 3 | `3.0.1` |

La corrección de la entrega del Hito 3 quedó identificada con el tag `v3.0.1`, asociado al commit `ff7e7ec`. Este tag se conserva como referencia del código entregado; las modificaciones posteriores de documentación no requieren moverlo.

Para consultar los tags disponibles:

```bash
git tag --list
```

Para inspeccionar el commit correspondiente a la entrega:

```bash
git show --no-patch v3.0.1
```

No es necesario recrear ni sobrescribir un tag que ya fue publicado.

## 9. Versionado de imágenes y despliegue

Las imágenes Docker se construyen a partir del código preparado para la entrega y se publican en Docker Hub.

Es importante mantener correspondencia entre la versión declarada en la aplicación, el tag Git y la etiqueta de Docker.

| Elemento | Referencia del Hito 3 |
|---|---|
| `package.json` | `3.0.1` |
| Tag Git | `v3.0.1` |
| Commit | `ff7e7ec` |
| Etiqueta Docker | `v3.0.1` |
| Imagen Docker | `sebackend/ecotienda-backend:v3.0.1` |

La imagen fue publicada en Docker Hub y se verificó su descarga y ejecución local para la arquitectura `linux/amd64`.

```mermaid
flowchart LR
    A["Código de entrega"] --> B["Tag Git"]
    B --> C["Imagen Docker versionada"]
    C --> D["Docker Hub"]
    D --> E["Servidor de despliegue"]
```

La publicación en Docker Hub facilita distribuir la aplicación sin reconstruir el Backend directamente desde el código fuente en cada servidor.

**Publicar una imagen y verificar su ejecución en un servidor remoto son actividades distintas.** El despliegue debe comprobarse mediante los servicios, contenedores, migraciones y endpoints que correspondan al entorno utilizado.

La integración con una pasarela de pagos reales no forma parte de la implementación actual del Backend.

Consultar [[Docker]] y [[Despliegue]].

## 10. Acuerdos de trabajo colaborativo

| Acuerdo | Descripción |
|---|---|
| Protección de ramas | Evitar modificaciones directas sobre `develop` y `main`. |
| Revisión colaborativa | Revisar los Pull Requests antes de integrar los cambios. |
| Una rama, un objetivo | Mantener un propósito concreto para cada rama. |
| Trazabilidad | Relacionar los cambios con issues y Pull Requests. |
| Verificación | Registrar las comprobaciones realizadas. |
| Coordinación | Informar a Frontend y Mobile los cambios de contratos y servicios. |
| Versionado | No sobrescribir los tags de entregas ya publicadas. |

El flujo debe adaptarse a los acuerdos y necesidades concretas del equipo, conservando la trazabilidad del desarrollo.

## 11. Referencias

### Documentación interna

- [[Home]]
- [[Docker]]
- [[Despliegue]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

### Recursos del proyecto

- [Repositorio GitHub](https://github.com/bootcamp-uchile-2026/grupo-2-backend)
- [GitHub Issues](https://github.com/bootcamp-uchile-2026/grupo-2-backend/issues)
- [Pull Requests](https://github.com/bootcamp-uchile-2026/grupo-2-backend/pulls)
- [Tags Git](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tags)
- [Docker Hub](https://hub.docker.com/r/sebackend/ecotienda-backend/tags)
