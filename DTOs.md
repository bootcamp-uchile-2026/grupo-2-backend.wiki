# DTOs

Los DTO (Data Transfer Objects) definen la estructura de los datos intercambiados entre el Backend de EcoTienda y sus clientes, principalmente las aplicaciones Frontend y Mobile.

Los DTO permiten establecer contratos explícitos respecto de los datos que recibe y devuelve la API.

Para cada servicio identificado se determinará si requiere:

- DTO de entrada.
- DTO de salida.
- Parámetros de ruta.
- Parámetros de consulta.
- Información de errores.

## DTO de Entrada y Salida

### DTO de Entrada

Representa la información proporcionada por el cliente hacia el Backend.

Puede utilizarse, por ejemplo, al crear o actualizar recursos.

### DTO de Salida

Representa la información que el Backend entrega como respuesta a Frontend o Mobile.

Los DTO de salida permiten controlar explícitamente qué información será expuesta por la API.

## ProductoResumenResponseDto

Se propone un DTO de salida para representar la información resumida de un producto requerida por los componentes de la página de inicio.

### Estructura Inicial

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `id` | number | Sí | Identificador único del producto |
| `nombre` | string | Sí | Nombre del producto |
| `precio` | number | Sí | Precio normal del producto |
| `precioOferta` | number | No | Precio de oferta cuando exista una oferta vigente |
| `imagenUrl` | string | Sí | URL de la imagen utilizada para representar el producto |

> **Pendiente de validación:** los atributos definitivos deberán comprobarse contra los datos requeridos por los diseños de Frontend y Mobile.

## DTO por Servicio

### Obtener Productos en Oferta

**Operación:**

`obtenerProductosEnOferta()`

**Entrada:**

No requiere DTO de entrada en la definición inicial.

**Salida:**

Lista de `ProductoResumenResponseDto`.

---

### Obtener Productos Populares

**Operación:**

`obtenerProductosPopulares()`

**Entrada:**

No requiere DTO de entrada en la definición inicial.

**Salida:**

Lista de `ProductoResumenResponseDto`.

---

### Obtener Nuevos Productos

**Operación:**

`obtenerProductosNuevos()`

**Entrada:**

No requiere DTO de entrada en la definición inicial.

**Salida:**

Lista de `ProductoResumenResponseDto`.

## Matriz Inicial de DTO

| Servicio | DTO Entrada | DTO Salida |
|---|---|---|
| Obtener productos en oferta | No requiere inicialmente | `ProductoResumenResponseDto[]` |
| Obtener productos populares | No requiere inicialmente | `ProductoResumenResponseDto[]` |
| Obtener productos nuevos | No requiere inicialmente | `ProductoResumenResponseDto[]` |