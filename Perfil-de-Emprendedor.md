# Perfil de Emprendedor

La funcionalidad **Perfil de Emprendedor** permite que los usuarios de EcoTienda puedan consultar la información pública de un emprendedor registrado en la plataforma.

Desde la perspectiva Backend, esta funcionalidad consiste en identificar al emprendedor solicitado y proporcionar la información necesaria para construir su perfil público.

La presentación visual del perfil, distribución de sus contenidos y navegación corresponden a Frontend y Mobile.

---

## Objetivo

Proporcionar a Frontend y Mobile la información pública necesaria para mostrar el perfil de un emprendedor determinado.

---

## Responsabilidad Backend

El Backend deberá:

- Recibir el identificador del emprendedor solicitado.
- Verificar que el emprendedor exista.
- Consultar la información pública asociada al emprendedor.
- Entregar únicamente los datos necesarios para representar su perfil público.
- Evitar exponer información privada o administrativa de la cuenta del emprendedor.
- Informar cuando el emprendedor solicitado no exista.

---

## Contrato de API

**Endpoint asociado:**

[GET /emprendedores/:emprendedorId](Endpoints#get-emprendedoresemprendedorid)

**DTO de salida:**

[EmprendedorDetalleDto](DTOs#emprendedordetalledto)

La definición del método HTTP, ruta, parámetros y respuesta se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de salida se encuentra centralizada en [[DTOs]].

---

## Parámetro de Entrada

El endpoint recibe el identificador del emprendedor mediante un parámetro de ruta:

`emprendedorId`

Ejemplo:

```http
GET /emprendedores/2
```

El Backend deberá utilizar este identificador para buscar al emprendedor correspondiente.

---

## Información del Perfil

El perfil público podrá contener información como:

- Identificador del emprendedor.
- Nombre del emprendimiento.
- Descripción del emprendimiento.
- Imagen representativa.
- Historia o presentación del emprendimiento.

La estructura exacta de los datos expuestos será definida mediante `EmprendedorDetalleDto`.

---

## Reglas de Negocio

Para obtener el perfil de un emprendedor deberán cumplirse las siguientes condiciones:

- El `emprendedorId` debe corresponder a un emprendedor existente.
- La información entregada debe corresponder únicamente al perfil público.
- No deben exponerse credenciales de acceso.
- No deben exponerse datos administrativos o privados de la cuenta.
- Los productos asociados al emprendedor deberán obtenerse mediante la funcionalidad correspondiente a productos del emprendedor.

Si el emprendedor solicitado no existe, el Backend deberá responder con un error `404 Not Found`.

---

## Relación con Productos

Un emprendedor podrá tener uno o varios productos asociados.

La relación conceptual será:

```text
Emprendedor
     |
     | 1
     |
     | N
     v
Producto
```

Cada producto deberá poder identificar al emprendedor al cual pertenece.

Por ejemplo:

```text
Producto
    |
    v
emprendedorId
```

La obtención de los productos publicados por un emprendedor corresponde a una funcionalidad independiente.

**Endpoint relacionado:**

`GET /emprendedores/:emprendedorId/productos`

Ver [[Productos del Emprendedor]].

---

## Manejo de Errores

Si el identificador recibido no corresponde a un emprendedor existente, el Backend deberá responder:

```http
404 Not Found
```

Ejemplo de respuesta:

```json
{
  "statusCode": 404,
  "message": "Emprendedor no encontrado",
  "error": "Not Found"
}
```

---

## Relación con el Directorio de Emprendedores

Desde el directorio de emprendedores, el usuario podrá seleccionar un emprendimiento para acceder a su perfil público.

```text
Directorio de Emprendedores
          |
          v
Seleccionar Emprendedor
          |
          v
GET /emprendedores/:emprendedorId
          |
          v
Backend
          |
          v
EmprendedorDetalleDto
          |
          v
Perfil de Emprendedor
```

---

## Relación con el Backend

```text
Frontend / Mobile
       |
       | GET /emprendedores/:emprendedorId
       v
EmprendedoresController
       |
       v
EmprendedoresService
       |
       | buscar emprendedor por id
       v
Emprendedor
       |
       | transformar información
       v
EmprendedorDetalleDto
       |
       v
Frontend / Mobile
```

---

## Consideraciones de Seguridad

El perfil corresponde a información pública del emprendimiento.

Por lo tanto, esta funcionalidad no deberá entregar información relacionada con:

- Contraseñas.
- Credenciales.
- Información de autenticación.
- Datos administrativos internos.
- Métodos de pago.
- Información de facturación.
- Información privada del usuario propietario de la cuenta.


---

## Por definir aún

> **Pendiente de definición:** Campos públicos que compondrán el perfil del emprendedor.

> **Pendiente de definición:** determinar si el perfil podrá incluir información adicional como ubicación, redes sociales, sitio web, fecha de incorporación a EcoTienda u otros antecedentes públicos.

> **Pendiente de definición:** determinar si los emprendedores deberán poseer algún estado de publicación o aprobación antes de que su perfil pueda ser consultado públicamente.