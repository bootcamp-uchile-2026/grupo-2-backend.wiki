# Huella Verde del Producto

## Funcionalidad

Permite consultar la información ambiental y las características de sustentabilidad asociadas a los productos disponibles en BuenOrigen.

La Huella Verde del Producto proporciona información sobre:

- Kilogramos de CO₂ equivalente estimados que permite evitar una unidad del producto.
- Puntos Verdes asociados a su adquisición.
- Atributos de sustentabilidad asociados al producto.

Esta información puede presentarse dentro del detalle del producto y permite que Frontend y Mobile comuniquen al cliente los beneficios ambientales estimados de su compra.

---

## Objetivo

Proporcionar información ambiental que facilite la identificación y comparación de productos sustentables, incentivando decisiones de compra informadas y relacionando los beneficios ambientales de los productos con el sistema de Puntos Verdes de BuenOrigen.

---

## Responsabilidad del Backend

El Backend se encarga de:

1. Recibir el identificador del producto solicitado.
2. Validar el identificador recibido.
3. Verificar la existencia del producto.
4. Comprobar que el producto se encuentre disponible para consulta pública.
5. Consultar el CO₂ equivalente evitado asociado al producto.
6. Calcular los Puntos Verdes correspondientes.
7. Consultar los atributos de sustentabilidad asociados.
8. Transformar la información mediante `ProductGreenFootprintDto`.
9. Proporcionar la información ambiental sin duplicar datos derivados.
10. Mantener criterios consistentes de cálculo en los distintos dominios de BuenOrigen.

---

## Contrato de API

**Endpoint asociado:**

`GET /products/:productId/green-footprint` (consultar [[Endpoints]])

**DTO de salida:**

`ProductGreenFootprintDto` (consultar [[DTOs]])

### Parámetros de ruta

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| `productId` | number | Identificador único del producto. |

La consulta es pública y no requiere autenticación.

La definición completa del método HTTP, parámetros y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos devueltos se encuentra centralizada en [[DTOs]].

---

## Información de Huella Verde

`ProductGreenFootprintDto` contiene la información ambiental correspondiente al producto solicitado.

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| `productId` | number | Identificador del producto. |
| `co2Avoided` | number | Kilogramos de CO₂ equivalente estimados que permite evitar una unidad del producto. |
| `greenPoints` | number | Puntos Verdes asociados a una unidad del producto. |
| `sustainabilityAttributes` | array | Atributos de sustentabilidad asociados al producto. |

Cada atributo de sustentabilidad contiene:

| Atributo | Tipo | Descripción |
| --- | --- | --- |
| `id` | number | Identificador del atributo. |
| `name` | string | Nombre del atributo de sustentabilidad. |
| `description` | string o null | Descripción del atributo. |

---

## CO₂ equivalente evitado

Cada producto contiene el atributo `co2Avoided`.

Este atributo representa una estimación de los kilogramos de CO₂ equivalente que permite evitar la adquisición de una unidad del producto.

### Características del atributo

| Característica | Definición |
| --- | --- |
| Nombre | co2Avoided |
| Columna PostgreSQL | co2_avoided |
| Tipo PostgreSQL | numeric(10,4) |
| Unidad de medida | Kilogramos de CO₂ equivalente. |
| Valor mínimo | 0 |
| Precisión decimal | Cuatro decimales. |
| Persistencia | Tabla products. |

El valor se almacena directamente como parte de la información del producto.

BuenOrigen no implementa actualmente un algoritmo científico que determine automáticamente las emisiones evitadas a partir de los materiales, procesos de fabricación, transporte u otros factores ambientales.

El Backend utiliza el valor registrado para realizar los cálculos asociados a compras, Puntos Verdes e indicadores ambientales.

Por esta razón, el indicador corresponde a una estimación ambiental y no constituye una certificación oficial de reducción de emisiones.

---

## Cálculo de Puntos Verdes

Los Puntos Verdes asociados a un producto se calculan a partir del atributo co2Avoided.

BuenOrigen establece la siguiente equivalencia:

```text
1 kg de CO₂ equivalente evitado = 100 Puntos Verdes
```

El cálculo corresponde a:

```text
Puntos Verdes unitarios = Parte entera de (CO₂ evitado × 100)
```

El resultado debe corresponder a un número entero.

### Ejemplos

| CO₂ evitado por unidad | Puntos Verdes |
| ---: | ---: |
| 0.0000 kg | 0 |
| 0.5000 kg | 50 |
| 1.0000 kg | 100 |
| 2.2962 kg | 229 |
| 3.0562 kg | 305 |
| 4.1962 kg | 419 |
| 5.0000 kg | 500 |

El cálculo se encuentra centralizado en el método `calculateGreenPoints()` de `ProductsService`.

Esto permite reutilizar la misma lógica en las consultas de productos, el carrito de compras y la confirmación de pedidos.

Los Puntos Verdes unitarios no se almacenan como un atributo independiente en la tabla `products`, ya que corresponden a un valor derivado del CO₂ evitado.

---

## Atributos de sustentabilidad

BuenOrigen contempla un catálogo de atributos de sustentabilidad que permite identificar características ambientales y de producción asociadas a los productos.

Actualmente se consideran siete atributos.

| Atributo | Descripción general |
| --- | --- |
| Vegano | Producto asociado a características de origen no animal. |
| Cruelty-free | Producto asociado a prácticas libres de experimentación animal. |
| Material reciclado | Producto elaborado utilizando materiales reciclados. |
| Reutilizable | Producto diseñado para utilizarse en múltiples ocasiones. |
| Libre de plástico | Producto identificado como libre de plástico. |
| Orgánico certificado | Producto asociado a una certificación orgánica. |
| Compostable certificado | Producto asociado a una certificación de compostabilidad. |

Los atributos corresponden a información registrada en el catálogo y no representan verificaciones ambientales independientes efectuadas por el Backend.

Su incorporación no implica que el Backend valide automáticamente la autenticidad de las certificaciones o declaraciones ambientales asociadas.

---

## Asociación de atributos a productos

Un producto puede encontrarse asociado a uno o más atributos de sustentabilidad.

Un mismo atributo puede encontrarse asociado a diferentes productos del catálogo.

Por ejemplo:

| Producto | Atributos de sustentabilidad |
| --- | --- |
| Bolsa de tela | Reutilizable, Libre de plástico. |
| Shampoo sólido | Vegano, Cruelty-free. |
| Macetero reciclado | Material reciclado, Reutilizable. |

Los ejemplos son ilustrativos.

Esta relación permite reutilizar el catálogo de atributos sin duplicar sus nombres y descripciones en cada producto.

---

## Modelo de datos y persistencia

La información de Huella Verde se obtiene mediante PostgreSQL y TypeORM; el valor de CO₂ evitado se almacena en el producto y los Puntos Verdes se calculan a partir de él.

| Tabla | Responsabilidad |
| --- | --- |
| `products` | Almacenar la información del producto y su CO₂ evitado. |
| `sustainability_attributes` | Almacenar el catálogo de atributos de sustentabilidad. |
| `product_sustainability_attributes` | Registrar las asociaciones entre productos y atributos. |

### Entidades relacionadas

| Entidad | Responsabilidad |
| --- | --- |
| `ProductEntity` | Representar el producto y su información ambiental general. |
| `SustainabilityAttributeEntity` | Representar un atributo de sustentabilidad. |
| `ProductSustainabilityAttributeEntity` | Representar la asociación entre un producto y un atributo. |

### Diagrama entidad-relación

```mermaid
erDiagram
    PRODUCTS ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : posee
    SUSTAINABILITY_ATTRIBUTES ||--o{ PRODUCT_SUSTAINABILITY_ATTRIBUTES : clasifica

    PRODUCTS {
        int id PK
        string name
        numeric co2_avoided
    }

    SUSTAINABILITY_ATTRIBUTES {
        int id PK
        string name
        string description
    }

    PRODUCT_SUSTAINABILITY_ATTRIBUTES {
        int product_id PK, FK
        int sustainability_attribute_id PK, FK
    }
```

La tabla intermedia utiliza una clave primaria compuesta por `product_id` y `sustainability_attribute_id`.

Esta restricción permite evitar asociaciones duplicadas entre un producto y un mismo atributo de sustentabilidad.

No existe una tabla independiente denominada Huella Verde.

La información se obtiene a partir de los productos y sus asociaciones con los atributos de sustentabilidad.

Para más información, consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## Diferencia entre atributos de sustentabilidad y atributos especializados

BuenOrigen contempla dos tipos diferentes de características de productos.

| Tipo | Descripción | Ejemplos |
| --- | --- | --- |
| Atributos de sustentabilidad | Características ambientales que pueden aplicarse a productos de distintas categorías. | Vegano, Reutilizable, Material reciclado. |
| Atributos especializados | Características técnicas específicas de cada categoría. | Peso, volumen, material, talla, ingredientes. |

Los atributos especializados se almacenan en las tablas correspondientes a cada categoría de productos.

Por ejemplo:

- Alimentos: peso, ingredientes y alérgenos.
- Cuidado personal: volumen, ingredientes y tipo de piel.
- Ropa y accesorios: talla, color y material.
- Decoración y artesanía: material, dimensiones, peso y color.

El material de un producto constituye un atributo especializado cuando corresponde a su categoría.

No debe confundirse con el atributo de sustentabilidad Material reciclado.

Los atributos especializados se consultan mediante el endpoint de detalle del producto.

Los atributos de sustentabilidad se consultan mediante el endpoint de Huella Verde.

---

## Ejemplo de solicitud

```http
GET /products/65/green-footprint
```

La solicitud no requiere cuerpo ni autenticación.

---

## Ejemplo de respuesta

```json
{
    "productId": 65,
    "co2Avoided": 3.0562,
    "greenPoints": 305,
    "sustainabilityAttributes": [
        {
            "id": 11,
            "name": "Reutilizable",
            "description": "Producto diseñado para utilizarse en múltiples ocasiones."
        },
        {
            "id": 12,
            "name": "Libre de plástico",
            "description": "Producto identificado como libre de plástico."
        }
    ]
}
```

Respuesta HTTP:

```text
200 OK
```

El ejemplo es ilustrativo de la estructura del contrato de respuesta.

Los atributos y descripciones utilizados son ilustrativos y no necesariamente corresponden a las asociaciones registradas para el producto indicado.

---

## Producto sin atributos de sustentabilidad

Un producto puede existir sin atributos de sustentabilidad asociados.

En este caso, el Backend proporciona igualmente su información de CO₂ evitado y Puntos Verdes.

```json
{
    "productId": 65,
    "co2Avoided": 3.0562,
    "greenPoints": 305,
    "sustainabilityAttributes": []
}
```

La ausencia de atributos asociados no representa un error.

La respuesta corresponde a HTTP 200.

---

## Producto sin CO₂ evitado

El modelo permite registrar productos con un valor de CO₂ evitado igual a cero.

En este caso, los Puntos Verdes correspondientes también serán iguales a cero.

```json
{
    "productId": 65,
    "co2Avoided": 0,
    "greenPoints": 0,
    "sustainabilityAttributes": []
}
```

El producto puede igualmente disponer de atributos de sustentabilidad.

La existencia de atributos de sustentabilidad no modifica automáticamente el valor numérico de CO₂ evitado.

---

## Validación del producto

Antes de consultar la información ambiental, el Backend verifica que el producto exista y se encuentre disponible para consulta pública.

El método `findGreenFootprint()` de `ProductsService` reutiliza los mecanismos de validación y consulta de productos del catálogo público.

| Situación | Resultado |
| --- | --- |
| Producto activo y disponible para consulta pública | HTTP 200. |
| Producto activo sin stock | Puede consultarse su Huella Verde. |
| Producto inexistente | HTTP 404. |
| Producto inactivo | HTTP 404 en la consulta pública. |
| Producto perteneciente a un emprendedor inactivo | HTTP 404 en la consulta pública. |
| Identificador inválido | HTTP 400. |

La disponibilidad de stock afecta la posibilidad de comprar el producto, pero no necesariamente la consulta de su información ambiental.

---

## Relación con el carrito de compras

Cuando un cliente incorpora productos al carrito, el Backend calcula los indicadores ambientales estimados considerando las cantidades seleccionadas.

```text
CO₂ evitado estimado = CO₂ evitado unitario × Cantidad
```

```text
Puntos Verdes estimados = Puntos Verdes unitarios × Cantidad
```

### Ejemplo

| Concepto | Valor |
| --- | ---: |
| CO₂ evitado por unidad | 3.0562 kg |
| Puntos Verdes por unidad | 305 |
| Cantidad | 2 |
| CO₂ evitado estimado | 6.1124 kg |
| Puntos Verdes estimados | 610 |

Los indicadores presentados en el carrito tienen carácter informativo.

Agregar un producto al carrito no acredita Puntos Verdes ni incrementa el CO₂ evitado acumulado del cliente.

Para más información, consultar [[Carrito de Compras]].

---

## Relación con el proceso de compra

Durante la confirmación de compra, el Backend conserva los valores ambientales correspondientes a cada producto en el detalle del pedido.

Se registran:

- Cantidad adquirida.
- CO₂ evitado unitario histórico.
- Puntos Verdes unitarios históricos.

Esto permite mantener la información ambiental correspondiente al momento de la compra.

### Ejemplo

| Información | Valor |
| --- | ---: |
| CO₂ evitado al momento de la compra | 3.0562 kg |
| CO₂ evitado vigente después de una actualización | 3.2500 kg |

Los pedidos anteriores conservan el valor histórico de 3.0562 kg por unidad.

La actualización posterior del producto no modifica la información ambiental registrada en compras anteriores.

Para más información, consultar [[Mis Compras]].

---

## Diferencia entre Huella Verde del Producto y Huella Verde del Cliente

Ambas funcionalidades se encuentran relacionadas, pero representan información diferente.

| Característica | Huella Verde del Producto | Huella Verde del Cliente |
| --- | --- | --- |
| Alcance | Un producto. | Compras acumuladas de un cliente. |
| CO₂ evitado | Valor estimado por unidad. | Valor acumulado de compras entregadas. |
| Información utilizada | Datos vigentes del producto. | Información histórica de pedidos y devoluciones. |
| Atributos de sustentabilidad | Sí. | No corresponde al indicador acumulado. |
| Autenticación | No requerida. | Requerida. |
| Efecto de devoluciones | No modifica el valor unitario del producto. | Disminuye el CO₂ evitado acumulado. |

La Huella Verde del Cliente se obtiene mediante:

```http
GET /customers/:customerId/green-footprint
```

Este indicador considera las compras entregadas y descuenta los valores ambientales correspondientes a las devoluciones completadas.

El registro de una cuenta, la creación de valoraciones y el canje de Puntos Verdes no incrementan ni disminuyen directamente la Huella Verde acumulada del cliente.

---

## Administración de información ambiental

La información ambiental forma parte de los datos administrados en el dominio Products.

El CO₂ evitado y las asociaciones de sustentabilidad se encuentran contemplados en el modelo de datos.

La creación y actualización de estos atributos mediante los endpoints privados del productor forma parte de la funcionalidad de administración de productos.

La administración de productos del Backend contempla la creación y actualización de su información ambiental y de las asociaciones de sustentabilidad. La disponibilidad de estos cambios en Frontend y Mobile depende de la integración de sus respectivas aplicaciones.

Para más información, consultar [[Mis Productos]].

---

## Reglas de negocio

- La Huella Verde del Producto puede consultarse sin autenticación.
- El producto debe existir y encontrarse disponible para consulta pública.
- El CO₂ evitado debe ser un valor no negativo.
- El CO₂ evitado se expresa en kilogramos de CO₂ equivalente.
- El valor admite hasta cuatro decimales.
- Los Puntos Verdes se calculan a partir del CO₂ evitado.
- Se generan 100 Puntos Verdes por kilogramo de CO₂ equivalente evitado.
- Los Puntos Verdes deben corresponder a números enteros.
- Los Puntos Verdes unitarios no se almacenan como un atributo redundante del producto.
- Un producto puede disponer de múltiples atributos de sustentabilidad.
- Un atributo de sustentabilidad puede asociarse a diferentes productos.
- Las asociaciones duplicadas no están permitidas.
- Los atributos de sustentabilidad no modifican automáticamente el CO₂ evitado.
- Los atributos especializados y de sustentabilidad cumplen responsabilidades diferentes.
- La falta de atributos de sustentabilidad no representa un error.
- Los productos sin stock pueden conservar su información ambiental pública.
- Los valores ambientales históricos deben conservarse en los pedidos.
- Los puntos asociados a compras se acreditan cuando el pedido alcanza el estado `DELIVERED`, no al agregar productos al carrito ni al confirmar inicialmente el pedido.
- Consultar la Huella Verde de un producto no modifica la información almacenada.

---

## Respuestas HTTP

| Código | Situación |
| --- | --- |
| `200 OK` | Información de Huella Verde obtenida correctamente. |
| `400 Bad Request` | Identificador inválido. |
| `404 Not Found` | Producto inexistente o no disponible para consulta pública. |
| `500 Internal Server Error` | Error interno durante el procesamiento de la operación. |

Las excepciones asociadas a productos no encontrados se gestionan mediante `ProductNotFoundError` y `ResourceNotFoundFilter`.

---

## Relación con Detalle de Producto

La información general del producto y su Huella Verde se consultan mediante endpoints independientes.

| Endpoint | Información |
| --- | --- |
| `GET /products/:productId` | Información comercial, descripción y atributos especializados. |
| `GET /products/:productId/green-footprint` | CO₂ evitado, Puntos Verdes y atributos de sustentabilidad. |
| `GET /products/:productId/reviews` | Valoraciones públicas del producto. |

Esta separación permite que Frontend y Mobile construyan la página de detalle utilizando los contratos necesarios.

```mermaid
flowchart TD
    A[Detalle de Producto] --> B[Informacion general]
    A --> C[Huella Verde]
    A --> D[Valoraciones]

    B --> E[GET products/productId]
    C --> F[GET products/productId/green-footprint]
    D --> G[GET products/productId/reviews]

    F --> H[ProductsController]
    H --> I[ProductsService]

    I --> J[Validar producto publico]

    J --> K{Producto disponible}

    K -->|No| L[HTTP 404]
    K -->|Si| M[(PostgreSQL)]

    M --> N[Consultar CO2 evitado]
    M --> O[Consultar atributos de sustentabilidad]

    N --> P[Calcular Puntos Verdes]

    P --> Q[ProductGreenFootprintDto]
    O --> Q

    Q --> R[HTTP 200]
    R --> S[Mostrar informacion ambiental]
```

---

## Componentes Backend relacionados

| Componente | Responsabilidad |
| --- | --- |
| `ProductsModule` | Organización del dominio de productos. |
| `ProductsController` | Recepción de solicitudes de consulta pública. |
| `ProductsService` | Consulta y procesamiento de información ambiental. |
| `findGreenFootprint()` | Obtener la Huella Verde del producto. |
| `findPublicProduct()` | Validar y consultar productos públicos. |
| `calculateGreenPoints()` | Calcular los Puntos Verdes unitarios. |
| `ProductEntity` | Almacenar la información del producto y CO₂ evitado. |
| `SustainabilityAttributeEntity` | Representar los atributos de sustentabilidad. |
| `ProductSustainabilityAttributeEntity` | Representar las asociaciones entre productos y atributos. |
| `ProductGreenFootprintDto` | Contrato de respuesta de Huella Verde. |
| `ParseIntPipe` | Validación y transformación del identificador. |
| `ProductNotFoundError` | Identificar productos no encontrados. |
| `ResourceNotFoundFilter` | Gestionar respuestas HTTP 404. |

---

## Estado de implementación

| Funcionalidad | Estado |
| --- | --- |
| Consulta pública de Huella Verde | Implementado |
| Persistencia de CO₂ evitado | Implementado |
| Precisión de cuatro decimales | Implementado |
| Cálculo de Puntos Verdes | Implementado |
| Catálogo de atributos de sustentabilidad | Implementado |
| Relación entre productos y atributos | Implementado |
| Prevención de asociaciones duplicadas | Implementado |
| Diferenciación de atributos especializados | Implementado |
| Integración con el carrito de compras | Implementado |
| Conservación de valores ambientales históricos | Implementado |
| Integración con pedidos | Implementado |
| Cálculo de Huella Verde acumulada del cliente | Implementado |
| Integración con devoluciones | Implementado |
| Persistencia en PostgreSQL | Implementado |
| Documentación en Swagger | Implementado |
| Administración de información ambiental del producto desde el Backend | Implementado |
| Cálculo científico automático de emisiones evitadas | No contemplado |
| Validación automática de certificaciones ambientales | No contemplado |

---

## Referencias

- [[Detalle de Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]
- [[Búsqueda de Productos]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Mis Productos]]
- [[Puntos Verdes]]
- [[Devoluciones]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Endpoints]]
- [[DTOs]]
- [[Componentes Transversales]]
- [[OpenAPI y Swagger]]
## Código fuente

- [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts)
- [ProductsService](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.service.ts)
- [DTOs](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/dto)
- [Entidades TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/models)
