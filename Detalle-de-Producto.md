# Detalle de Producto

## Introducción

La funcionalidad **Detalle de Producto** permite que Frontend y Mobile consulten la información ampliada de un producto de **BuenOrigen** seleccionado desde el catálogo, la página de inicio, favoritos u otras secciones de la plataforma.

En el Hito 3, el Backend utiliza **NestJS, TypeORM y PostgreSQL** para obtener los datos persistidos del producto y construir el contrato de respuesta. La presentación visual y las interacciones de la ficha corresponden a Frontend y Mobile.

---

## 1. Objetivo y estado

**Estado: implementado en Backend.**

Proporcionar la información necesaria para presentar la ficha de un producto, manteniendo separadas la consulta de datos, las reglas de negocio y las operaciones que modifican el carrito o generan pedidos.

```mermaid
flowchart LR
    A["Frontend / Mobile"] -->|"GET /products/:productId"| B["ProductsController"]
    B --> C["ProductsService"]
    C --> D["TypeORM"]
    D --> E[("PostgreSQL")]
    C --> F["ProductDetailDto"]
    F --> A
```

La implementación pertenece al módulo `ProductsModule` y utiliza `ProductsController` y `ProductsService`.

---

## 2. Responsabilidades del Backend

- Recibir el identificador del producto mediante un parámetro de ruta.
- Validar el formato del identificador antes de realizar la consulta.
- Consultar PostgreSQL mediante los componentes de persistencia de TypeORM.
- Obtener la información general del producto y sus datos relacionados que correspondan al contrato de detalle.
- Construir la respuesta utilizando los DTOs y las transformaciones implementadas en el dominio de productos.
- Informar cuando el producto solicitado no exista o no pueda consultarse conforme a las reglas de acceso del servicio.
- Mantener la operación como una consulta, sin modificar stock, carrito ni pedidos.

---

## 3. Contrato de API

### Endpoint

```http
GET /products/:productId
```

**Acceso:** público; no requiere JWT para consultar la ficha pública de un producto.

**Ejemplo:**

```http
GET /products/25
```

| Elemento | Descripción |
|---|---|
| Método | `GET` |
| Ruta | `/products/:productId` |
| Parámetro de ruta | `productId` |
| Tipo esperado | Identificador entero del producto |
| Body | No requiere |
| Consulta | No requiere parámetros de búsqueda |
| Contrato de respuesta | `ProductDetailDto` |

La referencia general de esta operación se encuentra en [[Endpoints]] y sus contratos se documentan en [[DTOs]] y [[OpenAPI y Swagger]].

---

## 4. Identificador y validación

El identificador llega en la URL como texto y debe validarse antes de utilizarlo para consultar la base de datos.

```http
GET /products/25
```

Un identificador numérico válido permite continuar con la búsqueda del registro. En cambio, un valor con formato incorrecto, como:

```http
GET /products/abc
```

puede producir una respuesta `400 Bad Request` mediante las validaciones de parámetros de NestJS.

Cuando el identificador tiene un formato válido, pero el producto no existe, la consulta debe responder `404 Not Found` conforme al tratamiento de recursos inexistentes.

```mermaid
flowchart TD
    A["GET /products/:productId"] --> B{"¿Identificador válido?"}
    B -->|No| C["400 Bad Request"]
    B -->|Sí| D["Consultar producto en PostgreSQL"]
    D --> E{"¿Producto consultable?"}
    E -->|No| F["404 Not Found"]
    E -->|Sí| G["Construir ProductDetailDto"]
    G --> H["200 OK"]
```

Las condiciones precisas de acceso y visibilidad del producto son responsabilidad del servicio; el diagrama resume el flujo funcional y no sustituye el código del controller.

---

## 5. Información que representa el modelo

El producto se almacena en la tabla `products`, con relaciones hacia el productor, la categoría, las imágenes, los atributos de sustentabilidad y los detalles especializados.

| Entidad o tabla | Información que aporta |
|---|---|
| `products` | Identificador, nombre, descripción, precio, oferta, stock, estado y CO₂ evitado. |
| `categories` | Categoría a la que pertenece el producto. |
| `producers` | Productor o emprendimiento asociado. |
| `product_images` y `files` | Imágenes y referencias a archivos del producto. |
| `sustainability_attributes` | Atributos sustentables vinculados al producto. |
| Tablas de detalle especializado | Características particulares según la categoría. |

La respuesta HTTP no tiene por qué exponer todas las columnas ni todas las relaciones de PostgreSQL. El Backend selecciona y transforma los datos de acuerdo con el contrato del endpoint.

Consultar [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## 6. DTO de respuesta

El contrato de detalle documentado para el Hito 3 es **`ProductDetailDto`**, que extiende `ProductSummaryDto` y agrega información específica.

Entre sus propiedades documentadas se encuentran:

| Propiedad | Propósito |
|---|---|
| Campos heredados de `ProductSummaryDto` | Información resumida del producto utilizada en el catálogo. |
| `description` | Descripción ampliada del producto. |
| `categoryName` | Nombre de la categoría. |
| `imageFileIds` | Identificadores de archivos de imágenes asociados. |
| `details` | Objeto de características especializadas o `null`, según corresponda. |

Fragmento representativo del contrato:

```typescript
export class ProductDetailDto extends ProductSummaryDto {
  description: string;
  categoryName: string;
  imageFileIds: string[];
  details: Record<string, string | number | null> | null;
}
```

Este fragmento ilustra las propiedades adicionales conocidas, no reemplaza el archivo completo del DTO ni reproduce los decoradores Swagger.

**Importante:** el contrato del Hito 2, `ProductoDetalleDto`, con propiedades en español como `nombre`, `imagenes`, `colores` o `tallas`, no corresponde a la estructura actual y no debe utilizarse como referencia de integración.

---

## 7. Detalles especializados de productos

BuenOrigen separa los atributos generales de cada producto de sus características específicas mediante ocho tablas especializadas.

| Categoría | Tabla de detalles |
|---|---|
| Alimentos | `food_details` |
| Cuidado personal | `personal_care_details` |
| Huerto y jardín | `garden_details` |
| Limpieza del hogar | `home_cleaning_details` |
| Aromas y bienestar | `wellness_details` |
| Ropa y accesorios | `clothing_details` |
| Mascotas | `pet_details` |
| Decoración y artesanía | `craft_details` |

El atributo `details` del contrato permite presentar las características que correspondan al tipo de producto. Por ejemplo, un producto de ropa puede incluir `size`, `color` y `material`, mientras que un alimento puede incluir ingredientes o alérgenos.

La correspondencia entre la categoría y su tabla especializada se administra mediante las reglas de negocio de la aplicación.

### Colores, tallas y variantes

A diferencia del modelo anterior, **no se documentan arreglos independientes de colores y tallas como variantes de inventario**. En el modelamiento aprobado para el Hito 3, cada combinación de talla y color que se comercializa se representa como **un producto independiente**, con su propia identificación y stock.

Por ejemplo, una polera verde talla M y una polera negra talla L pueden registrarse como productos diferentes. El Backend no debe asumir que seleccionar otro color o talla modifica automáticamente el inventario del mismo registro.

---

## 8. Imágenes del producto

Las imágenes se administran mediante `product_images` y `files`. PostgreSQL almacena sus metadatos y relaciones, mientras que el contenido físico se conserva en el directorio configurado por `BASE_ARCHIVOS`.

El DTO de detalle documenta `imageFileIds`, que permite identificar los archivos asociados. La aplicación también dispone de mecanismos de acceso a archivos y rutas públicas de imágenes, según su clasificación y visibilidad.

```http
GET /files/:fileId
GET /files/:fileId/content
```

Los identificadores deben corresponder a archivos existentes. Las URL exactas de presentación dependen de cómo el cliente utilice el contrato y los recursos de archivos disponibles.

Consultar [[Endpoints]] y [[Componentes Transversales]].

---

## 9. Precio, ofertas y disponibilidad

Los productos cuentan con un precio base, información opcional de oferta, stock y estado de actividad.

Las ofertas se representan mediante campos del modelo como `offer_price`, `offer_start_at` y `offer_end_at`. Su vigencia depende de las reglas de negocio aplicadas por el Backend; la sola existencia de un precio de oferta no basta para describir todas las condiciones temporales.

El stock se almacena en PostgreSQL y se comprueba en las operaciones que lo requieren, especialmente al confirmar la compra. **Consultar el detalle no reserva ni descuenta unidades.**

La forma exacta en que el DTO comunica precio efectivo y disponibilidad debe comprobarse en el contrato publicado en Swagger; no se reproducen aquí campos de salida no confirmados.

Consultar [[Carrusel de Ofertas]] y [[Carrito de Compras]].

---

## 10. Integración con el carrito de compras

El carrito **sí se encuentra implementado en el Hito 3**. Desde una ficha de producto, Frontend o Mobile puede iniciar una operación de incorporación de productos al carrito de un cliente autenticado.

```http
POST /customers/:customerId/cart/items
```

La operación de consulta del detalle y la incorporación al carrito tienen responsabilidades diferentes:

| Operación | Efecto |
|---|---|
| `GET /products/:productId` | Consultar la información de un producto. |
| `POST /customers/:customerId/cart/items` | Solicitar la incorporación de un producto al carrito del cliente. |
| `POST /customers/:customerId/checkout` | Confirmar una compra según las validaciones y reglas del checkout. |

El Backend valida la propiedad del carrito y las restricciones aplicables sobre productos, cantidades y disponibilidad. La selección visual de cantidad corresponde al cliente, pero sus límites se validan en el Backend.

La regla documentada para los ítems de carrito permite entre **una y tres unidades por producto**.

Consultar [[Carrito de Compras]], [[Servicios de la API]] y [[Autenticación]].

---

## 11. Funcionalidades relacionadas con la ficha

La interfaz puede combinar el detalle principal con consultas adicionales. Estas rutas corresponden a responsabilidades independientes del dominio de productos.

| Funcionalidad | Endpoint | Página |
|---|---|---|
| Detalle principal | `GET /products/:productId` | [[Detalle de Producto]] |
| Huella Verde | `GET /products/:productId/green-footprint` | [[Huella Verde del Producto]] |
| Valoraciones | `GET /products/:productId/reviews` | [[Valoraciones de Producto]] |
| Productos relacionados | `GET /products/:productId/related` | [[Productos Relacionados]] |

```mermaid
flowchart TD
    A["Ficha de producto en Frontend / Mobile"]
    A --> B["GET /products/:productId"]
    A --> C["GET /products/:productId/green-footprint"]
    A --> D["GET /products/:productId/reviews"]
    A --> E["GET /products/:productId/related"]
    A --> F["POST /customers/:customerId/cart/items"]
    F --> G["Requiere JWT y autorización del cliente"]
```

Este diagrama representa una **posible integración de la interfaz**. No afirma que Frontend y Mobile hayan implementado todas estas llamadas de forma idéntica.

---

## 12. Ejemplos de consulta

### Consulta válida

```bash
curl -i http://localhost:3000/products/25
```

**Resultado esperado:** `200 OK`, si el producto existe y es consultable.

### Identificador inválido

```bash
curl -i http://localhost:3000/products/abc
```

**Resultado esperado:** `400 Bad Request`, conforme a la validación del identificador.

### Producto inexistente

```bash
curl -i http://localhost:3000/products/999999
```

**Resultado esperado:** `404 Not Found`, cuando ese identificador no corresponde a un producto consultable.

Los valores de identificación son ejemplos y deben ajustarse a los registros existentes en la base de datos utilizada.

Para conocer los nombres y tipos exactos de las propiedades del JSON de respuesta, consultar la operación en Swagger:

```text
http://localhost:3000/api
```

---

## 13. Respuestas HTTP

| Código | Situación |
|---|---|
| `200 OK` | El detalle se consulta correctamente. |
| `400 Bad Request` | El identificador o los parámetros recibidos no cumplen la validación. |
| `404 Not Found` | El producto solicitado no existe o no está disponible para la consulta correspondiente. |

Los códigos y estructuras de error definitivos se encuentran documentados en [[OpenAPI y Swagger]].

---

## 14. Consulta sin efectos secundarios

La operación `GET` se utiliza para recuperar información. Por sí sola, no debe:

- Descontar stock.
- Incorporar artículos al carrito.
- Crear pedidos.
- Registrar pagos.
- Registrar devoluciones.
- Modificar los atributos persistidos del producto.

Estas acciones pertenecen a operaciones específicas de los dominios correspondientes y requieren las validaciones de seguridad, integridad y negocio que correspondan.

---

## 15. Documentación relacionada

- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Módulos y Dominios]]
- [[Servicios de la API]]
- [[Carrusel de Ofertas]]
- [[Carrito de Compras]]
- [[Huella Verde del Producto]]
- [[Valoraciones de Producto]]
- [[Productos Relacionados]]

## Código fuente

- [ProductsController](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.controller.ts)
- [ProductsService](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/products/products.service.ts)
- [ProductDetailDto](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/dto/product-detail.dto.ts)
- [Entidades TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/models)
