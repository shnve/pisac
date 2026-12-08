# `plan-002`: Plan Técnico de Ejecución — Endurecimiento de Perímetro API, Perfil Seguro, Anti-SSRF, Timeouts SQL, Reintentos SMTP y Política Estricta de Contraseñas

- **ID de Plan:** `plan-002-endurecimiento-api-perimetro-y-resiliencia`
- **Spec asociada:** [spec-002-endurecimiento-api-perimetro-y-resiliencia.md](../specs/spec-002-endurecimiento-api-perimetro-y-resiliencia.md)
- **Intent origen:** [intent-002-endurecimiento-api-perimetro-y-resiliencia.md](../intents/intent-002-endurecimiento-api-perimetro-y-resiliencia.md)
- **Estado:** `WAITING_HUMAN_APPROVAL` *(rev. 2 — incluye alcance sobre `ping-web`, `ping-api` y tema/script de Keycloak; no ejecutar hasta visto bueno final)*

---

## 1. Estrategia General de Ejecución (Multi-Submódulo de Adentro hacia Afuera)

Con la incorporación de la lista blanca estricta de caracteres especiales en contraseñas y sus mensajes explícitos bilingües (**`D-4`** dentro de `V11-15`), este plan abarca **ambos submódulos de aplicación sobre `release/v1.1.0`** (`ping-web` y `ping-api`, sin tocar `auth.service.ts` de `intent-003` ni `pom.xml` de `intent-006`). Conforme a [convenciones.md](file:///C:/Users/meben/Documents/SHN/shnve_s124/.agent/rules/convenciones.md) §5.4, el trabajo se ejecutará **de adentro hacia afuera**:

1. **Etapa 1 — Submódulo `ping-web` (`release/v1.1.0` @ `060ceb9`):**
   - Actualizar `src/app/auth/password-policy.ts` con la lista blanca cerrada de 17 caracteres especiales (`! @ # $ % ^ & * ( ) - _ = + . , ?`) y límite `10..128`.
   - Incorporar la indicación visible permanente en `account-creation.component.html` y `reset-password.component.html`, actualizar las claves ES/EN en `es.json` y `en.json`, añadir la suite `password-policy.spec.ts` (y actualizar `reset-password.component.spec.ts`), validar `lint` + `build:prod` + tests headless y realizar commit atómico en `ping-web`.
2. **Etapa 2 — Submódulo `ping-api`: Perímetro, Configuración, `@ValidPassword`, `systemd` y Keycloak (`release/v1.1.0` @ `5336d9a`):**
   - Cerrar `/internal/**` en doble capa (`PingApiKeycloakSecurityConfig` + `@ConditionalOnProperty` en los 3 `*InternalController`).
   - Endurecer `application.yml` (`server.address=127.0.0.1`, defaults `WARN`/`INFO`, `show-sql=false`, `statement_timeout=30000`, timeouts de enlaces) y `.env.example`.
   - Crear `@ValidPassword` + `ValidPasswordValidator`, aplicarlo en `CreatePublicUserDto` y `UpdatePasswordDto`, y devolver `BadRequestException` (`400`) en `AbstractAccountService.resetPassword`.
   - Alinear `db/servidor/ping-api.service` (`User=pisac` fuera de `docker`, `-Duser.timezone=UTC`, `LF`), actualizar `db/keycloak-seguridad-sesion.sh` + `db/keycloak-password-blacklist.txt` (`scope-mappings`, `fullScopeAllowed=false`, `regexPattern` de lista blanca y `passwordBlacklist`, `LF`) y añadir el aviso/mensajes bilingües de caracteres permitidos en `db/keycloak-themes/pisac/login/`.
3. **Etapa 3 — Submódulo `ping-api`: Resiliencia SMTP, Anti-SSRF, Suites de Prueba y Commit Atómico (`release/v1.1.0`):**
   - Implementar reintentos exponenciales Resilience4j en `SmtpEmailService` + `MAX_POLL_RECORDS_CONFIG = 5` en `KafkaConsumerConfig`.
   - Implementar `ExternalUrlSafetyValidator` e integrarlo en `GeoregulationAdminService.autoCheckLinks()`.
   - Crear las 5 suites de prueba (`InternalPerimeterSecurityWebMvcTest`, `PasswordPolicyValidationTest`, `ExternalUrlSafetyValidatorTest`, `SmtpEmailServiceRetryTest`, `PerimeterConfigurationContractTest`), verificar `mvn clean test` + `mvn package -DskipTests` con JDK 21 portable y realizar commit atómico en `ping-api`.
4. **Etapa 4 — Meta-repositorio `pisac` (`main`):**
   - Actualizar estado de `spec-002` / `plan-002`, registrar los nuevos punteros de `ping-web` y `ping-api` y verificar limpieza total (**sin `git push`**).

---

## 2. Pasos Detallados de Implementación

### Etapa 1: Submódulo `ping-web` (Rama `release/v1.1.0` — Política de Contraseñas y Mensajes ES/EN)

1. **Verificar rama activa y estado limpio en `ping-web`:**
   ```powershell
   git -C C:\Users\meben\Documents\SHN\shnve_s124\ping-web branch --show-current   # Debe ser release/v1.1.0
   git -C C:\Users\meben\Documents\SHN\shnve_s124\ping-web log -n 2 --oneline        # HEAD en 060ceb9 sobre 9b96d27
   git -C C:\Users\meben\Documents\SHN\shnve_s124\ping-web status -sb
   ```
2. **Actualizar validador canónico en [src/app/auth/password-policy.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/auth/password-policy.ts):**
   - Definir `PASSWORD_MIN_LENGTH = 10`, `PASSWORD_MAX_LENGTH = 128`, `PASSWORD_ALLOWED_SPECIAL_CHARS = '! @ # $ % ^ & * ( ) - _ = + . , ?'` y `PASSWORD_PATTERN = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[!@#$%^&*\x28\x29_=+.,?-])[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$/`.
   - Añadir `Validators.maxLength(PASSWORD_MAX_LENGTH)` a `passwordPolicyValidators`.
3. **Mostrar ayuda explícita en formularios y sincronizar medidor `<p-password>`:**
   - En [account-creation.component.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/components/pages/account/creation/account-creation.component.ts) / [account-creation.component.html](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/components/pages/account/creation/account-creation.component.html) y en [reset-password.component.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/admin/components/reset-password/reset-password.component.ts) / [reset-password.component.html](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/admin/components/reset-password/reset-password.component.html):
     - Exponer `readonly passwordStrongRegex = PASSWORD_PATTERN.source;` para `[strongRegex]="passwordStrongRegex"` en `<p-password>`.
     - Añadir debajo de `<p-password>` el texto permanente `<small class="pisac-field__hint" translate>account.creation.credentials.password-allowed-specials</small>`.
4. **Actualizar diccionarios bilingües [src/assets/i18n/es.json](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/assets/i18n/es.json) y [src/assets/i18n/en.json](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/assets/i18n/en.json):**
   - Añadir `account.creation.credentials.password-allowed-specials` y actualizar `account.creation.p-password-component.footer.tip5`, `account.creation.errors.password-invalid`, `account.creation.errors.enum.user-creation-error-message.password-policy-not-met` y `message.error.api.password-updated` según `spec-002` §3.2 (`R2.2`).
5. **Añadir y ejecutar pruebas unitarias, lint y build de producción en `ping-web`:**
   - Crear `src/app/auth/password-policy.spec.ts` probando los 17 símbolos permitidos, el rechazo de `/` y demás caracteres excluidos y los bordes de longitud `9/10/128/129`.
   - Actualizar [reset-password.component.spec.ts](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-web/src/app/admin/components/reset-password/reset-password.component.spec.ts) para probar rechazo de contraseña con `/` y éxito con contraseña válida.
   ```powershell
   Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-web
   npm run lint
   npx ng test --watch=false --browsers=ChromeHeadless --include=src/app/auth/password-policy.spec.ts
   npx ng test --watch=false --browsers=ChromeHeadless --include=src/app/admin/components/reset-password/reset-password.component.spec.ts
   npx ng test --watch=false --browsers=ChromeHeadless --include=src/app/components/pages/account/creation/account-creation.component.spec.ts
   npm run build:prod
   ```
6. **Commit atómico en `ping-web` (sin `git push`):**
   - Mensaje propuesto:
     `feat(seguridad,i18n): restringir caracteres especiales en contrasenas e indicar lista permitida ES/EN`

---

### Etapa 2: Submódulo `ping-api` — Perímetro, Configuración, `@ValidPassword`, `systemd` y Keycloak

1. **Verificar estado limpio y rama activa en `ping-api`:**
   ```powershell
   git -C C:\Users\meben\Documents\SHN\shnve_s124\ping-api branch --show-current   # Debe ser release/v1.1.0
   git -C C:\Users\meben\Documents\SHN\shnve_s124\ping-api log -n 2 --oneline        # HEAD en 5336d9a sobre f40d24e
   git -C C:\Users\meben\Documents\SHN\shnve_s124\ping-api status -sb
   ```
2. **Cerrar `/internal/**` en doble capa (`A.2`):**
   - En [PingApiKeycloakSecurityConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/PingApiKeycloakSecurityConfig.java), añadir `.requestMatchers("/internal/**").denyAll()` como primera regla de `authorizeHttpRequests`.
   - Añadir `@ConditionalOnProperty(prefix = "ping.internal-api", name = "enabled", havingValue = "true", matchIfMissing = false)` en [WarningInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/WarningInternalController.java), [MaritimeServiceInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/MaritimeServiceInternalController.java) y [MaritimeEntityInternalController.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/controller/MaritimeEntityInternalController.java).
3. **Actualizar [application.yml](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/resources/application.yml) y [.env.example](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/.env.example) (`A.2`, `A.3`, `V11-12`, `V11-13`, `V11-14`):**
   - Configurar `server.address: ${SERVER_ADDRESS:127.0.0.1}`, `ping.internal-api.enabled: ${PING_INTERNAL_API_ENABLED:false}` y retirar `- /internal/**` de `ping.security.ignored-paths`.
   - Añadir `connect-timeout-ms`, `read-timeout-ms` y `max-redirects` bajo `ping.georegulations-cron-check-links`.
   - Configurar `connection-timeout: ${DB_CONNECTION_TIMEOUT_MS:10000}` y `data-source-properties.options: "-c statement_timeout=${DB_STATEMENT_TIMEOUT_MS:30000}"` en `spring.datasource.hikari` (y `options: ""` en `on-profile: test`).
   - Parametrizar defaults seguros (`show-sql: false`, logs `WARN`/`INFO`) en los bloques `local` y `local-prod`, y documentar todas las nuevas variables en `.env.example` con salto de línea final `LF`.
4. **Implementar `@ValidPassword` en `ping-api` (`V11-15`):**
   - Crear `src/main/java/fr/shom/ping/validation/ValidPassword.java` y `ValidPasswordValidator.java` con la lista blanca `^[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$` + clases obligatorias.
   - Anotar `password` en [CreatePublicUserDto.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/dto/CreatePublicUserDto.java) y [UpdatePasswordDto.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/model/dto/UpdatePasswordDto.java), y cambiar `RuntimeException` (`500`) por `fr.shom.ping.exception.BadRequestException("message.error.api.password-updated")` (`400`) en [AbstractAccountService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/AbstractAccountService.java).
5. **Actualizar `ping-api.service`, `keycloak-seguridad-sesion.sh` y el tema `pisac` de Keycloak (`A.3`, `V11-15`):**
   - Actualizar [db/servidor/ping-api.service](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/servidor/ping-api.service) (`User=pisac`, `Group=pisac`, rutas `pisac_prod`, `-Duser.timezone=UTC`, `LF`).
   - Crear `db/keycloak-password-blacklist.txt` (UTF-8, `LF`) y actualizar [db/keycloak-seguridad-sesion.sh](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-seguridad-sesion.sh) (UTF-8, `LF`, modo `100755`) con `regexPattern(^[A-Za-z0-9!@#$%^&*\x28\x29_=+.,?-]{10,128}$)`, `passwordBlacklist(pisac-blacklist.txt)`, mapeo previo de *role scope mappings* y `fullScopeAllowed=false` en `ping-web` y `ping-admin`.
   - Actualizar [template.ftl](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/template.ftl), [pisac-login.css](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/resources/css/pisac-login.css), [messages_es.properties](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/messages/messages_es.properties) y [messages_en.properties](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/db/keycloak-themes/pisac/login/messages/messages_en.properties) (todos en UTF-8 / `LF`) para mostrar el recuadro de reglas y lista exacta `! @ # $ % ^ & * ( ) - _ = + . , ?` en `login-update-password.ftl` y sobreescribir `invalidPasswordRegexPatternMessage` / `invalidPasswordMinSpecialCharsMessage` en ES y EN.

---

### Etapa 3: Submódulo `ping-api` — Reintentos SMTP, Anti-SSRF, Suites de Prueba y Commit

1. **Implementar reintentos exponenciales en [SmtpEmailService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/SmtpEmailService.java) y límite de lote en [KafkaConsumerConfig.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/KafkaConsumerConfig.java) (`V11-12`):**
   - Costura `MailSenderFactory`, `Retry` de Resilience4j (`4` intentos, `1 s → 2 s → 4 s`), timeouts de `10000 ms`, clasificación transitoria vs. permanente, enmascaramiento `sanitizeErrorMessage` y `MAX_POLL_RECORDS_CONFIG = 5`.
2. **Implementar `ExternalUrlSafetyValidator` e integrarlo en `GeoregulationAdminService` (`V11-13`):**
   - Crear `src/main/java/fr/shom/ping/utils/ExternalUrlSafetyValidator.java`, ampliar [GeoregulationsCronCheckLinksProperties.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/properties/GeoregulationsCronCheckLinksProperties.java) y actualizar `autoCheckLinks()` en [GeoregulationAdminService.java](file:///C:/Users/meben/Documents/SHN/shnve_s124/ping-api/src/main/java/fr/shom/ping/service/GeoregulationAdminService.java) eliminando `@SuppressWarnings("findsecbugs:URLCONNECTION_SSRF_FD")`.
3. **Crear las 5 suites de prueba de `spec-002` §4.1:**
   - `src/test/java/fr/shom/ping/controller/InternalPerimeterSecurityWebMvcTest.java` (seguridad `/internal/**` sobre `AbstractPingWebMvcTest` con `enabled=false` y `enabled=true`, más rechazo HTTP `400` de contraseñas con `/` en `UserController`).
   - `src/test/java/fr/shom/ping/validation/PasswordPolicyValidationTest.java` (17 símbolos permitidos, símbolos prohibidos como `/` y `\`, bordes `10..128` y clases requeridas).
   - `src/test/java/fr/shom/ping/utils/ExternalUrlSafetyValidatorTest.java`.
   - `src/test/java/fr/shom/ping/service/SmtpEmailServiceRetryTest.java`.
   - `src/test/java/fr/shom/ping/PerimeterConfigurationContractTest.java` (incluyendo validación `LF` y contrato de `regexPattern` + mensajes ES/EN del tema de Keycloak).
4. **Ejecutar validación completa con JDK 21 portable en `ping-api`:**
   ```powershell
   Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-api
   $env:JAVA_HOME = "$PWD\jdk-21.0.12+8"
   $env:PATH = "$env:JAVA_HOME\bin;$PWD\apache-maven-3.9.9\bin;$env:PATH"
   mvn clean test
   if ($LASTEXITCODE -eq 0) { mvn package -DskipTests }
   git ls-files --stage db/keycloak-seguridad-sesion.sh   # Confirmar modo 100755
   ```
5. **Commit atómico en `ping-api` (sin `git push`):**
   - Mensaje propuesto:
     `feat(seguridad,keycloak): cerrar rutas internal, anti-ssrf, retry smtp, statement_timeout y lista blanca de contrasenas`

---

### Etapa 4: Meta-Repositorio `pisac` (Rama `main`, sin `git push`)

1. **Actualizar estado documental y registrar punteros de submódulos:**
   - Actualizar estado de `spec-002` y `plan-002` tras el cierre de pruebas.
   - Registrar en el meta-repositorio `git add docs/sdlc ping-api ping-web` y crear el commit integrador local verificando cumplimiento de `CA-01` a `CA-06` (**sin ejecutar `git push`**).

---

## 3. Plan de Reversión (Rollback Local y Operativo)

- **En código (`ping-web` y `ping-api`):** commits atómicos independientes sobre `release/v1.1.0` sin migraciones Liquibase ni cambios de esquema en base de datos, reversibles localmente antes de publicar a `origin`.
- **Compatibilidad con contraseñas existentes en Keycloak:** las políticas de contraseña en Keycloak (`passwordPolicy`) se evalúan **únicamente al crear o cambiar una contraseña**, nunca durante el login de credenciales ya almacenadas ( salvo que un proxy WAF externo intercepte el formulario, en cuyo caso el usuario puede actualizar su clave siguiendo la nueva guía visible de símbolos permitidos).
- **En Keycloak (`keycloak-seguridad-sesion.sh`):** tanto `fullScopeAllowed` como `passwordPolicy` pueden reajustarse en caliente mediante `kcadm.sh` sin reiniciar `ping_keycloak`.
