# Carrusel de Ofertas

La funcionalidad **Carrusel de Ofertas** permite que la página de inicio de EcoTienda presente una selección de productos que poseen una oferta vigente.

Desde la perspectiva Backend, esta funcionalidad consiste en identificar y proporcionar los productos que cumplen las condiciones definidas para ser considerados en oferta.

La construcción visual del carrusel, su navegación y comportamiento corresponden a Frontend y Mobile.

---

## Objetivo

Proporcionar a Frontend y Mobile la información necesaria para mostrar productos con ofertas vigentes en la página de inicio.

---

## Responsabilidad Backend

El Backend deberá:

- Consultar los productos del catálogo.
- Identificar los productos que poseen una oferta vigente.
- Aplicar las reglas de negocio asociadas a la vigencia de una oferta.
- Entregar la información necesaria para representar cada producto en oferta.
- Proporcionar los resultados requeridos por las aplicaciones cliente.

---

## Contrato de API

**Endpoint asociado:**

[GET /productos/ofertas](Endpoints#get-productosofertas)

**DTO de salida:**

[ProductoOfertaDto[]](DTOs#productoofertadto)

La definición del método HTTP, ruta y respuesta se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos de salida se encuentra centralizada en [[DTOs]].

---

## Reglas de Negocio

Para que un producto pueda aparecer en esta sección deberá cumplir las condiciones definidas para una oferta vigente.

La selección de los productos que cumplen estas condiciones corresponde al Backend.

> **Pendiente de definición:** establecer las reglas exactas de vigencia de una oferta, por ejemplo fecha de inicio, fecha de término, estado de publicación u otras condiciones definidas por el negocio.

---

## Relación con la Página de Inicio

```text
Página de Inicio
      |
      v
Carrusel de Ofertas
      |
      v
GET /productos/ofertas
      |
      v
Backend
      |
      v
ProductoOfertaDto[]
```