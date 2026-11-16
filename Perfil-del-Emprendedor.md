# Perfil del Emprendedor

## Funcionalidad

Permite al emprendedor autenticado consultar la información asociada a su perfil comercial y conocer los datos mediante los cuales se presenta dentro de BuenOrigen.

El perfil del emprendedor se encuentra asociado a una cuenta de usuario con el rol PRODUCER.

Esta funcionalidad forma parte de la sección Cuenta de Emprendedor y se relaciona con la administración de productos, ventas e indicadores comerciales y ambientales.

---

## Objetivo

Proporcionar al emprendedor acceso a la información correspondiente a su perfil comercial, diferenciando los datos públicos del negocio de la información privada de su cuenta de usuario.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Autenticar al usuario mediante sus credenciales.
2. Identificar el rol del usuario autenticado.
3. Identificar el perfil de emprendedor asociado a la cuenta.
4. Consultar la información comercial del emprendedor.
5. Proporcionar la información pública correspondiente a su negocio.
6. Validar la propiedad del perfil en las operaciones privadas.
7. Evitar la exposición de información personal sensible.
8. Restringir las operaciones privadas a los perfiles autorizados.
9. Mantener la relación entre el usuario, el emprendedor y sus productos.

---

## Contrato de API

### Identificación del emprendedor

**Endpoint asociado:**

[POST /auth/login](Endpoints#post-authlogin)

La respuesta de autenticación permite identificar al usuario, su rol y el identificador del perfil de emprendedor asociado.

El atributo producerId permite identificar el perfil correspondiente al usuario autenticado.

### Consulta del perfil comercial

**Endpoint asociado:**

[GET /producers/:producerId](Endpoints#get-producersproducerid)

Permite consultar la información pública del emprendedor.

### Operaciones relacionadas

| Método | Endpoint | Funcionalidad |
| --- | --- | --- |
| POST | `/auth/login` | Autenticar e identificar al emprendedor. |
| GET | `/producers/:producerId` | Consultar el perfil comercial público. |
| GET | `/producers/:producerId/products` | Consultar los productos públicos del emprendedor. |
| GET | `/producers/:producerId/statistics` | Consultar los indicadores privados del emprendedor. |

El endpoint de estadísticas requiere autenticación mediante JWT, rol PRODUCER y validación de propiedad.

La consulta pública del perfil comercial no requiere autenticación.

La definición completa de los métodos HTTP, parámetros, DTOs y respuestas se encuentra centralizada en [[Endpoints]] y [[DTOs]].

---

## Separación entre usuario y emprendedor

El modelo de datos de BuenOrigen diferencia la cuenta de usuario del perfil de emprendedor.

### Usuario

Representa la identidad utilizada para autenticarse en la plataforma.

Contiene información relacionada con:

- Nombre.
- Apellido.
- Correo electrónico.
- Teléfono.
- Credenciales de autenticación.
- Rol.
- Estado de la cuenta.
- Imagen de perfil, cuando corresponda.

### Emprendedor

Representa el perfil comercial asociado al usuario.

Contiene la información necesaria para identificar y presentar al negocio dentro de BuenOrigen.

Esta separación permite administrar de manera diferenciada la identidad del usuario y la información comercial del emprendimiento.

---

## Identificación del perfil

El identificador del usuario y el identificador del emprendedor corresponden a entidades diferentes.

| Identificador | Responsabilidad |
| --- | --- |
| `userId` | Identificar la cuenta de usuario. |
| `producerId` | Identificar el perfil comercial del emprendedor. |

Por ejemplo, un usuario puede disponer del identificador 19 y encontrarse asociado al perfil de emprendedor 12.

Ambos identificadores representan registros diferentes dentro de PostgreSQL.

Durante la autenticación, el Backend proporciona la información necesaria para identificar el perfil asociado al usuario.

Frontend y Mobile pueden utilizar producerId para realizar las consultas correspondientes.

---

## Rol del emprendedor

Los usuarios asociados a un perfil de emprendedor disponen del rol PRODUCER.

Este rol permite identificar las operaciones de carácter privado que corresponden a la cuenta del emprendedor.

Entre estas operaciones se encuentran:

- Consulta de estadísticas propias.
- Consulta de ventas correspondientes a sus productos.
- Gestión de la preparación de productos asociados a pedidos.
- Administración de sus productos, una vez integrada la funcionalidad correspondiente.

El rol PRODUCER no permite administrar productos ni información privada perteneciente a otros emprendedores.

---

## Información del perfil comercial

El perfil comercial permite presentar la información del emprendimiento dentro de BuenOrigen.

Entre sus elementos se encuentra el nombre comercial del negocio, representado mediante businessName.

La información pública del emprendedor puede reutilizarse desde diferentes secciones de la plataforma:

- Nuestros Emprendedores.
- Perfil de Emprendedor.
- Productos del Emprendedor.
- Detalle de Producto.
- Dashboard del Emprendedor.
- Cuenta de Emprendedor.

Los atributos exactos, tipos de datos y restricciones del perfil se encuentran documentados en [[DTOs]] y [[Modelo de Datos]].

---

## Diferencia entre perfil público y cuenta privada

BuenOrigen distingue la consulta pública del emprendimiento de las operaciones privadas asociadas a su propietario.

| Característica | Perfil público | Cuenta privada |
| --- | --- | --- |
| Información comercial | Sí | Sí |
| Consulta de productos públicos | Sí | Sí |
| Autenticación requerida | No | Sí |
| Indicadores comerciales privados | No | Sí |
| Información privada de ventas | No | Sí |
| Gestión de productos propios | No | Según funcionalidad implementada |
| Preparación de productos vendidos | No | Sí |
| Validación de propiedad | No | Sí |

La información pública puede ser consultada por cualquier visitante de BuenOrigen.

Las operaciones privadas requieren autenticación, autorización y validación de propiedad.

Para más información sobre la presentación pública del emprendimiento, consultar [[Perfil de Emprendedor]].

---

## Autenticación y autorización

Las operaciones privadas del emprendedor requieren un token JWT válido.

```http
Authorization: Bearer <access_token>
```

El Backend utiliza los siguientes componentes:

| Componente | Responsabilidad |
| --- | --- |
| `JwtAuthGuard` | Validar la autenticación del usuario. |
| `RolesGuard` | Verificar que el usuario disponga del rol requerido. |
| `CurrentUser` | Obtener la información del usuario autenticado. |
| `ProducersService` | Validar la existencia y propiedad del perfil. |
| `validateOwnership()` | Comprobar que el perfil corresponde al usuario autenticado. |

El emprendedor únicamente puede ejecutar operaciones privadas sobre los recursos que le pertenecen.

Proporcionar un producerId en la URL no reemplaza las validaciones de autenticación y autorización.

---

## Validación de propiedad

ProducersService incorpora un mecanismo reutilizable para validar la propiedad del perfil de emprendedor.

Conceptualmente:

```typescript
await this.validateOwnership(producerId, userId);
```

Esta validación permite comprobar que el usuario autenticado corresponde al propietario del perfil solicitado.

El mecanismo puede reutilizarse en las distintas operaciones privadas relacionadas con el emprendedor.

```mermaid
flowchart TD
    A[Solicitud privada] --> B[JwtAuthGuard]
    B --> C[RolesGuard]
    C --> D[CurrentUser]

    D --> E[ProducersService]
    E --> F[validateOwnership]

    F --> G{Perfil autorizado}

    G -->|No| H[Respuesta de error]
    G -->|Si| I[Ejecutar operacion]
```

---

## Estado de la cuenta

El estado activo del usuario permite controlar su acceso a la plataforma.

Un emprendedor asociado a una cuenta inactiva no debe acceder a las operaciones privadas de la cuenta.

El estado del emprendedor también se considera durante las consultas públicas del catálogo.

Los productos pertenecientes a emprendedores inactivos no se encuentran disponibles para consulta pública.

La administración del estado de las cuentas no corresponde a una operación que el emprendedor pueda modificar directamente.

---

## Actualización del perfil

El modelo de datos contempla información personal y comercial asociada al emprendedor.

Sin embargo, actualmente no se dispone de un endpoint privado específico para actualizar el perfil personal o comercial del emprendedor.

La creación de una funcionalidad de actualización deberá considerar:

- Autenticación mediante JWT.
- Rol PRODUCER.
- Validación de propiedad.
- DTO de entrada.
- Validaciones de los atributos modificables.
- Persistencia en PostgreSQL.
- Protección de atributos administrados por el sistema.

El emprendedor no debe modificar directamente atributos como su identificador, rol o estado de cuenta.

La actualización del perfil constituye una funcionalidad pendiente y no debe confundirse con la consulta pública ya implementada.

---

## Imagen de perfil

El modelo de usuarios contempla el atributo profileFileId para asociar un archivo a la cuenta.

Este atributo permite representar la relación entre el usuario y un archivo de imagen.

La carga y actualización de imágenes forma parte de las funcionalidades pendientes relacionadas con la administración de archivos.

---

## Modelo de datos y persistencia

La información del emprendedor se almacena en PostgreSQL mediante TypeORM.

| Tabla | Responsabilidad |
| --- | --- |
| `users` | Almacenar la identidad, credenciales, rol y estado del usuario. |
| `producers` | Almacenar la información comercial del emprendedor. |
| `products` | Almacenar los productos asociados al emprendimiento. |
| `files` | Representar archivos asociados a los recursos de la plataforma. |

### Relaciones principales

```mermaid
erDiagram
    USERS ||--o| PRODUCERS : posee
    PRODUCERS ||--o{ PRODUCTS : comercializa

    USERS {
        int id PK
        string email
        string role
        boolean is_active
    }

    PRODUCERS {
        int id PK
        int user_id FK
        string business_name
    }

    PRODUCTS {
        int id PK
        int producer_id FK
        string name
    }
```

Cada perfil de emprendedor se encuentra asociado a una cuenta de usuario.

Un emprendedor puede disponer de múltiples productos.

Cada producto pertenece a un único emprendedor.

Para más información, consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## Relación con el Dashboard del Emprendedor

El perfil permite identificar al emprendedor cuyos indicadores serán consultados mediante:

```http
GET /producers/:producerId/statistics
```

El Dashboard reutiliza la información del perfil y las estadísticas proporcionadas por ProducersService.

Los indicadores comerciales y ambientales no se almacenan directamente en el perfil.

Estos se calculan utilizando la información persistida de productos, pedidos y devoluciones.

Para más información, consultar [[Dashboard del Emprendedor]].

---

## Relación con Mis Productos

Cada producto se encuentra asociado a un único emprendedor mediante producerId.

La consulta pública de productos permite obtener el catálogo correspondiente al perfil solicitado.

```http
GET /producers/:producerId/products
```

La administración privada de productos contempla operaciones diferenciadas para crear, consultar y actualizar los productos propios.

La integración de estas operaciones se encuentra sujeta al Pull Request correspondiente.

Para más información, consultar [[Mis Productos]].

---

## Relación con Mis Ventas

El emprendedor puede consultar las ventas correspondientes a sus productos y gestionar su preparación.

BuenOrigen utiliza un único pedido general que puede contener productos de diferentes emprendedores.

Cada emprendedor administra exclusivamente los elementos que corresponden a sus propios productos.

El perfil comercial permite establecer la relación entre el emprendedor, sus productos y las ventas realizadas.

Para más información, consultar [[Mis Ventas]].

---

## Reglas de negocio

- Cada emprendedor debe encontrarse asociado a una cuenta de usuario.
- La cuenta asociada debe disponer del rol PRODUCER.
- El usuario debe estar autenticado para acceder a operaciones privadas.
- La cuenta debe encontrarse activa.
- El emprendedor únicamente puede administrar sus propios recursos.
- La información comercial pública puede consultarse sin autenticación.
- La información personal sensible no debe exponerse públicamente.
- Las contraseñas y sus hashes no deben formar parte de las respuestas.
- Los identificadores del usuario y del emprendedor deben mantenerse diferenciados.
- El emprendedor no puede modificar directamente su rol ni estado de cuenta.
- Cada producto debe pertenecer a un único emprendedor.
- Los productos pertenecientes a emprendedores inactivos no deben mostrarse en el catálogo público.
- Los indicadores comerciales y ambientales deben obtenerse a partir de la información persistida.
- Las operaciones privadas deben validar la propiedad de los recursos.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Información del emprendedor obtenida correctamente. |
| `400 Bad Request` | Identificador o datos inválidos. |
| `401 Unauthorized` | Autenticación inválida o inexistente en operaciones protegidas. |
| `403 Forbidden` | Operación privada no autorizada. |
| `404 Not Found` | Emprendedor no encontrado o no disponible para consulta pública. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

Los códigos específicos de cada endpoint se encuentran centralizados en [[Endpoints]].

---

## Relación con la página Cuenta de Emprendedor

```mermaid
flowchart TD
    A[Usuario] --> B[POST auth/login]
    B --> C[Validar credenciales]

    C --> D{Rol PRODUCER}

    D -->|No| E[Acceso a cuenta de emprendedor no permitido]
    D -->|Si| F[Obtener producerId]

    F --> G[Cuenta de Emprendedor]

    G --> H[Perfil del Emprendedor]
    G --> I[Dashboard del Emprendedor]
    G --> J[Mis Productos]
    G --> K[Mis Ventas]

    H --> L[GET producers/producerId]
    I --> M[GET producers/producerId/statistics]

    L --> N[ProducersService]
    M --> N

    N --> O[(PostgreSQL)]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `AuthModule` | Autenticación de usuarios. |
| `AuthService` | Validación de credenciales e identificación del perfil asociado. |
| `ProducersModule` | Organización del dominio de emprendedores. |
| `ProducersController` | Recepción de solicitudes relacionadas con emprendedores. |
| `ProducersService` | Consulta de perfiles, validación de propiedad y estadísticas. |
| `ProducerEntity` | Representación persistente del perfil comercial. |
| `UserEntity` | Representación persistente de la cuenta de usuario. |
| `ProductEntity` | Representación de los productos del emprendedor. |
| `ProducerNotFoundError` | Identificación de emprendedores no encontrados. |
| `ResourceNotFoundFilter` | Gestión de respuestas HTTP 404. |
| `JwtAuthGuard` | Autenticación de solicitudes protegidas. |
| `RolesGuard` | Autorización basada en roles. |
| `CurrentUser` | Identificación del usuario autenticado. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Modelo de datos del emprendedor | Implementado |
| Asociación entre usuario y emprendedor | Implementado |
| Rol PRODUCER | Implementado |
| Autenticación mediante JWT | Implementado |
| Identificación del perfil durante el login | Implementado |
| Consulta pública del perfil comercial | Implementado |
| Consulta pública de productos | Implementado |
| Validación de usuarios activos | Implementado |
| Validación de propiedad en operaciones privadas | Implementado |
| Consulta de estadísticas propias | Implementado |
| Integración con ventas | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Documentación en Swagger | Implementado |
| Administración privada de productos | Pendiente de integración mediante Pull Request |
| Consulta privada específica del perfil personal | Pendiente |
| Actualización de datos personales del emprendedor | Pendiente |
| Actualización de información comercial | Pendiente |
| Carga y actualización de imágenes | Pendiente |

---

## Referencias

- [[Autenticación]]
- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]
- [[Dashboard del Emprendedor]]
- [[Mis Productos]]
- [[Mis Ventas]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]