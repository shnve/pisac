# Registro de Cambios (CHANGELOG) — PISAC (`shnve/pisac`)

> **Aviso de atribución y modificaciones conforme al Artículo 5 de la licencia EUPL v1.2:**
> **PISAC** (*Plataforma de Información de Seguridad Acuática*) se construye a partir de *forks* institucionales de los componentes de código abierto del proyecto **PING** (`shom-fr/ping-api` y `shom-fr/ping-web`), cuyos derechos de autor originales pertenecen a **© Shom (*Service Hydrographique et Océanographique de la Marine*, Francia), 2020–2025**, distribuidos bajo la **Licencia Pública de la Unión Europea (EUPL v1.2)**.
> Todas las adaptaciones hidrográficas, cartográficas, criptográficas, de seguridad, bilingüismo (`es`/`en`) y operación documentadas en este registro y en los submódulos [`ping-api/CHANGELOG.md`](ping-api/CHANGELOG.md) y [`ping-web/CHANGELOG.md`](ping-web/CHANGELOG.md) han sido realizadas por **SHOMAR Venezuela** (*Servicio de Hidrografía, Oceanografía, Meteorología y Cartografiado Náutico*) y se distribuyen bajo la misma licencia **EUPL v1.2**.

---

## [v1.1.0] — 2026-12-21 *(Modificaciones de SHOMAR Venezuela)*

### Resumen Ejecutivo de la Versión
Consolidación de conformidad técnica con el **IHO SECOM Support Service** (**OHI S-100 Ed. 5.2.0 Parte 15**, **S-124 v2.0.0** e **IEC 63173-2 SECOM v1**), endurecimiento integral de seguridad en cliente, API, contenedores y perímetro Nginx, e incorporación de integración continua DevSecOps con generación automatizada de **SBOM CycloneDX 1.6**.

### Principales Cambios Integrados por Submódulo
- **Interoperabilidad OHI S-100 / SECOM v1 (`spec-004`, `spec-005`, `spec-008`):**
  - Endpoint público M2M de descubrimiento ligero `GET /secom/{serviceInstanceId}/v1/object/summary` (`getSummary: true` en `/v1/capability`) y contrato limpio `PingResponseObject` en `/v1/ping`.
  - Filtrado espacial WKT (`EPSG:4326`, orden lon/lat) y temporal UTC (`validFrom`, `validTo`) sobre PostGIS en `/v1/object/summary` y `/v1/object`.
  - Consola administrativa y endpoints de gobernanza criptográfica OHI (`/admin-api/secom/certificates-status`, re-firma masiva atómica `/admin-api/secom/resign-published` para rotación de certificados oficiales sin pérdida de servicio y bitácora `s100_signature_audit_log`).
  - Suite automatizada de certificación cruzada S-100 Parte 15 / SECOM v1 (`S100SecomCertificationTest`) y script extractor `ping-api/db/servidor/extraer_s124_bluemap.sh` para validación externa en **BLUEMAP**.
- **Distribución Automática Internacional por Correo en Inglés (`spec-009`):**
  - Consola administrativa `/administration/distribution-recipients` y API `/admin-api/distribution-recipients` restringidas exclusivamente a `functional-admin`, respaldadas por migración aditiva Liquibase (`distribution_recipient` y `distribution_recipient_serie`).
  - Despacho asíncrono post-commit (`AFTER_COMMIT`) en pool dedicado aislado de `applicationTaskExecutor`, enviando correos individuales (`To` único, plantilla institucional con pie legal SOLAS en inglés y reintentos Resilience4j) con boletín PDF en inglés generado en servidor (`iText 8.0.2`, código QR y captura WMS local `STYLES=raster` / `cartografia_ve_pdf` con *fallback* esquemático Java2D headless) y/o paquete firmado `124VE00*E.ZIP` en `PUBLISHED`, y boletín PDF de cancelación en `CANCELLED`.
- **Seguridad OIDC, API, Perímetro y Contenedores (`spec-002`, `spec-003`, `spec-006`):**
  - Tokens OIDC custodiados exclusivamente en memoria RAM del navegador con sincronización multi-pestaña y *Silent SSO* (cero tokens en `localStorage`/`sessionStorage`).
  - Cierre de rutas `/internal/**`, protección anti-SSRF, `statement_timeout` SQL (`30 s`), reintentos SMTP en Kafka, política de contraseñas `10–128` caracteres con `passwordBlacklist` en Keycloak y validación estricta de idiomas obligatorios en avisos náuticos.
  - Remediación de CVEs en dependencias Java (`ping-api`: Spring Boot `3.4.13`, Tomcat `10.1.59`, Jackson `2.18.11`, PostgreSQL `42.7.12`, Tika `3.2.3`, Bouncy Castle `1.86`, entre otros; retiro de `querydsl-apt`/`codegen` del JAR ejecutable) y frontend (`ping-web`: `dompurify` `3.5.2`, `jspdf` `4.2.1`, `jspdf-autotable` `5.0.9`, `lodash-es` `4.18.1`, `maplibre-gl` `5.24.1`), cabeceras HTTP sin duplicación (`eager` + `proxy_hide_header`) y fijación de imágenes Docker por `@sha256`.
- **CI/CD DevSecOps, Cadena de Suministro y Documentación (`spec-007`, `spec-008`):**
  - Workflows `.github/workflows/ci.yml` en `pisac`, `ping-api` y `ping-web` con `gitleaks` (`v8.24.2`), suites unitarias y artefactos **SBOM CycloneDX 1.6**.
  - Actualización de manuales operativos de producción, respaldos post-cuánticos (`age >= 1.3.0` `-pq`), guías OHI (`urn:mrn:iho:`) y runbook de despliegue `docs/sdlc/runbook-despliegue-v1.1.0.md`.

---

## [v1.0.2] — 2026-11-26 *(Línea base productiva inicial de SHOMAR Venezuela)*

- Lanzamiento pre-operacional de **PISAC** con soporte completo **OHI S-124 v2.0.0**, firmas **ECDSA P-384**, flujo de visto bueno de cuatro ojos, visor cartográfico náutico híbrido (OpenLayers + MapLibre/PMTiles + GeoServer), boletines PDF por banda cartográfica, bilingüismo `es`/`en` y respaldos diarios cifrados con `age`.
