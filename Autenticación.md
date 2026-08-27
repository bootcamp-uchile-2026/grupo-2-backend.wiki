# Autenticación

## Funcionalidad 
Permite al usuario ingresar a la plataforma mediante la validación de sus credenciales.

---

## Objetivo
Validar la identidad del usuario y proporcionar el mecanismo necesario para acceder de forma segura a los recursos protegidos.

---

## Responsabilidad del Backend

El backend deberá:
1. Recibir las credenciales del usuario.
2. Validar las credenciales proporcionadas.
3. Generar y entregar un mecanismo de autenticación para las solicitudes posteriores.

---

## Contrato de API

**Endpoint asociado:**

[POST /auth/login](Endpoints#post-authlogin)

**DTO de salida:**

[AutentificarUsuarioDto[]](DTOs#autentificarusuariodto)

La definición completa del método HTTP, query parameters y respuestas se encuentra centralizada en [[Endpoints]].

La estructura completa de los datos devueltos se encuentra centralizada en [[DTOs]].

---

## Reglas de negocio

- (Texto)
- (Texto)
- (Texto)

---

## Relación con Página de SubCategorías 

(Texto)
