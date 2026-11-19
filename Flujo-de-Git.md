# Flujo de Git

## 1. Propósito

Esta página documenta la metodología de trabajo colaborativo utilizada en **BuenOrigen Backend**, basada en GitFlow y acordada entre los equipos de Backend, Frontend y Mobile.

Su propósito es organizar el desarrollo, facilitar la revisión de cambios, mantener versiones estables de la aplicación y asegurar la trazabilidad de las actividades del proyecto.

## 2. Repositorio y herramientas de colaboración

| Elemento | Configuración |
| --- | --- |
| Control de versiones | Git |
| Plataforma de colaboración | GitHub |
| Repositorio | `bootcamp-uchile-2026/grupo-2-backend` |
| Tablero del proyecto | GitHub Projects `grupo-2` |
| Metodología | GitFlow |
| Versionado | Semantic Versioning |
| Registro de imágenes | Docker Hub |

## 3. Estrategia de ramas

La metodología GitFlow establece dos ramas principales y tres categorías de ramas de apoyo.

| Rama | Propósito |
| --- | --- |
| `main` | Mantener la versión estable y publicada de la aplicación. |
| `develop` | Integración continua de los cambios desarrollados por el equipo. |
| `feature/*` | Desarrollo de nuevas funcionalidades. |
| `release/*` | Preparación y validación de una versión estable. |
| `hotfix/*` | Correcciones urgentes de producción. |

Las ramas `feature/*` se originan desde `develop`, mientras que las ramas `hotfix/*` se originan desde `main`.

### 3.1. Flujo general

```mermaid
flowchart LR
    A["feature/*"]
    B["develop"]
    C["release/*"]
    D["main"]

    A -->|"Pull Request"| B
    B -->|"Preparación de versión"| C
    C -->|"QA y aprobación"| D
    C -->|"Reintegración"| B
```

Las funcionalidades se integran inicialmente en `develop`. Cuando se prepara una nueva versión, se crea una rama `release/*` para realizar las pruebas y correcciones correspondientes antes de publicar en `main`.

## 4. Administración de issues y backlog

Las actividades del Backend se gestionan mediante GitHub Issues y GitHub Projects.

Antes de comenzar una actividad, se debe:

1. Revisar los issues existentes y el tablero del proyecto.
2. Crear un issue cuando no exista uno que cubra el requerimiento.
3. Definir su alcance y criterios de aceptación.
4. Mantener actualizado su estado durante el desarrollo.
5. Relacionar el Pull Request con el issue correspondiente.
6. Cerrar el issue una vez cumplidos sus criterios de aceptación.

```mermaid
flowchart LR
    A["Issue"] --> B["Backlog"]
    B --> C["Rama"]
    C --> D["Desarrollo"]
    D --> E["Pull Request"]
    E --> F["Revisión e integración"]
    F --> G["Cierre"]
```

## 5. Convenciones de trabajo

### 5.1. Nombres de ramas

La metodología GitFlow contempla las siguientes convenciones:

| Tipo | Ejemplo |
| --- | --- |
| Nueva funcionalidad | `feature/12345-catalogo-productos` |
| Preparación de versión | `release/3.0.0` |
| Corrección urgente | `hotfix/12345-error-carrito` |

Como convenciones complementarias, el equipo Backend utiliza ramas con los prefijos `fix/`, `refactor/`, `docs/` y `test/`, según el propósito de la actividad.

Durante el desarrollo también se utilizan nombres descriptivos, manteniendo la asociación con los issues mediante GitHub Projects y los Pull Requests.

### 5.2. Commits

Los mensajes de commit se redactan en español y deben describir brevemente los cambios realizados.

Ejemplos:

```text
feat: implementar carrito de compras
fix: corregir validaciones
refactor: reorganizar servicio de productos
docs: actualizar documentación de la API
test: agregar pruebas de validación
```

La asociación con los issues se realiza mediante los Pull Requests y el backlog del proyecto.

### 5.3. Nombres técnicos

Las clases, entidades, interfaces, DTOs, propiedades, métodos y demás identificadores del código se escriben en inglés.

Las descripciones de actividades, documentación y mensajes de commit se redactan en español.

Las modificaciones de los contratos de la API deben coordinarse con Frontend y Mobile.

## 6. Secuencia de trabajo

La metodología acordada establece ocho etapas para el desarrollo y publicación de versiones.

### 6.1. Crear la rama feature

Actualizar `develop` y crear una rama dedicada a la funcionalidad correspondiente.

```bash
git switch develop
git pull --ff-only origin develop
git switch -c feature/descripcion
```

### 6.2. Desarrollar y probar

Implementar la funcionalidad y realizar las comprobaciones necesarias antes de publicar los cambios.

Las verificaciones pueden incluir compilación, pruebas automatizadas, pruebas de endpoints, consultas a PostgreSQL y revisión de la documentación.

### 6.3. Pull Request hacia develop

Publicar la rama y crear un Pull Request hacia `develop`.

Cada Pull Request debe ser revisado por otro integrante del equipo. Las observaciones deben resolverse antes de integrar los cambios.

### 6.4. Crear la rama release

Cuando `develop` se encuentre preparado para una entrega, crear una rama `release/*` destinada a la preparación de la versión estable.

Ejemplo:

```text
release/3.0.0
```

### 6.5. Validar la versión

QA realiza las pruebas funcionales e integradas sobre la rama release.

La validación debe considerar el funcionamiento de la aplicación, sus componentes y la integración entre Backend, Frontend y Mobile.

### 6.6. Corregir hallazgos

Las observaciones identificadas durante QA deben corregirse en la rama release.

Estas correcciones deben reflejarse posteriormente en `develop`.

### 6.7. Publicar en main

Una vez aprobada la versión, crear un Pull Request desde la rama release hacia `main` y etiquetar la versión estable mediante un tag Git.

### 6.8. Cerrar la release

Reintegrar los cambios de la release en `develop` y eliminar la rama una vez completado el flujo.

Actualizar el backlog y la documentación correspondiente.

## 7. Correcciones urgentes de producción

Cuando se identifica un problema crítico en una versión estable, se utiliza una rama `hotfix/*` creada desde `main`.

Una vez implementada y validada la corrección, los cambios deben incorporarse tanto en `main` como en `develop`.

```mermaid
flowchart LR
    A["main"] --> B["hotfix/*"]
    B --> C["main"]
    B --> D["develop"]
```

Este mecanismo permite corregir problemas de producción sin perder los cambios durante el desarrollo de futuras versiones.

## 8. Versionado semántico

BuenOrigen Backend utiliza versionado semántico para identificar las versiones de la aplicación.

```text
MAJOR.MINOR.PATCH
```

| Componente | Propósito |
| --- | --- |
| MAJOR | Cambios incompatibles. |
| MINOR | Incorporación de funcionalidades compatibles. |
| PATCH | Correcciones compatibles de errores. |

Las versiones de la aplicación se registran en `package.json` y las versiones estables del código se identifican mediante tags Git.

| Entrega | Versión de referencia |
| --- | --- |
| Hito 1 | `1.0.0` |
| Hito 2 | `2.0.0` |
| Hito 3 | `3.0.0` |

Ejemplo de creación y publicación de un tag después de aprobar una versión estable:

```bash
git tag -a v3.0.0 -m "Entrega Hito 3"
git push origin v3.0.0
```

## 9. Versionado de imágenes y despliegue

Las imágenes Docker deben construirse a partir de versiones estables del código y publicarse en Docker Hub.

El proceso debe mantener la correspondencia entre la versión de la aplicación, el tag Git y la etiqueta de la imagen Docker.

Ejemplo de correspondencia:

| Elemento | Identificador |
| --- | --- |
| `package.json` | `3.0.0` |
| Tag Git | `v3.0.0` |
| Etiqueta Docker | `3.0.0` |
| Imagen Docker | `zavaletedocker/ecotienda-backend:3.0.0` |

```mermaid
flowchart LR
    A["Versión estable"] --> B["Tag Git"]
    B --> C["Imagen Docker"]
    C --> D["Docker Hub"]
    D --> E["Oracle Cloud"]
```

La publicación de imágenes facilita la distribución y actualización de la aplicación sin necesidad de reconstruir el código fuente directamente en el servidor.

Los procedimientos correspondientes se documentan en [[Docker]] y [[Despliegue]].

## 10. Acuerdos de trabajo colaborativo

La metodología GitFlow establece los siguientes acuerdos:

| Acuerdo | Descripción |
| --- | --- |
| Protección de ramas | Evitar commits directos sobre `develop` y `main`. |
| Revisión colaborativa | Revisar los Pull Requests antes de integrar los cambios. |
| Una rama, un objetivo | Mantener un propósito concreto para cada rama. |
| Sin saltos en el flujo | Integrar las funcionalidades en `develop` y validarlas mediante una release antes de publicar en `main`. |

Adicionalmente, los integrantes deben mantener actualizado el backlog, coordinar los cambios que afecten a otras aplicaciones y registrar las comprobaciones realizadas.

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
- [Docker Hub](https://hub.docker.com/r/zavaletedocker/ecotienda-backend)