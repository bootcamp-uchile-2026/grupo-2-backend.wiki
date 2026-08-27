# BuenOrigen Backend

Esta Wiki centraliza la documentación del Backend de **BuenOrigen**, desarrollado como parte del proyecto del Bootcamp de Desarrollo Backend.

La documentación reúne las funcionalidades identificadas a partir de los flujos, wireframes y sitemap de UX/UI, su relación con los dominios y módulos de NestJS, los servicios requeridos y los contratos de la API.

A medida que avanza el desarrollo, esta Wiki también permite distinguir entre funcionalidades que ya se encuentran implementadas y funcionalidades que permanecen pendientes.

---

# Objetivo

El Backend de BuenOrigen busca proporcionar los servicios necesarios para soportar las funcionalidades de las aplicaciones Frontend y Mobile.

Entre los principales objetivos técnicos se encuentran:

- Desarrollar el Backend utilizando NestJS.
- Organizar la aplicación mediante módulos y dominios.
- Implementar las principales funcionalidades del negocio.
- Definir servicios responsables de la lógica de negocio.
- Definir endpoints para la comunicación con Frontend y Mobile.
- Utilizar DTO para establecer contratos de entrada y salida.
- Validar la información recibida por la API.
- Documentar las interfaces mediante OpenAPI/Swagger.
- Mantener un flujo de trabajo colaborativo utilizando Git y GitHub.

---

# Funcionalidades Identificadas

Las funcionalidades de BuenOrigen se organizan de acuerdo con las principales secciones identificadas en UX/UI y el sitemap del proyecto.

---

## Header

Funcionalidades disponibles desde el Header de BuenOrigen:

- [[Búsqueda de Productos]]
- [[Favoritos]]
- [[Perfil de Usuario]]
- [[Carrito de Compras]]

Estas funcionalidades permiten acceder a operaciones transversales del e-commerce como búsqueda, favoritos, cuenta de usuario y carrito de compras.

---

## Página de Inicio

La página de inicio consume información proveniente de distintos servicios Backend.

Actualmente se encuentran identificadas las siguientes funcionalidades:

- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Novedades o Nuevos Productos]]
- [[Nuestros Emprendedores]]
- [[Artículos de nuestro Blog]]

Cada sección posee responsabilidades Backend específicas y contratos asociados documentados en [[Endpoints]] y [[DTOs]].

---

## Emprendedores

El dominio de Emprendedores permite consultar la información pública de los emprendimientos disponibles en BuenOrigen.

Actualmente se encuentran documentadas:

- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]

Las principales operaciones implementadas permiten:

- Obtener el listado de emprendedores.
- Consultar el perfil público de un emprendedor.
- Consultar los productos asociados a un emprendedor.

---

## Página de Subcategoría

La página de subcategoría permite navegar y consultar productos pertenecientes a una clasificación específica del catálogo.

Actualmente se encuentran identificadas:

- [[Subcategorías Existentes]]
- [[Productos por Subcategoría]]
- [[Productos más Populares por Subcategoría]]

Estas funcionalidades permiten estructurar la navegación del catálogo y consultar productos de acuerdo con su clasificación.

---

## Detalle de Producto

La vista de detalle concentra la información asociada a un producto específico.

Actualmente se encuentran documentadas e implementadas:

- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

El contrato principal de detalle utiliza:

```http
GET /productos/:productoId
```

con el DTO:

```text
ProductoDetalleDto
```

Las funcionalidades de Huella Verde, Valoraciones y Productos Relacionados poseen endpoints y DTO específicos documentados en [[Endpoints]] y [[DTOs]].

---

## Cuenta de Usuario

Las funcionalidades asociadas a la cuenta del comprador permiten administrar información y operaciones privadas relacionadas con el usuario.

Actualmente se encuentran identificadas funcionalidades como:

- [[Autenticación]]
- [[Perfil de Usuario]]

A partir del sitemap también se han identificado futuras funcionalidades relacionadas con:

- Direcciones.
- Compras.
- Devoluciones.
- Puntos Verdes.
- Métodos de pago.

Estas funcionalidades serán documentadas e implementadas progresivamente.

---

## Cuenta de Emprendedor

Las funcionalidades privadas asociadas a la administración de un emprendimiento se encuentran organizadas en:

- [[Dashboard del Emprendedor]]
- [[Perfil del Emprendedor]]
- [[Mis Productos]]
- [[Mis Ventas]]

Estas funcionalidades son distintas del perfil público del emprendimiento.

Conceptualmente:

```text
Perfil de Emprendedor
        |
        v
Información pública


Perfil del Emprendedor
        |
        v
Administración privada de la cuenta
```

El perfil público puede ser consultado por los usuarios de BuenOrigen, mientras que la cuenta del emprendedor corresponde a funcionalidades privadas destinadas a la administración de su emprendimiento.

---

# Arquitectura Backend

La arquitectura Backend se organiza mediante dominios y módulos de NestJS.

## Módulos actualmente implementados

Actualmente se encuentran implementados los siguientes módulos principales:

```text
ProductosModule
SubcategoriasModule
EmprendedoresModule
```

Cada módulo puede contener componentes como:

```text
Module
   |
   +--> Controller
   |
   +--> Service
   |
   +--> Models
   |
   +--> DTOs
```

---

## Dominios identificados

A partir de los flujos, wireframes y sitemap del proyecto se han identificado dominios como:

```text
Productos
Subcategorías
Emprendedores
Usuarios
Favoritos
Carrito
Artículos
Pedidos
Direcciones
Devoluciones
Pagos
Envíos
```

No todos estos dominios se encuentran implementados actualmente.

La identificación de un dominio no implica necesariamente que deba existir inmediatamente un módulo independiente. La separación dependerá de las responsabilidades y reglas de negocio de cada área.

La definición y evolución de la arquitectura se encuentra documentada en:

- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]

---

# Contratos de API

Los contratos de comunicación entre Backend, Frontend y Mobile se encuentran centralizados en:

- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

La página [[Endpoints]] permite consultar:

- Método HTTP.
- Ruta del endpoint.
- Funcionalidad asociada.
- Estado de implementación.
- Archivo del código donde puede revisarse la implementación.

La página [[DTOs]] centraliza las estructuras de datos utilizadas por los distintos servicios de la API.

---

# OpenAPI y Swagger

La API de BuenOrigen utiliza **OpenAPI/Swagger** para documentar sus endpoints.

Swagger permite visualizar, entre otros elementos:

- Endpoints disponibles.
- Métodos HTTP.
- Parámetros de ruta.
- Query parameters.
- DTO de respuesta.
- Códigos de respuesta HTTP.
- Descripción de las operaciones.

En NestJS, la documentación se incorpora mediante decoradores como:

```typescript
@ApiTags()
@ApiOperation()
@ApiParam()
@ApiQuery()
@ApiOkResponse()
@ApiNotFoundResponse()
@ApiProperty()
```

Estos decoradores permiten documentar el contrato de la API, pero no reemplazan la validación de los datos recibidos.

Los endpoints implementados deberán mantenerse sincronizados con la documentación disponible en [[Endpoints]] y [[DTOs]].

---

# Flujo General

Conceptualmente, la integración entre las aplicaciones cliente y el Backend sigue el siguiente flujo:

```text
Frontend / Mobile
        |
        | HTTP Request
        v
     Endpoint
        |
        v
    Controller
        |
        v
      Service
        |
        v
 Datos / Reglas de Negocio
        |
        v
       DTO
        |
        v
Frontend / Mobile
```

El Controller recibe la petición HTTP y delega la lógica de negocio al Service.

El Service procesa la información y devuelve los datos necesarios utilizando los contratos definidos mediante DTO.

---

# Relación entre Funcionalidades y Dominios

| Área de la Wiki | Funcionalidades principales | Dominio Backend |
| --- | --- | --- |
| Header | Búsqueda de Productos | Productos |
| Header | Favoritos | Favoritos |
| Header | Perfil de Usuario | Usuarios |
| Header | Carrito de Compras | Carrito |
| Página de Inicio | Ofertas, Populares y Nuevos Productos | Productos |
| Página de Inicio | Nuestros Emprendedores | Emprendedores |
| Página de Inicio | Artículos de nuestro Blog | Artículos |
| Emprendedores | Directorio, Perfil y Productos del Emprendedor | Emprendedores / Productos |
| Página de Subcategoría | Subcategorías y productos asociados | Subcategorías / Productos |
| Detalle de Producto | Detalle, Huella Verde, Valoraciones y Relacionados | Productos |
| Cuenta de Usuario | Perfil y funcionalidades privadas del comprador | Usuarios y dominios relacionados |
| Cuenta de Emprendedor | Perfil, Productos, Ventas y Dashboard | Emprendedores y dominios relacionados |

---

# Navegación de la Wiki

## Funcionalidades

### Header

- [[Búsqueda de Productos]]
- [[Favoritos]]
- [[Perfil de Usuario]]
- [[Carrito de Compras]]

### Página de Inicio

- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Novedades o Nuevos Productos]]
- [[Nuestros Emprendedores]]
- [[Artículos de nuestro Blog]]

### Emprendedores

- [[Nuestros Emprendedores]]
- [[Perfil de Emprendedor]]
- [[Productos del Emprendedor]]

### Página de Subcategoría

- [[Subcategorías Existentes]]
- [[Productos por Subcategoría]]
- [[Productos más Populares por Subcategoría]]

### Detalle de Producto

- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

### Cuenta de Usuario

- [[Autenticación]]
- [[Perfil de Usuario]]

### Cuenta de Emprendedor

- [[Dashboard del Emprendedor]]
- [[Perfil del Emprendedor]]
- [[Mis Productos]]
- [[Mis Ventas]]

---

## Arquitectura Backend

- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]

---

## Contratos de API

- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

---

## Desarrollo

- [[Flujo de Git]]

---

# Estado de la Implementación

El desarrollo del Backend de BuenOrigen se realiza de forma incremental.

Actualmente existen funcionalidades implementadas principalmente en los siguientes dominios:

```text
Productos
Subcategorías
Emprendedores
```

Entre las funcionalidades actualmente implementadas se encuentran:

### Productos

- Búsqueda de productos.
- Productos en oferta.
- Productos más vendidos.
- Productos nuevos.
- Detalle de producto.
- Huella Verde.
- Valoraciones.
- Productos relacionados.

### Subcategorías

- Obtención de subcategorías.
- Productos por subcategoría.
- Productos populares por subcategoría.

### Emprendedores

- Listado de emprendedores.
- Perfil público del emprendedor.
- Productos asociados al emprendedor.

Otras funcionalidades se encuentran documentadas pero pendientes de implementación.

El estado detallado de cada operación se encuentra disponible en la tabla de [[Endpoints]].

---

# Estado de la Documentación

La documentación deberá evolucionar junto con el código.

Cuando se implemente o modifique una funcionalidad se deberán revisar, cuando corresponda:

```text
Página funcional
      |
      v
Endpoints
      |
      v
DTOs
      |
      v
OpenAPI / Swagger
      |
      v
Código Backend
```

