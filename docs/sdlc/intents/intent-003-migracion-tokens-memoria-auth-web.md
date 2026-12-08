# `intent-003`: Eliminación de Tokens OIDC en `localStorage` (Brecha P0 `2A.2`) y Saneamiento de `AuthService`

- **ID:** `intent-003-migracion-tokens-memoria-auth-web`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` (listo para `spec`)
- **Orden de ejecución:** `3 / 8` (**Dependencias:** `intent-001`)
- **Entregables `v1.1` cubiertos:** **`V11-11`** (Checklist de Seguridad v2 **`2A.2`** — único control **P0** pendiente)
- **Hallazgos estáticos cubiertos:** **`A.1`** (tokens en `localStorage` con clave estática `'XXXX'`), **`B.3`** (método roto `getNonExpiredToken()` y rutas residuales `nw/v1/...` en `environment.default.ts`)
- **Rama base obligatoria:**
  - `ping-web`: ramificar e integrar **exclusivamente sobre `release/v1.1.0`** (preservando `V11-01`/`V11-02` y la regla de no auto-aprobación en UI `9b96d27`).

---

## 1. Objetivo

Cerrar de forma definitiva la brecha **P0 (`2A.2`)** en `ping-web` eliminando el almacenamiento de `access_token`, `refresh_token`, `id_token` y perfil autenticado en `localStorage` (así como el cifrado ilusorio con `CryptoJS.AES` y clave pública `'XXXX'`), migrando los tokens a **memoria RAM** de la aplicación Angular mientras se preserva una experiencia de usuario fluida ante **recarga de página (`F5`)**, **apertura de múltiples pestañas**, **renovación silenciosa coordinada** y **cierre por inactividad** en ambos *realms* (`ping-pro` 10 min y `ping-public` 30 min).

---

## 2. Alcance y Requisitos

### 2.1 En alcance
1. **Tokens OIDC exclusivamente en memoria RAM (`V11-11` / `A.1`):**
   - Refactorizar `AuthService` (`src/app/auth/auth.service.ts`) y `ApiInterceptor` (`src/app/interceptors/api.interceptor.ts`) para que `access_token`, `id_token`, `refresh_token` y `AuthenticatedUser` residan únicamente en estado privado en memoria dentro de `AuthService` / `SessionState`.
   - Eliminar `environment.localStorageKey: 'XXXX'` de `environment.default.ts` y retirar la dependencia `crypto-js` de `package.json` tras verificar que ningún otro módulo de `ping-web` la utiliza.
   - Conservar en `sessionStorage` (efímero por pestaña y borrado inmediatamente tras el canje OIDC en `RedirectAfterAuthenticationComponent`) únicamente los parámetros transitorios del handshake Authorization Code + PKCE (`_state`, `_nonce`, `_pkce_verifier`) y banderas no sensibles (`lang`, `pisac_logout_reason`, `LAST_ACTIVITY_KEY`).
2. **Experiencia de usuario sin fricción ante `F5` (recarga) y múltiples pestañas (Requisito obligatorio):**
   - **Recarga de página (`F5`) y navegación directa a rutas protegidas:** al inicializarse la SPA sin token en RAM, recuperar de forma transparente la sesión activa contra la cookie SSO `HttpOnly`/`Secure` de Keycloak (`/auth` en el mismo origen `https://pisac.shn.gob.ve`), evitando pedir credenciales de nuevo mientras la sesión de Keycloak no haya expirado por inactividad, sin bucles de redirección para visitantes anónimos y preservando la ruta interna destino (`to`).
   - **Sincronización multi-pestaña:** coordinar entre pestañas abiertas del mismo navegador (p. ej. vía `BroadcastChannel` + `Web Locks API` `navigator.locks` ya empleada en `REFRESH_LOCK_NAME`) la compartición en memoria de sesión/renovación de tokens, la marca de actividad (`SessionActivityService`) y el cierre inmediato de todas las pestañas cuando el usuario cierra sesión en cualquiera de ellas.
   - **Compatibilidad estricta con CSP y Cookies (`SameSite` / `frame-ancestors`):** el mecanismo elegido en `spec.md` (*silent check-sso* con `prompt=none` en iframe oculto mismo-origen, o flujo equivalente soportado por Keycloak 26.8.0 bajo `/auth`) **debe ser 100 % compatible** con las cabeceras de `ping-api/db/servidor/nginx-seguridad.conf` (`X-Frame-Options: SAMEORIGIN`, `Content-Security-Policy: frame-ancestors 'self'`, `script-src` sin scripts inline nuevos) y con los atributos `SameSite` / `Secure` / `HttpOnly` de las cookies de Keycloak tanto en producción (`same-origin` bajo `/auth`) como en desarrollo local (`localhost:4200` ↔ `localhost:8180`).
3. **Limpieza de deuda técnica en `AuthService` y `environment.default.ts` (`B.3`):**
   - Eliminar el método defectuoso y sin uso `AuthService.getNonExpiredToken()` (o unificar toda obtención de token vigente a través de `ApiInterceptor` + `refreshAccessToken()`).
   - Actualizar en `src/environments/environment.default.ts` las rutas residuales `downloadS124: 'nw/v1/Get_NW_Message'` y `downloadS124Messages: 'nw/v1/Get_NW_Messages'` a `nw/v2/...` (o retirarlas si fueron reemplazadas íntegramente por `downloadS124ExchangeSet`), verificando sus referencias en `src/app/`.
4. **Destrabe preventivo de `npm run ci:test` (`M-02` detectado en `04-review-deploy` de `intent-001`):**
   - Completar en `ping-web/src/shom2-dummy.ts` las 5 firmas stub faltantes (`CartoLayer` con constructor `(...args: any[])`, tipo/constante `ToolKey`, constantes `FEATURE_PROPERTY_DIFFERENCE` y `FEATURE_PROPERTY_NATURE`, y `getSphereRadius(arg?)`) —junto con el ajuste mínimo del mock heredado en `geometries-form.component.spec.ts` si aplica— para que `tsconfig.spec.json` compile limpio y `npm run ci:test` corra en verde.

### 2.2 Fuera de alcance
- Introducción de un servidor BFF (*Backend-For-Frontend*) con estado de sesión en `ping-api` (rompería la arquitectura `STATELESS` actual de `PingApiKeycloakSecurityConfig`).

---

## 3. Submódulos, Rutas Clave y Estrategia de Rama

| Componente | Rama Base / Integración | Archivos / Rutas Clave |
| :--- | :--- | :--- |
| **`ping-web`** | **`release/v1.1.0`** *(rama de trabajo ej. `feat/v1.1-auth-tokens-memoria` -> PR/merge a `release/v1.1.0`)* | `src/app/auth/auth.service.ts`, `src/app/auth/auth.service.spec.ts`, `src/app/auth/session-activity.service.ts`, `src/app/interceptors/api.interceptor.ts`, `src/app/components/pages/redirect-after-authentication/`, `src/app/app.module.ts` (`APP_INITIALIZER` si aplica), `src/environments/environment.default.ts`, `src/shom2-dummy.ts`, `package.json` |

---

## 4. Restricciones Aplicables de `.agent/rules/`

- **`arquitectura.md` §3.2:** Respetar la arquitectura Angular `NgModule` y el flujo `Component -> Facade/State -> Api -> HttpClient (Interceptors)`; ningún componente visual debe leer tokens directamente.
- **`convenciones.md` §1.3 y §2.2:** Comillas simples, indentación de 2 espacios, alias `@app/*` / `@env/*`, gestión limpia de suscripciones RxJS y notificaciones exclusivamente vía `AlertMessageService` + claves i18n (`es.json` y `en.json`).
- **`convenciones.md` §3.4:** Prohibido introducir secretos o claves de ofuscación en `src/environments/environment*.ts`; mantener compatibilidad con `--source-map=false`.

---

## 5. Criterios de Éxito Verificables

1. **Cero tokens en almacenamiento Web (`2A.2`):** tras iniciar sesión en `ping-pro` o `ping-public`, `Object.keys(localStorage)` y `Object.keys(sessionStorage)` no contienen `access_token`, `refresh_token`, `id_token`, `authenticated_user`, `_pkce_verifier` ni cadenas cifradas `U2FsdGVkX1...`.
2. **Persistencia fluida en `F5` y multi-pestaña:**
   - Al pulsar `F5` en una vista autenticada (ej. `/admin/...` o `/infosource/...`), el usuario conserva su sesión y permanece en la ruta actual sin pantalla de login intermedia mientras la sesión SSO de Keycloak siga vigente.
   - Al abrir una segunda pestaña del portal, reconoce la sesión activa; al ejecutar *Cerrar sesión* en la pestaña A, la pestaña B limpia su memoria RAM y redirige a `/`.
3. **Inactividad intacta:** tras superar `idleTimeoutMinutes` (`10 min` en `ping-pro`, `30 min` en `ping-public`) sin actividad de usuario, no se ejecuta renovación silenciosa, se cierra la sesión en Keycloak y `SessionTimeoutComponent` informa el motivo (`idle`).
4. **Calidad y compilación:** `crypto-js` eliminado de `package.json` (si no tiene otros usos), `0` referencias a `nw/v1/` en `src/`, `npm run lint` sin errores, `npm run build:prod` exitoso y suite `npm run ci:test` (incluyendo nuevos tests unitarios de `AuthService` y `ApiInterceptor`) en verde.

---

## 6. Preguntas Abiertas para `spec.md`

1. **Estrategia exacta de recuperación en `F5` y nuevas pestañas:** ¿combinamos **1)** transferencia rápida en memoria entre pestañas abiertas vía `BroadcastChannel` (latencia `~0 ms`, evita golpear Keycloak al abrir nueva pestaña) con **2)** *fallback* OIDC `prompt=none` (iframe oculto con `X-Frame-Options: SAMEORIGIN` o chequeo ligero condicionado a una bandera no sensible `pisac_has_session=1` para no ejecutar `prompt=none` en cada visita anónima pública)?
2. **Compatibilidad en desarrollo local (`localhost:4200` vs `localhost:8180`):** dado que en desarrollo local los puertos difieren (aunque ambos son `localhost`, considerados *same-site* por los navegadores modernos, pero distintos en `X-Frame-Options` si Keycloak envía `SAMEORIGIN`), ¿verificamos en el `spec` si `iframe` `prompt=none` requiere proxy `/auth` en `angular.json` (`proxy.conf.json`) para desarrollo local idéntico a Nginx en producción?
3. Confirmar si el canal SSE (`/secured-api/events` y `/admin-api/events`, que usa `event-source-polyfill` con cabecera `Authorization`) lee el token desde `AuthService.getToken()` en memoria y reconecta adecuadamente tras una renovación silenciosa.
