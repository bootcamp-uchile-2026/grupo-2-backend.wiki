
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

export default new DataSource({
    type: 'postgres',
    host: process.env.DB_HOST,
    port: Number(process.env.DB_PORT),
    username: process.env.DB_USERNAME,
    password: process.env.DB_PASSWORD,
    database: process.env.DB_DATABASE,
    entities: ['src/**/*.entity.ts'],
    migrations: ['src/database/migrations/*.ts'],
    synchronize: false,
});
```

Las entidades se encuentran en el directorio `src/models`, mientras que las migraciones se almacenan en `src/database/migrations`.

La configuración utiliza variables de entorno para establecer la conexión con PostgreSQL, evitando incorporar las credenciales directamente en el código fuente.

### Variables de entorno

| Variable | Descripción |
|---|---|
| DB_HOST | Servidor de base de datos. |
| DB_PORT | Puerto de conexión. |
| DB_USERNAME | Usuario de PostgreSQL. |
| DB_PASSWORD | Contraseña de PostgreSQL. |
| DB_DATABASE | Nombre de la base de datos. |

### Sincronización automática

La propiedad `synchronize` se encuentra desactivada mediante `synchronize: false`.

De esta manera, las modificaciones del esquema se realizan mediante migraciones explícitas, permitiendo controlar y mantener un historial de los cambios.

---

## 2. Organización de las migraciones

El proyecto cuenta con diez migraciones, distribuidas en dos grupos:

| Grupo | Cantidad | Propósito |
|---|---:|---|
| Migraciones de estructura | 6 | Creación de tablas, relaciones, tipos ENUM, restricciones e índices. |
| Migraciones de datos | 4 | Incorporación de registros iniciales para pruebas de la aplicación. |
| Total | 10 | Inicialización del modelo de datos. |

Las migraciones se ejecutan en orden cronológico, respetando las dependencias entre las tablas.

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

Crea las estructuras relacionadas con los carritos de compra y las direcciones de despacho.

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

Crea las estructuras relacionadas con las interacciones de los clientes y los movimientos de puntos verdes.

Tablas:

- `reviews`
- `favorites`
- `green_point_movements`

### 3.6. CreateArticles

Crea la estructura correspondiente al contenido editorial del blog.

Tabla:

- `articles`

### Resultado de las migraciones de estructura

| Elemento | Cantidad |
|---|---:|
| Tablas del negocio | 28 |
| Columnas | 203 |
| Restricciones PK, FK, UNIQUE y CHECK | 117 |
| Índices | 45 |
| Tipos ENUM | 7 |

La tabla de control de migraciones administrada por TypeORM no se incluye en las 28 tablas del negocio.

---

## 4. Migraciones de datos de prueba

Las migraciones de datos permiten disponer de información inicial para verificar los servicios de BuenOrigen y facilitar la integración con las aplicaciones Web y Mobile.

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
- Productos con ofertas vigentes y vencidas al momento de preparar los datos.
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
- Movimientos de puntos verdes.
- Artículos del blog en distintos estados de publicación.

Los datos representan escenarios de prueba del modelo relacional. Su existencia no implica que todos los servicios asociados se encuentren implementados.

---

## 5. Datos iniciales

La carga inicial contempla los siguientes registros principales:

| Tabla | Cantidad de registros |
|---|---:|
| users | 14 |
| customers | 5 |
| producers | 8 |
| categories | 8 |
| products | 64 |
| sustainability_attributes | 7 |
| product_sustainability_attributes | 42 |
| Detalles especializados de productos | 64 |
| carts | 5 |
| cart_items | 10 |
| addresses | 10 |
| orders | 10 |
| order_items | 20 |
| returns | 3 |
| return_items | 4 |
| reviews | 10 |
| favorites | 15 |
| green_point_movements | 22 |
| articles | 5 |
| files | 0 |
| product_images | 0 |
| Total | 326 |

Los 64 registros de detalles especializados se distribuyen entre las ocho tablas correspondientes a las categorías de productos.

Las tablas de archivos e imágenes se mantienen inicialmente sin registros, debido a que su integración depende de la implementación de los servicios de gestión de archivos.

---

## 6. Categorías disponibles

| Categoría | Productos |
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

Los siguientes comandos deben ejecutarse desde el directorio raíz del repositorio Backend.

### Consultar el estado de las migraciones

```bash
npx typeorm-ts-node-commonjs migration:show -d src/typeorm.config.ts
```

Permite identificar las migraciones ejecutadas y aquellas que se encuentran pendientes.

### Ejecutar migraciones

```bash
npx typeorm-ts-node-commonjs migration:run -d src/typeorm.config.ts
```

Ejecuta las migraciones pendientes respetando su orden cronológico.

En un entorno de desarrollo preparado para los datos de prueba, este procedimiento permite crear las tablas e incorporar los registros iniciales sin ejecutar scripts SQL independientes.

### Revertir una migración

```bash
npx typeorm-ts-node-commonjs migration:revert -d src/typeorm.config.ts
```

Revierte la última migración ejecutada mediante su método `down`.

Este comando debe utilizarse con precaución, debido a que la reversión puede eliminar registros o estructuras de la base de datos.

### Verificar la consistencia del esquema

```bash
npx typeorm-ts-node-commonjs schema:log -d src/typeorm.config.ts
```

Permite identificar diferencias entre las entidades TypeORM y el esquema existente en PostgreSQL, sin ejecutar las modificaciones propuestas.

El resultado esperado cuando ambos se encuentran sincronizados es:

```text
Your schema is up to date - there are no queries to be executed by schema synchronization.
```

---

## 8. Métodos up y down

Las migraciones de TypeORM implementan los métodos `up` y `down`.

| Método | Propósito |
|---|---|
| up | Ejecutar los cambios correspondientes a la migración. |
| down | Revertir los cambios realizados por la migración. |

Las migraciones de estructura incorporan las instrucciones SQL necesarias para crear las tablas y sus restricciones.

Las migraciones de datos incorporan las instrucciones necesarias para registrar los datos iniciales.

El código completo de las migraciones se encuentra disponible en el repositorio, evitando duplicar su contenido en esta documentación.

---

## 9. Verificación de las migraciones

Se verificó el funcionamiento de las diez migraciones mediante la aplicación Backend y consultas directas a PostgreSQL.

### Estado de ejecución

| Migración | Estado |
|---|---|
| CreateUsersAndFiles1794676587318 | Ejecutada |
| CreateProductCatalog1794677059315 | Ejecutada |
| CreateCartsAndAddresses1794677394300 | Ejecutada |
| CreateOrdersAndReturns1794677761696 | Ejecutada |
| CreateCustomerInteractions1794678129022 | Ejecutada |
| CreateArticles1794678425165 | Ejecutada |
| InsertUsersAndMasterData1794690677838 | Ejecutada |
| InsertProductCatalog1794691492041 | Ejecutada |
| InsertCartsOrdersAndReturns1794692131915 | Ejecutada |
| InsertCustomerInteractionsAndArticles1794692618752 | Ejecutada |

### Validaciones realizadas

- Ejecución de migraciones de estructura.
- Carga de datos de prueba.
- Reversión y nueva ejecución de migraciones.
- Verificación de las tablas creadas.
- Verificación de claves primarias y foráneas.
- Verificación de restricciones de unicidad y CHECK.
- Comprobación de los índices y tipos ENUM.
- Validación de cantidades de registros.
- Verificación de consistencia entre entidades y PostgreSQL.
- Compilación de la aplicación NestJS.

---

## 10. Verificación de servicios conectados con PostgreSQL

La integración entre los servicios Backend y la base de datos fue comprobada mediante Swagger, curl y consultas SQL en DBeaver.

| Módulo | Operaciones verificadas |
|---|---|
| Categories | Consulta, paginación y ordenamiento de categorías. |
| Producers | Consulta de productores activos y sus productos. |
| Products | Catálogo, filtros, ofertas, ranking, detalles, huella verde y valoraciones. |
| Articles | Consulta de artículos publicados. |
| Customers | Registro, consulta y actualización de clientes. |
| Favorites | Consulta, incorporación y eliminación de favoritos. |

También se verificaron:

- Persistencia de información después de reiniciar el servidor.
- Restricciones de unicidad.
- Manejo de registros inexistentes.
- Validaciones de entrada.
- Generación y verificación de hashes Argon2id.
- Reversión de operaciones mediante transacciones ante errores.
- Creación automática del carrito y movimiento de bienvenida durante el registro de clientes.

---

## 11. Consideraciones sobre los datos de prueba

- Los datos iniciales están destinados a entornos de desarrollo y demostración.
- Las credenciales y variables de entorno sensibles no deben publicarse en la Wiki.
- Las fechas de ofertas y pedidos pueden afectar los resultados de consultas que dependen de la fecha de ejecución.
- Las migraciones de datos incorporan controles para impedir la carga de registros de prueba en un entorno configurado como producción.
- El procedimiento definitivo de inicialización en el servidor deberá considerar esta separación entre estructura y datos de prueba.
- Las modificaciones futuras del modelo deben incorporarse mediante nuevas migraciones.

---

## Documentación relacionada

- [[Modelo de Datos]]
- [[Diagrama Entidad Relación]]
- [[Instalación y Configuración Local]]
- [[Servicios de la API]]
- [[Docker]]
- [[Despliegue]]

## Código fuente

- [Entidades TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/models)
- [Migraciones](https://github.com/bootcamp-uchile-2026/grupo-2-backend/tree/develop/src/database/migrations)
- [Configuración de TypeORM](https://github.com/bootcamp-uchile-2026/grupo-2-backend/blob/develop/src/typeorm.config.ts)
