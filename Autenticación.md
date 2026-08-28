# Autenticación

## Funcionalidad 
Permite al usuario ingresar a la plataforma mediante la validación de sus credenciales.

---

## Objetivo
Validar la identidad del usuario y proporcionar el mecanismo necesario para acceder de forma segura a los recursos protegidos.

---

## Responsabilidad del Backend

El backend deberá:
1. Recibir las credenciales ingresadas por el usuario.
2. Validar las credenciales contra la información registrada.
3. Identificar al usuario correspondiente cuando las credenciales sean válidas.
4. Generar y entregar el mecanismo de autenticación necesario para acceder a los recursos protegidos.
5. Controlar los intentos fallidos de autenticación y aplicar las medidas de seguridad correspondientes.

---

## Contrato de API

**Endpoint asociado:**

[POST /auth/login](Endpoints#post-authlogin)

**DTO de entrada:**

[AutentificarUsuarioDto[]](DTOs#autentificarusuariodto)

La definición completa del método HTTP, query parameters y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos devueltos se encuentra centralizada en [[DTOs]].

---

## Reglas de negocio

- Las credenciales ingresadas deben estar asociadas a un único usuario registrado.
- El usuario tendrá un máximo de 3 intentos fallidos consecutivos de autenticación antes de aplicar una medida de restricción temporal.
- El contador de intentos fallidos deberá asociarse al usuario y no únicamente a la sesión del navegador.
- El sistema deberá contar con mecanismos adicionales para prevenir intentos masivos de autenticación sobre diferentes cuentas.
- Los intentos fallidos se contabilizarán cuando las credenciales proporcionadas no permitan autenticar correctamente al usuario.
- Las contraseñas no deberán almacenarse en texto plano y deberán utilizar un mecanismo seguro de hash.
- Las credenciales válidas permitirán generar el mecanismo de autenticación necesario para acceder a los recursos protegidos.

---

## Relación con Página de Cuenta de Usuario 

``` mermaid
flowchart TD
    A[Cuenta de Usuario] --> B[Ingresar]
    B --> C[POST /auth/login]
    C --> D{¿Credenciales válidas?}

    D -->|Sí| E[Usuario autenticado]
    D -->|No| F[Registrar intento fallido]

    F --> G{¿Alcanza 3 intentos?}
    G -->|No| B
    G -->|Sí| H[Aplicar restricción temporal]

    E --> I[Perfil de Usuario]
    I --> J[GET /usuario/me]
