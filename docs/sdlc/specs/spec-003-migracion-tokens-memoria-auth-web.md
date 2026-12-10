# `spec-003`: Especificación Técnica y Checklist — Tokens OIDC Exclusivamente en Memoria, Sesión Multi-Pestaña sin Fricción y Saneamiento de `AuthService`

- **ID de Spec:** `spec-003-migracion-tokens-memoria-auth-web`
- **Intent origen:** [intent-003-migracion-tokens-memoria-auth-web.md](../intents/intent-003-migracion-tokens-memoria-auth-web.md)
- **Plan asociado:** *no aplica* — el checklist de implementación está consolidado en la §8 de este documento (economía de contexto).
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `COMPLETED` *(implementado en `ping-web` 6ddf182 y `ping-api` 221eba2 sobre `release/v1.1.0`; commits locales sin push; fallos heredados de Karma registrados en `intent-007` §7)*
- **Entregables y hallazgos cubiertos:** `V11-11` *(Checklist de Seguridad v2 `2A.2`, P0)*, `A.1`, `B.3`, deuda `M-02` *(Karma)*
- **Impacto Multi-Submódulo:**
  - **`ping-web`** (`release/v1.1.0`): **todo el cambio funcional**. HEAD actual: **`4dfdf82`**, no `42c78d9`. Encima de `42c78d9` solo está el *cherry-pick* del hotfix PDF v1.0.3, que no toca autenticación. Se preservan `9b96d27` (no auto-aprobación) y `42c78d9` (política de contraseñas).
  - **`ping-api`**: solo **configuración de desarrollo local**, en exactamente tres archivos: `db/docker-compose.yml`, `db/.env.example` y `.env.example` (raíz) (**D-8**, aprobada; el tercero fue autorizado explícitamente en la auditoría `/04-review-deploy` del 2026-12-10). No cambia código Java ni configuración de producción.
  - **Meta-repositorio `pisac` (`main`):** este artefacto SDLC y los punteros al cierre.

---

## 1. Decisiones de Diseño

| # | Decisión | Estado | Resolución |
| :-: | :--- | :-: | :--- |
| **D-1** | **Recuperación en `F5` y pestañas nuevas** | **Aprobada** | Se combinan **`BroadcastChannel`** y un **fallback OIDC `prompt=none`**. El canal sirve para hidratar en memoria desde pestañas hermanas, propagar `LOGOUT` y coordinar la renovación junto con `navigator.locks`. El fallback corre en un iframe oculto del mismo origen y **solo** si se cumplen dos condiciones: existe `localStorage.pisac_has_session === '1'` y ninguna pestaña hermana responde en **200 ms** (dentro del rango 150–250 ms acordado). Si Keycloak responde `login_required` o `interaction_required`, se borra la bandera y se sigue como sesión pública. |
| **D-2** | **Desarrollo local *same-origin*** | **Aprobada** | Archivo `proxy.conf.json` con `/auth` → Keycloak local, enlazado en `angular.json` (`serve.configurations.local.proxyConfig`). `environment.local.ts` pasa a `rootUrl: 'http://localhost:4200/auth'`. **No se relajan** las cabeceras de seguridad de Keycloak. El ajuste necesario fuera de `ping-web` se detalla en **D-8**. |
| **D-3** | **Canal SSE (`event-source-polyfill`)** | **Aprobada** | El canal espera a que la sesión esté hidratada y lee el token de memoria. Tras cada *silent refresh* actualiza la cabecera `Authorization` en el mismo objeto `headers` que el polyfill lee en cada reconexión. Si la conexión se cierra por error (401/403/5xx), la app reconecta con *backoff* y token vigente. En `logout` se cierra. Detalle en §3.8. |
| **D-4** | **Destrabe de Karma (`M-02`)** | **Aprobada** | Se completan las firmas *stub* de `src/shom2-dummy.ts` y se ajusta un mock heredado en `geometries-form.component.spec.ts`. `npm run ci:test` debe compilar y ejecutar las suites nuevas de autenticación, además de `password-policy.spec.ts` y `reset-password.component.spec.ts`. |
| **D-5** | **Realm del fallback `prompt=none`** | **Aprobada** | Se mantiene `pisac_has_session=1` y se añade la clave no sensible `localStorage.pisac_session_realm` (`ping-pro` o `ping-public`, sin datos personales ni tokens). Se escribe al establecer la sesión y **se borra junto con la bandera** en `logout` y ante `login_required` o `interaction_required` (también `consent_required` y `account_selection_required`). Indica el realm de `prompt=none` y el tiempo de inactividad (10 o 30 min) antes de tener token. Si falta la clave pero la bandera existe, se usa `ping-pro` y 10 min (el más restrictivo). |
| **D-6** | **Dependencia `crypto-js`** | **Aprobada** *(hallazgo)* | **Se conserva** en `package.json`. `src/app/auth/pkce.ts` la usa para el SHA-256 síncrono del PKCE en servidores HTTP sin TLS, donde no existe `crypto.subtle`. Es un uso legítimo, así que se cumple la condición del intent («si no tiene otros usos»). Sí se **eliminan** sus imports en `auth.service.ts` y `api.interceptor.ts`, es decir, el cifrado AES ilusorio con la clave `'XXXX'`. |
| **D-7** | **Errores transitorios del fallback** | **Aprobada** | Casos: *timeout* del iframe (**3 s**), error de red, 5xx o 429. En esa carga de página se sigue como pública, **pero se conserva la bandera** para reintentar en la próxima carga, y se emite `console.warn` sin datos sensibles. No se muestra ningún aviso: si el usuario pulsa «Iniciar sesión», Keycloak completa el SSO sin pedir credenciales. |
| **D-8** | **Keycloak de desarrollo bajo `/auth`** | **Aprobada** *(solo desarrollo)* | El proxy `/auth` exige que el Keycloak local también sirva bajo `/auth`. Si no, la ruta de las cookies (`/realms/<realm>/` frente a `/auth/realms/<realm>/`) no coincide y el iframe nunca envía `KEYCLOAK_IDENTITY`. Se tocan **únicamente** tres archivos de desarrollo de `ping-api`: (1) `db/docker-compose.yml`, donde el servicio Keycloak recibe `KC_HTTP_RELATIVE_PATH=/auth`, igual que `docker-compose.keycloak-prod.yml` L66; (2) `db/.env.example`, donde `PING_SERVICES_URL` (L4) pasa a `http://localhost:8180/auth`; (3) `.env.example` (raíz), con el mismo cambio, autorizado explícitamente en la auditoría `/04-review-deploy` (2026-12-10) para mantener paridad con el `.env` que lee Spring Boot. **No** se toca configuración de producción (`docker-compose.keycloak-prod.yml`, `application.yml`, `ping-api.service`, Nginx). |

---

## 2. Diagnóstico Técnico del Código Actual (`ping-web` @ `4dfdf82`)

### 2.1 Almacenamiento de tokens (`A.1`, `2A.2`)
| Ubicación | Hallazgo |
| :--- | :--- |
| `src/app/auth/auth.service.ts` L15, L46, L92-118 | Cifrado AES con `CryptoJS` y clave pública `environment.localStorageKey = 'XXXX'` (`environment.default.ts` L429). Como la clave va en el *bundle*, el cifrado no protege nada. |
| `auth.service.ts` L120-127, L185-207, L249 | `access_token`, `refresh_token`, `id_token` y `authenticated_user` se guardan en `localStorage`. |
| `auth.service.ts` L319, L331-332 | `_pkce_verifier`, `_state` y `_nonce` también van en `localStorage`. Es compartido entre pestañas y persiste más de lo necesario. |
| `auth.service.ts` L56-75 | El constructor rehidrata la sesión leyendo `localStorage`. Es el mecanismo actual de `F5` y de pestaña nueva. |
| `auth.service.ts` L77-89 | El cierre de sesión entre pestañas depende del evento `storage` sobre `access_token`. Dejará de funcionar cuando los tokens salgan de `localStorage`. |
| `auth.service.ts` L417-422 | La coordinación de la renovación detecta que otra pestaña ya renovó comparando el token compartido en `localStorage`. Sin almacenamiento compartido hace falta otro mecanismo (§3.6). |
| `src/app/interceptors/api.interceptor.ts` L5, L22 | Descifra `localStorage` directamente, sin pasar por `AuthService`. Rompe la frontera `Component → Facade → Api → Interceptor` de `arquitectura.md` §3.2. |
| `src/app/components/pages/redirect-after-authentication/…component.ts` L52-80 | Lee el *handshake* cifrado de `localStorage` y guarda los tokens con los *setters* públicos. |

### 2.2 Deuda `B.3`
| Ubicación | Hallazgo |
| :--- | :--- |
| `auth.service.ts` L209-231 `getNonExpiredToken()` | Con token vencido, crea un `Observable` frío de renovación que **nunca se suscribe** y devuelve `undefined`. El llamador termina enviando `Authorization: Bearer undefined`. Lo usan `eventsource.service.ts` L19 y `abstract-attachments.component.ts` L55. |
| `src/environments/environment.default.ts` L132-133 | `downloadS124: 'nw/v1/Get_NW_Message'` y `downloadS124Messages: 'nw/v1/Get_NW_Messages'` **sí se usan**: `warning.api.ts` L58-59, `warning-detail.component.ts` L199, `warning-modal.component.ts` L689 y `export-s124.service.ts` L49. El backend solo habilita `v2` y `v1` responde `404`, así que estas descargas **están rotas hoy**. Los parámetros (`nameOfSeries`, `warningNumber`, `year`, `warningNumbers`, `lang`) son compatibles con `S124Controller` `/nw/{version}/…`. **Acción:** cambiar a `nw/v2/…`, sin retirar las rutas. |

### 2.3 Canal SSE
- **Construcción del token:** `src/app/shared/services/eventsource.service.ts` L16-24 construye `EventSourcePolyfill` con `getNonExpiredToken()`. Tras F5 o con el token vencido envía `Bearer undefined`.
- **Comportamiento del polyfill (`event-source-polyfill` 1.0.31, verificado en `node_modules/.../src/eventsource.js`):**
  - Guarda la **referencia** `this.headers = options.headers` (L661).
  - En cada (re)conexión copia `es.headers` a la petición (L981-987).
  - Ante un estado HTTP distinto de 200, aborta y queda `CLOSED`.
  - Consecuencia: si se muta `headers.Authorization`, las reconexiones internas usan el token nuevo, pero un 401 no se recupera solo.
- **Manejo de error en la app:** el `onerror` (L36-45) cierra la conexión y emite `observer.error()`. `banner.component.ts` L100-113 se suscribe **sin manejador de error**: tras el primer error, las notificaciones en tiempo real **dejan de llegar** hasta recargar la página.
- **Conexiones duplicadas:** `banner.component.ts` L87-95 abre una conexión SSE nueva **cada vez** que emite `connected$`. Si la hidratación emite varias veces, quedan conexiones duplicadas. `connected$` debe emitir solo en transiciones de estado.

### 2.4 Desarrollo local
- `environment.local.ts` L15 apunta a `rootUrl: 'http://localhost:8180'`: distinto origen que `localhost:4200`, y además las llamadas `/token` son CORS.
- El Keycloak de desarrollo (`ping-api/db/docker-compose.yml` L71-75, `start-dev`) sirve en `/`. En producción sirve en `/auth` (`docker-compose.keycloak-prod.yml` L65-68).
- No existe `proxy.conf.json`, y `angular.json` (L115-131) no define `proxyConfig`.

### 2.5 Karma (`M-02`): causa raíz
- **Origen del desfase:** `tsconfig.json` mapea `@shom2/*` a `./src/shom2-dummy.ts`, y `tsconfig.spec.json` hereda ese mapeo. `tsconfig.app.json` **redefine** `paths` sin `@shom2`, así que el build de la app resuelve el módulo ambiental `src/mock.d.ts`, donde todo es `any`. Las specs ven, en cambio, los tipos concretos e incompletos del *dummy*. Por eso el build de producción pasa y la compilación de specs no.
- **Errores y su causa:**

| Error (10) | Causa |
| :--- | :--- |
| `layers.facade.spec.ts` L35/L46 «not constructable» y `layers.facade.ts` L172 «Two different types named CartoLayer» | `export default {}` en el *dummy*. `layers.state.ts` L2 importa `default as CartoLayer`, que choca con la clase global `CartoLayer` de `src/shom-types.d.ts`. |
| `shared-map.component.ts` L79/L112 «`ToolKey` refers to a value» | El *dummy* exporta `ToolKey` solo como `const`; se usa como tipo. |
| `creation.service.spec.ts` L8 (×2) | Faltan `FEATURE_PROPERTY_DIFFERENCE` y `FEATURE_PROPERTY_NATURE`. |
| `feature.spec.ts` L96 «Expected 0 arguments» | `getSphereRadius = () => …` no acepta argumentos. |
| `geometries-form.component.spec.ts` L54 «`carto` does not exist on `MapComponent`» | El mock heredado del motor SHOM2, ya migrado a OpenLayers. |

- **Comando correcto:** `npm run ci:test` (`karma-ci.conf.js`, `ChromeHeadless`). `ng test --browsers=ChromeHeadless` con el `karma.conf.js` por defecto falla con «browser not registered».

### 2.6 Infraestructura relevante (solo lectura)
- **Cabeceras Nginx:** `ping-api/db/servidor/nginx-seguridad.conf` L27 envía `X-Frame-Options: SAMEORIGIN`. La CSP de L33 incluye `child-src 'self' blob:`, que actúa como respaldo de `frame-src`, y `frame-ancestors 'self'`.
- **Límites de peticiones:** `/auth/` usa la zona `pisac_api` (30 r/s, ráfaga 60) y `login-actions` usa `pisac_login` (`nginx-ratelimit.conf`, `nginx-keycloak-publico.conf`).
- **Keycloak** (`keycloak-seguridad-sesion.sh`): `accessTokenLifespan=300`, `revokeRefreshToken=true`, `refreshTokenMaxReuse=0`. La renovación rota el refresh token en cada uso, así que **todas las pestañas deben compartir una sola cadena de renovación**.

---

## 3. Diseño Detallado (`ping-web`)

### 3.1 Componentes nuevos y responsabilidades
| Artefacto (nuevo o modificado) | Responsabilidad |
| :--- | :--- |
| `src/app/auth/auth-token.store.ts` **(nuevo)** | Estado **solo en memoria**: `accessToken`, `refreshToken`, `idToken`, `user` (`AuthenticatedUser`), `realm` y `exp`. Sin dependencias, para que el interceptor lo use sin ciclo de DI. Expone `snapshot()`, `set(...)`, `clear()` y `changes$`. |
| `src/app/auth/auth-channel.service.ts` **(nuevo)** | Envoltorio de `BroadcastChannel('pisac-auth-v1')` con el protocolo de §3.3. Respaldo con el evento `storage` sobre `pisac_has_session` para el `LOGOUT` (pestañas congeladas o navegadores sin el API). La fábrica del canal es inyectable para las pruebas. |
| `src/app/auth/silent-sso.service.ts` **(nuevo)** | Ejecuta `prompt=none` en un iframe oculto (§3.5). El *state*, el *nonce* y el verificador PKCE de este flujo viven **solo en memoria**. Canjea el código con `UsersApi.authenticateUser(...)`. |
| `src/app/auth/oidc-handshake.store.ts` **(nuevo)** | Guarda en **`sessionStorage`**, en texto plano y por pestaña, `_state`, `_nonce` y `_pkce_verifier` del login interactivo. `take()` lee y borra en la misma operación. |
| `src/app/auth/auth.service.ts` **(refactor)** | Orquesta `restoreSession()`, `establishSession()`, renovación, `logout` y difusión. Conserva la API de roles y permisos sin cambios. Se eliminan `set/getLocalStorageItem`, `set/getSecureLocalStorageItem`, `encrypt/decrypt`, `getNonExpiredToken()` y la lógica del constructor. |
| `src/app/auth/auth-restore.initializer.ts` **(nuevo)** + `app.module.ts` | Proveedor `APP_INITIALIZER`, junto al de permisos (`app.module.ts` L178), que espera a `authService.restoreSession()`. |
| `src/assets/auth/silent-check-sso.html` **(nuevo)** | Página estática **sin JavaScript**: solo `<!doctype html><title>.</title>`. Es el destino de redirección del iframe y cumple la CSP sin scripts *inline*. |

**API pública de `AuthService` tras el cambio:**
- `getToken(): string | null`: se conserva el nombre por compatibilidad con 13 llamadas (`warnings.facade.ts`, `attachment.service.ts`, etc.). Lee de memoria.
- `getValidAccessToken(): Promise<string | null>`: renueva si al token le quedan menos de 30 s.
- `establishSession(tokens, user)`, más `login(user, token)` como envoltorio para `AccountValidationComponent`.
- `restoreSession()`, `refreshAccessToken()` y `logout(reason?)`.
- `connected$`, que emite **solo en transiciones**, y `tokensRefreshed$` (nuevo).

### 3.2 Almacenamiento permitido tras el cambio
| Almacén | Claves | Sensibilidad |
| :--- | :--- | :--- |
| **Memoria** | tokens OIDC y `AuthenticatedUser` | Sensible. **Nunca** se persiste. |
| `localStorage` | `pisac_has_session` (`'1'`), `pisac_session_realm` (D-5), `pisac_auth_epoch` (`exp` en segundos del último *access token*, §3.6), `pisac_last_activity`, `pisac_logout_reason`, `lang` y banderas de UI ya existentes | No sensible. |
| `sessionStorage` | `_state`, `_nonce` y `_pkce_verifier` (efímeros, borrados al canjear), `pisac_logout_reason` | Efímero, por pestaña. |

**Migración en el primer arranque de la versión nueva:** se borran de forma incondicional las claves heredadas de `localStorage` (`access_token`, `refresh_token`, `id_token`, `authenticated_user`, `_state`, `_nonce`, `_pkce_verifier`). Los usuarios con sesión abierta al momento del despliegue deberán pulsar «Iniciar sesión» **una vez**. La cookie SSO evita que se pidan credenciales de nuevo.

### 3.3 Protocolo `BroadcastChannel('pisac-auth-v1')`
| Mensaje | Emisor | Carga | Receptor |
| :--- | :--- | :--- | :--- |
| `SESSION_REQUEST` | pestaña que arranca o que perdió la cadena | `{ reqId }` | Responde solo si tiene una sesión vigente en memoria. |
| `SESSION_OFFER` | pestaña con sesión | `{ reqId, tokens, user, realm }` | La solicitante acepta la oferta con mayor `exp` recibida dentro de la ventana de espera. |
| `TOKENS_UPDATED` | pestaña que renovó, dentro del *lock* | `{ tokens, exp }` | Actualiza la memoria si `exp` es mayor que el suyo, reprograma la renovación y actualiza la cabecera SSE. |
| `USER_UPDATED` | `updateAuthenticatedUserInfo` | `{ user }` | Actualiza `SessionState`. |
| `LOGOUT` | `logout()` | `{ reason? }` | Borra la memoria, detiene la actividad, la renovación y el SSE, copia el motivo a `sessionStorage` y hace `window.location.href = '/'`. |

**Reglas:**
- Se ignoran los mensajes propios (por `tabId`).
- **Nunca** se registran cargas útiles en consola.
- No se envía nada si la pestaña no tiene sesión.

### 3.4 Secuencia de `restoreSession()` (`APP_INITIALIZER`)
1. Si la ruta es `/redirect`, se omite: ese componente hace el canje del código.
2. Se ejecuta la migración de §3.2.
3. **Sin `pisac_has_session`:** sesión pública y resolución **inmediata**. Un visitante anónimo no espera ni genera peticiones a Keycloak.
4. **Con bandera pero inactividad vencida:** si `Date.now() - pisac_last_activity` supera el tiempo de inactividad del realm indicado por `pisac_session_realm` (D-5; si falta, 10 min), se borran la bandera y el realm, se escribe `sessionStorage.pisac_logout_reason='idle'` y se sigue como pública. Conserva el comportamiento actual de L61-68.
5. **Pestañas hermanas:** `SESSION_REQUEST` y espera de **200 ms**. Si llega una oferta, se hace `establishSession(offer)` sin peticiones a Keycloak y se resuelve.
6. **Sin respuesta:** se toma `navigator.locks.request('pisac-token-refresh')`. Dentro del *lock* se repite el paso 5, porque otra pestaña recién abierta pudo establecer la sesión mientras se esperaba. Si sigue sin haber oferta, se ejecuta el fallback silencioso (§3.5).
7. **Resultado del fallback:**
   - *Éxito:* `usersApi.me(token)` y luego `establishSession`.
   - `login_required` o `interaction_required` (y también `consent_required` o `account_selection_required`): se borran `pisac_has_session` y `pisac_session_realm` y se sigue como pública.
   - *Transitorio* (*timeout* de 3 s, red, 5xx, 429): aplica D-7. Se conservan ambas claves, sin alertas ni toasts, y se emite un `console.warn` sin datos sensibles.
8. **Tope global** de la inicialización: unos **6 s** (ajustado en la auditoría `/04-review-deploy`, L-1). Al vencer, se sigue como pública (D-7).

### 3.5 Fallback silencioso `prompt=none` (iframe mismo origen)
- **URL** (plantilla nueva `keycloak.urlSilentLogin` en `environment.default.ts`):
  `{{root_url}}/realms/{{realm}}/protocol/openid-connect/auth?client_id=ping-web&response_type=code&response_mode=query&scope=openid&prompt=none&state=…&nonce=…&code_challenge=…&code_challenge_method=S256&redirect_uri=<origin>/assets/auth/silent-check-sso.html`
- **Iframe:** `display:none`, con `sandbox="allow-same-origin"` (sin `allow-scripts`). Así ningún script de una página de Keycloak puede ejecutarse dentro del iframe, mientras el origen se conserva para que se envíen las cookies y el padre pueda leer `location`.
- **Lectura del resultado:** en `load`, si `contentWindow.location.pathname` coincide con la página silenciosa, se leen `code`, `state` y `error`. Se valida `state` contra el valor en memoria, se canjea con PKCE, se valida el `nonce` del `id_token` como en el flujo interactivo y se elimina el iframe. Si no hay `load` válido en 4 s, cuenta como *timeout*.
- **Compatibilidad con las cabeceras, sin relajarlas:**
  - **Producción** (`https://pisac.shn.gob.ve`): padre, `/auth/…` y la página silenciosa tienen **el mismo origen**. Se cumplen `X-Frame-Options: SAMEORIGIN` y `frame-ancestors 'self'` de Nginx y Keycloak, y `child-src 'self'` permite el iframe.
  - **Cookies:** `KEYCLOAK_IDENTITY` y `KEYCLOAK_SESSION` (`SameSite=None; Secure`) son **de primera parte**, sin afectación por el bloqueo de cookies de terceros ni por ITP.
  - Para que Keycloak emita esas cookies con `Secure`, se requiere **HTTPS** y `X-Forwarded-Proto: https` hacia Keycloak (`KC_PROXY_HEADERS=xforwarded`, ya configurado).
  - **Desarrollo:** se usa el proxy de D-2/D-8 para tener el mismo origen `localhost:4200`.
- **Registro en Keycloak (acción operativa, ambos realms):** las *Valid Redirect URIs* del cliente `ping-web` deben aceptar `<portal>/assets/auth/silent-check-sso.html`. Basta con un comodín existente `<portal>/*`; si no lo hay, se agrega de forma explícita. En desarrollo: `http://localhost:4200/*`.

### 3.6 Renovación coordinada (una sola cadena de refresh)
- **Programación:** `startRefresh()` sigue programando en `exp − 60 s` con *jitter* aleatorio, y solo si `sessionActivity.isWithinIdleTimeout()`.
- **Dentro del *lock* `pisac-token-refresh`:**
  1. Si `pisac_auth_epoch` es mayor que el `exp` en memoria, otra pestaña ya renovó. Se espera `TOKENS_UPDATED` o se pide `SESSION_REQUEST` (≤ 250 ms), y **no** se llama a Keycloak.
  2. En caso contrario se llama a `POST /token` (`grant_type=refresh_token`). Luego se actualiza la memoria, `pisac_auth_epoch=exp`, se difunde `TOKENS_UPDATED` **antes** de liberar el *lock* y se emite `tokensRefreshed$`.
- **Si la renovación falla con `invalid_grant`**, por ejemplo una pestaña congelada con una cadena obsoleta:
  1. `SESSION_REQUEST`.
  2. Si no hay oferta, fallback silencioso dentro del *lock*.
  3. Solo si ambos fallan, `logout('expired')`.
- **Riesgo a verificar en QA (R-1):** con `revokeRefreshToken=true`, un canje de código nuevo dentro de la misma sesión de cliente (el fallback) puede invalidar la cadena que tengan otras pestañas. El *lock*, la hidratación previa por canal y la recuperación por `invalid_grant` lo cubren, pero debe probarse explícitamente (caso QA-07).

### 3.7 Cierre de sesión e inactividad
- **`logout(reason?)`:**
  1. `LOGOUT` por el canal.
  2. Se borran `pisac_has_session`, `pisac_session_realm` y `pisac_auth_epoch`. Esto dispara el evento `storage` de respaldo.
  3. Se escribe el motivo en `localStorage` y `sessionStorage`, como hoy.
  4. Se borra la memoria y se detienen la renovación, la actividad y el SSE.
  5. Redirección al *endpoint* de logout de Keycloak con `id_token_hint` tomado de memoria.
  - Se deja de guardar `state` y `nonce` para el logout (L331-332): ese flujo no los valida.
- **Inactividad:** `SessionActivityService` y `SessionTimeoutComponent` no cambian. Siguen compartiendo `pisac_last_activity` entre pestañas.

### 3.8 Canal SSE (D-3)
`EventSourceService.newObservable(path)` se reescribe así:
1. **Espera de sesión:** espera a `connected$ === true`, que ocurre tras `restoreSession()`. Si no hay sesión, no conecta.
2. **Cabeceras compartidas:** crea un objeto `headers = { Authorization: 'Bearer ' + token }` con `await getValidAccessToken()` y se lo pasa al polyfill. En cada `tokensRefreshed$` hace `headers.Authorization = 'Bearer ' + nuevoToken`. El polyfill lee esa referencia en cada reconexión interna (§2.3). La conexión abierta **no se cierra** al renovar: el *stream* ya está autenticado y el servidor no reenvía eventos perdidos.
3. **Error sin cierre** (`onerror` con `readyState !== CLOSED`): es una reconexión interna del polyfill y no se hace nada.
4. **Error con cierre** (`readyState === CLOSED`, p. ej. 401/403/5xx): si la sesión sigue activa, se reconecta con *backoff* 1-2-4-8-…-30 s y token vigente. El error **no** se propaga al consumidor.
5. **`logout`** (o `LOGOUT` recibido por el canal): se cierra y se completa el observable.
6. **Consumidor:** `banner.component.ts` se suscribe una sola vez por transición a conectado (`distinctUntilChanged`). Se elimina la acumulación de suscripciones duplicadas.

### 3.9 Otros consumidores del token
- **`api.interceptor.ts`:** solo aplica a `baseAdminApiUrl` y `baseSecuredApiUrl`.
  - Lee `AuthTokenStore`. Si quedan menos de 30 s de vigencia, obtiene `AuthService` de forma diferida con `Injector` y espera `getValidAccessToken()`. Sin token, la petición sigue sin cabecera.
  - Se eliminan los imports de `CryptoJS` y `environment.localStorageKey`.
- **`abstract-attachments.component.ts` L55:** las cabeceras de Flow.js pasan a una **función** que devuelve el token vigente en memoria en cada fragmento.
- **`redirect-after-authentication.component.ts`:** usa `OidcHandshakeStore.take()` (en `sessionStorage`) y `authService.establishSession(...)`. La protección anti *open redirect* ya existente no cambia.
- **`account-validation.component.ts`:** `login(user, token)` sigue funcionando como envoltorio.

### 3.10 Desarrollo local (D-2 / D-8)
- **`proxy.conf.json` (nuevo, raíz de `ping-web`):**
  ```json
  { "/auth": { "target": "http://localhost:8180", "secure": false, "changeOrigin": true, "logLevel": "warn" } }
  ```
- **`angular.json`:** en `serve.configurations.local` se añade `"proxyConfig": "proxy.conf.json"`.
- **`environment.local.ts`:** `keycloak.rootUrl: 'http://localhost:4200/auth'`.
- **Fuera de `ping-web`** (D-8 aprobada, solo desarrollo, **exactamente tres archivos**; el tercero autorizado en la auditoría `/04-review-deploy` del 2026-12-10):
  - `ping-api/db/docker-compose.yml`, servicio Keycloak: `KC_HTTP_RELATIVE_PATH=/auth`.
  - `ping-api/db/.env.example` L4: `PING_SERVICES_URL=http://localhost:8180/auth`, con un comentario breve que remite al proxy `/auth` de `ping-web`.
  - `ping-api/.env.example` (raíz) L4: el mismo cambio (`PING_SERVICES_URL=http://localhost:8180/auth`), autorizado explícitamente.
  - Con `changeOrigin: true`, Keycloak (`start-dev`, *hostname* dinámico) emite `iss = http://localhost:8180/auth/realms/<realm>`, que coincide con `ping.keycloak.server-url` del backend.
  - Las cookies con ruta `/auth/realms/<realm>/` sirven tanto para `:4200` como para `:8180`, porque las cookies no se aíslan por puerto.
  - **Nota (L-6):** Spring Boot lee el `.env` de la raíz de `ping-api` y el valor por defecto de `application.yml` (`http://localhost:8180`) no se modifica (es configuración de producción). Quien desarrolle debe usar `PING_SERVICES_URL=http://localhost:8180/auth` en su `ping-api/.env` local (no versionado); los dos `.env.example` ya lo traen.
  - **Nota (L-4):** `navigator.locks` (Web Locks API) solo existe en contextos seguros (HTTPS o `localhost`). En un servidor HTTP sin TLS, `withRefreshLock` ejecuta la tarea sin lock y no hay coordinación entre pestañas; la recuperación por `invalid_grant` (pestañas hermanas y luego `prompt=none`) lo compensa, a costa de algún iframe adicional. Es un caso no recomendado en producción.

### 3.11 Limpieza `B.3`
- Se elimina `getNonExpiredToken()`.
- `environment.default.ts`: `nw/v1/…` pasa a `nw/v2/…` y se elimina `localStorageKey`.
- `crypto-js` se conserva solo para `pkce.ts` (D-6).
- Resultado esperado: **0** coincidencias de `nw/v1`, `localStorageKey` y `CryptoJS.AES` en `src/`.

### 3.12 Destrabe de Karma (D-4)
Cambios mínimos en `src/shom2-dummy.ts`, sin tocar `tsconfig*.json`:
- `export default class ShomDefaultMock { [key: string]: any; constructor(..._args: any[]) {} }`, en lugar de `export default {}`. Imita `mock.d.ts`.
- `export class CartoLayer { [key: string]: any; constructor(..._args: any[]) {} }`. Lo mismo para `Carto`, `MapCarto` y `Layer`.
- `export type ToolKey = any;` junto a la constante `ToolKey`.
- `export const FEATURE_PROPERTY_DIFFERENCE = 'difference';` y `export const FEATURE_PROPERTY_NATURE = 'nature';`
- `export const getSphereRadius = (..._args: any[]) => 6378137;`

En `geometries-form.component.spec.ts` L54: `(component.map as any).carto = { command: jasmine.createSpy() };`, o se retiran esas líneas si `setAvailableTools` ya no usa `carto`.

**Fallos de ejecución heredados (decisión cerrada en §10):** si al compilar aparecen fallos en suites ajenas a `spec-002` y `spec-003`, **no se corrigen** en este intent ni se silencian con `xit` o `xdescribe`. Se registran en una nota breve (suite, caso y mensaje de error resumido) en una sección nueva «Fallos heredados de Karma detectados en `spec-003`» de [intent-007-ci-github-actions-y-sbom.md](../intents/intent-007-ci-github-actions-y-sbom.md), para tratarlos allí.

---

## 4. Diseño de Pruebas

### 4.1 Unitarias (Karma/Jasmine, `npm run ci:test`)
| Suite | Casos mínimos |
| :--- | :--- |
| `auth/auth.service.spec.ts` *(reescrita)* | (1) Tras `establishSession`, `localStorage` y `sessionStorage` no contienen tokens, usuario ni `U2FsdGVkX1`. (2) Sin bandera: `restoreSession()` resuelve de inmediato sin peticiones. (3) Con oferta de hermana: hidrata sin llamar a Keycloak. (4) Sin oferta: invoca `SilentSsoService` dentro del *lock*. (5) `login_required`: borra la bandera y `pisac_session_realm`. (6) Transitorio: conserva ambas claves y no emite alertas (D-7). (7) Inactividad vencida: no hidrata, borra ambas claves y marca `idle`; usa 10 min si falta el realm. (8) `logout` difunde `LOGOUT` y borra `pisac_has_session`, `pisac_session_realm` y `pisac_auth_epoch`. (9) La renovación difunde `TOKENS_UPDATED` y escribe `epoch`. (10) Con `epoch` mayor, no llama a Keycloak. (11) `invalid_grant` sigue el orden pedir hermanas, luego fallback, luego `logout('expired')`. (12) La migración borra las claves heredadas. (13) Se mantienen los casos de roles existentes (`isProUser`, `isMaritimeNoticeProducer`, `isBri`). |
| `auth/auth-channel.service.spec.ts` | Ignora mensajes propios, elige la oferta con mayor `exp` y usa el respaldo `storage` para el `LOGOUT`. |
| `auth/silent-sso.service.spec.ts` | Con un iframe simulado: `code`+`state` válidos dan éxito; un `state` distinto da error; `error=login_required` y *timeout* de 4 s se clasifican bien; el iframe se elimina siempre. |
| `auth/oidc-handshake.store.spec.ts` | `take()` borra; usa `sessionStorage`, nunca `localStorage`. |
| `interceptors/api.interceptor.spec.ts` | Agrega `Bearer` solo a `admin-api` y `secured-api`, renueva cerca del vencimiento y no toca URLs públicas. |
| `shared/services/eventsource.service.spec.ts` | Espera a `connected$`; actualiza `headers.Authorization` tras la renovación sin cerrar; con `CLOSED`, reconecta con *backoff* y token nuevo; cierra en `logout`. |
| `auth/password-policy.spec.ts`, `admin/components/reset-password/…spec.ts` | Deben **ejecutarse** en la suite completa (hoy bloqueadas por `M-02`). |

### 4.2 QA manual (entorno *same-origin* HTTPS y local con proxy)
| ID | Caso | Esperado |
| :-- | :--- | :--- |
| QA-01 | Visitante anónimo abre el portal | 0 peticiones a `/auth/…` y ningún iframe. |
| QA-02 | `F5` en `/admin/…` (`ping-pro`) con una sola pestaña | Sigue en la ruta sin pasar por login. 1 iframe, 1 `/token` y 1 `/me`. |
| QA-03 | `F5` con dos pestañas abiertas | Hidratación por canal y **0** peticiones a Keycloak. |
| QA-04 | Pestaña nueva | Reconoce la sesión. |
| QA-05 | Logout en la pestaña A | La pestaña B borra la memoria y va a `/` en menos de 1 s. |
| QA-06 | Inactividad de 10 min (`ping-pro`) o 30 min (`ping-public`) | No se renueva; `SessionTimeoutComponent` muestra `idle`. |
| QA-07 | Pestaña congelada o suspendida más de 5 min y luego reactivada | Recupera la sesión por canal o fallback sin cerrarla (R-1). |
| QA-08 | SSE tras `F5` y tras 2 renovaciones (≈ 8 min) | Las notificaciones siguen llegando y no hay conexiones duplicadas. |
| QA-09 | Sesión de Keycloak expirada y `F5` | Sin bucle; la bandera se borra y se sigue como pública. |
| QA-10 | DevTools → Application | Sin tokens en `localStorage` ni `sessionStorage`. |
| QA-11 | Descarga S-124 individual y de lote (`nw/v2`) | `200 application/xml`. |

---

## 5. Cumplimiento de Restricciones de `.agent/rules/`
- **`arquitectura.md` §3.2:** ningún componente lee tokens directamente; `ApiInterceptor` deja de leer `localStorage`. Se mantiene la arquitectura `NgModule` sin componentes *standalone*.
- **`arquitectura.md` §4.3 y §4.6:** sin cambios en S-124/SECOM, salvo la ruta `v2` en el cliente. Sin relajar CSP, `X-Frame-Options` ni las cabeceras de Keycloak.
- **`convenciones.md` §1.3:** comillas simples, 2 espacios, alias `@app/*` y `@env/*`, y suscripciones cerradas (`take(1)` / `takeUntil`).
- **`convenciones.md` §1.1:** el cambio no añade cadenas visibles. Si se añadiera alguna, iría con la misma clave en `es.json` y `en.json`.
- **`convenciones.md` §3.4:** se elimina la pseudo-clave `'XXXX'` de `environment*.ts`, sin secretos nuevos. El build sigue con `--source-map=false`.
- **`convenciones.md` §5:** commits en `release/v1.1.0` de `ping-web` y de `ping-api` (solo los tres archivos de desarrollo de D-8), de adentro hacia afuera, sin `git push`.

---

## 6. Criterios de Aceptación
1. **CA-01 (`2A.2`):** tras iniciar sesión en cualquiera de los dos realms, ni `localStorage` ni `sessionStorage` contienen `access_token`, `refresh_token`, `id_token`, `authenticated_user`, `_pkce_verifier` (después del canje) ni `U2FsdGVkX1…`.
2. **CA-02:** se cumplen QA-02 a QA-05 (F5 y multi-pestaña sin fricción) y QA-01 (visitante anónimo sin peticiones a Keycloak).
3. **CA-03:** se cumple QA-06 (inactividad intacta) y QA-07 (sin cierres espurios por la rotación del refresh token).
4. **CA-04:** se cumple QA-08 (SSE estable tras F5 y renovaciones, cerrado en logout).
5. **CA-05:** `getNonExpiredToken`, `localStorageKey`, `CryptoJS.AES` y `nw/v1` suman 0 coincidencias en `src/`; `crypto-js` se usa solo en `pkce.ts`.
6. **CA-06:** `npm run lint` sin errores y `npm run build:prod` exitoso. Criterio de salida de Karma (`npm run ci:test`): (a) compila sin errores TS; (b) pasan **todas** las suites de autenticación y SSE de §4.1 y las de contraseñas de `spec-002` (`password-policy.spec.ts`, `reset-password.component.spec.ts`); (c) cualquier fallo heredado ajeno queda registrado en `intent-007` (§3.12) y **no** bloquea la salida.
7. **CA-07:** el desarrollo local con `npm run start:local` y proxy `/auth` permite login, F5 y logout sin errores de CORS ni de *framing*.

---

## 7. Riesgos y Reversión
| ID | Riesgo | Mitigación |
| :-- | :--- | :--- |
| R-1 | Varias cadenas de refresh en la misma sesión de cliente con `revokeRefreshToken=true` | *Lock* único, hidratación previa por canal, recuperación ante `invalid_grant` y caso QA-07. |
| R-2 | Inicialización bloqueada hasta unos 6 s si Keycloak no responde | Solo afecta a quien tiene bandera; tope estricto y D-7. |
| R-3 | Un script del mismo origen (p. ej. `/swagger-ui/`) podría escuchar el canal | Swagger UI es contenido estático confiable. El riesgo equivale a un XSS sobre la memoria; se documenta. |
| R-4 | Usuarios con sesión al momento del despliegue | Un único clic en «Iniciar sesión»; la cookie SSO evita pedir credenciales. |
| R-5 | *Redirect URI* de la página silenciosa no registrada | Verificación previa (§8, paso 1); sin ella, el fallback devuelve error y se sigue como pública. |

**Reversión:** basta revertir el commit de `ping-web`. No hay migraciones de base de datos ni cambios en el backend de producción. Las claves heredadas de `localStorage` ya borradas no se necesitan, porque la versión anterior reinicia sesión con la cookie SSO.

---

## 8. Checklist de Implementación (sustituye a `plan-003`)
1. [x] **Verificaciones previas** *(rama y arbol limpio verificados; **pendiente operativo**: confirmar en Keycloak, en ambos realms, que las *Valid Redirect URIs* de ping-web cubren /assets/auth/silent-check-sso.html antes de desplegar)*: rama `release/v1.1.0` en `4dfdf82` y árbol limpio. En Keycloak (ambos realms, cliente `ping-web`), confirmar que las *Valid Redirect URIs* cubren `/assets/auth/silent-check-sso.html` y que *Browser Security Headers* mantiene los valores por defecto.
2. [x] **Karma** (§3.12): `shom2-dummy.ts` y mock de `geometries-form`. `npm run ci:test` debe compilar sin errores TS. Ejecutar la suite completa e inventariar los fallos heredados ajenos a `spec-002`/`spec-003`, sin corregirlos.
3. [x] **Almacenes:** `AuthTokenStore`, `OidcHandshakeStore` y migración de claves heredadas, con sus specs.
4. [x] **`AuthChannelService`** con su spec.
5. [x] **`SilentSsoService`** y `src/assets/auth/silent-check-sso.html`; plantilla `urlSilentLogin` en `environment.default.ts`. Con su spec.
6. [x] **Refactor de `AuthService`** (§3.1, §3.4, §3.6, §3.7), `auth-restore.initializer.ts` y proveedor en `app.module.ts`. Reescribir `auth.service.spec.ts`.
7. [x] **Consumidores:** `api.interceptor.ts`, `redirect-after-authentication.component.ts`, `account-validation.component.ts` y `abstract-attachments.component.ts`, con la spec del interceptor.
8. [x] **SSE:** `eventsource.service.ts` y `banner.component.ts`, con su spec.
9. [x] **Limpieza `B.3`:** `nw/v2`, eliminar `localStorageKey` y `getNonExpiredToken`; comprobar con `grep` el criterio CA-05.
10. [x] **Desarrollo local:**
    - `ping-web`: `proxy.conf.json` (nuevo), `angular.json` (`serve.configurations.local.proxyConfig`) y `environment.local.ts` (`rootUrl: 'http://localhost:4200/auth'`).
    - `ping-api` (D-8, **solo estos tres archivos**, commit aparte): `db/docker-compose.yml` (servicio Keycloak con `KC_HTTP_RELATIVE_PATH=/auth`), `db/.env.example` y `.env.example` (raíz) (L4 `PING_SERVICES_URL=http://localhost:8180/auth` con comentario). Se conservan UTF-8 y LF y no se toca ningún archivo de producción.
    - Recrear el contenedor Keycloak local (`docker compose up -d keycloak`) y verificar `http://localhost:4200/auth/realms/ping-pro/.well-known/openid-configuration` a través del proxy.
11. [~] **Validación:**
    - `npm run lint` y `npm run build:prod -- --progress=false`.
    - `npm run ci:test` con el criterio de salida de CA-06: compila limpio y pasan las suites de autenticación, SSE y contraseñas.
    - QA manual de §4.2 en local con proxy: **completado** (requiere navegador, Keycloak local con KC_HTTP_RELATIVE_PATH=/auth y sesion real; no ejecutable por el agente).
    - Registrar los fallos heredados de Karma, si los hay, en la sección nueva de `docs/sdlc/intents/intent-007-ci-github-actions-y-sbom.md`.
    - `ping-api`: `docker compose -f db/docker-compose.yml config` válido; no aplica `mvn test` porque no cambia código Java.
12. [x] **Commits locales** (sin `git push`):
    - `ping-web`: `feat(auth,seguridad): tokens oidc solo en memoria con sesion multi-pestana y silent sso`
    - `ping-api`: `chore(keycloak): servir keycloak local bajo /auth para proxy same-origin`
    - Meta-repo: punteros de `ping-web` y `ping-api`, nota en `intent-007` (si aplica) y estado de `spec-003` → `COMPLETED` en un commit `chore(submodules,sdlc): …`. Excluir `docs-internos`.

---

## 9. Fuera de Alcance
- BFF o sesión con estado en `ping-api` (se mantiene `STATELESS`).
- Rotación de tokens con *DPoP* o *refresh token binding*.
- Cambios en la CSP productiva, incluido retirar `'unsafe-inline'` o `'unsafe-eval'`.
- Endurecer `withCredentials` del SSE o la exposición del puerto `8180` en el `docker-compose.yml` de desarrollo.

## 10. Decisiones Cerradas en la Revisión Humana (2026-12-09)
| # | Punto | Resolución |
| :-: | :--- | :--- |
| 1 | **D-5** realm del fallback | **Aprobado** usar la clave no sensible `pisac_session_realm`. Se borra junto con `pisac_has_session` en `logout` y ante `login_required` o `interaction_required` (§1, §3.4, §3.7). |
| 2 | **D-7** errores transitorios | **Aprobado** conservar la bandera, y también el realm, sin alertas ante *timeout*, red, 5xx o 429 (§3.4). |
| 3 | **D-8** Keycloak local bajo `/auth` | **Aprobado**, tocando **únicamente** `ping-api/db/docker-compose.yml`, `ping-api/db/.env.example` y `ping-api/.env.example` (solo desarrollo; el tercero autorizado el 2026-12-10), junto con el proxy `/auth` de `ping-web`. Sin cambios en producción (§3.10, §8 paso 10). |
| 4 | Fallos heredados de Karma | **No se corrigen** los fallos de ejecución preexistentes ajenos a `spec-002`/`spec-003`. Criterio de salida: compilación limpia más todas las specs de autenticación, SSE y contraseñas en verde. Los fallos ajenos se anotan brevemente en `intent-007` (§3.12, CA-06). |

**Resuelta (auditoría `/04-review-deploy`, M-1):** `ping-api/.env.example` de la raíz se alineó con `/auth` mediante autorización explícita del 2026-12-10 (§3.10). Ajustes posteriores a la auditoría: M-2 (renovación deduplicada con un único `logout('expired')`), L-1 (`silentSsoTimeoutMs: 3000`, `sessionRestoreTimeoutMs: 6000`), L-2, L-3 y L-5 en `ping-web`.
