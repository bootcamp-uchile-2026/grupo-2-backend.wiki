# Flujo de Git

El equipo Backend utilizará un flujo de ramas para organizar el desarrollo colaborativo de EcoTienda y evitar realizar cambios directamente sobre la versión estable del proyecto.

## Ramas Principales

### `main`

Representa la versión estable del proyecto.

La rama `main` contendrá las versiones consolidadas correspondientes a los hitos del proyecto.

No se realizarán desarrollos directamente sobre esta rama.

### `develop`

Representa la rama de integración del equipo Backend.

Las funcionalidades desarrolladas por los integrantes del equipo serán incorporadas inicialmente a `develop` mediante Pull Requests.

Una vez que los cambios asociados a un hito se encuentren revisados e integrados, `develop` podrá ser incorporada a `main`.

---

## Ramas de Trabajo

Las nuevas funcionalidades se desarrollarán utilizando ramas independientes creadas a partir de `develop`.

### Funcionalidades

Formato:

```text
feature/nombre-funcionalidad
```

Ejemplos:

```text
feature/productos
feature/inventario
feature/carrito
feature/pedidos
```

### Correcciones

Formato:

```text
fix/nombre-correccion
```

Ejemplos:

```text
fix/validacion-productos
fix/calculo-precio
```

### Documentación

Formato:

```text
docs/nombre-documentacion
```

Ejemplos:

```text
docs/swagger
docs/endpoints
```

---

## Flujo de Desarrollo

El flujo utilizado por el equipo será:

```text
main
  |
  v
develop
  |
  +---- feature/funcionalidad
  |            |
  |            | desarrollo
  |            | commits
  |            |
  |            v
  |      Pull Request
  |            |
  +------------+
  |
  v
develop
  |
  | cierre del hito
  v
Pull Request
  |
  v
main
```

---

## 1. Actualizar `develop`

Antes de comenzar una nueva funcionalidad se deberá trabajar desde la última versión disponible de `develop`.

```cmd
git switch develop
git pull origin develop
```

---

## 2. Crear una rama

La nueva rama deberá crearse a partir de `develop`.

```cmd
git switch -c feature/nombre-funcionalidad
```

Por ejemplo:

```cmd
git switch -c feature/productos
```

---

## 3. Desarrollar la funcionalidad

Los cambios se realizarán únicamente dentro de la rama correspondiente.

El estado de los archivos puede comprobarse mediante:

```cmd
git status
```

---

## 4. Registrar los cambios

Los archivos modificados deberán agregarse al área de preparación:

```cmd
git add .
```

Posteriormente se creará un commit:

```cmd
git commit -m "feat: agregar consulta de productos"
```

---

## 5. Publicar la rama

La rama local deberá publicarse en el repositorio remoto:

```cmd
git push -u origin feature/productos
```

La opción `-u` permite relacionar la rama local con la rama remota correspondiente.

Después de realizar este primer `push`, normalmente será suficiente utilizar:

```cmd
git push
```

---

## 6. Crear Pull Request

Una vez terminada la funcionalidad se deberá crear un Pull Request desde la rama de trabajo hacia `develop`.

Ejemplo:

```text
feature/productos
        |
        | Pull Request
        v
     develop
```

El Pull Request permitirá revisar los cambios antes de incorporarlos a la rama de integración.

---

## 7. Revisión e Integración

Los cambios deberán ser revisados antes de realizar el merge.

Cuando el Pull Request sea aprobado, la rama podrá integrarse en `develop`.

El flujo será:

```text
feature/productos
        |
        v
   Pull Request
        |
        v
     develop
```

---

## 8. Cierre del Hito

Cuando las funcionalidades correspondientes al hito hayan sido integradas y revisadas en `develop`, se realizará un Pull Request desde:

```text
develop
```

hacia:

```text
main
```

El flujo será:

```text
develop
   |
   | Pull Request
   v
main
```

De esta forma `main` conservará una versión estable del proyecto.

---

## Convención de Commits

Los mensajes de commit deberán indicar brevemente el tipo de modificación realizada.

Se utilizarán inicialmente los siguientes prefijos:

| Prefijo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de error |
| `docs:` | Documentación |
| `refactor:` | Reorganización del código sin cambiar funcionalidad |
| `test:` | Incorporación o modificación de pruebas |

### Ejemplos

```text
feat: agregar consulta de productos populares
fix: corregir validación de precio
docs: documentar endpoints de productos
refactor: reorganizar servicio de productos
test: agregar pruebas del servicio de productos
```

---

## Reglas del Equipo

- No desarrollar directamente sobre `main`.
- Las nuevas funcionalidades deberán crearse desde `develop`.
- Cada funcionalidad deberá utilizar su propia rama.
- Antes de crear una nueva rama se deberá actualizar `develop`.
- Los cambios deberán registrarse mediante commits descriptivos.
- Las ramas deberán publicarse en el repositorio remoto.
- Las funcionalidades deberán integrarse mediante Pull Requests.
- Los cambios deberán revisarse antes de realizar un merge.
- `main` contendrá únicamente versiones estables del proyecto.

---

## Resumen del Flujo

```text
1. Actualizar develop
        |
        v
2. Crear feature/*
        |
        v
3. Desarrollar
        |
        v
4. git add
        |
        v
5. git commit
        |
        v
6. git push
        |
        v
7. Pull Request
        |
        v
8. Merge a develop
        |
        v
9. Cierre del hito
        |
        v
10. Pull Request develop -> main
```

## Ejemplo Completo

Un desarrollador que debe implementar la funcionalidad de productos podría trabajar de la siguiente forma:

```cmd
git switch develop
git pull origin develop
git switch -c feature/productos
```

Después de realizar los cambios:

```cmd
git status
git add .
git commit -m "feat: agregar funcionalidades de productos"
git push -u origin feature/productos
```

Luego se deberá crear en GitHub un Pull Request:

```text
feature/productos -> develop
```

Una vez revisado y aprobado, los cambios podrán incorporarse a `develop`.

Al finalizar el Hito:

```text
develop -> main
```

mediante un nuevo Pull Request.