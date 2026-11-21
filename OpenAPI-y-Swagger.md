# OpenAPI y Swagger

## Introducción

BuenOrigen Backend utiliza **OpenAPI y Swagger** para documentar los contratos de los servicios REST disponibles.

La documentación permite a los equipos Backend, Frontend y Mobile consultar las operaciones implementadas, conocer sus estructuras de entrada y salida, identificar los requisitos de autenticación y realizar pruebas de integración.

---

## 1. Configuración de Swagger

La integración con Swagger se realiza mediante la dependencia `@nestjs/swagger`.

Su configuración se encuentra en el archivo `src/main.ts`.

```typescript
const config = new DocumentBuilder()
  .setTitle('BuenOrigen API')
  .setDescription('Backend API for BuenOrigen')
  .setVersion('3.0')
  .addBearerAuth()
  .build();

const document = SwaggerModule.createDocument(app, config);
SwaggerModule.setup('api', app, document);
```

### Configuración del documento

| Elemento | Configuración |
|---|---|
| Título | BuenOrigen API |
| Descripción | Backend API for BuenOrigen |
| Versión indicada en Swagger | `3.0` |
| Autenticación | Bearer Token |
| Ruta de documentación | `/api` |
| Formato de especificación | OpenAPI |

El valor `3.0` corresponde a la versión declarada en el documento generado por Swagger. No debe confundirse con el número de versión del paquete o con los tags utilizados para publicar el Backend.

La documentación se genera a partir de los controllers, DTOs y decoradores incorporados en la aplicación NestJS.

---

## 2. Acceso a la documentación

En el entorno local, utilizando el puerto predeterminado 3000, la documentación se encuentra disponible en las siguientes rutas:

| Recurso | URL |
|---|---|
| Swagger UI | http://localhost:3000/api |
| OpenAPI JSON | http://localhost:3000/api-json |

Swagger UI proporciona una interfaz gráfica para consultar y ejecutar las operaciones de la API.

La especificación OpenAPI JSON proporciona una representación estructurada de los contratos, que puede utilizarse mediante herramientas compatibles con OpenAPI.

Las URL dependen del servidor y puerto utilizados para ejecutar la aplicación. Las rutas locales solo estarán disponibles cuando el Backend esté en ejecución.

---

## 3. Decoradores de documentación

La aplicación utiliza decoradores de `@nestjs/swagger` en los controllers y DTOs para documentar sus contratos.

### Decoradores de controllers

| Decorador | Propósito |
|---|---|
| `@ApiTags()` | Agrupar operaciones por dominio. |
| `@ApiOperation()` | Describir el propósito de una operación. |
| `@ApiParam()` | Documentar parámetros de ruta. |
| `@ApiQuery()` | Documentar parámetros de consulta. |
| `@ApiBody()` | Documentar el cuerpo de una solicitud. |
| `@ApiOkResponse()` | Documentar respuestas HTTP 200. |
| `@ApiCreatedResponse()` | Documentar respuestas HTTP 201. |
| `@ApiBadRequestResponse()` | Documentar respuestas HTTP 400. |
| `@ApiUnauthorizedResponse()` | Documentar respuestas HTTP 401. |
| `@ApiForbiddenResponse()` | Documentar respuestas HTTP 403. |
| `@ApiNotFoundResponse()` | Documentar respuestas HTTP 404. |
| `@ApiConflictResponse()` | Documentar respuestas HTTP 409. |
| `@ApiBearerAuth()` | Documentar el requisito de autenticación mediante Bearer Token. |
| `@ApiConsumes()` | Documentar el tipo de contenido recibido por una operación. |

Los decoradores se utilizan según las características y necesidades de cada operación.

### Decoradores de DTOs

| Decorador | Propósito |
|---|---|
| `@ApiProperty()` | Documentar una propiedad del contrato. |
| `@ApiPropertyOptional()` | Documentar una propiedad opcional. |

Estos decoradores permiten incorporar tipos de datos, descripciones, ejemplos, valores predeterminados y restricciones documentales.

### Ejemplo: LoginDto

```typescript
export class LoginDto {
  @ApiProperty({
    example: 'usuario@correo.com',
    description: 'Correo electrónico registrado',
  })
  @IsEmail()
  email!: string;

  @ApiProperty({
    example: 'MiPassword123!',
    description: 'Contraseña de la cuenta',
  })
  @IsString()
  @IsNotEmpty()
  password!: string;
}
```

Este DTO permite documentar los atributos requeridos por el endpoint de autenticación y establecer sus validaciones de entrada.

Consultar [[DTOs]].

---

## 4. Operaciones documentadas

Swagger permite consultar las operaciones correspondientes a los distintos dominios de BuenOrigen.

| Dominio | Operaciones principales |
|---|---|
| Autenticación | Inicio de sesión mediante JWT. |
| Categorías | Consultas y administración de imágenes. |
| Productos | Catálogo, filtros, ofertas, novedades, productos más vendidos, detalles y valoraciones. |
| Productores | Consultas públicas, administración de perfiles, productos, imágenes y estadísticas. |
| Clientes | Registro, actualización, administración de cuentas, Huella Verde y Puntos Verdes. |
| Direcciones | Registro y administración de direcciones de despacho. |
| Favoritos | Consulta, incorporación y eliminación de favoritos. |
| Carrito | Administración de productos y cantidades. |
| Checkout | Vista previa y confirmación de compras simuladas. |
| Pedidos | Consultas, cancelaciones, preparación de productos, administración de estados y estadísticas. |
| Devoluciones | Solicitud, consulta y procesamiento de devoluciones. |
| Valoraciones | Registro, actualización y consulta de valoraciones. |
| Artículos | Consulta pública y administración de contenido editorial. |
| Archivos | Consulta de metadatos y acceso a contenidos públicos y privados. |

El inventario de operaciones, rutas y permisos se encuentra disponible en [[Endpoints]].

---

## 5. Autenticación mediante JWT

La configuración de Swagger incorpora el mecanismo Bearer Token mediante:

```typescript
.addBearerAuth()
```

Esto permite utilizar la opción **Authorize** de Swagger UI para realizar solicitudes a los endpoints protegidos.

### Procedimiento de autenticación

1. Ejecutar el endpoint `POST /auth/login` utilizando las credenciales de un usuario registrado.
2. Obtener el token JWT de la respuesta.
3. Seleccionar **Authorize** en Swagger UI.
4. Introducir el token obtenido en el campo de autorización.
5. Ejecutar las operaciones correspondientes al rol del usuario autenticado.

Swagger incorpora el token en el encabezado de las solicitudes protegidas:

```http
Authorization: Bearer <access_token>
```

Los permisos correspondientes a los roles `CUSTOMER`, `PRODUCER` y `ADMIN` se controlan mediante los guards y las reglas de negocio de la aplicación.

La autenticación en Swagger no permite omitir las restricciones de autorización ni las validaciones de propiedad de los recursos.

Consultar [[Autenticación]] y [[Componentes Transversales]].

---

## 6. Carga de imágenes mediante Swagger

Swagger permite ejecutar las operaciones de carga de imágenes implementadas en los distintos dominios.

Estas operaciones utilizan el tipo de contenido:

```text
multipart/form-data
```

El archivo se proporciona mediante el campo `file`.

Los servicios disponibles permiten incorporar:

- Imágenes de productos.
- Imágenes de perfil de clientes.
- Imágenes de perfil de productores.
- Logos de emprendimientos.
- Banners de emprendimientos.
- Imágenes de categorías.
- Portadas de artículos.

Las operaciones requieren autenticación y autorización según el rol correspondiente.

Los archivos recibidos se procesan y validan mediante los mecanismos definidos en los controllers y en `FilesService`.

El acceso directo a imágenes mediante archivos estáticos se configura de manera independiente a los controllers REST.

Consultar [[Endpoints]] y [[Servicios de la API]].

---

## 7. Documentación y validación

Los mecanismos de documentación OpenAPI y los mecanismos de validación de NestJS cumplen responsabilidades diferentes.

| Componente | Responsabilidad |
|---|---|
| OpenAPI | Representar formalmente los contratos de la API. |
| Swagger UI | Consultar y ejecutar las operaciones documentadas. |
| DTOs | Definir las estructuras de entrada, salida y consulta. |
| `class-validator` | Validar las restricciones declaradas en los DTOs. |
| `class-transformer` | Transformar determinados datos recibidos. |
| Pipes | Validar y transformar los datos de entrada. |
| Guards | Controlar la autenticación y autorización. |
| Services | Ejecutar las reglas de negocio. |
| Exception Filters | Gestionar determinadas excepciones y respuestas HTTP. |

Los decoradores de Swagger no sustituyen los mecanismos de validación, seguridad ni tratamiento de excepciones implementados en la aplicación.

Por ejemplo, `@ApiProperty()` documenta un atributo, mientras que `@IsEmail()` establece una validación sobre su contenido.

---

## 8. Pruebas mediante Swagger

Swagger UI se utiliza durante el desarrollo para realizar pruebas manuales de los servicios Backend.

Permite verificar:

- Solicitudes con datos válidos e inválidos.
- Respuestas HTTP.
- Estructuras de entrada y salida.
- Parámetros de ruta y consulta.
- Autenticación mediante JWT.
- Acceso a operaciones según el rol del usuario.
- Validaciones de negocio.
- Carga de archivos e imágenes.
- Integración de los servicios con PostgreSQL.

Las pruebas se complementan mediante solicitudes HTTP ejecutadas con `curl` y consultas directas a PostgreSQL mediante DBeaver.

### Alcance de las pruebas

Swagger permite ejecutar y observar operaciones reales del Backend, pero la documentación OpenAPI por sí sola no garantiza que un endpoint esté libre de errores o que se haya probado toda la integración Frontend y Mobile.

El checkout disponible en la API registra pedidos y operaciones de negocio con un proceso de pago simulado; no procesa transacciones bancarias reales.

---

## Documentación relacionada

- [[Endpoints]]
- [[DTOs]]
- [[Funcionalidades Backend]]
- [[Componentes Transversales]]
- [[Servicios de la API]]
- [[Autenticación]]
- [[Instalación y Configuración Local]]

## Código fuente

- [Configuración de Swagger en main.ts](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/main.ts)
- [DTOs](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/dto)
