# Docker

## Propósito

Esta página documentará la **contenedorización de BuenOrigen Backend** cuando la configuración desarrollada por el integrante responsable esté disponible e integrada al repositorio. Docker facilita distribuir una aplicación y sus dependencias de ejecución mediante imágenes y contenedores.

## Estado de la implementación

**Pendiente de confirmar.** En los antecedentes revisados al 13 de octubre de 2026, la implementación de Docker y su documentación detallada están asignadas a otro integrante del equipo. No se ha validado un `Dockerfile`, `compose.yaml` / `docker-compose.yml`, imágenes, puertos expuestos ni configuración de variables de entorno finales.

**No confundir:** que Docker sea parte de las actividades del Hito 2 no significa que esté integrado y funcionando.

## Evidencias necesarias antes de marcar como implementado

| Elemento | Qué documentar cuando exista |
| --- | --- |
| `Dockerfile` | Ubicación, etapas de construcción, imagen base y proceso de arranque |
| Compose (si aplica) | Archivo y servicios definidos; no presuponer una base de datos |
| Puertos | Puerto del contenedor y publicación en el host |
| Variables | Nombres requeridos y mecanismo seguro de inyección, sin secretos |
| Build | Comando realmente probado y resultado |
| Ejecución | Comando de arranque probado y verificación de disponibilidad |
| Swagger | URL comprobada bajo Docker, si está habilitada |
| Persistencia | Volúmenes o almacenamiento, únicamente si existen |
| Logs | Forma de consultarlos y comportamiento ante errores |
| Seguridad | Exclusión de credenciales e información sensible de la imagen |

## Flujo previsto de documentación

```text
Configuración Docker entregada
            |
            v
Revisión de archivos integrados en develop
            |
            v
Construcción y ejecución verificadas
            |
            v
Registro de comandos, puertos y variables
            |
            v
Actualización de esta Wiki
```

## Comandos (solo referencia conceptual, NO validados)

Los siguientes comandos son ejemplos de Docker y **no se deben presentar como instrucciones específicas de BuenOrigen** mientras no se conozcan los archivos reales:

```bash
docker build -t buenorigen-backend .
docker run --rm -p <puerto-host>:<puerto-contenedor> buenorigen-backend
```

El comando exacto, nombre de imagen, puertos y variables dependerán de la implementación efectiva. No se incluyen instrucciones de Compose inventadas.

## Criterio de cierre

Marcar Docker como **implementado** solo cuando se haya revisado su integración a `develop` y exista una ejecución comprobable, con instrucciones reproducibles. El cambio correspondiente debe contar con un issue del backend vinculado al tablero `grupo-2` y su PR, conforme a [[Flujo de Git]].

## Referencias

- [[Instalación y Configuración Local]]
- [[Despliegue]]
- [[Flujo de Git]]
- [[OpenAPI y Swagger]]
