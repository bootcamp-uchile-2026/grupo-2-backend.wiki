# Servicios de la API

Esta página identifica los servicios que deberá proporcionar el Backend de EcoTienda para soportar las principales funcionalidades del producto.

Los servicios se identifican a partir de las necesidades definidas en la especificación del producto, backlog, arquitectura funcional y flujos UX/UI.

En esta etapa los servicios representan capacidades o casos de uso del Backend. Su implementación completa podrá realizarse durante los siguientes hitos.

## Implementación en NestJS

Los servicios identificados serán implementados progresivamente mediante clases `Service` de NestJS.

Los Controllers serán responsables de recibir las solicitudes HTTP y delegar la ejecución de la lógica correspondiente al Service.

```text
Frontend / Mobile
        │
        │ HTTP
        ▼
Controller
        │
        ▼
Service
        │
        ▼
Lógica de negocio / Datos
```

## Servicios del Dominio Productos

### Obtener Productos en Oferta

Permite obtener los productos que poseen una oferta vigente para que Frontend y Mobile puedan utilizarlos en los componentes correspondientes.

**Responsabilidad Backend:**

- Consultar los productos disponibles.
- Determinar cuáles poseen una oferta vigente.
- Entregar la información requerida de cada producto.
- Informar el precio normal y el precio de oferta cuando corresponda.

**Servicio NestJS asociado:**

`ProductosService`

**Operación propuesta:**

`obtenerProductosEnOferta()`

### Obtener Productos Populares

Permite obtener los productos considerados populares según el criterio que defina el negocio.

**Responsabilidad Backend:**

- Consultar los productos disponibles.
- Aplicar el criterio de popularidad definido.
- Ordenar los resultados según dicho criterio.
- Entregar la información requerida de cada producto.

**Servicio NestJS asociado:**

`ProductosService`

**Operación propuesta:**

`obtenerProductosPopulares()`

> **Pendiente:** definir la regla de negocio utilizada para determinar la popularidad de un producto.

### Obtener Nuevos Productos

Permite obtener los productos incorporados recientemente al catálogo.

**Responsabilidad Backend:**

- Consultar los productos disponibles.
- Identificar los productos recientemente incorporados.
- Ordenarlos desde los más recientes a los más antiguos.
- Entregar la información requerida de cada producto.

**Servicio NestJS asociado:**

`ProductosService`

**Operación propuesta:**

`obtenerProductosNuevos()`

> **Pendiente:** definir el criterio mediante el cual un producto será considerado nuevo.

## Matriz Inicial de Servicios

| Funcionalidad | Servicio Backend | Service NestJS | Operación propuesta | Estado |
|---|---|---|---|---|
| Carrusel de Ofertas | Obtener productos con ofertas vigentes | `ProductosService` | `obtenerProductosEnOferta()` | Identificado |
| Productos más Populares | Obtener productos según popularidad | `ProductosService` | `obtenerProductosPopulares()` | Criterio de popularidad pendiente |
| Nuevos Productos | Obtener productos recientemente incorporados | `ProductosService` | `obtenerProductosNuevos()` | Criterio temporal pendiente |