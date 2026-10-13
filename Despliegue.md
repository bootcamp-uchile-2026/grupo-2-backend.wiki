# Despliegue

## Propósito

Esta página reunirá la configuración y el procedimiento para publicar **BuenOrigen Backend** fuera del entorno de desarrollo local y verificar la disponibilidad de sus interfaces HTTP.

## Estado

**Pendiente de confirmar.** El despliegue del Hito 2 está a cargo de otro integrante del equipo. No se dispone aquí de una configuración de infraestructura ya contrastada con la versión integrada en `develop`.

Por ello, **no se atribuye a BuenOrigen** un proveedor de nube, servidor, dominio, dirección IP, puerto público, URL de Swagger, base de datos ni herramientas de supervisión concretas.

> Los antecedentes de otros proyectos de práctica, como DeliveryTrack, **no deben trasladarse** automáticamente a la infraestructura de BuenOrigen.

## Información que debe completar el responsable

| Área | Información a verificar |
| --- | --- |
| Entorno | Proveedor o servidor utilizado y responsable técnico |
| Revisión desplegada | Rama, commit o versión publicada |
| Proceso de entrega | Pasos reproducibles desde el repositorio hasta ejecución |
| Ejecución | Runtime, contenedor o gestor de procesos realmente utilizado |
| Red | Puerto, dominio o URL pública confirmada |
| Configuración | Variables de entorno requeridas, sin divulgar secretos |
| API y Swagger | Endpoints accesibles y ubicación real de la documentación |
| Seguridad | Tratamiento de credenciales, acceso a la infraestructura y transporte HTTP/HTTPS |
| Registros | Procedimiento para consultar logs y diagnosticar incidentes |
| Recuperación | Reinicio, respaldo o rollback según los mecanismos efectivamente disponibles |

## Verificación funcional de despliegue

Cuando exista infraestructura operativa, registrar la evidencia de:

1. Inicio correcto de la versión desplegada.
2. Acceso HTTP a una ruta real de la API.
3. Contratos y respuestas acordes con [[Endpoints]] y [[DTOs]].
4. Swagger accesible solo en caso de estar habilitado en ese entorno.
5. Gestión segura de variables sensibles y revisión de errores.
6. Identificación del commit que se está ejecutando.

No publicar contraseñas, tokens, claves privadas, contenido de `.env` ni accesos administrativos dentro de la Wiki.

## Flujo conceptual de publicación

```text
Código aprobado en develop
           |
           v
Construcción y configuración según infraestructura real
           |
           v
Publicación de la versión
           |
           v
Verificación de API y documentación
           |
           v
Registro del resultado y actualización de la Wiki
```

Este esquema **no constituye un procedimiento de despliegue ejecutable**: será reemplazado por comandos, rutas y responsabilidades reales una vez comprobados.

## Criterio de cierre

Cambiar el estado a **implementado** solamente cuando existan ejecución y verificación documentadas, con issue y PR pertinentes vinculados al tablero `grupo-2`. Una URL o captura aislada no reemplaza el procedimiento reproducible.

## Referencias

- [[Instalación y Configuración Local]]
- [[Docker]]
- [[Flujo de Git]]
- [[Endpoints]]
- [[OpenAPI y Swagger]]
