# Flujo de Git

El equipo utilizará **GitFlow** como metodología de trabajo colaborativo para organizar el desarrollo, revisar los cambios y mantener una versión estable del proyecto EcoTienda.

El flujo permitirá separar el desarrollo de nuevas funcionalidades, la preparación de versiones y las correcciones urgentes, evitando realizar cambios directamente sobre las ramas principales.

---

## Ramas Principales y de Apoyo

El proyecto utilizará las siguientes ramas:

| Rama | Propósito |
|---|---|
| `main` | Mantener la versión estable y publicada del proyecto. |
| `develop` | Integrar continuamente los avances desarrollados por el equipo. |
| `feature/*` | Desarrollar nuevas funcionalidades. |
| `release/*` | Preparar, probar y validar una nueva versión antes de publicarla. |
| `hotfix/*` | Resolver correcciones urgentes sobre una versión publicada. |

---

## Flujo General de GitFlow

El flujo principal del proyecto será:

```text
feature/*
    |
    v
develop
    |
    v
release/*
    |
    v
main
```

Toda rama `feature/*` deberá crearse a partir de `develop`.

Cuando las funcionalidades necesarias para una entrega se encuentren integradas y `develop` esté estable, se creará una rama `release/*`.

La validación de QA se realizará sobre la rama `release/*` antes de promover la versión a `main`.

---

## Convención de Nombres

Las ramas deberán utilizar nombres descriptivos que permitan identificar claramente su propósito.

### Nueva funcionalidad

Formato:

```text
feature/identificador-descripcion
```

Ejemplo:

```text
feature/12345-catalogo-productos
```

### Preparación de versión

Formato:

```text
release/version
```

Ejemplo:

```text
release/1.0.0
```

### Corrección urgente

Formato:

```text
hotfix/identificador-descripcion
```

Ejemplo:

```text
hotfix/12345-error-carrito
```

---

# Flujo de Trabajo

## 1. Crear una rama `feature`

Antes de comenzar una nueva funcionalidad se deberá actualizar la rama `develop`.

```cmd
git switch develop
git pull origin develop
```

Luego se creará una nueva rama a partir de `develop`.

```cmd
git switch -c feature/12345-catalogo-productos
```

Cada rama `feature/*` deberá representar una funcionalidad concreta.

---

## 2. Desarrollar y Probar

El desarrollo se realizará dentro de la rama correspondiente.

Durante esta etapa se deberá verificar localmente que el proyecto compile y funcione correctamente.

Para revisar los cambios:

```cmd
git status
```

Para registrar cambios:

```cmd
git add .
```

```cmd
git commit -m "feat: agregar catálogo de productos"
```

Una vez realizados los commits, la rama deberá publicarse en el repositorio remoto:

```cmd
git push -u origin feature/12345-catalogo-productos
```

---

## 3. Pull Request hacia `develop`

Cuando la funcionalidad esté terminada se deberá crear un Pull Request desde:

```text
feature/*
```

hacia:

```text
develop
```

Ejemplo:

```text
feature/12345-catalogo-productos
                |
                | Pull Request
                v
             develop
```

El Pull Request deberá ser revisado por otro integrante del equipo.

Las observaciones realizadas durante la revisión deberán resolverse antes de realizar el merge.

No se deberán realizar commits directos sobre `develop`.

---

## 4. Crear una Rama `release`

Cuando `develop` se encuentre estable y contenga las funcionalidades necesarias para una entrega, se creará una rama `release/*`.

Ejemplo:

```cmd
git switch develop
git pull origin develop
git switch -c release/1.0.0
```

El flujo será:

```text
develop
   |
   v
release/1.0.0
```

La rama `release/*` representa una versión candidata a ser publicada.

---

## 5. Validar la Versión

Las pruebas de la versión candidata se realizarán sobre la rama `release/*`.

En esta etapa podrán realizarse:

- Pruebas funcionales.
- Pruebas integradas.
- Pruebas visuales.
- Validaciones de QA.

Conceptualmente:

```text
release/1.0.0
      |
      v
     QA
      |
      +---- aprobado
      |
      +---- errores detectados
```

---

## 6. Corregir Hallazgos

Si durante la validación se encuentran errores, estos deberán corregirse sobre la misma rama `release/*`.

Después de realizar las correcciones, los cambios deberán reflejarse también en `develop` para evitar perder las modificaciones realizadas durante la preparación de la versión.

```text
release/*
   |
   | correcciones
   |
   +----------------> develop
```

---

## 7. Publicar en `main`

Cuando QA apruebe la versión candidata, se creará un Pull Request desde:

```text
release/*
```

hacia:

```text
main
```

Ejemplo:

```text
release/1.0.0
      |
      | Pull Request
      v
     main
```

Después de realizar el merge, la versión deberá ser etiquetada.

Por ejemplo:

```text
v1.0.0
```

De esta manera `main` mantendrá únicamente versiones estables y aprobadas.

---

## 8. Cerrar la `release`

Una vez publicada la versión, la rama `release/*` deberá integrarse nuevamente en `develop`.

```text
release/1.0.0
      |
      v
   develop
```

Posteriormente la rama `release/*` podrá eliminarse.

El flujo completo será:

```text
feature/*
    |
    v
develop
    |
    v
release/*
   /     \
  v       v
main    develop
```

---

# Correcciones Urgentes

Cuando exista un problema crítico en una versión publicada se utilizará una rama `hotfix/*`.

A diferencia de las ramas `feature/*`, una rama `hotfix/*` nace directamente desde `main`.

El flujo será:

```text
main
 |
 v
hotfix/*
 |
 +--------> main
 |
 +--------> develop
```

Por ejemplo:

```cmd
git switch main
git pull origin main
git switch -c hotfix/12345-error-carrito
```

Después de realizar la corrección:

```cmd
git add .
git commit -m "fix: corregir error crítico del carrito"
git push -u origin hotfix/12345-error-carrito
```

Una vez revisado el cambio, el `hotfix` deberá integrarse tanto en:

```text
main
```

como en:

```text
develop
```

Esto permite que la corrección publicada no se pierda en las siguientes versiones del proyecto.

---

# Acuerdos de Trabajo

## Protección de Ramas

No se realizarán commits directos sobre:

```text
main
develop
```

Todos los cambios deberán incorporarse mediante Pull Request.

---

## Revisión Colaborativa

Cada Pull Request deberá ser revisado por otro integrante antes de realizar el merge.

El objetivo es detectar errores, revisar decisiones técnicas y mantener una visión compartida del código desarrollado.

---

## Una Rama, un Objetivo

Cada rama deberá tener un propósito concreto.

Por ejemplo:

```text
feature/12345-catalogo-productos
```

deberá contener únicamente cambios relacionados con esa funcionalidad.

Esto también aplica a:

```text
release/*
hotfix/*
```

---

## Sin Saltos en el Flujo

Las funcionalidades desarrolladas en ramas `feature/*` no deberán integrarse directamente en `main`.

El flujo deberá respetarse:

```text
feature/*
    |
    v
develop
    |
    v
release/*
    |
    v
main
```

La publicación en `main` se realizará únicamente después de la validación correspondiente.

---

# Participación de QA

QA validará la versión candidata utilizando la rama:

```text
release/*
```

Si se encuentran errores:

```text
release/*
    |
    v
corrección
    |
    v
nueva validación QA
```

Las correcciones realizadas durante esta etapa deberán sincronizarse posteriormente con `develop`.

Cuando QA apruebe la versión:

```text
release/*
    |
    v
main
```

---

# Resumen del Flujo

```text
1. Actualizar develop
        |
        v
2. Crear feature/*
        |
        v
3. Desarrollar y probar
        |
        v
4. Pull Request a develop
        |
        v
5. Integrar funcionalidades
        |
        v
6. Crear release/*
        |
        v
7. Validar con QA
        |
        v
8. Corregir hallazgos
        |
        v
9. Pull Request release/* -> main
        |
        v
10. Etiquetar versión
        |
        v
11. Integrar release/* -> develop
        |
        v
12. Eliminar release/*
```

---

# Flujo Resumido

```text
NUEVA FUNCIONALIDAD

develop
   |
   v
feature/*
   |
   | Pull Request
   v
develop


PREPARACIÓN DE VERSIÓN

develop
   |
   v
release/*
   |
   | QA
   v
main


CORRECCIÓN URGENTE

main
 |
 v
hotfix/*
 |
 +------> main
 |
 +------> develop
```

Este flujo permite mantener una separación clara entre el desarrollo activo, la validación de versiones y el código estable publicado.