### `GET /productos/mas-vendidos?cantidad=5`

Obtiene una lista con los productos más vendidos.



#### Respuesta

```json
[
  {
    "marca": "",
    "nombreProducto": ",
    "destacado": true,
    "precioOriginal": 62990,
    "precioDescuento": 28290,
    "descuentoPorcentaje": 55,
    "puntuacion": null
  },
  {
    "marca": "",
    "nombreProducto": ".",
    "destacado": true,
    "precioOriginal": 98990,
    "precioDescuento": 62190,
    "descuentoPorcentaje": 37,
    "puntuacion": 4
  }
]
```

#### DTO de salida

`ProductoMasVendidoDto[]`

Ver definición completa en [[DTOs#ProductoMasVendidoDto|DTOs - ProductoMasVendidoDto]]