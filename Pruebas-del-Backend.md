# Pruebas del Backend

## Funcionalidad

Esta página reúne las comprobaciones funcionales y técnicas del **Backend de BuenOrigen — Hito 3**, construido con NestJS, TypeORM y PostgreSQL 18.6. Las pruebas permiten validar los contratos REST, la persistencia, la seguridad, las reglas de negocio y la ejecución mediante Docker.

Las pruebas descritas corresponden a las verificaciones documentadas durante el desarrollo. No constituyen, por sí solas, un reporte automatizado completo de cobertura del código.

---

## Objetivo

Evidenciar que las operaciones principales de la API funcionan de acuerdo con las reglas de negocio, que los datos persisten de forma consistente y que el entorno de entrega puede inicializarse y ejecutarse utilizando los artefactos versionados del Hito 3.

---

## Alcance de las pruebas

| Área | Aspectos evaluados |
|---|---|
| Infraestructura | Construcción y ejecución de contenedores, conexión con PostgreSQL y persistencia. |
| Base de datos | Migraciones, datos de prueba, restricciones y relaciones. |
| API REST | Acceso a Swagger, solicitudes HTTP, DTOs y códigos de respuesta. |
| Autenticación | Inicio de sesión, credenciales inválidas, cuentas inactivas y acceso con JWT. |
| Autorización | Rol y propiedad de recursos solicitados. |
| Catálogo | Consultas, filtros, productos, categorías y disponibilidad. |
| Compras | Carrito, checkout, pedidos, stock y cancelación. |
| Emprendedores | Administración de productos, ventas y preparación de pedidos. |
| Incentivos | Puntos Verdes, CO₂ evitado, valoraciones y devoluciones. |
| Archivos | Carga y recuperación de imágenes mediante la API. |

---

## Herramientas y entorno

| Componente | Uso |
|---|---|
| Swagger UI | Ejecución y revisión de endpoints REST. |
| Solicitudes HTTP | Pruebas manuales de operaciones y respuestas. |
| PostgreSQL 18.6 | Validación de registros y consistencia de datos. |
| TypeORM | Migraciones, transacciones y operaciones de persistencia. |
| Docker Compose | Inicio del Backend y de la base de datos. |
| GitHub | Referencia del código versionado entregado. |
| Docker Hub | Descarga de la imagen publicada. |
| Oracle Cloud | Comprobaciones del servicio desplegado y almacenamiento persistente. |

Los comandos específicos de arranque y despliegue se mantienen en [[Instalación y Configuración Local]], [[Docker]] y [[Despliegue]].

---

## Preparación y ejecución

1. Obtener el código correspondiente a la versión que se desea evaluar.
2. Configurar las variables de entorno sin publicar secretos.
3. Iniciar PostgreSQL mediante Docker Compose.
4. Ejecutar las migraciones conforme a la configuración del repositorio.
5. Cargar los datos de prueba mediante las migraciones o seeds disponibles.
6. Iniciar el Backend y verificar su conexión con PostgreSQL.
7. Acceder a Swagger y probar primero los endpoints públicos.
8. Autenticarse para ejecutar los endpoints protegidos con el token correspondiente.
9. Revisar los cambios persistidos y comprobar que los errores no generen registros parciales.

La entrega utiliza **11 migraciones**, identificadas en el trabajo del Hito 3 como **7 de estructura y 4 de datos de prueba**. El procedimiento y nombres exactos se centralizan en [[Migraciones y Datos de Prueba]].

### Verificaciones básicas de contenedores

```bash
docker compose ps
docker compose logs backend
```

Estos comandos son ejemplos para el Compose local: el nombre del servicio debe corresponder al archivo usado. En Oracle Cloud se emplea la configuración de producción descrita en [[Despliegue]].

---

## Pruebas de migraciones y persistencia

| Escenario | Resultado a comprobar |
|---|---|
| Inicialización de una base vacía | Creación de tablas y relaciones previstas. |
| Ejecución de migraciones | Aplicación sin errores en el entorno configurado. |
| Datos de prueba | Registros disponibles para probar relaciones y endpoints. |
| Reinicio de los contenedores | Conservación de datos mediante volúmenes persistentes. |
| Operación transaccional fallida | Ausencia de modificaciones parciales. |
| Restricciones de unicidad | Rechazo de registros duplicados cuando corresponda. |

Durante el desarrollo se probaron la conexión, las migraciones desde una base vacía, datos de prueba, Swagger y persistencia al reiniciar el entorno.

---

## Pruebas de autenticación y seguridad

| Prueba | Resultado esperado | Evidencia documentada |
|---|---|---|
| Login con credenciales correctas | Token JWT y datos de usuario. | Realizada. |
| Login con contraseña incorrecta | Solicitud rechazada. | Realizada. |
| Cuenta desactivada | No permite autenticación. | Realizada. |
| Ruta protegida sin credenciales | `401 Unauthorized`. | Comprobaciones JWT registradas. |
| Rol incompatible | Solicitud no autorizada. | Comprobaciones de autorización registradas. |
| Acceso a recurso ajeno | Operación rechazada. | Pruebas de propiedad en distintos dominios. |
| JWT manipulado o expirado | `401 Unauthorized`. | **Pendiente de evidencia específica en el seguimiento anterior.** |

La vigencia configurada del token es de una hora. Consultar [[Autenticación JWT y Autorización]].

---

## Pruebas funcionales de productos y catálogo

Se documentaron pruebas del catálogo público y de la administración privada de productos, entre ellas:

| Escenario | Resultado esperado |
|---|---|
| Producto con categoría inexistente | Rechazo de creación, documentado como `404`. |
| Atributos especializados incompatibles | Conflicto de negocio, documentado como `409`. |
| Atributos de sustentabilidad inexistentes | Conflicto de negocio. |
| Creación válida | Producto registrado y respuesta `201`. |
| Modificación de precio, stock y atributos | Cambios persistidos para el propietario. |
| Edición de producto ajeno | Operación rechazada. |
| Oferta incompatible con precio normal | Conflicto de negocio. |
| Activación y desactivación | Cambia la disponibilidad pública sin borrar el producto. |
| Producto activo sin stock | Puede mostrarse en el catálogo, pero no comprarse. |

En las pruebas documentadas de creación se comprobó también la ausencia de registros parciales ante errores transaccionales. Consultar [[Mis Productos]], [[Productos por Categoría]] y [[Detalle de Producto]].

---

## Pruebas de carrito, checkout y concurrencia

Entre los escenarios registrados se encuentra una prueba de **dos clientes (identificadores 6 y 7)** que intentaron comprar un producto con **stock igual a 1** (producto 65).

El propósito fue verificar que la confirmación de compra no permitiera descontar unidades inexistentes ante solicitudes concurrentes.

| Escenario | Verificación |
|---|---|
| Agregar artículos | Se registra el producto y la cantidad en el carrito del cliente. |
| Consultar carrito | Se calculan los totales y la disponibilidad vigente. |
| Confirmar checkout | Se valida de nuevo el stock antes de confirmar el pedido. |
| Dos compras concurrentes con stock 1 | No deben confirmarse ambas si superarían el stock disponible. |
| Cancelación autorizada | Se registra `CANCELLED` y se restituye stock cuando corresponde. |
| Reembolso de cancelación | Se actualiza la información de pago conforme al flujo, incluyendo `REFUNDED` cuando corresponda. |
| Checkout exitoso | El carrito queda vacío. |

Rutas utilizadas durante estas comprobaciones:

```http
POST /customers/6/cart/items
POST /customers/6/checkout
POST /customers/6/orders/:orderId/cancel
GET /customers/6/orders
GET /customers/6/cart
```

Los identificadores son ejemplos de los datos de prueba documentados. Los cuerpos JSON específicos se encuentran en Swagger y [[DTOs]].

---

## Pruebas de ventas y preparación

La documentación del Hito 3 registra el uso de un **pedido general** que puede contener productos de varios emprendedores. Cada emprendedor visualiza solamente sus elementos y puede registrar su preparación.

Se verificó que la preparación modifica los campos `isPrepared` y `preparedAt`, sin volver a descontar stock.

Intentar preparar un elemento de un pedido en estado `SHIPPED` se documentó como un conflicto `409`.

Consultar [[Mis Ventas]] y [[Dashboard del Emprendedor]].

---

## Pruebas de Puntos Verdes y devoluciones

| Escenario | Regla validada o por validar |
|---|---|
| Registro de cliente | Asignación inicial de 80 Puntos Verdes. |
| Entrega de pedido | Acreditación de puntos según el CO₂ histórico de los productos. |
| Nueva valoración válida | Asignación de 5 puntos, sin duplicarlos al editar. |
| Canje | Límite de hasta el 20% del subtotal. |
| Cancelación | Restitución de puntos canjeados cuando corresponda. |
| Devolución completada | Reembolso simulado, ajuste de stock y movimientos de puntos. |
| Saldo negativo | El historial conserva el saldo y evita canjes no permitidos. |
| Huella Verde del cliente | Cálculo sobre compras entregadas menos devoluciones completadas. |

Las consultas ambientales del cliente se verificaron contrastando resultados de la API con información persistida en PostgreSQL. Consultar [[Puntos Verdes]], [[Devoluciones]] y [[Huella Verde del Cliente]].

---

## Pruebas de archivos y despliegue

Durante las comprobaciones del despliegue en Oracle Cloud se documentó:

- Acceso remoto por SSH a la máquina virtual.
- Disponibilidad de Docker Compose de producción.
- Acceso externo a Swagger.
- Registro e inicio de sesión de clientes.
- Carga de una imagen de perfil.
- Persistencia física del archivo en el servidor.
- Recuperación de imágenes privadas mediante JWT.

La imagen `sebackend/ecotienda-backend:v3.0.1` fue publicada y descargada; su ejecución se verificó localmente en `linux/amd64`.

**Límite de la evidencia:** la ejecución de una API en Oracle Cloud y la publicación de una imagen con ese tag son hechos diferentes. La página [[Despliegue]] indica que la correspondencia exacta entre la imagen `v3.0.1` y el contenedor actualmente ejecutado en la VM debe comprobarse específicamente.

---

## Flujo de verificación

```mermaid
flowchart TD
    A[Version de codigo seleccionada] --> B[Configurar entorno]
    B --> C[Iniciar PostgreSQL]
    C --> D[Aplicar migraciones y datos de prueba]
    D --> E[Iniciar Backend]
    E --> F[Consultar Swagger]
    F --> G[Probar endpoints publicos]
    G --> H[Autenticar usuarios de prueba]
    H --> I[Probar endpoints protegidos]
    I --> J[Verificar persistencia y reglas]
    J --> K[Registrar resultados y evidencias]
    K --> L{Resultado esperado}
    L -->|Si| M[Prueba conforme]
    L -->|No| N[Registrar incidencia y repetir tras correccion]
```

---

## Registro de evidencias

Para cada comprobación se recomienda conservar los siguientes datos:

| Evidencia | Descripción |
|---|---|
| Identificador de prueba | Caso y objetivo de la validación. |
| Entorno y versión | Local, Oracle Cloud, tag Git o imagen utilizada. |
| Solicitud | Endpoint, método HTTP y parámetros no sensibles. |
| Resultado | Código HTTP y atributos relevantes de la respuesta. |
| Persistencia | Registros o consultas de PostgreSQL que respaldan el resultado. |
| Conclusión | Conforme, no conforme o pendiente. |

No se deben incorporar contraseñas, tokens reales ni variables secretas en las capturas o evidencias.

---

## Estado de implementación y verificación

| Área | Estado de acuerdo con la documentación disponible |
|---|---|
| Base de datos y migraciones | Implementadas; pruebas de inicialización registradas. |
| Swagger y endpoints REST | Disponibles; pruebas manuales registradas. |
| Inicio de sesión JWT | Implementado; casos válidos e inválidos probados. |
| Autorización y propiedad | Implementadas; escenarios representativos probados. |
| Productos y administración de inventario | Implementados; validaciones funcionales registradas. |
| Carrito, checkout y concurrencia | Implementados; escenarios concurrentes registrados. |
| Pedidos y preparación del emprendedor | Implementados; pruebas funcionales registradas. |
| Puntos, devoluciones y Huella Verde | Implementados; verificaciones documentadas por dominio. |
| Carga y recuperación de imágenes | Probadas en el entorno desplegado. |
| Descarga y ejecución local de imagen `v3.0.1` | Verificadas. |
| Prueba específica de JWT modificado o expirado | Evidencia pendiente de confirmar. |
| Identidad exacta de la imagen `v3.0.1` en la VM | Verificación adicional necesaria. |
| Suite automatizada integral / cobertura porcentual | No acreditada en las fuentes utilizadas para esta página. |

---

## Referencias

- [[Migraciones y Datos de Prueba]]
- [[Instalación y Configuración Local]]
- [[Docker]]
- [[Despliegue]]
- [[Autenticación JWT y Autorización]]
- [[Componentes Transversales]]
- [[Mis Productos]]
- [[Carrito de Compras]]
- [[Mis Compras]]
- [[Mis Ventas]]
- [[Devoluciones]]
- [[Puntos Verdes]]
- [[Huella Verde del Cliente]]
- [[Endpoints]]
- [[DTOs]]
- [[OpenAPI y Swagger]]
