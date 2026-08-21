### `GET /productos/mas-vendidos?cantidad=5`

Obtiene una lista con los productos más vendidos.

#### Parámetro Query

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | Sí | Cantidad de productos más vendidos que se desea obtener. |

#### Ejemplo de solicitud

```http
GET /productos/mas-vendidos?cantidad=5
```

#### Respuesta

```json
[
  {
    "marca": "",
    "nombreProducto": ",
    "destacado": true,
    "precioOriginal": 62990,
    "precioDescuento": 28290,
    "descuentoProcentaje": 55,
    "puntuacion": null
  },
  {
    "marca": "",
    "nombreProducto": ".",
    "destacado": true,
    "precioOriginal": 98990,
    "precioDescuento": 62190,
    "descuentoProcentaje": 37,
    "puntuacion": 4
  }
]
```