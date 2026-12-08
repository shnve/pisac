# `intent-002`: Endurecimiento de Perímetro API, Perfil Seguro, Anti-SSRF, Timeouts SQL y Reintentos SMTP

- **ID:** `intent-002-endurecimiento-api-perimetro-y-resiliencia`
- **Versión objetivo:** PISAC `v1.1.0`
- **Estado:** `APPROVED_INTENT` (listo para `spec`)
- **Orden de ejecución:** `2 / 8` (**Dependencias:** `intent-001`)
- **Entregables `v1.1` cubiertos:** **`V11-12`**, **`V11-13`**, **`V11-14`**, **`V11-15`**
- **Hallazgos estáticos cubiertos:** **`A.2`** (`/internal/**` sin autenticación y bind local), **`A.3`** (perfil `local` y trazas `TRACE` activas por defecto + plantilla systemd)
- **Rama base obligatoria:**
  - `ping-api`: ramificar e integrar **exclusivamente sobre `release/v1.1.0`** (preservando `V11-01` a `V11-05` en `f40d24e`).

---

## 1. Objetivo

Cerrar las brechas de defensa en profundidad y resiliencia operativa del backend `ping-api`: bloquear los endpoints heredados `/internal/**` que hoy carecen de autenticación, garantizar valores por defecto seguros de red y logging si el `.jar` arranca sin overrides externos, proteger el verificador programado de enlaces contra **SSRF**, imponer límite de tiempo a consultas SQL (`statement_timeout`), incorporar reintentos automáticos ante fallos transitorios de correo SMTP (crítico para notificaciones SOLAS) y depurar *Full Scope Allowed* en el script de seguridad de Keycloak.

---

## 2. Alcance y Requisitos

### 2.1 En alcance
1. **Cierre en profundidad de `/internal/**` y bind `127.0.0.1` (`A.2`):**
   - Retirar `/internal/**` de `ping.security.ignored-paths` en `application.yml` y denegar su acceso por defecto en `PingApiKeycloakSecurityConfig` (`requestMatchers("/internal/**").denyAll()`), o condicionar los tres `*InternalController` (`WarningInternalController`, `MaritimeServiceInternalController`, `MaritimeEntityInternalController`) a una propiedad deshabilitada por defecto (`ping.internal-api.enabled=false`), dado que ningún componente de PISAC los consume.
   - Configurar `server.address: ${SERVER_ADDRESS:127.0.0.1}` por defecto en `application.yml` (manteniendo posibilidad de override por variable de entorno en contenedores si se requiere).
2. **Neutralización de trazas sensibles por defecto y plantilla systemd (`A.3`):**
   - Evitar que `application.yml` active por defecto niveles `TRACE`/`DEBUG` sobre `org.springframework.security`, `org.springframework.jdbc.core` y `org.hibernate.type.descriptor.sql.BasicBinder` o `show-sql: true` fuera de sesiones explícitas de depuración local.
   - Actualizar la plantilla versionada `ping-api/db/servidor/ping-api.service` para reflejar por defecto el usuario sin privilegios `User=pisac` y rutas estándar alineadas con `ping-api-endurecimiento.conf`.
3. **Reintentos automáticos en envíos de correo SMTP (`V11-12`):**
   - Incorporar política de reintento con *backoff* exponencial en `SmtpEmailService` / flujo consumidor de `pingEmailTopic` (p. ej. mediante Resilience4j `Retry` o reintento controlado de 3–4 intentos ante `MailSendException`, fallos transitorios de socket o resolución DNS de `mail.shn.gob.ve`), registrando `WARN` por intento fallido y `ERROR` estructurado (sin exponer credenciales SMTP) solo al agotar los reintentos.
4. **Protección Anti-SSRF y timeouts HTTP en verificación de enlaces (`V11-13` — Checklist `1.8` / `1.9`):**
   - En el job `georegulations-cron-check-links` (`GeoregulationAdminService`), validar estrictamente las URLs externas antes de conectar ( y en cada redirección HTTP, o deshabilitando seguimiento automático de redirecciones hacia destinos no validados):
     - Permitir únicamente esquemas `http` y `https`.
     - Resolver todas las IPs (`InetAddress.getAllByName`) y rechazar direcciones *loopback* (`127.0.0.0/8`, `::1`), privadas RFC 1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), *link-local* / metadatos (`169.254.0.0/16`, `fe80::/10`), multicast o `0.0.0.0`.
     - Fijar `connectTimeout` y `readTimeout` estrictos (ej. `5000 ms`, parametrizables).
5. **Timeout defensivo de sentencias SQL (`V11-14` — Checklist `1.11a`):**
   - Configurar en `application.yml` un `statement_timeout` defensivo a nivel de HikariCP / PostgreSQL (ej. `${DB_STATEMENT_TIMEOUT_MS:30000}`, 30 s) y documentar la variable en `ping-api/.env.example`.
6. **Ajuste de scopes mínimos en Keycloak (`V11-15` — Checklist `1.4` / `Seg-17`):**
   - Actualizar `ping-api/db/keycloak-seguridad-sesion.sh` para establecer `fullScopeAllowed=false` en los clientes `ping-web` y `ping-admin` (verificando que conserven los *client scopes* y *protocol mappers* de roles `ping-api` necesarios) y documentar el estado/evaluación de control de contraseñas filtradas.

### 2.2 Fuera de alcance
- Modificación del flujo OIDC en Angular (`intent-003`) o actualización de versiones en `pom.xml` (`intent-006`).

---

## 3. Submódulos, Rutas Clave y Estrategia de Rama

| Componente | Rama Base / Integración | Archivos / Rutas Clave |
| :--- | :--- | :--- |
| **`ping-api`** | **`release/v1.1.0`** *(rama de trabajo ej. `feat/v1.1-seguridad-api-y-resiliencia` -> PR/merge a `release/v1.1.0`)* | `src/main/java/fr/shom/ping/PingApiKeycloakSecurityConfig.java`, `controller/*InternalController.java`, `service/SmtpEmailService.java`, `service/GeoregulationAdminService.java`, `utils/` (validador URL anti-SSRF), `src/main/resources/application.yml`, `.env.example`, `db/servidor/ping-api.service`, `db/keycloak-seguridad-sesion.sh`, `src/test/java/fr/shom/ping/**` |

---

## 4. Restricciones Aplicables de `.agent/rules/`

- **`arquitectura.md` §4.6 y §4.7:** Mantener `server.error.include-message=never`, bind exclusivo a `127.0.0.1`, cero exposición de secretos/contraseñas en logs y marcas de tiempo en UTC.
- **`convenciones.md` §1.2 y §3.2:** Finales de línea `LF` obligatorios en `db/keycloak-seguridad-sesion.sh` y `db/servidor/ping-api.service`; toda nueva variable de entorno debe añadirse a `ping-api/.env.example` con valor seguro.
- **`convenciones.md` §4.1:** Verificar compilación y suite completa `mvn test` con JDK 21 portable.

---

## 5. Criterios de Éxito Verificables

1. **Test `@WebMvcTest` / Seguridad (`A.2`):** peticiones sin token y con token estándar hacia `/internal/warnings/telex`, `/internal/maritime-services` y `/internal/maritime-entities` son rechazadas (`403` o `404`), nunca `200 OK`.
2. **Test unitario Anti-SSRF (`V11-13`):** el validador rechaza esquemas `file://`, `ftp://`, `gopher://` y destinos que resuelvan a `127.0.0.1`, `localhost`, `10.x.x.x`, `172.16-31.x.x`, `192.168.x.x`, `169.254.169.254` y `::1`, incluyendo intentos de evasión por redirección `302` hacia IP interna.
3. **Test unitario Reintento SMTP (`V11-12`):** ante 2 fallos transitorios seguidos de éxito en el 3.er intento, el correo se entrega sin pérdida; si todos los intentos fallan, se registra el error controlado sin bloquear indefinidamente el hilo ni exponer `SMTP_PASSWORD`.
4. **Configuración verificada (`A.3`, `V11-14`, `V11-15`):** `application.yml` define `server.address: ${SERVER_ADDRESS:127.0.0.1}` y `statement_timeout` parametrizado; `bash -n db/keycloak-seguridad-sesion.sh` (o revisión sintáctica LF) es válido; `mvn clean test` pasa al 100 %.

---

## 6. Preguntas Abiertas para `spec.md`

1. Para `/internal/**`: ¿preferimos bloquearlos con `.requestMatchers("/internal/**").denyAll()` en `PingApiKeycloakSecurityConfig` + `@ConditionalOnProperty(name = "ping.internal-api.enabled", havingValue = "true", matchIfMissing = false)` en los 3 `*InternalController` para eliminar por completo los beans en runtime?
2. En reintentos SMTP (`V11-12`): ¿hacemos el reintento asíncrono/escalonado para no retener hilos del consumidor Kafka durante varios segundos cuando `mail.shn.gob.ve` esté inalcanzable (ej. *backoff* corto o cola en BD `EmailToSend` / `@Scheduled`), y cuál debe ser el número máximo de intentos y demora total?
3. Para el perfil `local` en `application.yml` (`A.3`): ¿mantenemos `spring.profiles.active: ${SPRING_PROFILES_ACTIVE:local}` bajando los logs del bloque `local` a `INFO`/`WARN` (con variables `${PING_LOG_LEVEL_*:WARN}`), o separamos un perfil `prod` explícito para `ping-api.service`?
