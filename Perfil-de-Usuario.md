# Perfil de Usuario

La funcionalidad **Perfil de Usuario** permitirá que un usuario autenticado consulte la información asociada a su cuenta en EcoTienda.

Esta funcionalidad tendrá acceso desde el Header y podrá ampliarse posteriormente de acuerdo con las definiciones de UX/UI y del producto.

Desde la perspectiva Backend, consiste en proporcionar la información correspondiente al usuario autenticado.

---

## Objetivo

Permitir que Frontend y Mobile consulten la información básica asociada al perfil de un usuario.

---

## Responsabilidad Backend

El Backend deberá:

- Identificar al usuario autenticado.
- Consultar la información asociada a su cuenta.
- Entregar únicamente la información que corresponda al propio usuario.
- Proporcionar los datos necesarios para representar su perfil.

---

## Contrato de API

> **Pendiente de definición:** el endpoint y el DTO asociados al perfil de usuario serán definidos cuando se establezcan los datos requeridos por UX/UI y las reglas de autenticación de EcoTienda.

Una posible operación futura será:

```http
GET /usuarios/me
```

Esta ruta representa conceptualmente la consulta de los datos correspondientes al usuario autenticado.

La definición definitiva deberá mantenerse centralizada en [[Endpoints]].

Los DTO asociados deberán mantenerse centralizados en [[DTOs]].

---

## Datos del Perfil

Los atributos definitivos del perfil todavía deben ser acordados con UX/UI y producto.

Inicialmente podrían considerarse datos básicos como:

- Nombre.
- Correo electrónico.
- Información necesaria para identificar la cuenta.

> **Pendiente de definición:** determinar los atributos exactos que deberán mostrarse y administrarse en el perfil.

---

## Reglas de Negocio

La funcionalidad deberá considerar inicialmente las siguientes reglas:

- Un usuario solo podrá consultar la información correspondiente a su propia cuenta.
- El Backend deberá identificar al usuario autenticado antes de entregar información del perfil.
- No deberán exponerse datos sensibles o información que no sea necesaria para la funcionalidad.

> **Pendiente de definición:** establecer el mecanismo de autenticación utilizado por EcoTienda.

> **Pendiente de definición:** determinar si el usuario podrá modificar sus datos desde esta sección.

---

## Relación con el Header

```text
Header
   |
   v
Perfil de Usuario
   |
   v
Usuario autenticado
   |
   v
Backend
   |
   v
Información del perfil
```

---

## Diferencia con Autenticación

**Perfil de Usuario** y **Autenticación** corresponden a responsabilidades distintas.

```text
Autenticación
     |
     +---- Iniciar sesión
     |
     +---- Crear cuenta
     |
     +---- Identificar al usuario

Perfil de Usuario
     |
     +---- Consultar información de la cuenta
     |
     +---- Administrar información del perfil
          (si se define posteriormente)
```

Las funcionalidades de inicio de sesión y registro deberán documentarse separadamente cuando sean incorporadas a la arquitectura Backend.