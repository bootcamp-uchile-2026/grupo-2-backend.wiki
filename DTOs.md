# DTOs

## Introducción

Los Data Transfer Objects (DTOs) definen los contratos de datos utilizados en las solicitudes y respuestas de BuenOrigen Backend.

Permiten establecer qué información recibe y entrega la API, incorporar validaciones de entrada y mantener una separación entre los contratos de comunicación y las entidades TypeORM utilizadas para la persistencia en PostgreSQL.

Los DTOs utilizan nombres de clases y propiedades en inglés, manteniendo contratos consistentes para Frontend y Mobile.

---

## 1. Organización

| Directorio | Responsabilidad |
|---|---|
| `src/dto/` | Contratos de entrada, salida y parámetros de consulta de la API. |
| `src/models/` | Entidades TypeORM asociadas al modelo de datos relacional. |
| `src/common/pipes/` | Validaciones personalizadas de entrada. |

Los controllers utilizan los DTOs para definir los contratos de las operaciones HTTP, mientras que los services utilizan sus atributos para ejecutar las reglas de negocio correspondientes.

---

## 2. Tipos de DTOs

### DTOs de entrada

Definen la información requerida para crear recursos, actualizar registros o ejecutar operaciones de negocio.

| DTO | Propósito |
|---|---|
| `LoginDto` | Credenciales de autenticación. |
| `CreateCustomerDto` | Registro de clientes. |
| `CreateProducerDto` | Registro de productores. |
| `CreateProductDto` | Creación de productos. |
| `UpdateProductDto` | Actualización de productos. |
| `CreateAddressDto` | Registro de direcciones. |
| `AddCartItemDto` | Incorporación de productos al carrito. |
| `CreateOrderDto` | Confirmación de compras. |
| `CreateReturnDto` | Solicitud de devoluciones. |
| `CreateReviewDto` | Registro de valoraciones. |
| `CreateArticleDto` | Creación de artículos. |
| `UpdateOrderStatusDto` | Actualización del estado de pedidos. |

### DTOs de salida

Definen la estructura de los datos entregados como respuesta por los servicios de la API.

| DTO | Propósito |
|---|---|
| `LoginResponseDto` | Respuesta de autenticación. |
| `CustomerResponseDto` | Información de clientes. |
| `ProducerSummaryDto` | Resumen público de productores. |
| `ProducerProfileDto` | Información privada del perfil del productor. |
| `ProductSummaryDto` | Resumen de productos. |
| `ProductDetailDto` | Detalle de productos. |
| `ManagedProductDto` | Información de productos para administración. |
| `CartResponseDto` | Información del carrito. |
| `CheckoutPreviewResponseDto` | Vista previa de una compra. |
| `OrderResponseDto` | Información de pedidos. |
| `ReturnResponseDto` | Información de devoluciones. |
| `CustomerGreenFootprintDto` | Huella Verde del cliente. |
| `GreenPointMovementDto` | Movimientos de Puntos Verdes. |
| `ProducerStatisticsDto` | Estadísticas del productor. |
| `OrderStatisticsDto` | Estadísticas generales de pedidos. |
| `ArticleDetailDto` | Detalle de artículos. |
| `FileResponseDto` | Metadatos de archivos. |

### DTOs de consulta

Definen los parámetros utilizados para filtrar, paginar y ordenar los resultados de las consultas.

| DTO | Propósito |
|---|---|
| `PaginationDto` | Parámetros generales de paginación y ordenamiento. |
| `ProductQueryDto` | Filtros generales y especializados del catálogo. |
| `BestSellingProductsQueryDto` | Consulta de productos más vendidos. |
| `NewProductsQueryDto` | Consulta de productos nuevos. |
| `OrderQueryDto` | Consulta y filtrado de pedidos. |
| `ReturnQueryDto` | Consulta y filtrado de devoluciones. |
| `StatisticsQueryDto` | Parámetros de consultas estadísticas. |

Las tablas anteriores presentan ejemplos representativos de los DTOs implementados. El inventario completo se encuentra disponible en el código fuente.

---

## 3. Validación de entrada

BuenOrigen utiliza `class-validator` para declarar las restricciones que deben cumplir los datos recibidos por la API.

### Decoradores de validación

| Decorador | Propósito |
|---|---|
| `@IsString()` | Validar cadenas de texto. |
| `@IsEmail()` | Validar el formato de un correo electrónico. |
| `@IsNotEmpty()` | Rechazar valores vacíos. |
| `@IsInt()` | Validar números enteros. |
| `@IsNumber()` | Validar valores numéricos. |
| `@IsBoolean()` | Validar valores booleanos. |
| `@IsOptional()` | Permitir la ausencia del atributo u omitir sus validaciones cuando es null o undefined. |
| `@Min()` | Establecer un valor numérico mínimo. |
| `@Max()` | Establecer un valor numérico máximo. |
| `@MinLength()` | Establecer una longitud mínima. |
| `@MaxLength()` | Establecer una longitud máxima. |
| `@IsIn()` | Restringir los valores permitidos. |
| `@Equals()` | Exigir un valor específico. |
| `@IsArray()` | Validar arreglos. |
| `@ArrayUnique()` | Evitar elementos duplicados en un arreglo. |
| `@IsObject()` | Validar objetos. |
| `@ValidateNested()` | Validar objetos anidados. |

### Ejemplo: LoginDto

```typescript
import { ApiProperty } from '@nestjs/swagger';
import { IsEmail, IsNotEmpty, IsString } from 'class-validator';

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

Este DTO establece el contrato de entrada utilizado por el endpoint:

```http
POST /auth/login
```

La validación del DTO comprueba el formato de las credenciales recibidas. La comprobación de las credenciales y la generación del token JWT corresponden a `AuthService`.

### Validación global

La aplicación utiliza `ValidationPipe` configurado globalmente en `main.ts`.

```typescript
app.useGlobalPipes(
    new ValidationPipe({
        whitelist: true,
        forbidNonWhitelisted: true,
        transform: true,
    }),
);
```

Esta configuración permite validar y transformar las solicitudes, además de rechazar atributos no contemplados por las validaciones del DTO.

Consultar [[Componentes Transversales]].

---

## 4. Validaciones asociadas a reglas de negocio

Los DTOs también incorporan restricciones relacionadas con determinadas condiciones del negocio.

### Ejemplo: precio y stock de productos

Fragmento de `CreateProductDto`:

```typescript
@ApiProperty({ example: 6990 })
@IsInt()
@Min(1)
@Max(2147483647)
price: number;

@ApiProperty({ example: 20 })
@IsInt()
@Min(0)
@Max(2147483647)
stock: number;
```

Estas validaciones establecen que el precio debe ser un número entero positivo y que el stock no puede ser negativo.

### Ejemplo: aceptación de la política de privacidad

Fragmento de `CreateCustomerDto`:

```typescript
@ApiProperty({
  example: true,
  description: 'Aceptación de la política de privacidad.',
})
@IsBoolean()
@Equals(true, {
  message: 'Debe aceptar la política de privacidad.',
})
privacyAccepted: boolean;
```

Las validaciones que requieren consultar información persistida, como la unicidad del correo electrónico, la existencia de una categoría o la disponibilidad de stock durante una compra, se complementan mediante pipes personalizados, services y restricciones de PostgreSQL.

---

## 5. Transformación de datos

La aplicación utiliza `class-transformer` para transformar determinados valores recibidos por la API.

| Decorador | Propósito |
|---|---|
| `@Type()` | Transformar valores al tipo especificado. |
| `@Transform()` | Aplicar una transformación personalizada. |

### Ejemplo: paginación

Fragmento de `PaginationDto`:

```typescript
@ApiPropertyOptional({
    description: 'Cantidad de registros por página',
    default: 20,
    example: 20,
})
@IsOptional()
@Type(() => Number)
@IsInt()
@Min(1)
@Max(100)
size: number = 20;
```

El decorador `@Type(() => Number)` transforma el parámetro recibido en un valor numérico, permitiendo ejecutar posteriormente sus validaciones.

### Parámetros generales de paginación

| Parámetro | Valor predeterminado | Restricción |
|---|---|---|
| `page` | 0 | Número entero mayor o igual a cero. |
| `size` | 20 | Número entero entre 1 y 100. |
| `sortBy` | id | Cadena de texto. |
| `sortDirection` | ASC | ASC o DESC. |

La paginación utiliza un índice inicial de cero.

Los DTOs específicos pueden extender o modificar los valores predeterminados de acuerdo con las necesidades de cada consulta.

---

## 6. Validación de objetos anidados y arreglos

La creación de productos contempla estructuras de datos que contienen arreglos y objetos anidados.

### Atributos de sustentabilidad

Fragmento de `CreateProductDto`:

```typescript
@ApiPropertyOptional({
    type: [Number],
    example: [11, 12],
})
@IsOptional()
@IsArray()
@ArrayUnique()
@IsInt({ each: true })
@Min(1, { each: true })
sustainabilityAttributeIds?: number[];
```

Esta configuración valida que los identificadores recibidos correspondan a números enteros positivos y que no se encuentren duplicados dentro del arreglo.

### Detalles especializados

Fragmento de `CreateProductDto`:

```typescript
@ApiPropertyOptional({
    type: ProductSpecializedDetailsDto,
})
@IsOptional()
@IsObject()
@ValidateNested()
@Type(() => ProductSpecializedDetailsDto)
details?: ProductSpecializedDetailsDto;
```

La combinación de `@ValidateNested()` y `@Type()` permite transformar y validar los atributos del objeto anidado.

La correspondencia entre los detalles especializados y la categoría del producto se controla mediante las reglas de negocio de los servicios.

Consultar [[Modelo de Datos]].

---

## 7. Reutilización de DTOs mediante herencia

La aplicación utiliza herencia para reutilizar atributos y contratos comunes.

| DTO base | DTO derivado | Propósito |
|---|---|---|
| `PaginationDto` | `ProductQueryDto` | Incorporar filtros del catálogo a la paginación general. |
| `PaginationDto` | `NewProductsQueryDto` | Especializar la consulta de productos nuevos. |
| `ProductSummaryDto` | `ProductDetailDto` | Incorporar información adicional al resumen de productos. |

### Ejemplo: ProductDetailDto

```typescript
import { ApiProperty } from '@nestjs/swagger';
import { ProductSummaryDto } from './product-summary.dto';

export class ProductDetailDto extends ProductSummaryDto {

  @ApiProperty({
    example: 'Producto elaborado artesanalmente.',
  })
  description: string;

  @ApiProperty({
    example: 'Alimentos',
  })
  categoryName: string;

  @ApiProperty({
    type: [String],
    description: 'Identificadores de archivos de imágenes',
    example: [],
  })
  imageFileIds: string[];

  @ApiProperty({
    type: Object,
    nullable: true,
    example: {
      size: 'L',
      color: 'Verde',
      material: 'Algodón',
    },
    description: 'Características específicas de la categoría',
  })
  details: Record<string, string | number | null> | null;
}
```

La herencia permite reutilizar los atributos generales definidos en `ProductSummaryDto`, incorporando información específica para el detalle de productos.

---

## 8. Entidades TypeORM y DTOs

Las entidades TypeORM y los DTOs cumplen responsabilidades diferentes.

| Componente | Responsabilidad |
|---|---|
| Entidad TypeORM | Representar la estructura persistida y sus relaciones con PostgreSQL. |
| DTO de entrada | Definir y validar los datos recibidos por la API. |
| DTO de salida | Definir los datos entregados como respuesta. |
| DTO de consulta | Definir parámetros de filtrado, paginación y ordenamiento. |
| Service | Ejecutar las reglas de negocio y transformar la información según los contratos correspondientes. |

```mermaid
flowchart LR
    A["Frontend / Mobile"] -->|Solicitud| B["DTO de entrada"]
    B --> C["ValidationPipe"]
    C --> D["Controller"]
    D --> E["Service"]
    E --> F["Repository / TypeORM"]
    F --> G[("PostgreSQL")]
    G --> F
    F --> E
    E --> H["DTO de salida"]
    H -->|Respuesta| A
```

La separación entre entidades y DTOs permite controlar los atributos expuestos por la API y evitar la exposición de información interna, como los hashes de contraseñas.

Los DTOs de salida definen los contratos de respuesta, pero no filtran automáticamente las propiedades retornadas por los servicios. La construcción de las respuestas debe respetar dichos contratos.

---

## 9. Integración con OpenAPI y Swagger

Los DTOs incorporan decoradores proporcionados por `@nestjs/swagger` para documentar los contratos de la API.

| Decorador | Propósito |
|---|---|
| `@ApiProperty()` | Documentar una propiedad del contrato. |
| `@ApiPropertyOptional()` | Documentar una propiedad opcional. |

Estos decoradores permiten especificar descripciones, ejemplos, tipos, valores predeterminados, arreglos y propiedades que admiten valores nulos.

### Consideraciones

- Los decoradores de Swagger documentan los contratos, pero no ejecutan por sí mismos las validaciones.
- Las restricciones de entrada se ejecutan mediante `class-validator` y los pipes correspondientes.
- Una propiedad opcional no es necesariamente equivalente a una propiedad que admite valores nulos.
- Los DTOs representan contratos de comunicación independientes de la estructura física de PostgreSQL.
- Los contratos completos de cada operación se encuentran disponibles mediante Swagger.

Consultar [[OpenAPI y Swagger]].

---

## Documentación relacionada

- [[Endpoints]]
- [[OpenAPI y Swagger]]
- [[Servicios de la API]]
- [[Componentes Transversales]]
- [[Modelo de Datos]]

## Código fuente

- [DTOs](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/dto)
- [Entidades TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/models)