# ADR-0005 · Identidad y autenticación

- **Estado:** Aceptada
- **Fecha:** 2026-12-16
- **Actualizado:** 2026-12-17
- **Autores:** @DesamttoOMIA, @gajhomia
- **Temas:** 6
- **Fuente:** [Propuesta Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20431953), [respuesta de @gajhomia](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20456265), [respuesta a las 8 preguntas](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464216), [respuesta · Tema 6](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20464603) y [confirmación](https://github.com/DesamttoOMIA/omia-proyecto-cmms/discussions/11#discussioncomment-20492022).

## Contexto

OMIA ya opera en Microsoft 365 / Entra ID, por lo que el personal interno debe
entrar con su cuenta corporativa y su MFA. Los usuarios externos (clientes
finales, terceros) necesitan cuenta local con un segundo factor robusto. La
identidad debe separarse de la autorización (`AccesoUsuario`, ADR-0009).

## Decisión

- **Dos tipos de usuario:**
  - **OMIA** (personal interno): SSO con **Microsoft Entra ID** (Office 365 /
    Azure) vía `django-allauth` (`allauth.socialaccount`); restringido al
    tenant de OMIA (`ENTRA_TENANT_ID` por entorno); se rechazan cuentas
    Microsoft externas; sin contraseña local; el MFA lo gestiona Microsoft
    Entra ID. El primer login aprovisiona al usuario por email corporativo
    verificado y nace **sin `AccesoUsuario` activo** hasta que un `GLOBAL` le
    asigne rol y alcance.
  - **Invitado** (usuario externo): **solo por invitación** de un `GLOBAL`
    con token de un solo uso con caducidad (72 h) asociado al email. **La
    invitación es la aprobación**: no hay un segundo paso de aprobación manual
    (`pendiente`/`rechazado`). El invitado completa el registro, verifica su
    correo, define contraseña (mínimo 12 caracteres, validadores de Django y
    Argon2id) y configura **2FA TOTP obligatorio** vía `allauth.mfa` (código
    QR + 10 códigos de recuperación de un solo uso; opción "recordar este
    dispositivo" 30 días; reset solo por `GLOBAL` con auditoría). Al completar
    verificación de email y TOTP la cuenta queda **activa** automáticamente;
    un `GLOBAL` puede **bloquearla** en cualquier momento y la invitación
    puede revocarse o expirar antes de usarse. El rol/alcance se define al
    invitar o después; nace sin visibilidad hasta tener `AccesoUsuario`
    activo.
- **`django-allauth` 65.23.x** como solución única de autenticación y MFA
  (`allauth.socialaccount` con proveedor Microsoft, cuentas locales,
  verificación de email, recuperación de contraseña y `allauth.mfa`). La
  versión exacta queda fijada en `uv.lock`.
- **Superusuario local de emergencia (break-glass)** para `GLOBAL`, con TOTP,
  credenciales fuera del repositorio y procedimiento documentado.
- **Emails:** backend de consola en local y SMTP en producción.
- **App nativa:** si el spike elige Capacitor, el login Entra ID se hace con
  OIDC + PKCE en el navegador del sistema (ADR-0010).
- **Sincronizador:** la API desde la PWA usa cookie de sesión; el servicio de
  sincronización y la app nativa usan **JWT de corta duración emitido por
  Django** (ADR-0012; el spike confirma el mecanismo).

## Alternativas descartadas

- **`mozilla-django-oidc` 5.0.2** y **`django-two-factor-auth` 1.18.1:** no
  declaran soporte para Django 6.1 y habrían obligado a combinar dos librerías
  sin soporte declarado.
- **Registro abierto con aprobación:** expone un endpoint público de registro
  y exige rate limiting/CAPTCHA antes de exponerlo; se cambió a solo por
  invitación.

## Consecuencias

- Identidad (allauth) y autorización (`AccesoUsuario`) quedan separadas.
- El MFA de OMIA depende de Microsoft Entra ID; el de invitados depende de
  `allauth.mfa`.
- La superficie pública de registro desaparece; un `GLOBAL` controla quién
  puede ser invitado.

## Decisiones relacionadas

ADR-0002 (stack), ADR-0006 (sesiones y acceso), ADR-0008 (auditoría),
ADR-0010 (local-first), ADR-0012 (API y tokens).
