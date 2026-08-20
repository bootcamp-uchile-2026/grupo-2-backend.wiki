# OpenAPI y Swagger

La API Backend de EcoTienda utilizará OpenAPI para documentar las interfaces disponibles para las aplicaciones Frontend y Mobile.

La documentación será generada utilizando la integración de Swagger proporcionada por NestJS.

Swagger permitirá visualizar los endpoints disponibles, los métodos HTTP utilizados, los datos de entrada, los DTO de salida y las posibles respuestas de la API.

## Objetivo

La documentación OpenAPI permitirá establecer un contrato de integración entre Backend, Frontend y Mobile.

Durante el Hito 1 se documentarán las interfaces iniciales de los servicios identificados, aunque algunas funcionalidades puedan no encontrarse completamente implementadas.

## Ruta de Documentación

La interfaz Swagger será expuesta inicialmente en:

`/api`

Durante el desarrollo local podrá consultarse en:

`http://localhost:3000/api`