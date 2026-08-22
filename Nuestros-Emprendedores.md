# Nuestros Emprendedores

La funcionalidad **Nuestros Emprendedores** permite presentar en la página de inicio una selección de emprendedores asociados a EcoTienda.

Desde la perspectiva Backend, esta funcionalidad consiste en proporcionar información pública y resumida de los emprendedores que serán presentados en esta sección.

La construcción del carrusel o presentación visual corresponde a Frontend y Mobile.

---

## Objetivo

Proporcionar a Frontend y Mobile una selección de emprendedores para representar la sección **Nuestros Emprendedores** de la página de inicio.

---

## Responsabilidad Backend

El Backend deberá:

- Consultar los emprendedores registrados.
- Seleccionar únicamente información destinada a exposición pública.
- Aplicar el criterio de selección y orden definido por el negocio.
- Limitar la cantidad de resultados cuando corresponda.
- Entregar la información necesaria para representar cada emprendedor.
- Proporcionar los resultados a las aplicaciones cliente.

---

## Contrato de API

**Endpoint asociado:**

[GET /emprendedores](Endpoints#get-emprendedores)

**Query Parameter asociado:**

`cantidad`

**DTO de salida:**

[EmprendedorResumenDto[]](DTOs#emprendedorresumendto)

La definición del parámetro `cantidad`, método HTTP, ruta y respuesta se encuentra centralizada en [[Endpoints]].

La estructura de los datos públicos del emprendedor se encuentra centralizada en [[DTOs]].

---

## Reglas de Negocio

La información mostrada deberá corresponder únicamente a emprendedores habilitados para aparecer públicamente en EcoTienda.

La cantidad máxima de emprendedores devueltos podrá ser determinada mediante el parámetro `cantidad`.

> **Pendiente de definición:** establecer el criterio utilizado para seleccionar y ordenar a los emprendedores mostrados en la página de inicio.

Algunas alternativas que deberán ser definidas por el producto son:

- Emprendedores destacados.
- Orden rotativo.
- Selección manual.
- Orden según actividad reciente.

---

## Relación con la Página de Inicio

```text
Página de Inicio
      |
      v
Nuestros Emprendedores
      |
      v
GET /emprendedores
      |
      v
Backend
      |
      v
EmprendedorResumenDto[]
```