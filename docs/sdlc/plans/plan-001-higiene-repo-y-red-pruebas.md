# `plan-001`: Plan Técnico de Ejecución — Higiene de Repositorios, Protección `.agyignore` y Red de Pruebas Base

- **ID de Plan:** `plan-001-higiene-repo-y-red-pruebas`
- **Spec asociada:** [spec-001-higiene-repo-y-red-pruebas.md](../specs/spec-001-higiene-repo-y-red-pruebas.md)
- **Intent origen:** [intent-001-higiene-repo-y-red-pruebas.md](../intents/intent-001-higiene-repo-y-red-pruebas.md)
- **Estado:** `WAITING_HUMAN_APPROVAL` *(No ejecutar hasta visto bueno del spec)*

---

## 1. Estrategia General de Ejecución

Conforme a [convenciones.md](file:///C:/Users/meben/Documents/SHN/shnve_s124/.agent/rules/convenciones.md) §5.4, el trabajo se ejecutará **de adentro hacia afuera**, asegurando compilación y pruebas en verde dentro de cada submódulo sobre **`release/v1.1.0`** antes de tocar los punteros en el meta-repositorio:

1. **Etapa 1 — Submódulo `ping-web` (`release/v1.1.0`):** retiro de `dist.zip` y `replace_lang.js`, endurecimiento de `.gitignore`, verificación `lint` + `build:prod` y commit atómico.
2. **Etapa 2 — Submódulo `ping-api` (`release/v1.1.0`):** limpieza de `pom.xml` (`querydsl` duplicado y `--enable-preview`), retiro de `generate_liquibase*`, factoría DI `@ConditionalOnMissingBean` para `JwtDecoder` en `PingApiKeycloakSecurityConfig`, creación del arnés `@WebMvcTest` (`PingWebMvcTestSecurityConfig`, `PingJwtTestSupport`, `SecuritySliceContractTest`), verificación `mvn clean test` con JDK 21 portable y commit atómico.
3. **Etapa 3 — Meta-repositorio `pisac` (`chore/setup-ai-sdlc`):** blindaje de `.agyignore`, eliminación de archivos Node huérfanos en la raíz local (`package.json`, `package-lock.json`, `node_modules/`) y verificación de estado Git limpio (**sin `git push`**).

---

## 2. Pasos Detallados de Implementación

### Etapa 1: Submódulo `ping-web` (Rama `release/v1.1.0`)

1. **Verificar rama activa y ancestro base:**
   ```powershell
   git -C ping-web branch --show-current   # Debe ser release/v1.1.0 (HEAD en 9b96d27)
   ```
2. **Retirar archivos versionados indebidos:**
   ```powershell
   git -C ping-web rm dist.zip replace_lang.js
   ```
3. **Actualizar `ping-web/.gitignore`:**
   - Añadir entradas `*.zip`, `*.tar.gz` y `*.log` (manteniendo formato UTF-8 / LF).
4. **Validar calidad y compilación en `ping-web`:**
   ```powershell
   Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-web
   npm run lint
   npm run build:prod
   ```
5. **Commit atómico en `ping-web` (tras verificación en verde):**
   - Mensaje propuesto:
     `chore(higiene): retirar dist.zip y replace_lang.js del repositorio e ignorar archivos comprimidos`

---

### Etapa 2: Submódulo `ping-api` (Rama `release/v1.1.0`)

1. **Verificar rama activa y ancestro base:**
   ```powershell
   git -C ping-api branch --show-current   # Debe ser release/v1.1.0 (HEAD en f40d24e)
   ```
2. **Retirar scripts ad-hoc de raíz:**
   ```powershell
   git -C ping-api rm generate_liquibase.js generate_liquibase.py generate_liquibase_full.js
   ```
3. **Sanear `ping-api/pom.xml`:**
   - Eliminar las líneas duplicadas de `com.querydsl:querydsl-jpa` y `com.querydsl:querydsl-apt` sin `<classifier>jakarta</classifier>`.
   - Eliminar `<compilerArgs><arg>--enable-preview</arg></compilerArgs>` en `maven-compiler-plugin`.
   - Ejecutar primera comprobación de compilación limpia con JDK 21 portable:
     ```powershell
     Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-api
     $env:JAVA_HOME = "$PWD\jdk-21.0.12+8"
     $env:PATH = "$env:JAVA_HOME\bin;$PWD\apache-maven-3.9.9\bin;$env:PATH"
     mvn clean test-compile
     ```
4. **Habilitar costura DI limpia en `PingApiKeycloakSecurityConfig.java`:**
   - Añadir interfaz funcional `IssuerJwtDecoderFactory` y bean `@Bean @ConditionalOnMissingBean public IssuerJwtDecoderFactory issuerJwtDecoderFactory() { return this::jwtDecoder; }`.
   - Inyectar `IssuerJwtDecoderFactory` en `resourceServerFilterChain(HttpSecurity http, IssuerJwtDecoderFactory jwtDecoderFactory)` construyendo un `Map<String, AuthenticationManager>` local (eliminando de paso el `HashMap` mutable de instancia `this.authenticationManagers`).
   - Documentar con comentario conciso `// PISAC: factoría sobreescribible en @WebMvcTest para pruebas offline sin alterar NimbusJwtDecoder en runtime`.
5. **Crear el arnés `@WebMvcTest` en `src/test/java/fr/shom/ping/controller/`:**
   - `PingJwtTestSupport.java`: constructor fluido de tokens `Jwt` y cabeceras `Authorization: Bearer ...` para `ping-public` y `ping-pro` (`service-user`, `functional-admin`, tokens expirados e *issuer* desconocido) con la estructura exacta de claims de Keycloak (`iss`, `preferred_username`, `resource_access.ping-api.roles`).
   - `AbstractPingWebMvcTest.java`: clase base anotada con `@Import({ PingApiKeycloakSecurityConfig.class, PingApiMethodSecurityConfig.class, ProxyProperties.class, PingApiExceptionHandler.class, ExtendedErrorAttributes.class, JacksonConfig.class, AbstractPingWebMvcTest.OfflineJwtTestConfig.class })` y `@MockitoBean` para `LockProvider` y `ServiceUserRepository`.
   - `SecuritySliceContractTest.java`: pruebas `@WebMvcTest` sobre `CartographyController`, `CartographyAdminController` y `S124Controller` cubriendo todos los escenarios de `spec-001` §3.3 (`R3.3.3`).
6. **Ejecutar validación integral en `ping-api`:**
   ```powershell
   Set-Location C:\Users\meben\Documents\SHN\shnve_s124\ping-api
   $env:JAVA_HOME = "$PWD\jdk-21.0.12+8"
   $env:PATH = "$env:JAVA_HOME\bin;$PWD\apache-maven-3.9.9\bin;$env:PATH"
   mvn clean test
   ```
7. **Commit atómico en `ping-api` (tras 100 % de tests en verde):**
   - Mensaje propuesto:
     `test(seguridad,build): limpiar pom.xml y scripts sueltos y habilitar arnes WebMvcTest offline`

---

### Etapa 3: Meta-Repositorio `pisac` (Rama `chore/setup-ai-sdlc`)

1. **Actualizar `.agyignore`:**
   - Añadir el bloque de protección de `logs_produccion/`, `scripts-locales/`, `*.pmtiles`, volcados SQL y archivos criptográficos (`*.jks`, `*.p12`, `*.pfx`, `*.key`, `*.pem`, `*.csr`, `*.age`, `.env*`).
2. **Eliminar archivos Node huérfanos en la raíz local:**
   ```powershell
   Set-Location C:\Users\meben\Documents\SHN\shnve_s124
   Remove-Item -LiteralPath package.json, package-lock.json -Force
   Remove-Item -LiteralPath node_modules -Recurse -Force
   ```
3. **Verificación final cruzada (sin `git push`):**
   - Revisar `git status` y `git log -n 2` en `ping-web`, `ping-api` y raíz `shnve_s124`.
   - Confirmar cumplimiento de `CA-01` a `CA-05` de `spec-001` y presentar resumen de diffs al usuario antes de registrar punteros o iniciar `intent-002`.

---

## 3. Plan de Reversión (Rollback Local)

- Todos los archivos eliminados (`dist.zip`, `replace_lang.js`, `generate_liquibase*`) ya existen en el commit padre de `release/v1.1.0` (`9b96d27` y `f40d24e`) y pueden recuperarse instantáneamente con `git checkout HEAD~1 -- <archivo>` si fuera necesario.
- Ninguna migración de base de datos ni configuración productiva externa es modificada en este plan.
