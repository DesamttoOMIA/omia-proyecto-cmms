# ADR-0005 · Identidad y autenticación

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 6
- **Fuente:** [Propuesta Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953) y [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456265).

## Contexto

OMIA ya opera en Microsoft 365 / Entra ID, por lo que el personal interno debe
entrar con su cuenta corporativa y su MFA. Los usuarios externos (clientes
finales, terceros) necesitan cuenta local con un segundo factor robusto. La
identidad debe separarse de la autorización (`AccesoUsuario`, ADR-0009).

## Decisión

- **Dos tipos de usuario:**
  - **OMIA** (personal interno): SSO con **Microsoft Entra ID** (Office 365 /
    Azure) vía `django-allauth`; restringido al tenant de OMIA
    (`ENTRA_TENANT_ID` por entorno); se rechazan cuentas Microsoft externas;
    sin contraseña local; el MFA lo gestiona Microsoft Entra ID. El primer
    login aprovisiona al usuario por email corporativo verificado y nace **sin
    `AccesoUsuario` activo** hasta que un `GLOBAL` le asigne rol y alcance.
  - **Invitado** (usuario externo): cuenta local con email + contraseña,
    verificación de correo y **2FA TOTP obligatorio** vía `allauth.mfa` (código
    QR + códigos de recuperación).
- **`django-allauth` 65.23.1** como solución única de autenticación y MFA
  (`allauth.socialaccount` con proveedor Microsoft, cuentas locales,
  verificación de email, recuperación de contraseña y `allauth.mfa`).
- **Superusuario local de emergencia (break-glass)** para `GLOBAL`, con TOTP,
  credenciales fuera del repositorio y procedimiento documentado.
- **Emails:** backend de consola en local y SMTP en producción.

## Alternativas descartadas

- **`mozilla-django-oidc` 5.0.2** y **`django-two-factor-auth` 1.18.1:** no
  declaran soporte para Django 6.1 y habrían obligado a combinar dos librerías
  sin soporte declarado.

## Consecuencias

- Identidad (allauth) y autorización (`AccesoUsuario`) quedan separadas.
- El MFA de OMIA depende de Microsoft Entra ID; el de invitados depende de
  `allauth.mfa`.
- El acceso de invitados queda supeditado al mecanismo de alta y aprobación.

## Decisiones relacionadas

ADR-0002 (stack), ADR-0006 (sesiones y acceso), ADR-0008 (auditoría).

## Propuestas abiertas

No forman parte de esta decisión; siguen en discusión en la discusión #11:

- **Mecanismo de alta de invitados:** registro abierto con aprobación de un
  `GLOBAL` (propuesta original de @DesamttoOMIA) frente a **solo por
  invitación** de un `GLOBAL` (sugerencia de @gajhomia).
- **Detalles del flujo de invitados** propuestos en el Tema 6 y supeditados al
  punto anterior: verificación de email obligatoria; estados `pendiente` /
  `aprobado` / `rechazado` / `bloqueado`; mientras está pendiente solo ve la
  pantalla "cuenta pendiente de aprobación"; aprobación desde Django Admin en
  el Módulo 0; contraseña de mínimo 12 caracteres con validadores de Django y
  Argon2id; TOTP con 10 códigos de recuperación de un solo uso, opción
  "recordar este dispositivo" 30 días y reset solo por `GLOBAL` con auditoría.
- **Login Entra ID en app nativa** con OIDC + PKCE en el navegador del sistema
  (requisito si se empaqueta con Capacitor; propuesta de @gajhomia).
