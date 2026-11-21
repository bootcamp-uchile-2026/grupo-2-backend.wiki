# Carrusel de Ofertas

## Introducción

La funcionalidad **Carrusel de Ofertas** proporciona a las aplicaciones Frontend y Mobile información de productos que tienen una oferta vigente en el catálogo de **BuenOrigen**. El Backend determina qué productos cumplen los criterios de oferta y entrega sus datos mediante una API REST. El diseño visual del carrusel, sus animaciones, controles de navegación y disposición de tarjetas corresponden a las aplicaciones consumidoras.

Durante el Hito 3, la funcionalidad fue integrada al catálogo persistido en **PostgreSQL**, utilizando **NestJS** y **TypeORM**. Por lo tanto, la documentación del Hito 2 basada en arreglos en memoria, nombres de clases en español y la sola presencia de `precioOferta` ya no describe la implementación vigente.

---

## 1. Objetivo

Permitir que Frontend y Mobile consulten los productos con ofertas vigentes para presentarlos en la página de inicio u otras secciones del catálogo, sin implementar las reglas de selección de ofertas en cada aplicación consumidora.

## 2. Estado y componentes

**Implementado en el Backend.** La operación está integrada al dominio de productos.

```mermaid
flowchart TD
    A["Frontend / Mobile"] -->|"GET /products/offers"| B["ProductsController"]
    B --> C["ProductsService"]
    C --> D["TypeORM"]
    D --> E[("PostgreSQL")]
    E --> D
    D --> C
    C -->|"Resultados del catálogo"| B
    B --> A
```

| Componente | Responsabilidad |
|---|---|
| `ProductsController` | Exponer la operación HTTP de consulta de ofertas. |
| `ProductsService` | Aplicar los criterios de negocio y obtener los productos correspondientes. |
| TypeORM | Consultar los registros persistidos del catálogo. |
| PostgreSQL | Conservar precios, períodos de oferta, estado y demás atributos de los productos. |
| Frontend / Mobile | Representar visualmente el carrusel utilizando la respuesta de la API. |

Consultar [[Módulos y Dominios]] y [[Servicios de la API]].

---

## 3. Contrato de API

### Endpoint

```http
GET /products/offers
```

**Acceso:** público; no requiere token JWT para consultar el catálogo.

La ruta no recibe parámetros de identificación en el path ni requiere un cuerpo de solicitud.

```bash
curl -i http://localhost:3000/products/offers
```

El contrato exacto de respuesta, sus propiedades, la paginación y los posibles parámetros de consulta deben consultarse en Swagger y en el código de `ProductsController`. No se reproduce aquí un DTO antiguo como si correspondiera a la versión actual.

| Recurso | Dirección local |
|---|---|
| Swagger UI | `http://localhost:3000/api` |
| Especificación OpenAPI | `http://localhost:3000/api-json` |

Consultar [[Endpoints]], [[DTOs]] y [[OpenAPI y Swagger]].

---

## 4. Responsabilidades del Backend

La funcionalidad contempla las siguientes responsabilidades:

- Obtener información de productos desde la base de datos relacional.
- Identificar las ofertas vigentes según los atributos de precio y período registrados.
- Aplicar las condiciones de visibilidad del catálogo definidas por el servicio.
- Proporcionar la información necesaria para representar cada producto en la interfaz.
- Mantener el contrato de respuesta de la API separado de las entidades de persistencia.
- Responder correctamente cuando no existen productos que cumplan los criterios.

El Backend **no** implementa el componente visual, el desplazamiento horizontal ni las animaciones del carrusel.

---

## 5. Identificación de ofertas vigentes

A diferencia del Hito 2, el modelo actual contempla los atributos de ofertas:

| Campo del modelo | Propósito |
|---|---|
| `price` | Precio general del producto, expresado en pesos chilenos. |
| `offer_price` | Precio de oferta, cuando corresponde. |
| `offer_start_at` | Fecha y hora de inicio de la oferta. |
| `offer_end_at` | Fecha y hora de término de la oferta. |
| `is_active` | Estado del producto dentro del catálogo. |
| `stock` | Cantidad disponible del producto. |

La distinción entre **tener un precio de oferta registrado** y **tener una oferta vigente** es importante: la sola existencia de `offer_price` no basta para representar la validez temporal cuando se utilizan fechas de inicio y término.

De manera conceptual, la consulta debe considerar que el precio de oferta y el período de vigencia satisfagan las reglas del servicio. La comparación exacta de límites de fecha, las condiciones de stock y el ordenamiento efectivo se determinan por la implementación de `ProductsService`; no se presentan aquí como condiciones SQL textuales verificadas.

```mermaid
flowchart TD
    A["Consultar catálogo en PostgreSQL"] --> B["Evaluar condiciones de oferta"]
    B --> C{"¿Oferta vigente según reglas del servicio?"}
    C -->|Sí| D["Incluir producto en resultados"]
    C -->|No| E["Excluir del conjunto de ofertas"]
    D --> F["Construir respuesta de la API"]
    E --> F
    F --> G["Frontend / Mobile"]
```

Consultar [[Modelo de Datos]] y [[Servicios de la API]].

---

## 6. Precios y descuento

En el catálogo, el precio general y el precio de oferta se registran en **pesos chilenos**, como valores enteros. Una interfaz puede utilizar ambos valores para mostrar el ahorro al comprador.

### Cálculo conceptual

El porcentaje de descuento se obtiene de la siguiente expresión:

\[
\text{Descuento (\%)} = \frac{\text{Precio original} - \text{Precio de oferta}}{\text{Precio original}} \times 100
\]

Por ejemplo, con un precio original de **$12.990** y uno de oferta de **$9.990**:

```text
Precio original:  $12.990
Precio de oferta: $ 9.990
Diferencia:       $ 3.000
Descuento:        ≈ 23,09 %
```

Si se redondea al entero más cercano, la cifra mostrada sería **23 %**.

**Importante:** el cálculo y el redondeo anteriores son ilustrativos. La documentación proporcionada no acredita por sí sola si el porcentaje se entrega calculado desde el Backend, con qué nombre de propiedad, o si lo calcula la aplicación consumidora. El contrato efectivo debe verificarse en Swagger y en los DTOs de salida.

---

## 7. Flujo de consulta

El flujo funcional puede resumirse así:

1. Frontend o Mobile solicita `GET /products/offers`.
2. `ProductsController` recibe la solicitud y delega su procesamiento.
3. `ProductsService` consulta el catálogo persistido mediante TypeORM.
4. El servicio selecciona los productos que cumplen los criterios de oferta vigentes.
5. El Backend construye la respuesta según el contrato de la operación.
6. La aplicación consumidora utiliza los resultados para representar el carrusel.

```mermaid
sequenceDiagram
    participant Cliente as Frontend / Mobile
    participant Controller as ProductsController
    participant Service as ProductsService
    participant DB as PostgreSQL
    Cliente->>Controller: GET /products/offers
    Controller->>Service: Consultar ofertas
    Service->>DB: Consulta mediante TypeORM
    DB-->>Service: Productos correspondientes
    Service-->>Controller: Datos de respuesta
    Controller-->>Cliente: Respuesta HTTP
```

---

## 8. Ejemplo de solicitud y respuesta

### Solicitud

```http
GET /products/offers
```

Una operación exitosa se consulta habitualmente con **HTTP 200 OK**. Si no existen ofertas disponibles, la aplicación debe contemplar un estado vacío.

El siguiente objeto es **un ejemplo conceptual de presentación**, no una transcripción del JSON devuelto por el endpoint:

```json
{
  "id": 1,
  "name": "Polera de algodón",
  "price": 12990,
  "offerPrice": 9990
}
```

Los nombres, campos adicionales y estructura de envoltura de la respuesta real deben obtenerse de la especificación OpenAPI. No se deben reutilizar campos antiguos como `marca`, `precioOriginal`, `precioDescuento` o `imagenUrl` sin confirmar que pertenecen al contrato vigente.

---

## 9. Ausencia de ofertas

La ausencia de productos que cumplan los criterios de oferta **no implica por sí misma un error de negocio**. Frontend y Mobile deben poder representar un carrusel vacío, ocultarlo o mostrar un mensaje alternativo según sus decisiones de interfaz.

No se fija aquí que la respuesta literal sea `[]`, porque el contrato de catálogo podría utilizar una estructura paginada o un objeto contenedor. El comportamiento exacto debe comprobarse en Swagger o mediante una prueba del endpoint.

---

## 10. Validaciones y reglas relacionadas

Las ofertas forman parte del catálogo y se relacionan con otras reglas implementadas en BuenOrigen:

- **Precio y vigencia:** el modelo considera precio general, precio de oferta y fechas.
- **Estado de producto:** las consultas públicas aplican las condiciones de visibilidad definidas por el servicio.
- **Stock:** las compras verifican la disponibilidad real; visualizar una oferta no reserva unidades.
- **Checkout:** la confirmación de una compra vuelve a validar precios, disponibilidad y condiciones aplicables.
- **Persistencia:** la información se obtiene de PostgreSQL y no de arreglos en memoria.
- **Autorización:** la consulta pública es diferente de las operaciones de creación y modificación de productos, reservadas a los roles habilitados.

La visualización de una oferta no equivale a confirmar el precio final de una compra futura: las condiciones pueden variar entre la consulta del catálogo y el checkout.

Consultar [[Carrito de Compras]], [[Mis Compras]] y [[Servicios de la API]].

---

## 11. Pruebas funcionales

Desde el entorno local puede consultarse la operación con:

```bash
curl -i http://localhost:3000/products/offers
```

La validación de la funcionalidad puede considerar los siguientes escenarios:

| Escenario | Aspecto por comprobar |
|---|---|
| Producto con oferta vigente | El producto aparece en la respuesta cuando cumple las reglas de visibilidad. |
| Producto sin precio de oferta | No se presenta como oferta. |
| Oferta todavía no iniciada | No se considera vigente cuando el período lo impide. |
| Oferta vencida | No se considera vigente una vez finalizado el período correspondiente. |
| Sin ofertas disponibles | Se obtiene un resultado vacío conforme al contrato del endpoint. |
| Precio o stock modificados | La respuesta refleja el estado persistido del catálogo. |

Esta tabla establece **casos de verificación**, no afirma que todos hayan sido ejecutados individualmente en esta revisión.

---

## 12. Swagger y documentación técnica

La operación forma parte de la documentación OpenAPI generada por NestJS mediante `@nestjs/swagger`. Allí pueden consultarse la ruta, la estructura de respuesta y los parámetros que admita la implementación.

| Documento | Información |
|---|---|
| [[Endpoints]] | Inventario de rutas y niveles de acceso. |
| [[DTOs]] | Contratos de entrada, salida y consulta. |
| [[OpenAPI y Swagger]] | Uso de la interfaz y documentación OpenAPI. |
| [[Modelo de Datos]] | Atributos relacionales del catálogo y las ofertas. |
| [[Servicios de la API]] | Reglas y procesamiento del dominio Productos. |

**Código fuente:** [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/products/products.controller.ts) · [Módulo de productos](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/products)

---

## 13. Relación con la página de inicio

```mermaid
flowchart LR
    A["Página de inicio"] --> B["Carrusel de ofertas"]
    B --> C["GET /products/offers"]
    C --> D["ProductsController"]
    D --> E["ProductsService"]
    E --> F[("PostgreSQL")]
```

La ubicación, el diseño y el comportamiento del carrusel son decisiones de Frontend y Mobile. El Backend ofrece el recurso para que ambas aplicaciones utilicen información coherente del catálogo.

---

## Documentación relacionada

- [[Endpoints]]
- [[DTOs]]
- [[Servicios de la API]]
- [[OpenAPI y Swagger]]
- [[Módulos y Dominios]]
- [[Modelo de Datos]]
- [[Búsqueda de Productos]]
- [[Carrito de Compras]]

