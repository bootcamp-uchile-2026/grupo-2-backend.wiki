### `GET /productos/nuevosProductos`

Obtiene una lista de los productos nuevos tras navegar a través del menú de productos y categorías.



#### Respuesta

```json
[ 
{ 
"id": 103, 
"nombre": "Leche Entera 1 Litro", 
"precio": 1290, 
"precioOferta": null, 
"imagenUrl": "[https://ejemplo.cl/imagenes/leche.jpg](https://ejemplo.cl/imagenes/leche.jpg)" 
}, 
{ 
"id": 104, 
"nombre": "Pan Hallulla (Kg)", 
"precio": 1890, 
"precioOferta": 1590, 
"imagenUrl": "[https://ejemplo.cl/imagenes/pan.jpg](https://ejemplo.cl/imagenes/pan.jpg)" 
} 
] 

## DTO de salida 
`ProductoResumenNuevosDto[]` 

```