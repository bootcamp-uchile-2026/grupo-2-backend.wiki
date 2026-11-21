# Migraciones y Datos de Prueba

## Introducción

Durante el Hito 3, BuenOrigen Backend incorpora migraciones de TypeORM para administrar la estructura de PostgreSQL y realizar la carga inicial de datos de prueba.

Las migraciones permiten preparar la base de datos de manera reproducible, evitando la ejecución manual de scripts SQL independientes y manteniendo un historial de las modificaciones realizadas sobre el esquema.

---

## 1. Configuración de TypeORM

La configuración de las migraciones se encuentra en el archivo `src/typeorm.config.ts`.

```typescript
import { DataSource } from 'typeorm';
import 'dotenv/config';

const isProduction = process.env.NODE_ENV === 'production';

export default new DataSource({
    type: 'postgres',
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),
    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_DATABASE,
    entities: [isProduction ? 'dist/**/*.entity.js' : 'src/**/*.entity.ts'],
    migrations: [isProduction ? 'dist/database/migrations/*.js' : 'src/database/migrations/*.ts'],
    synchronize: false,
});
```

Las entidades se encuentran en el directorio `src/models/`, mientras que las migraciones se almacenan en `src/database/migrations/`.

La configuración utiliza variables de entorno para establecer la conexión con PostgreSQL, evitando incorporar las credenciales directamente en el código fuente. Según `NODE_ENV`, carga las entidades y migraciones TypeScript desde `src/` o los archivos JavaScript compilados desde `dist/`.

### Variables de entorno

| Variable | Descripción |
|---|---|
| `DB_HOST` | Servidor de base de datos. |
| `DB_PORT` | Puerto de conexión. |
| `DB_USERNAME` | Usuario de PostgreSQL. |
| `DB_PASSWORD` | Contraseña de PostgreSQL. |
| `DB_DATABASE` | Nombre de la base de datos. |
| `NODE_ENV` | Entorno de ejecución de la aplicación. |

### Sincronización automática

La propiedad `synchronize` se encuentra desactivada mediante `synchronize: false`.

La estructura de PostgreSQL se administra mediante migraciones explícitas de TypeORM.

---

## 2. Organización de las migraciones

El proyecto cuenta con 11 migraciones, distribuidas en dos grupos:

| Grupo | Cantidad | Propósito |
|---|---:|---|
| Migraciones de estructura | 7 | Creación y modificación de tablas, relaciones, tipos ENUM, restricciones e índices. |
| Migraciones de datos | 4 | Incorporación de registros iniciales para pruebas de la aplicación. |
| Total | 11 | Inicialización y evolución del modelo de datos. |

Las migraciones se ejecutan en orden cronológico, de acuerdo con sus identificadores temporales.

Las seis primeras migraciones crean la estructura inicial del modelo. Posteriormente se incorporan los datos de prueba y se ejecuta la migración correspondiente a las imágenes de categorías.

```mermaid
flowchart TD
    A["Base de datos PostgreSQL"] --> B["CreateUsersAndFiles"]
    B --> C["CreateProductCatalog"]
    C --> D["CreateCartsAndAddresses"]
    D --> E["CreateOrdersAndReturns"]
    E --> F["CreateCustomerInteractions"]
    F --> G["CreateArticles"]
    G --> H["InsertUsersAndMasterData"]
    H --> I["InsertProductCatalog"]
    I --> J["InsertCartsOrdersAndReturns"]
    J --> K["InsertCustomerInteractionsAndArticles"]
    K --> L["AddCategoryImage"]
    L --> M["Esquema actualizado"]
```

El diagrama representa el orden de ejecución de las migraciones disponibles en el repositorio.

---

## 3. Migraciones de estructura

### 3.1. CreateUsersAndFiles

Crea las estructuras relacionadas con la identificación de usuarios, perfiles y metadatos de archivos.

Tablas:

- `files`
- `users`
- `customers`
- `producers`

### 3.2. CreateProductCatalog

Crea las estructuras relacionadas con el catálogo de productos y sus características generales y específicas.

Tablas:

- `categories`
- `products`
- `product_images`
- `sustainability_attributes`
- `product_sustainability_attributes`
- `food_details`
- `personal_care_details`
- `garden_details`
- `home_cleaning_details`
- `wellness_details`
- `clothing_details`
- `pet_details`
- `craft_details`

### 3.3. CreateCartsAndAddresses

Crea las estructuras relacionadas con los carritos de compras y las direcciones de despacho.

Tablas:

- `carts`
- `cart_items`
- `addresses`

### 3.4. CreateOrdersAndReturns

Crea las estructuras relacionadas con pedidos, detalles de compra y devoluciones.

Tablas:

- `orders`
- `order_items`
- `returns`
- `return_items`

### 3.5. CreateCustomerInteractions

Crea las estructuras relacionadas con las interacciones de los clientes y los movimientos de Puntos Verdes.

Tablas:

- `reviews`
- `favorites`
- `green_point_movements`

### 3.6. CreateArticles

Crea la estructura correspondiente al contenido editorial del blog.

Tabla:

- `articles`

### 3.7. AddCategoryImage

Modifica la tabla `categories` para incorporar una imagen representativa de cada categoría.

La migración agrega los siguientes elementos:

| Elemento | Configuración |
|---|---|
| Tabla modificada | `categories` |
| Columna | `image_file_id` |
| Tipo de dato | UUID |
| Nulabilidad | Admite NULL |
| Clave foránea | `fk_categories_image_file` |
| Tabla referenciada | `files` |
| Columna referenciada | `id` |
| ON DELETE | RESTRICT |
| ON UPDATE | NO ACTION |

Esta migración permite asociar imágenes a las categorías existentes sin requerir la creación de una tabla adicional.

La incorporación de la columna no exige que las categorías dispongan inicialmente de una imagen.

### Resultado de las migraciones de estructura

| Elemento | Cantidad |
|---|---:|
| Tablas del negocio | 28 |
| Columnas | 204 |
| Claves primarias | 28 |
| Claves foráneas | 42 |
| Restricciones UNIQUE | 14 |
| Índices | 45 |
| Tipos ENUM | 7 |

La tabla de control de migraciones administrada por TypeORM no se incluye en las 28 tablas del negocio.

Las características y restricciones del esquema se documentan en [[Modelo de Datos]] y [[Diagrama Entidad Relación]].

---

## 4. Migraciones de datos de prueba

Las migraciones de datos permiten disponer de información inicial para verificar los servicios de BuenOrigen y facilitar la integración con las aplicaciones Frontend y Mobile.

### 4.1. InsertUsersAndMasterData

Incorpora:

- Usuario administrador.
- Usuarios y perfiles de productores.
- Usuarios y perfiles de clientes.
- Categorías de productos.
- Atributos de sustentabilidad.

Las contraseñas de los usuarios de prueba se almacenan mediante hashes Argon2id.

### 4.2. InsertProductCatalog

Incorpora:

- Productos asociados a las ocho categorías.
- Detalles especializados según la categoría.
- Asociaciones entre productos y atributos de sustentabilidad.
- Productos con diferentes condiciones de oferta.
- Productos con diferentes cantidades de stock.
- Productos sin stock.

### 4.3. InsertCartsOrdersAndReturns

Incorpora:

- Carritos de clientes.
- Productos asociados a los carritos.
- Direcciones de despacho.
- Pedidos y detalles de pedidos.
- Pedidos en distintos estados.
- Solicitudes y detalles de devoluciones.

### 4.4. InsertCustomerInteractionsAndArticles

Incorpora:

- Valoraciones de productos.
- Productos favoritos.
- Movimientos de Puntos Verdes.
- Artículos del blog en distintos estados de publicación.

Los datos representan escenarios de prueba que permiten verificar las consultas, validaciones y reglas de negocio de los servicios implementados.

---

## 5. Datos iniciales

La carga inicial contempla los siguientes registros:

| Tabla | Cantidad de registros |
|---|---:|
| `users` | 14 |
| `customers` | 5 |
| `producers` | 8 |
| `categories` | 8 |
| `products` | 64 |
| `sustainability_attributes` | 7 |
| `product_sustainability_attributes` | 42 |
| Detalles especializados de productos | 64 |
| `carts` | 5 |
| `cart_items` | 10 |
| `addresses` | 10 |
| `orders` | 10 |
| `order_items` | 20 |
| `returns` | 3 |
| `return_items` | 4 |
| `reviews` | 10 |
| `favorites` | 15 |
| `green_point_movements` | 22 |
| `articles` | 5 |
| `files` | 0 |
| `product_images` | 0 |
| Total | 326 |

Los 64 registros de detalles especializados se distribuyen entre las ocho tablas correspondientes a las categorías de productos.

Las cantidades representan los datos iniciales incorporados mediante las migraciones y no necesariamente los registros existentes después de realizar pruebas funcionales o utilizar la aplicación.

### Imágenes y archivos

Las migraciones de datos no incorporan registros iniciales en las tablas `files` y `product_images`.

Las imágenes de productos, perfiles, logos, banners, categorías y portadas de artículos se incorporan posteriormente mediante los endpoints de carga de imágenes implementados en el Backend.

Los archivos se almacenan físicamente en el directorio definido mediante `BASE_ARCHIVOS`, mientras que sus metadatos y asociaciones se registran en PostgreSQL.

Consultar [[Servicios de la API]] y [[Componentes Transversales]].

---

## 6. Categorías disponibles

| Categoría | Productos iniciales |
|---|---:|
| Alimentos | 8 |
| Cuidado personal | 8 |
| Huerto y jardín | 8 |
| Limpieza del hogar | 8 |
| Aromas y bienestar | 8 |
| Ropa y accesorios | 8 |
| Mascotas | 8 |
| Decoración y artesanía | 8 |
| Total | 64 |

Los productos disponen de información general y atributos específicos según su categoría.

---

## 7. Ejecución de migraciones

### Requisitos previos

- Dependencias del proyecto instaladas.
- PostgreSQL en ejecución.
- Base de datos creada.
- Variables de entorno configuradas.
- Conexión a PostgreSQL disponible.

Los siguientes comandos corresponden al entorno de desarrollo y deben ejecutarse desde el directorio raíz del repositorio Backend.

### Scripts disponibles

El archivo `package.json` incorpora los siguientes scripts:

```json
{
    "typeorm": "typeorm-ts-node-commonjs -d src/typeorm.config.ts",
    "migration:generate": "npm run typeorm -- migration:generate",
    "migration:show": "npm run typeorm -- migration:show",
    "migration:show:prod": "typeorm migration:show -d dist/typeorm.config.js",
    "migration:run": "npm run typeorm -- migration:run",
    "migration:run:prod": "typeorm migration:run -d dist/typeorm.config.js",
    "migration:revert": "npm run typeorm -- migration:revert"
}
```

Estos scripts permiten ejecutar las operaciones de TypeORM utilizando la configuración definida en `src/typeorm.config.ts`.

### Consultar el estado de las migraciones

```bash
npm run migration:show
```

Permite identificar las migraciones ejecutadas y aquellas que se encuentran pendientes.

### Generar una migración

```bash
npm run migration:generate -- src/database/migrations/NombreMigracion
```

Permite generar una migración a partir de las diferencias detectadas entre las entidades TypeORM y el esquema existente en PostgreSQL.

### Ejecutar migraciones

```bash
npm run migration:run
```

Ejecuta las migraciones pendientes respetando su orden cronológico.

En un entorno de desarrollo preparado para los datos de prueba, este procedimiento permite crear las tablas e incorporar los registros iniciales sin ejecutar scripts SQL independientes.

### Revertir una migración

```bash
npm run migration:revert
```

Revierte la última migración ejecutada mediante su método `down`.

Este comando debe utilizarse con precaución, debido a que la reversión puede eliminar registros o estructuras de la base de datos.

### Verificar la consistencia del esquema

```bash
npx typeorm-ts-node-commonjs schema:log -d src/typeorm.config.ts
```

Permite identificar diferencias entre las entidades TypeORM y el esquema existente en PostgreSQL, sin ejecutar las modificaciones propuestas.

El resultado esperado cuando ambos se encuentran actualizados es:

```text
Your schema is up to date - there are no queries to be executed by schema synchronization.
```

---

## 8. Métodos up y down

Las migraciones de TypeORM implementan los métodos `up` y `down`.

| Método | Propósito |
|---|---|
| `up()` | Ejecutar los cambios correspondientes a la migración. |
| `down()` | Revertir los cambios realizados por la migración. |

Las migraciones de estructura incorporan las instrucciones SQL necesarias para crear o modificar las tablas y sus restricciones.

Las migraciones de datos incorporan las instrucciones necesarias para registrar los datos iniciales.

### Ejemplo: AddCategoryImage

La migración `1794891399593-AddCategoryImage.ts` incorpora la siguiente implementación:

```typescript
import { MigrationInterface, QueryRunner } from "typeorm";

export class AddCategoryImage1794891399593 implements MigrationInterface {
    name = 'AddCategoryImage1794891399593'

    public async up(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`ALTER TABLE "categories" ADD "image_file_id" uuid`);
        await queryRunner.query(`ALTER TABLE "categories" ADD CONSTRAINT "fk_categories_image_file" FOREIGN KEY ("image_file_id") REFERENCES "files"("id") ON DELETE RESTRICT ON UPDATE NO ACTION`);
    }

    public async down(queryRunner: QueryRunner): Promise<void> {
        await queryRunner.query(`ALTER TABLE "categories" DROP CONSTRAINT "fk_categories_image_file"`);
        await queryRunner.query(`ALTER TABLE "categories" DROP COLUMN "image_file_id"`);
    }
}
```

El método `up()` agrega la columna y su restricción de clave foránea.

El método `down()` elimina primero la restricción y posteriormente la columna, respetando las dependencias existentes.

El código completo de las migraciones se encuentra disponible en el repositorio Backend.

---

## 9. Verificación de las migraciones

Se verificó la ejecución de las 11 migraciones mediante consultas directas a PostgreSQL desde DBeaver.

### Estado de ejecución

| Migración | Tipo | Estado local |
|---|---|---|
| CreateUsersAndFiles1794676587318 | Estructura | Ejecutada |
| CreateProductCatalog1794677059315 | Estructura | Ejecutada |
| CreateCartsAndAddresses1794677394300 | Estructura | Ejecutada |
| CreateOrdersAndReturns1794677761696 | Estructura | Ejecutada |
| CreateCustomerInteractions1794678129022 | Estructura | Ejecutada |
| CreateArticles1794678425165 | Estructura | Ejecutada |
| InsertUsersAndMasterData1794690677838 | Datos | Ejecutada |
| InsertProductCatalog1794691492041 | Datos | Ejecutada |
| InsertCartsOrdersAndReturns1794692131915 | Datos | Ejecutada |
| InsertCustomerInteractionsAndArticles1794692618752 | Datos | Ejecutada |
| AddCategoryImage1794891399593 | Estructura | Ejecutada |

### Tabla de control de migraciones

TypeORM mantiene un registro de las migraciones ejecutadas mediante la tabla `migrations`.

Su contenido puede consultarse utilizando:

```sql
SELECT *
FROM migrations
ORDER BY id;
```

La consulta realizada en el entorno local confirmó la existencia de los 11 registros correspondientes a las migraciones del proyecto.

### Validaciones realizadas

Durante el desarrollo se realizaron las siguientes verificaciones:

- Ejecución de migraciones de estructura.
- Carga de datos de prueba.
- Reversión y nueva ejecución de migraciones durante la preparación inicial del modelo.
- Verificación de las tablas creadas.
- Verificación de claves primarias y foráneas.
- Verificación de restricciones de unicidad y CHECK.
- Comprobación de índices y tipos ENUM.
- Validación de cantidades de registros iniciales.
- Compilación de la aplicación NestJS.
- Verificación de consistencia entre entidades y PostgreSQL.


---

## 10. Verificación de servicios conectados con PostgreSQL

La integración entre los servicios Backend y la base de datos fue comprobada mediante Swagger, curl y consultas SQL en DBeaver.

Las pruebas realizadas consideran distintos ámbitos de la aplicación:

| Ámbito | Operaciones verificadas |
|---|---|
| Catálogo | Consultas, filtros, categorías, ofertas y detalles de productos. |
| Clientes | Registro, consulta y actualización de información. |
| Autenticación | Inicio de sesión y validación de tokens JWT. |
| Interacciones | Operaciones de favoritos y valoraciones. |
| Carrito | Administración de productos y cantidades. |
| Compras | Confirmación y cancelación de pedidos. |
| Puntos Verdes | Consulta de saldo, canje y restitución. |
| Archivos | Carga y consulta de imágenes mediante los servicios correspondientes. |
| Concurrencia | Compras sobre productos con stock limitado y solicitudes duplicadas de checkout. |
| Persistencia | Conservación de registros al recrear los contenedores de Docker. |

Estas verificaciones permiten comprobar el funcionamiento de los servicios sobre el modelo relacional implementado.

Consultar [[Funcionalidades Backend]] y [[Servicios de la API]].

---

## 11. Consideraciones sobre los datos de prueba y producción

Los datos iniciales están destinados a entornos de desarrollo y demostración. Incluyen usuarios y registros de ejemplo que no deben considerarse información real de producción.

### Distinción entre entorno de desarrollo y producción

La configuración de TypeORM determina las rutas de entidades y migraciones según el valor de `NODE_ENV`:

| Entorno | Entidades | Migraciones | Comando |
|---|---|---|---|
| Desarrollo | `src/**/*.entity.ts` | `src/database/migrations/*.ts` | `npm run migration:run` |
| Producción | `dist/**/*.entity.js` | `dist/database/migrations/*.js` | `npm run migration:run:prod` |

El proyecto incluye scripts específicos para consultar y ejecutar migraciones compiladas:

```bash
npm run migration:show:prod
npm run migration:run:prod
```

Estos comandos requieren una compilación disponible y la conexión a PostgreSQL configurada. Su ejecución debe realizarse desde un entorno que cuente con las dependencias y archivos necesarios.

### Precaución con los datos de prueba

Las cuatro migraciones `Insert...` están registradas en la misma secuencia de TypeORM que las migraciones estructurales. **Configurar `NODE_ENV=production` no significa, por sí solo, que TypeORM excluya automáticamente las migraciones de datos de prueba.**

Antes de inicializar una base de datos real con esta secuencia, se debe verificar expresamente qué migraciones se ejecutarán y evitar cargar los usuarios y datos de demostración en un entorno productivo.

En la migración `InsertUsersAndMasterData` del código de entrega, el método `up()` inserta datos de prueba y no presenta una comprobación inicial de `NODE_ENV`. Por ello, esta Wiki no afirma que las cuatro migraciones estén bloqueadas automáticamente en producción.

Las fechas de ofertas y pedidos de prueba pueden afectar los resultados de las consultas que dependen de la fecha de ejecución.

Las credenciales y variables de entorno sensibles no se publican en esta documentación.

### Inicialización en el servidor

Para preparar PostgreSQL en un servidor corresponde:

1. Configurar la conexión y las variables de entorno requeridas.
2. Disponer de la versión compilada y de los scripts de TypeORM.
3. Consultar las migraciones pendientes antes de ejecutarlas.
4. Revisar el efecto de las migraciones de datos de prueba sobre el entorno de destino.
5. Ejecutar únicamente el procedimiento aprobado para ese entorno.
6. Confirmar el estado de las migraciones y la disponibilidad de los servicios.

La publicación de una imagen Docker, la ejecución de migraciones y la verificación del despliegue son actividades distintas.

Consultar [[Docker]] y [[Despliegue]].

---

## Documentación relacionada

- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Instalación y Configuración Local]]
- [[Servicios de la API]]
- [[Docker]]
- [[Despliegue]]

## Código fuente

- [Entidades TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/models)
- [Migraciones](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/v3.0.1/src/database/migrations)
- [Configuración de TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/src/typeorm.config.ts)
- [Configuración de package.json](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/v3.0.1/package.json)