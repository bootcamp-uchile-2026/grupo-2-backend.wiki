### `GET /productos/nuevosProductos`

Obtiene una lista de productos incorporados recientemente al catálogo de EcoTienda.

#### Datos de entrada

No requiere body de entrada.

#### Respuesta exitosa

`200 OK`

#### Respuesta

```json
[
  {
    "id": 103,
    "nombre": "Leche Entera 1 Litro",
    "precio": 1290,
    "precioOferta": null,
    "imagenUrl": "https://ejemplo.cl/imagenes/leche.jpg"
  },
  {
    "id": 104,
    "nombre": "Pan Hallulla (Kg)",
    "precio": 1890,
    "precioOferta": 1590,
    "imagenUrl": "https://ejemplo.cl/imagenes/pan.jpg"
  }
]
```

#### DTO de salida

`ProductoResumenNuevosDto[]`

Ver definición completa en [[DTOs#ProductoResumenNuevosDto|DTOs - ProductoResumenNuevosDto]]