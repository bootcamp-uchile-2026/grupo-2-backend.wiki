# Módulos y Dominios

La aplicación Backend de EcoTienda será organizada mediante módulos de NestJS asociados a las principales responsabilidades o dominios del negocio.

La definición de módulos busca separar responsabilidades y mantener agrupadas las funcionalidades que trabajan sobre un mismo concepto del negocio.

Los módulos no serán definidos a partir de componentes visuales del Frontend, sino a partir de las capacidades y entidades que deberá gestionar la API.

## Criterio de Organización

Para identificar un módulo se considerará principalmente:

- El concepto de negocio involucrado.
- Las responsabilidades asociadas a ese concepto.
- Los datos que deberá gestionar.
- Las reglas de negocio relacionadas.
- Los servicios que deberá proporcionar a otros componentes del sistema.

Una pantalla o componente visual no implica necesariamente la creación de un módulo Backend.

## Dominio Productos

El dominio Productos será responsable de las operaciones asociadas al catálogo de productos de EcoTienda.

Inicialmente este dominio deberá soportar funcionalidades como:

- Obtener productos.
- Obtener información de un producto.
- Obtener productos que se encuentren en oferta.
- Obtener productos considerados populares.
- Obtener productos recientemente incorporados.

Estas funcionalidades serán agrupadas inicialmente dentro de un módulo de NestJS denominado `ProductosModule`.

### Estructura Inicial

```text
ProductosModule
│
├── ProductosController
│
├── ProductosService
│
└── DTOs