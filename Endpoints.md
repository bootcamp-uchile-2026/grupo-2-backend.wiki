# Endpoints

Esta página centraliza los endpoints inicialmente identificados para la API Backend de EcoTienda.

Cada endpoint representa una interfaz de comunicación entre el Backend y las aplicaciones Frontend y Mobile.

La documentación detallada de cada operación se encuentra disponible en la página de la funcionalidad correspondiente.

---

## Endpoints de la Página de Inicio

| Método | Endpoint | Funcionalidad | DTO de salida |
|---|---|---|---|
| `GET` | `/productos/ofertas` | [[Carrusel de Ofertas]] | `ProductoOfertaDto[]` |
| `GET` | `/productos/mas-vendidos?cantidad=5` | [[Productos más Populares]] | `ProductoMasVendidoDto[]` |
| `GET` | `/productos/nuevosProductos` | [[Novedades o Nuevos Productos]] | `ProductoResumenNuevosDto[]` |
| `GET` | `/emprendedores?cantidad=4` | [[Nuestros Emprendedores]] | `EmprendedorResumenDto[]` |
| `GET` | `/articulos?cantidad=3` | [[Artículos de nuestro Blog]] | `ArticuloResumenDto[]` |

---

# Productos

## `GET /productos/ofertas`

Obtiene los productos que poseen una oferta vigente.

**Funcionalidad asociada:**  
[[Carrusel de Ofertas]]

**DTO de salida:**  
`ProductoOfertaDto[]`

Ver definición en:

[[DTOs#ProductoOfertaDto|DTOs - ProductoOfertaDto]]

---

## `GET /productos/mas-vendidos?cantidad=5`

Obtiene una cantidad determinada de los productos más vendidos de EcoTienda.

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | Sí | Cantidad de productos que se desea obtener |

**Funcionalidad asociada:**  
[[Productos más Populares]]

**DTO de salida:**  
`ProductoMasVendidoDto[]`

Ver definición en:

[[DTOs#ProductoMasVendidoDto|DTOs - ProductoMasVendidoDto]]

---

## `GET /productos/nuevosProductos`

Obtiene los productos recientemente incorporados al catálogo de EcoTienda.

**Funcionalidad asociada:**  
[[Novedades o Nuevos Productos]]

**DTO de salida:**  
`ProductoResumenNuevosDto[]`

Ver definición en:

[[DTOs#ProductoResumenNuevosDto|DTOs - ProductoResumenNuevosDto]]

---

# Emprendedores

## `GET /emprendedores?cantidad=4`

Obtiene una selección de emprendedores registrados en EcoTienda.

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | No | Cantidad máxima de emprendedores que se desea obtener |

**Funcionalidad asociada:**  
[[Nuestros Emprendedores]]

**DTO de salida:**  
`EmprendedorResumenDto[]`

Ver definición en:

[[DTOs#EmprendedorResumenDto|DTOs - EmprendedorResumenDto]]

---

# Artículos

## `GET /articulos?cantidad=3`

Obtiene una selección de artículos publicados en el blog de EcoTienda.

### Query Parameter

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | No | Cantidad máxima de artículos que se desea obtener |

**Funcionalidad asociada:**  
[[Artículos de nuestro Blog]]

**DTO de salida:**  
`ArticuloResumenDto[]`

Ver definición en:

[[DTOs#ArticuloResumenDto|DTOs - ArticuloResumenDto]]

---

# Respuestas HTTP

Los endpoints de consulta definidos inicialmente utilizarán el método HTTP `GET`.

Una consulta procesada correctamente devolverá:

`200 OK`

Cuando una consulta no encuentre elementos, podrá devolver una lista vacía:

```json
[]
```

Esto indica que la solicitud fue procesada correctamente, pero no existen elementos que cumplan el criterio solicitado.

---

# Relación entre Endpoints y Backend

Los endpoints serán implementados mediante Controllers de NestJS.

Conceptualmente:

```text
Frontend / Mobile
        |
        | HTTP Request
        v
     Endpoint
        |
        v
    Controller
        |
        v
      Service
        |
        v
DTO de respuesta
```

Por ejemplo:

```text
GET /productos/mas-vendidos?cantidad=5
                |
                v
       ProductosController
                |
                v
        ProductosService
                |
                v
   obtenerProductosMasVendidos()
                |
                v
     ProductoMasVendidoDto[]
```

---

# Resumen

Actualmente se han identificado los siguientes endpoints para soportar la página de inicio de EcoTienda:

```text
GET /productos/ofertas

GET /productos/mas-vendidos?cantidad=5

GET /productos/nuevosProductos

GET /emprendedores?cantidad=4

GET /articulos?cantidad=3
```

Estos contratos serán documentados posteriormente mediante OpenAPI/Swagger y podrán evolucionar de acuerdo con las definiciones del producto y los siguientes hitos.