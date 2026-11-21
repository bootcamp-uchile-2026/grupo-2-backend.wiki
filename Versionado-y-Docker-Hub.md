# Versionado y Docker Hub

## Funcionalidad

Esta página documenta la identificación, publicación, distribución y comprobación de versiones de **BuenOrigen Backend** para el Hito 3.

El proyecto utiliza Git y GitHub para controlar el código fuente y sus puntos de entrega, y Docker Hub para distribuir la imagen que puede ejecutarse en entornos compatibles mediante Docker.

El repositorio de la imagen conserva el nombre histórico `ecotienda-backend`; este nombre **no cambia** la denominación actual del proyecto, **BuenOrigen**.

---

## Objetivo

Mantener una correspondencia trazable entre el código entregado, la versión declarada en la aplicación, el tag Git y la imagen Docker publicada, facilitando pruebas, distribución y despliegues reproducibles.

---

## Responsabilidad del equipo Backend

1. Mantener el código y la configuración bajo control de versiones.
2. Respetar el flujo de ramas y Pull Requests acordado por el equipo.
3. Identificar un commit estable para cada entrega.
4. Declarar la versión correspondiente en los archivos del proyecto.
5. Crear un tag Git que identifique el commit de entrega.
6. Construir una imagen Docker compatible con la plataforma objetivo.
7. Publicar la imagen bajo el tag correcto en Docker Hub.
8. Verificar que la imagen pueda descargarse y ejecutarse.
9. Mantener protegidas las variables de entorno y las credenciales.
10. Documentar qué versión se utiliza realmente en el ambiente de despliegue.

---

## Identificadores del Hito 3

| Elemento | Identificador |
|---|---|
| Proyecto | BuenOrigen Backend |
| Repositorio GitHub | `bootcamp-uchile-2026/grupo-2-backend` |
| Versión de la aplicación (`package.json`) | `3.0.1` |
| Tag Git de entrega | `v3.0.1` |
| Commit asociado al tag | `ff7e7ec` |
| Repositorio Docker Hub | `sebackend/ecotienda-backend` |
| Tag de imagen Docker | `v3.0.1` |
| Referencia completa de imagen | `sebackend/ecotienda-backend:v3.0.1` |
| Plataforma de la imagen validada | `linux/amd64` |
| Motor de base de datos del proyecto | PostgreSQL 18.6 |

**Estado documentado:** imagen publicada, descargada y ejecutada localmente para `linux/amd64`; tag Git y versión interna alineados con `3.0.1`.

---

## Versionado semántico

La aplicación utiliza el esquema `MAJOR.MINOR.PATCH`.

| Componente | Significado |
|---|---|
| `MAJOR` | Cambios incompatibles. |
| `MINOR` | Nuevas funcionalidades compatibles. |
| `PATCH` | Correcciones compatibles de errores. |

La versión `3.0.1` representa la corrección de la entrega del Hito 3, identificada mediante el tag `v3.0.1`.

Un tag es una referencia a un commit: **no debe recrearse ni moverse para reflejar modificaciones posteriores de documentación**.

---

## Relación entre GitHub, la versión y Docker Hub

```mermaid
flowchart TD
    A[Codigo estable del Hito 3] --> B[Commit ff7e7ec]
    B --> C[Tag Git v3.0.1]
    C --> D[Version de aplicacion 3.0.1]
    C --> E[Construccion de imagen Docker]
    E --> F[Imagen linux/amd64]
    F --> G[Docker Hub sebackend/ecotienda-backend:v3.0.1]
    G --> H[Descarga de imagen]
    H --> I[Prueba local]
    H --> J[Despliegue en VM segun Compose]
    J --> K[Verificar version efectivamente ejecutada]
```

Los tags Git y Docker tienen usos distintos: el primero señala un commit del repositorio; el segundo identifica una referencia de imagen en el registro. Compartir el número `3.0.1` permite relacionarlos, pero **no demuestra automáticamente** que ambos artefactos contengan el mismo código: la construcción y sus evidencias aportan esa trazabilidad.

---

## Flujo de trabajo con Git

El equipo utiliza un flujo de colaboración basado en ramas y Pull Requests, manteniendo `main` como referencia de las entregas y `develop` como rama de integración del trabajo.

### Verificar el estado del repositorio

```bash
git status
git branch --show-current
git fetch origin
git tag --list
```

### Inspeccionar el tag de entrega

```bash
git show --no-patch v3.0.1
git rev-parse v3.0.1^{commit}
```

El commit mostrado debe corresponder al identificador documentado para la entrega.

La creación de branches, Pull Requests, revisiones y fusiones se documenta en [[Flujo de Git]].

---

## Construcción y publicación de la imagen

La imagen de entrega se encuentra publicada en Docker Hub:

```text
sebackend/ecotienda-backend:v3.0.1
```

### Verificar la imagen publicada

```bash
docker pull sebackend/ecotienda-backend:v3.0.1
docker image inspect sebackend/ecotienda-backend:v3.0.1
```

Para consultar imágenes locales:

```bash
docker images
```

Para comprobar la arquitectura de una imagen descargada:

```bash
docker image inspect sebackend/ecotienda-backend:v3.0.1 --format '{{.Os}}/{{.Architecture}}'
```

El resultado esperado en el entorno validado es `linux/amd64`.

### Ejemplo de publicación para una nueva versión

El siguiente flujo es **orientativo** y no constituye una instrucción para sobrescribir la entrega existente:

```bash
docker buildx build --platform linux/amd64 -t USUARIO/REPOSITORIO:NUEVA_VERSION --push .
```

La publicación requiere sesión iniciada, permisos sobre el repositorio Docker Hub y una configuración de Buildx disponible. La etiqueta de ejemplo debe reemplazarse por la de una **versión nueva**, aprobada por el equipo.

**No es necesario reconstruir, retaggear ni volver a publicar `v3.0.1` para completar la documentación de la Wiki.**

---

## Compatibilidad de plataforma

La imagen del Hito 3 se validó para `linux/amd64`.

Esto significa que existe evidencia de ejecución en esa arquitectura. No corresponde afirmar automáticamente que la misma imagen fue probada de forma nativa en `linux/arm64` u otras arquitecturas.

Docker puede incorporar mecanismos de emulación en algunos entornos, pero su disponibilidad y rendimiento dependen de la configuración del equipo. La compatibilidad multiplataforma debe verificarse explícitamente si se exige soporte nativo adicional.

---

## Relación con Docker Compose

BuenOrigen ejecuta el Backend y PostgreSQL como servicios separados. La configuración local se documenta en [[Docker]].

Para el ambiente de Oracle Cloud se utiliza:

```text
docker-compose.oracle.yml
```

En producción, la configuración de Compose debe señalar la imagen y la versión que se desea desplegar.

```bash
docker compose -f docker-compose.oracle.yml ps
```

Este comando permite consultar el estado de los servicios definidos en el archivo. La imagen y el ID real del contenedor deben verificarse en el servidor antes de afirmar qué versión está funcionando.

No se deben incluir secretos, contraseñas ni archivos `.env` reales en la Wiki o el repositorio.

---

## Verificación de despliegue

La documentación de [[Despliegue]] registra disponibilidad del Backend en una VM Ubuntu de Oracle Cloud, acceso a Swagger, autenticación JWT, persistencia en PostgreSQL y recuperación de imágenes.

No obstante, la publicación de `v3.0.1` en Docker Hub y la ejecución de una API en Oracle Cloud **no prueban por sí mismas que el contenedor de la VM esté ejecutando exactamente ese tag**.

Para verificarlo, corresponde consultar en la máquina virtual autorizada:

```bash
docker compose -f docker-compose.oracle.yml ps
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
```

La comprobación también puede complementarse con el identificador de imagen y su digest cuando sea necesario establecer trazabilidad más precisa.

---

## Reglas de versionado y publicación

- Cada entrega estable debe identificar un commit concreto.
- La versión de la aplicación, el tag Git y la etiqueta Docker deben ser coherentes.
- Un tag publicado no debe sobrescribirse para ocultar cambios posteriores.
- Las correcciones deben prepararse en nuevas ramas y seguir el flujo de revisión del equipo.
- Las versiones nuevas deben utilizar identificadores nuevos.
- La imagen debe validarse para la arquitectura requerida.
- Las migraciones deben corresponder a la versión del código que se ejecutará.
- El despliegue requiere variables de entorno configuradas de forma segura.
- La publicación de una imagen no equivale a una verificación de su ejecución en producción.
- Las evidencias de despliegue deben indicar el entorno y la versión realmente comprobados.

---

## Pruebas y evidencias de la versión

| Comprobación | Estado documentado |
|---|---|
| Existencia del tag Git `v3.0.1` | Confirmado en el desarrollo. |
| Asociación del tag al commit `ff7e7ec` | Confirmada en la documentación del proyecto. |
| Versión interna `3.0.1` | Verificada. |
| Imagen publicada en Docker Hub | Verificada. |
| Descarga de la imagen | Verificada. |
| Compatibilidad `linux/amd64` | Validada. |
| Ejecución local de la imagen publicada | Verificada. |
| Servicio Backend disponible en Oracle Cloud | Verificado. |
| Correspondencia exacta de la imagen activa en VM con `v3.0.1` | Requiere comprobación específica. |
| Ejecución nativa en `linux/arm64` | No acreditada. |

---

## Estado de implementación

**Implementado y publicado para el Hito 3**, con una distinción entre los artefactos versionados que se verificaron y las comprobaciones de despliegue adicionales que pueden requerirse.

La versión de referencia del Hito 3 continúa siendo **`v3.0.1`**. La creación de estas páginas de Wiki no modifica el código, el tag, el commit ni la imagen publicada.

---

## Referencias

- [[Flujo de Git]]
- [[Docker]]
- [[Despliegue]]
- [[Instalación y Configuración Local]]
- [[Migraciones y Datos de Prueba]]
- [[Pruebas del Backend]]
- [[OpenAPI y Swagger]]
- [[Componentes Transversales]]
