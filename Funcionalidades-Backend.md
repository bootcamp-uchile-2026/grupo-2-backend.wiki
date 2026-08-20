# Funcionalidades Backend

Esta página identifica las principales funcionalidades que deberá soportar la API Backend de EcoTienda.

Las funcionalidades se determinan a partir de los requerimientos del producto, el backlog, la arquitectura funcional y los flujos definidos por UX/UI.

El Backend no será responsable de la representación visual de estas funcionalidades, sino de proporcionar los datos y ejecutar la lógica de negocio necesaria para que las aplicaciones Frontend y Mobile puedan implementarlas.

## Funcionalidades de la Página de Inicio

A partir de los componentes definidos para la página de inicio de EcoTienda, se identifican inicialmente las siguientes necesidades para el Backend.

### Productos en Oferta

La aplicación deberá poder obtener los productos que actualmente poseen una oferta vigente.

El Backend deberá permitir:

- Obtener los productos que se encuentran en oferta.
- Entregar la información necesaria para representar cada producto.
- Informar el precio normal y el precio de oferta cuando corresponda.
- Considerar únicamente ofertas vigentes según las reglas de negocio definidas.

### Productos más Populares

La aplicación deberá poder obtener una selección de los productos considerados más populares dentro de EcoTienda.

El Backend deberá permitir:

- Obtener una lista de productos populares.
- Entregar la información necesaria para representar cada producto.
- Ordenar los productos de acuerdo con el criterio de popularidad definido por el negocio.

> **Pendiente de definición:** se deberá establecer junto al equipo de producto el criterio utilizado para determinar cuándo un producto se considera popular.

### Nuevos Productos

La aplicación deberá permitir mostrar los productos incorporados recientemente al catálogo de EcoTienda.

El Backend deberá permitir:

- Obtener los productos recientemente incorporados.
- Ordenar los productos desde los más recientes a los más antiguos.
- Entregar la información necesaria para representar cada producto.

## Matriz Inicial de Funcionalidades

| Funcionalidad UX/UI | Necesidad Backend | Estado |
|---|---|---|
| Carrusel de Ofertas | Obtener productos con ofertas vigentes | Identificada |
| Productos más Populares | Obtener productos según un criterio de popularidad | Criterio pendiente de definición |
| Nuevos Productos | Obtener productos recientemente incorporados | Criterio temporal pendiente de definición |