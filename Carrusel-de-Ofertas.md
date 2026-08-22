# Carrusel de Ofertas

Esta funcionalidad permite obtener los productos que actualmente poseen una oferta vigente para ser utilizados por Frontend y Mobile en la sección de ofertas de EcoTienda.

El Backend será responsable de entregar los datos asociados a los productos en oferta. La representación visual mediante carrusel corresponde a las aplicaciones cliente.

---

### `GET /productos/ofertas`

Obtiene una lista de productos que poseen una oferta vigente.

#### Propósito

Permitir que Frontend y Mobile consulten los productos que actualmente se encuentran en oferta.

#### Datos de entrada

No requiere body de entrada.

#### Respuesta exitosa

`200 OK`

#### Respuesta

```json
[
  {
    "marca": "Totto",
    "nombreProducto": "Maleta de Viaje Mediana Trip Negra",
    "destacado": true,
    "precioOriginal": 62990,
    "precioDescuento": 28290,
    "descuentoPorcentaje": 55,
    "imagenUrl": "https://ejemplo.cl/imagenes/maleta-trip-negra.jpg"
  },
  {
    "marca": "Totto",
    "nombreProducto": "Maleta de Viaje Grande",
    "destacado": false,
    "precioOriginal": 98990,
    "precioDescuento": 62190,
    "descuentoPorcentaje": 37,
    "imagenUrl": "https://ejemplo.cl/imagenes/maleta-grande.jpg"
  }
]
```

#### DTO de salida

`ProductoOfertaDto[]`

Ver definición completa en [[DTOs#ProductoOfertaDto|DTOs - ProductoOfertaDto]]

---

## Reglas Iniciales

El Backend deberá:

- Obtener únicamente productos que posean una oferta vigente.
- Entregar el precio original del producto.
- Entregar el precio con descuento.
- Informar el porcentaje de descuento aplicado.
- Entregar la información necesaria para representar el producto en Frontend y Mobile.

> **Pendiente de definición:** deberán establecerse las reglas mediante las cuales una oferta se considera vigente, por ejemplo, fecha de inicio, fecha de término o estado de la oferta.

---

## Relación Backend

La funcionalidad se relaciona inicialmente con los siguientes componentes:

```text
GET /productos/ofertas
        |
        v
ProductosController
        |
        v
ProductosService
        |
        v
obtenerProductosEnOferta()
        |
        v
ProductoOfertaDto[]
```

---
