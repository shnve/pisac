# `spec-002`: Especificación Técnica — Endurecimiento de Perímetro API, Perfil Seguro, Anti-SSRF, Timeouts SQL, Reintentos SMTP y Política Estricta de Contraseñas

- **ID de Spec:** `spec-002-endurecimiento-api-perimetro-y-resiliencia`
- **Intent origen:** [intent-002-endurecimiento-api-perimetro-y-resiliencia.md](../intents/intent-002-endurecimiento-api-perimetro-y-resiliencia.md)
- **Plan asociado:** [plan-002-endurecimiento-api-perimetro-y-resiliencia.md](../plans/plan-002-endurecimiento-api-perimetro-y-resiliencia.md)
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `COMPLETED` *(implementado y auditado en `/04-review-deploy`; ajustes M1, M2, B1, B2, B5, B6 y B7 aplicados; commits locales sin push)*
- **Entregables `v1.1` y hallazgos cubiertos:** `V11-12`, `V11-13` *(Checklist `1.8` / `1.9`)*, `V11-14` *(Checklist `1.11a`)*, `V11-15` *(Checklist `1.4` / `6.2b` / `Seg-17` + lista blanca de caracteres especiales en contraseñas)*, `A.2`, `A.3`
- **Impacto Multi-Submódulo (actualizado en rev. 2):**
  - **`ping-api`** (**`release/v1.1.0`**, HEAD actual en `5336d9a`, preservando `f40d24e`): seguridad `/internal/**`, `application.yml`, `SmtpEmailService`, `ExternalUrlSafetyValidator`, `@ValidPassword` en DTOs, `ping-api.service`, `keycloak-seguridad-sesion.sh` y tema de Keycloak `db/keycloak-themes/pisac/login/`.
  - **`ping-web`** (**`release/v1.1.0`**, HEAD actual en `060ceb9`, preservando `9b96d27`): **sí requiere cambios acotados y sin solapamiento con `intent-003`** en `src/app/auth/password-policy.ts`, plantillas de creación/cambio de contraseña (`AccountCreationComponent`, `ResetPasswordComponent`) y diccionarios `es.json` / `en.json` para validar en cliente la misma lista blanca y mostrar explícitamente los caracteres especiales permitidos.
  - **Meta-repositorio (`pisac` — rama `main`):** artefactos SDLC y actualización de punteros de `ping-api` y `ping-web` al cierre.

---

## 1. Decisiones de Diseño Aprobadas y Ampliación `V11-15`

Las decisiones **D-1**, **D-2**, **D-3** y la salvaguarda de *Role Scope Mappings* en Keycloak cuentan ya con visto bueno humano; se incorpora **D-4** para cerrar el incidente detectado en pruebas con el carácter `/` en contraseñas:

| # | Decisión | Estado | Resolución Arquitectónica |
| :-: | :--- | :-: | :--- |
| **D-1** | **Bloqueo en doble capa de `/internal/**` (`A.2`)** | **Aprobada** | Retirar `/internal/**` de `ping.security.ignored-paths`, imponer `.requestMatchers("/internal/**").denyAll()` en `PingApiKeycloakSecurityConfig` **y** anotar los 3 `*InternalController` con `@ConditionalOnProperty(prefix = "ping.internal-api", name = "enabled", havingValue = "true", matchIfMissing = false)`. |
| **D-2** | **Reintentos SMTP y protección del consumidor Kafka (`V11-12`)** | **Aprobada** | `Retry` programático de Resilience4j en `SmtpEmailService` (`4` intentos totales, *backoff* `1 s → 2 s → 4 s`, timeout de socket `10 s`, corte inmediato en errores permanentes `535`/`550` y enmascaramiento de `SMTP_PASSWORD`) + `MAX_POLL_RECORDS_CONFIG = 5` en `emailConsumerFactory()`. |
| **D-3** | **Perfil `local` seguro por defecto y `ping-api.service` (`A.3`)** | **Aprobada** | Conservar `spring.profiles.active: ${SPRING_PROFILES_ACTIVE:local}` y `spring.config.import` para compatibilidad con `.env` de `182`/`183`, cambiando los defaults a `show-sql: false` y logs `WARN`/`INFO`, y alineando `ping-api.service` (`User=pisac` fuera del grupo `docker`, rutas `pisac_prod` y `-Duser.timezone=UTC`). |
| **D-4** | **Lista blanca estricta de caracteres especiales en contraseñas y aviso explícito ES/EN (`V11-15`)** | **Nueva (para visto bueno)** | Unificar en las **3 capas** (`ping-web`, `ping-api` y Keycloak + su tema visual `pisac`) una lista blanca cerrada de **17 caracteres especiales ASCII seguros**:<br>`! @ # $ % ^ & * ( ) - _ = + . , ?`<br>Excluyendo `/`, `\`, comillas (`'`, `"`, `` ` ``), `<`, `>`, `;`, `:`, `|`, llaves/corchetes (`[ ] { }`), `~`, espacios, caracteres de control y caracteres no-ASCII, y mostrando de forma explícita y permanente en ES/EN cuáles símbolos están permitidos en todas las pantallas donde el usuario crea o actualiza su contraseña. |

---

## 2. Diagnóstico Técnico Exacto del Código Actual

### 2.1 Perímetro, configuración, SMTP, Anti-SSRF y Keycloak (`ping-api` @ `5336d9a`)

1. **Exposición local sin autenticación de `/internal/**` y ausencia de `server.address` (`A.2`):**
   - [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml#L91-L94) incluye `- /internal/**` en `ping.security.ignored-paths` (excluido por `webSecurityCustomizer()` en [PingApiKeycloakSecurityConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiKeycloakSecurityConfig.java#L205-L210)) y `resourceServerFilterChain` (`L160-L163`) termina en `.anyRequest().permitAll()`, dejando abiertos [WarningInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/WarningInternalController.java), [MaritimeServiceInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/MaritimeServiceInternalController.java) y [MaritimeEntityInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/MaritimeEntityInternalController.java). Tampoco define `server.address: ${SERVER_ADDRESS:127.0.0.1}` (`L14-L18`).
2. **Trazas sensibles activas por defecto y desalineación en `ping-api.service` (`A.3`):**
   - [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml#L473-L505) y `L539-L553` activan por defecto `show-sql: true` y niveles `trace`/`debug` en `security`, `jdbc.core`, `keycloak` y `BasicBinder`.
   - [ping-api.service](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/servidor/ping-api.service#L7-L33) conserva `User=root1`, rutas `pisac_dev`, un comentario obsoleto sugiriendo el grupo `docker` (contradictorio con [ping-api-endurecimiento.conf](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/servidor/ping-api-endurecimiento.conf#L2)) y omite `-Duser.timezone=UTC`.
3. **Pérdida de correos ante fallos transitorios en `SmtpEmailService` (`V11-12`):**
   - [SmtpEmailService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/SmtpEmailService.java#L79-L116) ejecuta un único intento de envío sin reintento ante fallos de DNS/red/4xx, y [KafkaConsumerConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/KafkaConsumerConfig.java#L47-L52) no acota `max.poll.records` en `emailConsumerFactory()`.
4. **Vulnerabilidad SSRF, redirecciones sin validar, falta de timeouts y `ClassCastException` en `autoCheckLinks` (`V11-13`):**
   - En [GeoregulationAdminService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/GeoregulationAdminService.java#L749-L781), `autoCheckLinks()` abre `(HttpURLConnection) new URL(link).openConnection()` sin validar esquema (`file://` provoca `ClassCastException` no capturada), sin bloquear IPs internas IPv4/IPv6, con `instanceFollowRedirects=true` (evasión SSRF vía `302`), sin `connectTimeout`/`readTimeout`, sin `disconnect()` e instanciando `InetSocketAddress("proxy-internet.localnet", 3128)` aunque `useProxy=false`. ([TranslationService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/TranslationService.java#L46-L49) y [GeoserverSyncService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/GeoserverSyncService.java#L57-L59) ya cuentan con timeouts estrictos).
5. **Ausencia de `statement_timeout` SQL en HikariCP (`V11-14`):**
   - [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml#L340-L344) no define `-c statement_timeout` en `spring.datasource.hikari`.
6. **Dependencia de *Role Scope Mappings* al desactivar `fullScopeAllowed` en Keycloak (`V11-15`):**
   - Apagar `fullScopeAllowed=false` en `ping-web` y `ping-admin` dentro de [keycloak-seguridad-sesion.sh](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-seguridad-sesion.sh) exige mapear previamente `ping-api` → `ping-web` (`functional-admin`, `service-user`) y `realm-management` → `ping-admin` para no vaciar `resource_access` en los JWT.

### 2.2 Diagnóstico forense del fallo por carácter `/` y flujos de contraseña (`V11-15`)

La inspección completa de `ping-web`, `ping-api` y `ping-api/db/` identificó **por qué `/` provoca error** y **dónde existen brechas entre capas**:

1. **¿Por qué el carácter `/` en la contraseña provoca error en el sistema?**
   - **Inspección de Proxy Inverso / WAF Perimetral sobre cuerpos `POST`:** PISAC opera detrás de un equipo proxy/WAF perimetral (`190.97.227.130`, documentado en `docs-internos/Solicitud_TI_Proxy_Perimetral_PISAC_2026-12-01.md`) y reglas anti-inyección que inspeccionan cuerpos `application/x-www-form-urlencoded` (formularios de login y cambio de clave en `/auth/realms/{realm}/login-actions/...`) y `application/json` (`POST /api/users`, `PUT /api/users/{id}/reset-password`). Cuando una contraseña contiene `/` (formando secuencias como `./`, `../`, `//`, `/*`, `/etc`, `</`), los filtros anti-*path traversal*, comentarios SQL (`/*`) o cierre de etiquetas HTML (`</`) interceptan el payload y rechazan la petición con error HTTP (`403` / `500`). Caracteres como `\`, `<`, `>`, comillas (`'`, `"`, `` ` ``) o `;` presentan el mismo vector de bloqueo o corrupción de escape.
   - **Falta de acotación y manejo dispar de errores entre las 3 capas:**
     - **Capa 1 — Frontend (`ping-web`):** [password-policy.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/auth/password-policy.ts#L9) define `PASSWORD_PATTERN = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^A-Za-z0-9]).{10,}$/`, aceptando **cualquier** carácter no alfanumérico (`[^A-Za-z0-9]`, incluidos `/`, `\`, espacios, `<`, `>`, comillas y caracteres no-ASCII) en las dos pantallas que capturan contraseñas en Angular:
       1. Registro público: [account-creation.component.html](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/components/pages/account/creation/account-creation.component.html#L24-L45) (`POST /api/users`).
       2. Cambio administrativo de contraseña de usuario público: [reset-password.component.html](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/admin/components/reset-password/reset-password.component.html#L1-L29) (`PUT /api/users/{id}/reset-password`).
       Además, el consejo `tip5` en [es.json](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/assets/i18n/es.json#L1375) / [en.json](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/assets/i18n/en.json#L1375) solo muestra un ejemplo parcial `(ej. ! @ # $ %)` dentro del *overlay* flotante de `<p-password>` (invisible cuando el campo pierde el foco), y `message.error.api.password-updated` (`es.json` `L2187` / `en.json` `L2178`) cita erróneamente *"las 3 últimas utilizadas"* en lugar de `5`.
     - **Capa 2 — Backend (`ping-api`):**
       - [CreatePublicUserDto.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/dto/CreatePublicUserDto.java#L52-L54) solo valida `@NotEmpty` sobre `password` (con una clave heredada errónea `title.not-empty`) sin validar longitud máxima ni caracteres permitidos antes de invocar a Keycloak.
       - [UpdatePasswordDto.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/dto/UpdatePasswordDto.java#L18-L20) **no tiene ninguna anotación de validación** pese al `@Valid` en [UserController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/UserController.java#L101), y cuando Keycloak rechaza la contraseña en [AbstractAccountService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/AbstractAccountService.java#L47-L49), el método lanza `new RuntimeException("error.api.password-updated")` generando un **`500 Internal Server Error`** en lugar de `400 Bad Request`.
     - **Capa 3 — Keycloak y su tema visual `pisac` (`ping-api/db/`):**
       - **Todos los usuarios institucionales (`ping-pro`)** y cualquier usuario público o institucional que solicite restablecer/cambiar su contraseña (`SendResetPasswordEmailComponent` → acción `UPDATE_PASSWORD` / *¿Olvidó su contraseña?*) definen su clave directamente en la página **`login-update-password.ftl` de Keycloak**, renderizada con [template.ftl](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/template.ftl).
       - Hoy [keycloak-seguridad-sesion.sh](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-seguridad-sesion.sh#L29) usa únicamente `specialChars(1)` (que en `SpecialCharsPasswordPolicyProvider` de Keycloak acepta cualquier `!Character.isLetterOrDigit(c)` sin lista blanca) y la pantalla de actualización de contraseña de Keycloak **no muestra al usuario** las reglas ni los símbolos permitidos antes de enviar el formulario.

---

## 3. Especificación Detallada de Cambios por Submódulo

### 3.1 Submódulo Backend (`ping-api` — sobre `release/v1.1.0` @ `5336d9a`)

#### R1.1 Cierre en profundidad de `/internal/**` y bind local `127.0.0.1` (`A.2`)
1. En [PingApiKeycloakSecurityConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiKeycloakSecurityConfig.java) (`L160-L163`), anteponer `.requestMatchers("/internal/**").denyAll()` antes de `/admin-api/**`, `/secured-api/**` y `.anyRequest().permitAll()`.
2. Añadir `@ConditionalOnProperty(prefix = "ping.internal-api", name = "enabled", havingValue = "true", matchIfMissing = false)` en [WarningInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/WarningInternalController.java), [MaritimeServiceInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/MaritimeServiceInternalController.java) y [MaritimeEntityInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/MaritimeEntityInternalController.java).
3. En [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml): añadir `server.address: ${SERVER_ADDRESS:127.0.0.1}`, añadir `ping.internal-api.enabled: ${PING_INTERNAL_API_ENABLED:false}` y retirar `- /internal/**` de `ping.security.ignored-paths`.

#### R1.2 Neutralización de trazas sensibles por defecto y plantilla `systemd` (`A.3`)
1. En [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml) (`L477-L505` y `L539-L553`), parametrizar `spring.profiles.active: ${SPRING_PROFILES_ACTIVE:local}`, cambiar `spring.jpa.show-sql: ${PING_API_JPA_SHOW_SQL:false}` y bajar los niveles de log por defecto a `WARN` (`security`, `jdbc.core`, `keycloak`, `BasicBinder`) e `INFO` (`fr.shom.ping`, `kafka`).
2. En [db/servidor/ping-api.service](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/servidor/ping-api.service), establecer `User=pisac`, `Group=pisac`, `WorkingDirectory=/home/pisac/pisac_prod/ping-api`, `-Duser.timezone=UTC`, ruta `.jar` en `pisac_prod`, comentario explícito de `pisac` sin `sudo` y **fuera del grupo `docker`** (GDAL nativo) y finales de línea `LF`.

#### R1.3 Reintentos automáticos con *backoff* exponencial en `SmtpEmailService` (`V11-12`)
1. En [SmtpEmailService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/SmtpEmailService.java):
   - Parametrizar `SMTP_TIMEOUT_MS` (`10000`), `SMTP_RETRY_MAX_ATTEMPTS` (`4`), `SMTP_RETRY_INITIAL_INTERVAL_MS` (`1000`) y `SMTP_RETRY_MULTIPLIER` (`2.0`), más costura package-private `MailSenderFactory` para pruebas unitarias rápidas.
   - Ejecutar `mailSender.send(mimeMessage)` bajo `io.github.resilience4j.retry.Retry` con `IntervalFunction.ofExponentialBackoff`, reintentando solo fallos transitorios (red/DNS/timeouts y códigos SMTP `4xx`) y abortando al primer intento ante errores permanentes (`MailAuthenticationException`, `MailParseException`, `AddressException` o códigos SMTP `5xx`).
   - Emitir `log.warn` en cada reintento y un único `log.error` final sanitizado (`sanitizeErrorMessage`, enmascarando `smtpPassword` si apareciera en algún mensaje).
2. En [KafkaConsumerConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/KafkaConsumerConfig.java) (`L47-L52`), fijar `props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 5)` en `emailConsumerFactory()`.

#### R1.4 Protección Anti-SSRF y timeouts HTTP en verificación de enlaces (`V11-13` — Checklist `1.8` / `1.9`)
1. Crear `fr.shom.ping.utils.ExternalUrlSafetyValidator` (*stateless*, *thread-safe*, con interfaces funcionales `DnsResolver` y `HttpConnectionOpener`):
   - Aceptar exclusivamente esquemas `http` y `https`, sin `userInfo`, sin caracteres de control y rechazando `localhost` / `*.localhost`.
   - Resolver todas las IPs del host y rechazar si cualquier registro cae en rangos no públicos IPv4 (`0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.0.0.0/24`, `192.0.2.0/24`, `192.168.0.0/16`, `198.18.0.0/15`, `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4`, `240.0.0.0/4`) o IPv6 (`::`, `::1`, `fc00::/7` ULA RFC 4193, `fe80::/10`, `ff00::/8`, `2001:db8::/32` y direcciones IPv4 embebidas/mapeadas `::ffff:0:0/96`, `::/96`, `64:ff9b::/96`).
   - Desactivar seguimiento automático (`setInstanceFollowRedirects(false)`), aplicar `connectTimeoutMs` (`5000`) y `readTimeoutMs` (`5000`), invocar `disconnect()` en `finally`, instanciar `Proxy` solo si `useProxy=true` y seguir manualmente hasta `maxRedirects` (`3`) redirecciones `301/302/303/307/308` revalidando cada salto contra Anti-SSRF antes de conectar.
2. Añadir `connectTimeoutMs`, `readTimeoutMs` y `maxRedirects` en [GeoregulationsCronCheckLinksProperties.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/properties/GeoregulationsCronCheckLinksProperties.java) y `application.yml`, y actualizar `autoCheckLinks()` en [GeoregulationAdminService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/GeoregulationAdminService.java) retirando `@SuppressWarnings("findsecbugs:URLCONNECTION_SSRF_FD")`.

#### R1.5 Timeout defensivo de sentencias SQL (`V11-14` — Checklist `1.11a`)
1. En [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml) (`L340-L344`), configurar `spring.datasource.hikari.connection-timeout: ${DB_CONNECTION_TIMEOUT_MS:10000}` y `spring.datasource.hikari.data-source-properties.options: "-c statement_timeout=${DB_STATEMENT_TIMEOUT_MS:30000}"` (con `options: ""` en `on-profile: test`).
2. Documentar todas las variables nuevas en [ping-api/.env.example](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/.env.example) con valores seguros y salto de línea final `LF`.

#### R1.6 Lista blanca de caracteres especiales en contraseñas — Backend, Política Keycloak y Tema Bilingüe Keycloak (`V11-15`)

1. **Definición canónica de la política y lista blanca de caracteres especiales:**
   - **Longitud:** mínimo **`10`** y máximo **`128`** caracteres (previene además DoS por hashing de contraseñas gigantes).
   - **Clases obligatorias:** al menos `1` minúscula ASCII (`a-z`), `1` mayúscula ASCII (`A-Z`), `1` dígito (`0-9`) y `1` carácter especial de la lista blanca.
   - **Lista blanca cerrada de 17 caracteres especiales permitidos:**
     ```text
     ! @ # $ % ^ & * ( ) - _ = + . , ?
     ```
   - **Caracteres explícitamente prohibidos:** `/`, `\`, espacio (` `), comillas (`'`, `"`, `` ` ``), `<`, `>`, `;`, `:`, `|`, `[`, `]`, `{`, `}`, `~`, caracteres de control y cualquier carácter fuera de ASCII imprimible (`ñ`, tildes, emojis).
   - **Expresión regular segura para parsers (sin rangos accidentales ni paréntesis literales en ` [...]`):**
     - En una clase de caracteres `[...]`, los paréntesis se codifican como `\x28` (`(`) y `\x29` (`)`) y el guion `-` se ubica estrictamente **al final** antes de `]` (`[...?-]`), evitando tanto errores de parseo en `PasswordPolicy` de Keycloak como rangos ASCII accidentales (ej. `)-_` incluiría `/` y `\`).
     - Patrón completo en Java (`ValidPasswordValidator`) y TypeScript (`password-policy.ts`):
       `^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[!@#$%^&*\x28\x29_=+.,?-])[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$`
     - Patrón de lista blanca total para `regexPattern(...)` en Keycloak (combinado con `length(10)`, `upperCase(1)`, `lowerCase(1)`, `digits(1)` y `specialChars(1)`):
       `^[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$`

2. **Validación en frontera HTTP de `ping-api` (`@ValidPassword`):**
   - Crear en `fr.shom.ping.validation` (conforme a [convenciones.md](file:///C:/Users/meben/Documents/SHN/shnve_s124/.agent/rules/convenciones.md) §1.2):
     - `ValidPassword.java` (`@Constraint(validatedBy = ValidPasswordValidator.class)`, `message = "enum.user-creation-error-message.password-policy-not-met"`).
     - `ValidPasswordValidator.java` (rechaza `null`/vacío y valida contra el `Pattern` precompilado inmutable *thread-safe*).
   - Aplicar `@ValidPassword` en:
     - [CreatePublicUserDto.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/dto/CreatePublicUserDto.java#L52-L54) (corrigiendo también el mensaje de `@NotEmpty` a `"validation.create-public-user.password.not-empty"`).
     - [UpdatePasswordDto.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/dto/UpdatePasswordDto.java#L18-L20) (`@NotEmpty` + `@ValidPassword`).
   - En [AbstractAccountService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/AbstractAccountService.java#L47-L49), sustituir `throw new RuntimeException("error.api.password-updated")` (`500`) por `throw new fr.shom.ping.exception.BadRequestException("message.error.api.password-updated")` (`400 Bad Request`).

3. **Política de Keycloak, scopes mínimos y lista negra offline en [db/keycloak-seguridad-sesion.sh](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-seguridad-sesion.sh) (`V11-15`):**
   - Crear `ping-api/db/keycloak-password-blacklist.txt` (UTF-8, `LF`, usando solo contraseñas filtradas/predecibles de `>= 10` caracteres) e instalarlo de forma idempotente en `/opt/keycloak/data/password-blacklists/pisac-blacklist.txt`.
   - Configurar `PASSWORD_POLICY` en `ping-pro` y `ping-public` como:
     ```bash
     PASSWORD_POLICY='length(10) and upperCase(1) and lowerCase(1) and digits(1) and specialChars(1) and regexPattern(^[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$) and notUsername(undefined) and notEmail(undefined) and passwordHistory(5) and passwordBlacklist(pisac-blacklist.txt)'
     ```
   - Mapear de forma idempotente los roles de `ping-api` sobre `ping-web` (`scope-mappings/clients/$API_CLIENT_ID`) y los roles efectivos de `realm-management` del service account sobre `ping-admin` (`scope-mappings/clients/$RM_CLIENT_ID`) antes de fijar `fullScopeAllowed=false` en ambos clientes, y documentar la evaluación offline frente a HIBP (`Checklist 1.4`).

4. **Aviso explícito y mensajes de error bilingües (ES/EN) en el tema de Keycloak (`ping-api/db/keycloak-themes/pisac/login/`):**
   - En [template.ftl](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/template.ftl#L235), inmediatamente antes de `<#nested "form">`, renderizar cuando `(pageId!'') == "login-update-password.ftl"` un bloque informativo permanente (`class="pf-c-alert pf-m-info pisac-password-rules"`, estilizado en [pisac-login.css](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/resources/css/pisac-login.css)) que muestre al usuario antes de escribir:
     - Requisitos de longitud (`10–128`), mayúscula, minúscula, número y carácter especial.
     - **Lista exacta resaltada en `<code>` de los únicos caracteres especiales permitidos:** `! @ # $ % ^ & * ( ) - _ = + . , ?` y advertencia explícita de que **no se permiten `/`, `\`, espacios, comillas ni otros símbolos**.
   - En [messages_es.properties](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/messages/messages_es.properties) y [messages_en.properties](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/messages/messages_en.properties) (UTF-8, `LF`):
     - Definir `pisacPasswordRulesTitle`, `pisacPasswordRulesSummary`, `pisacPasswordRulesAllowedLabel`, `pisacPasswordRulesAllowedChars=! @ # $ % ^ & * ( ) - _ = + . , ?` y `pisacPasswordRulesExcluded`.
     - Sobreescribir **`invalidPasswordRegexPatternMessage`** e **`invalidPasswordMinSpecialCharsMessage`** en ambos idiomas para que cualquier rechazo del servidor Keycloak indique con total claridad la lista exacta `! @ # $ % ^ & * ( ) - _ = + . , ?` y que no se permiten `/`, `\`, espacios ni otros símbolos.

---

### 3.2 Submódulo Frontend (`ping-web` — sobre `release/v1.1.0` @ `060ceb9`)

#### R2.1 Validación de lista blanca en `password-policy.ts`
En [src/app/auth/password-policy.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/auth/password-policy.ts):
- Exportar las constantes canónicas sincronizadas con `ping-api` y Keycloak:
  ```typescript
  export const PASSWORD_MIN_LENGTH = 10;
  export const PASSWORD_MAX_LENGTH = 128;
  export const PASSWORD_ALLOWED_SPECIAL_CHARS = '! @ # $ % ^ & * ( ) - _ = + . , ?';
  export const PASSWORD_PATTERN =
    /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[!@#$%^&*\x28\x29_=+.,?-])[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$/;

  export const passwordPolicyValidators: ValidatorFn[] = [
    Validators.required,
    Validators.minLength(PASSWORD_MIN_LENGTH),
    Validators.maxLength(PASSWORD_MAX_LENGTH),
    Validators.pattern(PASSWORD_PATTERN)
  ];
  ```
- *(Aislamiento de alcance)*: no se toca `auth.service.ts`, evitando cualquier conflicto de merge con `intent-003`.

#### R2.2 Indicación explícita y visible al usuario en los formularios de contraseña (ES / EN)
1. **Plantillas HTML donde se ingresa una contraseña en `ping-web`:**
   - [account-creation.component.html](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/components/pages/account/creation/account-creation.component.html#L24-L45) (registro público de cuenta): añadir debajo de `<p-password>` una ayuda permanente siempre visible `<small class="pisac-field__hint" translate>account.creation.credentials.password-allowed-specials</small>` y fijar `[strongRegex]="passwordStrongRegex"` alineado con `PASSWORD_PATTERN` para que el medidor visual no marque *"Fuerte"* si el usuario introduce `/` o un símbolo prohibido.
   - [reset-password.component.html](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/admin/components/reset-password/reset-password.component.html#L1-L29) (restablecimiento administrativo de contraseña de usuario público): añadir la misma ayuda permanente `account.creation.credentials.password-allowed-specials` debajo de `<p-password>` y `[strongRegex]` alineado.
2. **Diccionarios bilingües [src/assets/i18n/es.json](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/assets/i18n/es.json) y [src/assets/i18n/en.json](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/assets/i18n/en.json) (misma clave jerárquica en ambos):**
   - `account.creation.credentials.password-allowed-specials`:
     - **ES:** `"Caracteres especiales permitidos: ! @ # $ % ^ & * ( ) - _ = + . , ? (no use /, \\, espacios, comillas ni otros símbolos)."`
     - **EN:** `"Allowed special characters: ! @ # $ % ^ & * ( ) - _ = + . , ? (do not use /, \\, spaces, quotes or other symbols)."`
   - `account.creation.p-password-component.footer.tip5`:
     - **ES:** `"Al menos un carácter especial permitido: ! @ # $ % ^ & * ( ) - _ = + . , ?"`
     - **EN:** `"At least one allowed special character: ! @ # $ % ^ & * ( ) - _ = + . , ?"`
   - `account.creation.errors.password-invalid`:
     - **ES:** `"La contraseña debe tener entre 10 y 128 caracteres, incluir mayúscula, minúscula, número y al menos un carácter especial permitido (! @ # $ % ^ & * ( ) - _ = + . , ?), sin /, \\, espacios ni otros símbolos."`
     - **EN:** `"The password must be 10 to 128 characters long, include uppercase, lowercase, a number and at least one allowed special character (! @ # $ % ^ & * ( ) - _ = + . , ?), without /, \\, spaces or other symbols."`
   - `account.creation.errors.enum.user-creation-error-message.password-policy-not-met`:
     - **ES:** `"La contraseña no cumple la política de seguridad, contiene caracteres no permitidos (solo se aceptan ! @ # $ % ^ & * ( ) - _ = + . , ?) o ya fue utilizada recientemente."`
     - **EN:** `"The password does not meet the security policy, contains disallowed characters (only ! @ # $ % ^ & * ( ) - _ = + . , ? are accepted) or was recently used."`
   - `message.error.api.password-updated`:
     - **ES:** `"La contraseña no fue actualizada (use solo los caracteres especiales permitidos ! @ # $ % ^ & * ( ) - _ = + . , ? y una clave distinta de las 5 últimas utilizadas)."`
     - **EN:** `"Password was not updated (use only allowed special characters ! @ # $ % ^ & * ( ) - _ = + . , ? and a password different from the last 5 used)."`

---

## 4. Diseño de Pruebas Automatizadas

### 4.1 Backend (`ping-api` — 100 % offline con JDK 21 portable)

1. **`InternalPerimeterSecurityWebMvcTest.java` (`fr.shom.ping.controller`, sobre `AbstractPingWebMvcTest`):**
   - **Caso por defecto (`ping.internal-api.enabled=false`) y caso `@Nested` (`ping.internal-api.enabled=true`):** verifica ausencia de beans `*InternalController` por defecto y rechazo `403 Forbidden` en `/internal/warnings/telex`, `/internal/maritime-services/sissy-ids` y `/internal/maritime-entities/sissy-ids` para los 4 perfiles de `PingJwtTestSupport` (anónimo, `ping-public`, `service-user`, `functional-admin`), con `verifyNoInteractions` sobre servicios/repositorios.
   - **Validación HTTP de `@ValidPassword` en `UserController` (usando el mismo arnés `@WebMvcTest`):**
     - `POST /api/users` y `PUT /api/users/{id}/reset-password` (con JWT `functional-admin`) enviando una contraseña con `/` (`"Clave/Segura1!"`), `\` o espacio devuelven **`400 Bad Request`** con `"invalid-arguments": { "password": "enum.user-creation-error-message.password-policy-not-met" }` sin invocar `UserService` ni `PublicAccountService`.
2. **`PasswordPolicyValidationTest.java` (`fr.shom.ping.validation`):**
   - Valida exhaustivamente `ValidPasswordValidator`: acepta cada uno de los **17** caracteres especiales permitidos (`!@#$%^&*()-_=+.,?`) en contraseñas válidas de `10` a `128` caracteres, y rechaza `/`, `\`, espacio, `'`, `"`, `` ` ``, `<`, `>`, `;`, `:`, `|`, `[`, `]`, `{`, `}`, `~`, `ñ`, tildes, longitudes `< 10` o `> 128`, y ausencia de mayúscula, minúscula, dígito o símbolo.
3. **`ExternalUrlSafetyValidatorTest.java` (`fr.shom.ping.utils`):**
   - Rechazo de esquemas prohibidos (`file`, `ftp`, `gopher`, `jar`, `javascript`, `data`), `userInfo`, todos los rangos IPv4/IPv6 privados/loopback/link-local/CGNAT/ULA/IPv4-embebido, registros DNS mixtos, evasión SSRF por redirección `302` hacia IPs internas, límite de `3` redirecciones, verificación de timeouts/`disconnect()` y prueba unitaria de `GeoregulationAdminService.autoCheckLinks()`.
4. **`SmtpEmailServiceRetryTest.java` (`fr.shom.ping.service`):**
   - Éxito en el 3.er intento tras 2 fallos transitorios (`UnknownHostException`, `SocketTimeoutException`), agotamiento en 4 intentos registrando `WARN` + `ERROR` sin exponer jamás `SMTP_PASSWORD` (verificado con Logback `ListAppender`), y corte en 1 solo intento ante errores permanentes (`MailAuthenticationException` `535` / código `550`).
5. **`PerimeterConfigurationContractTest.java` (`fr.shom.ping`):**
   - Valida programáticamente `application.yml` (`server.address=127.0.0.1`, `ping.internal-api.enabled=false`, sin `/internal/**` en `ignored-paths`, `show-sql=false`, logs sin `trace`/`debug` fijo, `statement_timeout=30000`), `.env.example`, `db/servidor/ping-api.service` (`User=pisac`, `-Duser.timezone=UTC`, `LF`), `db/keycloak-seguridad-sesion.sh` (`scope-mappings`, `fullScopeAllowed=false`, `regexPattern(^[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$)`, `passwordBlacklist`, `LF`) y `db/keycloak-themes/pisac/login/{template.ftl,messages_es.properties,messages_en.properties}` (`invalidPasswordRegexPatternMessage`, `pisacPasswordRules*`, `LF`).

### 4.2 Frontend (`ping-web` — Karma/Jasmine ChromeHeadless + ESLint + Build Producción)

1. **`src/app/auth/password-policy.spec.ts` (nueva suite unitaria):**
   - Verifica que `PASSWORD_PATTERN` y `passwordPolicyValidators` acepten cada uno de los **17** caracteres especiales permitidos (`!@#$%^&*()-_=+.,?`) y rechacen `/`, `\`, espacio, `'`, `"`, `` ` ``, `<`, `>`, `;`, `:`, `|`, `[`, `]`, `{`, `}`, `~`, `ñ` y longitudes fuera de `10..128`.
2. **Actualización y verificación de `reset-password.component.spec.ts` y `account-creation.component.spec.ts`:**
   - Asegurar que `reset-password.component.spec.ts` pruebe tanto el rechazo de una contraseña con `/` (botón deshabilitado y `resetPassword` no invocado) como el envío válido con un símbolo permitido (`ClaveSegura1!`), y comprobar paridad de claves nuevas en `es.json` y `en.json`.

---

## 5. Cumplimiento de Restricciones de `.agent/rules/`

| Regla Institucional | Cumplimiento en `spec-002` |
| :--- | :--- |
| **Licencia EUPL v1.2 y paquete `fr.shom.ping` (`arquitectura.md` §4.1)** | Intactos. `ValidPassword`, `ValidPasswordValidator` y `ExternalUrlSafetyValidator` residen bajo `fr.shom.ping.*`. |
| **Política lingüística ES/EN (`convenciones.md` §1.1)** | Todas las claves nuevas existen con idéntica ruta jerárquica en `es.json` y `en.json` de `ping-web`, y en `messages_es.properties` y `messages_en.properties` del tema `pisac` de Keycloak. |
| **Inmutabilidad Liquibase (`arquitectura.md` §4.4)** | Cero modificaciones en `src/main/resources/db/`; `ddl-auto: validate` intacto. |
| **Seguridad defensiva, bind `127.0.0.1` y UTC (`arquitectura.md` §4.6–4.7)** | `server.address=127.0.0.1`, `-Duser.timezone=UTC` en `ping-api.service`, `BadRequestException` (`400`) en lugar de `RuntimeException` (`500`) en `AbstractAccountService.resetPassword` y cero exposición de `SMTP_PASSWORD`. |
| **Flujo de submódulos (`convenciones.md` §5.4–5.5)** | Commits independientes de adentro hacia afuera en `ping-web` (`release/v1.1.0`) y `ping-api` (`release/v1.1.0`) antes de actualizar el meta-repositorio; **cero `git push`**. |

---

## 6. Criterios de Aceptación Verificables

1. **CA-01 (`A.2` — Cierre de `/internal/**` y bind `127.0.0.1`):** `InternalPerimeterSecurityWebMvcTest` confirma que los 3 beans `*InternalController` no se registran por defecto y que toda petición a `/internal/**` (anónima o autenticada, incluso con `ping.internal-api.enabled=true`) responde `403 Forbidden`.
2. **CA-02 (`A.3` — Trazas seguras por defecto y `ping-api.service`):** `PerimeterConfigurationContractTest` confirma que ningún perfil activa `show-sql: true` ni `TRACE`/`DEBUG` por defecto y que `ping-api.service` usa `User=pisac`, `-Duser.timezone=UTC` y finales de línea `LF`.
3. **CA-03 (`V11-12` — Reintentos SMTP sin pérdida ni fuga de credenciales):** `SmtpEmailServiceRetryTest` confirma entrega en el 3.er intento tras 2 fallos transitorios, agotamiento en 4 intentos sin exponer `SMTP_PASSWORD` y no reintento ante errores permanentes `535`/`550`.
4. **CA-04 (`V11-13` — Bloqueo Anti-SSRF directo y por redirección + timeouts):** `ExternalUrlSafetyValidatorTest` confirma bloqueo de esquemas no-HTTP, IPs internas IPv4/IPv6 y redirecciones `302` hacia rangos internos, con timeouts de `5000 ms` y retiro de `@SuppressWarnings("findsecbugs:URLCONNECTION_SSRF_FD")`.
5. **CA-05 (`V11-14` — `statement_timeout` SQL):** `application.yml` define `-c statement_timeout=${DB_STATEMENT_TIMEOUT_MS:30000}` en HikariCP y la variable queda documentada en `ping-api/.env.example`.
6. **CA-06 (`V11-15` — Scopes mínimos Keycloak + Lista blanca de contraseñas y mensajes ES/EN en las 3 capas):**
   - *Dado* un usuario creando o actualizando su contraseña en el registro público (`ping-web`), en administración (`ping-web` → `ping-api`) o en la pantalla de actualización de contraseña de Keycloak (`ping-pro` y `ping-public`),
   - *Cuando* visualiza el formulario o intenta introducir `/` u otro carácter fuera de `! @ # $ % ^ & * ( ) - _ = + . , ?`,
   - *Entonces* ve de forma explícita en ES o EN la lista exacta de caracteres especiales permitidos, la contraseña con `/` es rechazada consistentemente en Angular (`passwordPolicyValidators`), en `ping-api` (`@ValidPassword` → `400 Bad Request`) y en Keycloak (`regexPattern`), y todas las suites de `ping-api` (`mvn clean test`) y `ping-web` (`npm run lint`, `npm run build:prod`, tests headless de política/formularios) pasan al 100 %.
