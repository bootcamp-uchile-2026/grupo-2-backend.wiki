# BuenOrigen Backend

Esta Wiki centraliza la documentación inicial del Backend de **BuenOrigen**, desarrollada para el Hito 1 del proyecto.

La documentación reúne las funcionalidades identificadas desde los flujos y wireframes de UX/UI, su relación con los dominios y módulos de NestJS, los servicios requeridos y los contratos iniciales de la API.

---

## Objetivo del Hito 1

Para esta etapa se busca establecer la base técnica del Backend de EcoTienda, considerando principalmente:

- Proyecto Backend desarrollado con NestJS.
- Organización inicial por módulos y dominios.
- Identificación de las principales funcionalidades Backend.
- Identificación de los servicios necesarios para soportar los flujos de Frontend y Mobile.
- Definición inicial de endpoints.
- Definición de DTO de entrada y salida.
- Documentación de las interfaces mediante OpenAPI/Swagger.
- Definición del flujo de trabajo con Git.

La implementación completa de todas las funcionalidades no forma parte necesariamente de este hito.

---

# Funcionalidades Identificadas

Las funcionalidades documentadas se organizan de acuerdo con las principales secciones identificadas en UX/UI.

---

## Header

Funcionalidades disponibles desde el Header de EcoTienda:

- [[Búsqueda de Productos]]
- [[Favoritos]]
- [[Perfil de Usuario]]
- [[Carrito de Compras]]

Estas funcionalidades permiten acceder a operaciones transversales del e-commerce, como búsqueda, gestión de favoritos, perfil y carrito.

---

## Página de Inicio

La página de inicio utiliza información proveniente de distintos servicios Backend.

Actualmente se encuentran documentadas las siguientes funcionalidades:

- [[Carrusel de Ofertas]]
- [[Productos más Populares]]
- [[Novedades o Nuevos Productos]]
- [[Nuestros Emprendedores]]
- [[Artículos de nuestro Blog]]

Cada sección posee responsabilidades Backend específicas y contratos asociados cuando estos han sido definidos.

---

## Página de Subcategoría

La página de subcategoría permite navegar y consultar productos pertenecientes a una clasificación específica del catálogo.

Actualmente se encuentran identificadas:

- [[Subcategorías Existentes]]
- [[Productos por Subcategoría]]
- [[Productos más Populares por Subcategoría]]

Estas funcionalidades forman parte del dominio de Productos y permiten estructurar la navegación del catálogo.

---

## Detalle de Producto

La vista de detalle concentra la información asociada a un producto específico.

Actualmente se encuentran documentadas:

- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

El contrato principal de detalle utiliza:

```http
GET /productos/:productoId
```

con el DTO:

```typescript
ProductoDetalleDto
```

Las capacidades específicas de Huella Verde, Valoraciones y Productos Relacionados podrán ampliar sus contratos a medida que sean definidos.

---

# Arquitectura Backend

La arquitectura inicial se encuentra organizada por responsabilidades del negocio y módulos de NestJS.

Actualmente se identifican los siguientes dominios principales:

```text
Productos
Favoritos
Usuarios
Carrito
Emprendedores
Artículos
```

Su organización se encuentra documentada en:

- [[Funcionalidades Backend]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]

La organización de la Wiki responde a las vistas y flujos de UX/UI, mientras que la arquitectura Backend se estructura por dominios.

Por ejemplo:

```text
Página de Inicio
│
├── Carrusel de Ofertas
├── Productos más Populares
└── Nuevos Productos
          |
          v
   ProductosModule
```

---

# Contratos de API

Los contratos de comunicación entre Backend, Frontend y Mobile se encuentran centralizados en:

- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]

La documentación de funcionalidades describe las responsabilidades y reglas de negocio.

La página [[Endpoints]] centraliza las operaciones HTTP.

La página [[DTOs]] centraliza las estructuras de datos de entrada y salida.

OpenAPI/Swagger permitirá posteriormente representar estos contratos directamente desde la aplicación NestJS.

---

# Flujo General

Conceptualmente, la integración entre las aplicaciones cliente y el Backend seguirá el siguiente flujo:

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
   Datos / Reglas
        |
        v
      DTO
        |
        v
Frontend / Mobile
```

---

# Relación entre Funcionalidades y Dominios

| Área de la Wiki | Funcionalidades principales | Dominio Backend |
|---|---|---|
| Header | Búsqueda de Productos | Productos |
| Header | Favoritos | Favoritos |
| Header | Perfil de Usuario | Usuarios |
| Header | Carrito de Compras | Carrito |
| Página de Inicio | Ofertas, Populares y Nuevos Productos | Productos |
| Página de Inicio | Nuestros Emprendedores | Emprendedores |
| Página de Inicio | Artículos de nuestro Blog | Artículos |
| Página de Subcategoría | Subcategorías y productos asociados | Productos |
| Detalle de Producto | Detalle, Huella Verde, Valoraciones y Relacionados | Productos |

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

### Página de Subcategoría

- [[Subcategorías Existentes]]
- [[Productos por Subcategoría]]
- [[Productos más Populares por Subcategoría]]

### Detalle de Producto

- [[Detalle de Producto]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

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

# Estado de la Documentación

La documentación corresponde a una definición inicial para el Hito 1.

Los endpoints, DTO, módulos y servicios podrán evolucionar a medida que:

- Se incorporen nuevos flujos de UX/UI.
- Se definan nuevas reglas de negocio.
- Se avance en la implementación del Backend.
- Se incorporen nuevas funcionalidades en los siguientes hitos.