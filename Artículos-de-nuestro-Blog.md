# Artículos de nuestro Blog

Esta funcionalidad permite obtener una selección de artículos publicados en el blog de EcoTienda para mostrarlos en la página de inicio.

El Backend será responsable de entregar la información resumida de los artículos. La representación visual mediante tarjetas corresponde a Frontend y Mobile.

---

### `GET /articulos?cantidad=3`

Obtiene una lista de artículos publicados en el blog de EcoTienda.

#### Parámetro Query

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | No | Cantidad máxima de artículos que se desea obtener. |

#### Ejemplo de solicitud

```http
GET /articulos?cantidad=3
```

#### Propósito

Permitir que Frontend y Mobile obtengan una selección de artículos para representar la sección **Artículos de nuestro Blog** de la página de inicio.

#### Datos de entrada

No requiere body de entrada.

Puede recibir el parámetro de consulta opcional:

```text
cantidad
```

#### Respuesta exitosa

`200 OK`

#### Respuesta

```json
[
  {
    "id": 15,
    "titulo": "Cómo reducir residuos en el hogar",
    "resumen": "Consejos prácticos para disminuir el uso de productos desechables.",
    "imagenUrl": "https://ejemplo.cl/imagenes/articulo-residuos.jpg",
    "slug": "como-reducir-residuos-en-el-hogar"
  },
  {
    "id": 16,
    "titulo": "Beneficios de comprar productos locales",
    "resumen": "Conoce el impacto positivo de apoyar a productores y emprendedores locales.",
    "imagenUrl": "https://ejemplo.cl/imagenes/articulo-local.jpg",
    "slug": "beneficios-productos-locales"
  }
]
```

#### DTO de salida

`ArticuloResumenDto[]`

Ver definición completa en [[DTOs#ArticuloResumenDto|DTOs - ArticuloResumenDto]]

---

## Reglas Iniciales

El Backend deberá:

- Obtener artículos publicados.
- Entregar únicamente información necesaria para la vista resumida.
- Permitir limitar la cantidad de artículos solicitados.
- Entregar un identificador o referencia que permita acceder posteriormente al artículo completo.

> **Pendiente de definición:** se deberá establecer el criterio de selección de los artículos mostrados en la página de inicio, por ejemplo, más recientes, destacados o seleccionados editorialmente.

---

## Relación Backend

```text
GET /articulos?cantidad=3
           |
           v
ArticulosController
           |
           v
ArticulosService
           |
           v
obtenerArticulos()
           |
           v
ArticuloResumenDto[]
```

---

## Responsabilidades

### Frontend / Mobile

- Mostrar imagen del artículo.
- Mostrar título y resumen.
- Construir las tarjetas de la sección.
- Mostrar la opción "Leer más".
- Navegar al detalle del artículo.

### Backend

- Consultar los artículos publicados.
- Aplicar el criterio de selección correspondiente.
- Limitar la cantidad de resultados cuando se indique.
- Entregar la información mediante `ArticuloResumenDto`.