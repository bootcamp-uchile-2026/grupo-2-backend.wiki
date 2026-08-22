# DTOs

Esta página centraliza los Data Transfer Objects utilizados por la API Backend de EcoTienda.

Los DTO permiten definir de forma explícita la estructura de los datos que recibe y devuelve cada servicio, facilitando la integración entre Backend, Frontend y Mobile.

---

## DTOs de Productos

### ProductoResumenNuevosDto

DTO de salida utilizado para representar productos incorporados recientemente al catálogo.

#### Utilizado por

`GET /productos/nuevosProductos`

Página relacionada:

[[Novedades o Nuevos Productos]]

#### Tipo

DTO de salida.

#### Estructura

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del producto |
| `nombre` | string | Sí | Nombre del producto |
| `precio` | number | Sí | Precio normal del producto |
| `precioOferta` | number \| null | No | Precio con descuento cuando corresponda |
| `imagenUrl` | string | Sí | URL de la imagen del producto |

#### Representación conceptual en TypeScript

```typescript
export class ProductoResumenNuevosDto {
  id: number;
  nombre: string;
  precio: number;
  precioOferta: number | null;
  imagenUrl: string;
}
```

#### Ejemplo

```json
{
  "id": 103,
  "nombre": "Leche Entera 1 Litro",
  "precio": 1290,
  "precioOferta": null,
  "imagenUrl": "https://ejemplo.cl/imagenes/leche.jpg"
}
```

#### Respuesta del servicio

El endpoint devuelve una lista:

```typescript
ProductoResumenNuevosDto[]
```

Ejemplo:

```json
[
  {
    "id": 103,
    "nombre": "Leche Entera 1 Litro",
    "precio": 1290,
    "precioOferta": null,
    "imagenUrl": "https://ejemplo.cl/imagenes/leche.jpg"
  }
]
```