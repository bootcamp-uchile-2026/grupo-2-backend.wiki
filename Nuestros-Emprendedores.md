# Nuestros Emprendedores

Esta funcionalidad permite obtener una selección de emprendedores asociados a EcoTienda para mostrarlos en la página de inicio.

El Backend será responsable de entregar la información de los emprendedores. La representación visual mediante tarjetas o carrusel corresponde a Frontend y Mobile.

---

### `GET /emprendedores?cantidad=4`

Obtiene una lista de emprendedores registrados en EcoTienda.

#### Parámetro Query

| Parámetro | Tipo | Requerido | Descripción |
|---|---|---|---|
| `cantidad` | number | No | Cantidad máxima de emprendedores que se desea obtener. |

#### Ejemplo de solicitud

```http
GET /emprendedores?cantidad=4
```

#### Propósito

Permitir que Frontend y Mobile obtengan la información necesaria para representar la sección **Nuestros Emprendedores** de la página de inicio.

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
    "id": 1,
    "nombre": "Nombre Apellido",
    "descripcion": "Emprendedora dedicada a la elaboración de productos sustentables.",
    "imagenUrl": "https://ejemplo.cl/imagenes/emprendedor-1.jpg"
  },
  {
    "id": 2,
    "nombre": "Nombre Apellido",
    "descripcion": "Emprendedor dedicado a productos reutilizables y de bajo impacto ambiental.",
    "imagenUrl": "https://ejemplo.cl/imagenes/emprendedor-2.jpg"
  }
]
```

#### DTO de salida

`EmprendedorResumenDto[]`

Ver definición completa en [[DTOs#EmprendedorResumenDto|DTOs - EmprendedorResumenDto]]

---

## Reglas Iniciales

El Backend deberá:

- Obtener emprendedores registrados en EcoTienda.
- Entregar la información necesaria para representar cada emprendedor.
- Permitir limitar la cantidad de resultados solicitados.
- Entregar únicamente información destinada a ser expuesta públicamente.

> **Pendiente de definición:** se deberá establecer el criterio utilizado para seleccionar y ordenar los emprendedores que serán mostrados en la página de inicio.

---

## Relación Backend

```text
GET /emprendedores?cantidad=4
            |
            v
EmprendedoresController
            |
            v
EmprendedoresService
            |
            v
obtenerEmprendedores()
            |
            v
EmprendedorResumenDto[]
```

---

## Responsabilidades

### Frontend / Mobile

- Mostrar la fotografía del emprendedor.
- Mostrar nombre y descripción.
- Construir el carrusel o presentación visual.
- Administrar navegación y comportamiento visual.

### Backend

- Consultar los emprendedores.
- Aplicar el criterio de selección correspondiente.
- Limitar la cantidad de resultados cuando se indique.
- Entregar los datos mediante `EmprendedorResumenDto`.