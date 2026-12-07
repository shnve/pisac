---
trigger: always_on
description: Arquitectura técnica real, estructura multi-repositorio, puntos de entrada, integraciones y restricciones inviolables de PISAC (SHN Venezuela - IHO S-124).
---

# Arquitectura del Sistema — PISAC (SHN Venezuela)

**PISAC** (*Plataforma de Información de Seguridad Acuática*) es el sistema institucional del **Servicio de Hidrografía, Oceanografía, Meteorología y Cartografiado Náutico (SHN Venezuela)** para la producción, aprobación, publicación y difusión multicanal de advertencias náuticas, avisos a los navegantes y regulaciones marítimas bajo el estándar **OHI S-124 v2.0.0** (*Navigational Warnings*, marco **IHO S-100**) e intercambio máquina a máquina **SECOM v1** (**IEC 63173-2**).

El sistema parte de *forks* institucionales del proyecto abierto **PING** del **SHOM** (Francia), distribuidos bajo licencia **EUPL v1.2**, con adaptaciones hidrográficas, cartográficas, criptográficas, de flujo de aprobación y bilingüismo (**ES / EN**) propias del SHN Venezuela.

---

## 1. Topología Multi-Repositorio y Stack Tecnológico Real

El directorio raíz (`shnve/pisac`) actúa como **meta-repositorio integrador** mediante **Git Submodules**:

| Componente | Ruta | Repositorio (`origin`) | Upstream | Rol |
| :--- | :--- | :--- | :--- | :--- |
| **Meta-repo** | `/` | `shnve/pisac` | — | Orquestación de submódulos, configuración `.agent/` y documentación general. |
| **Backend API** | `ping-api/` | `shnve/ping-api` | `shom-fr/ping-api` | API REST, motor S-124/S-100, SECOM, seguridad OAuth2, PDF/NAVTEX/TELEX y procesamiento cartográfico. |
| **Portal Web** | `ping-web/` | `shnve/ping-web` | `shom-fr/ping-web` | SPA pública y consola administrativa/operativa con visor cartográfico náutico. |
| **Docs Internos** | `docs-internos/` | `shnve/pisac-docs` *(privado)* | — | Guías de despliegue, auditorías de seguridad, planes de versión, scripts operativos y gestión PKI OHI. |

### 1.1 Stack de `ping-api` (Backend)
- **Lenguaje y Runtime:** Java **21** (OpenJDK Temurin 21 LTS; compilador con `--enable-preview` y ejecución obligatoria en `-Duser.timezone=UTC`), Maven **3.9.x**.
- **Framework Base:** Spring Boot **3.4.4** (`spring-boot-starter-web`, `data-jpa`, `security`, `oauth2-resource-server`, `oauth2-client`, `validation`, `hateoas`, `quartz`, `mail`, `actuator`, `aop`).
- **Persistencia y Geoespacial:** Hibernate ORM / Spatial **6.6.1** (`PostgisPG95JsonDialect`), QueryDSL **5.x** (`jakarta`), Liquibase (`liquibase-core`), JTS **1.18.2**, GeoTools **29.6** (`gt-main`, `gt-shapefile`, `gt-epsg-hsql`), `jpx` **2.3.0** (GPX).
- **Estándares Marítimos y Documentos:** `org.grad.secom:secom-core-jakarta:0.0.50` (SECOM v1), Jackson XML + JAXB annotations (GML S-124 v2.0.0 y catálogos S-100 Parte 15), **iText 8.0.2** (generación de boletines PDF).
- **Seguridad, Tareas y Resiliencia:** `keycloak-admin-client` **26.0.4**, OWASP Java HTML Sanitizer, Apache Tika **2.9.3**, `clamav-client` **2.1.2**, Resilience4j **1.7.1** (RateLimiter), Quartz Clustered JDBC + ShedLock **4.46.0**, SpringDoc OpenAPI **2.7.0**, Lombok.

### 1.2 Stack de `ping-web` (Frontend)
- **Framework Base:** Angular **18.2.4** (arquitectura basada en **`NgModule`**, no *standalone*), TypeScript **5.4.4**, RxJS **~6.5.5**, Zone.js **~0.14.10**.
- **UI e Internacionalización:** PrimeNG **17.18.10** + PrimeFlex **2.0** + PrimeIcons **7.0** + tema institucional `src/styling/pisac/theme/pisac-lara-light.css`, `@ngx-translate/core` **15.0** (`es` por defecto y `en`), editores ricos Quill **1.3.7** y Summernote **0.8.20**, `@rxweb/reactive-form-validators`.
- **Motor Cartográfico Híbrido (`src/app/sig/`):**
  - **OpenLayers 6.15.1 (`ol`):** lienzo maestro de interacción, dibujo/edición de geometrías, medición náutica y superposición WMTS/WMS de cartas náuticas oficiales desde GeoServer.
  - **MapLibre GL 5.24.0 + PMTiles 4.5.0 + `@protomaps/basemaps` 5.7.2 (`LocalBasemapService`):** mapa base vectorial local (`world.pmtiles` + `venezuela.pmtiles`) sincronizado cuadro a cuadro bajo el lienzo de OpenLayers, con cambio de idioma en caliente (`es`/`en`).
- **Exportación y Seguridad en Cliente:** `jspdf` + `jspdf-autotable` + `pdfmake` (boletines PDF en cliente con captura atómica WMS `GetMap` por banda cartográfica), OIDC Authorization Code + **PKCE (`S256`)**, `angular-jwt-updated`, `dompurify`, `crypto-js`.

### 1.3 Infraestructura y Servicios de Plataforma (`ping-api/db/`)
- **Bases de Datos:** PostgreSQL + PostGIS (`ping_api_db`, contenedor `127.0.0.1:5432`) para el modelo geoespacial; PostgreSQL 16 dedicado (`ping_keycloak_db`) en producción para Keycloak.
- **Gestión de Identidades (IdP):** Keycloak **26.8.0** (`127.0.0.1:8180`, expuesto tras Nginx en `/auth`) con dos *realms*: `ping-public` (usuarios marítimos externos, sesión inactiva 30 min) y `ping-pro` (personal SHN y organismos, sesión inactiva 10 min).
- **Servidor Cartográfico y Procesamiento Raster:** GeoServer (`kartoza/geoserver`, `127.0.0.1:8082`, workspace `pisac_shn`, *layer groups* `cartografia_ve` y `cartografia_ve_pdf`) + **GDAL 3.8+** (conversión de cartas GeoPDF/GeoTIFF a Cloud Optimized GeoTIFF `EPSG:3395`).
- **Servicios Internos (`127.0.0.1`):** Apache Kafka + ZooKeeper (`:9092` / `:2181`, notificaciones SSE y eventos asíncronos), ClamAV (`:4310`, antivirus de adjuntos), LibreTranslate **v1.9.6** (`:5000`, traducción asistida local `es <-> en` sin salida a internet), SMTP institucional (`mail.shn.gob.ve:465` / Mailpit `:1025` en desarrollo) y **Nginx** como proxy inverso de borde TLS.

---

## 2. Estructura de Carpetas Clave

```text
shnve_s124/                          # Meta-repositorio (shnve/pisac)
├── .agent/                          # Reglas y flujos AI-Native SDLC
│   ├── rules/                       # Reglas siempre activas (arquitectura, convenciones)
│   └── workflows/                   # Flujos operativos de agentes
├── ping-api/                        # Submódulo Backend (Spring Boot / Java 21)
│   ├── src/main/java/fr/shom/ping/
│   │   ├── controller/              # Controladores REST (*Controller, *Secured*, *Admin*, *Internal*)
│   │   ├── service/                 # Lógica de negocio, S-124, SECOM, GDAL, GeoServer, Keycloak, correo
│   │   ├── repository/              # Repositorios Spring Data JPA + QueryDSL
│   │   ├── model/                   # Entidades JPA, dto/, enums/, mapper/, predicate/, converter/
│   │   ├── properties/              # Clases @ConfigurationProperties (prefijo ping.*, keycloak.*, etc.)
│   │   ├── validation/              # Anotaciones y validadores Jakarta Bean Validation (@NoHtml, @Valid*)
│   │   ├── exception/               # Excepciones tipadas de dominio y HTTP
│   │   ├── scheduling/              # Jobs programados (Quartz / @Scheduled + @SchedulerLock)
│   │   └── utils/                   # S100Util, S124v2Util, CustomGMLWriter, XmlUtil, Navtex/Telex, GeoUtil
│   ├── src/main/resources/
│   │   ├── application.yml          # Configuración multi-perfil (default, test, local, local-prod, deploy)
│   │   ├── db/                      # Liquibase: db.changelog.xml -> schemes/db.schemes.xml y data/
│   │   └── secom/                   # Keystore autofirmado SOLO para pruebas locales/CI
│   ├── src/test/java/fr/shom/ping/  # Suites de pruebas unitarias JUnit 5 + Mockito + AssertJ
│   └── db/                          # Docker Compose, temas Keycloak (pisac), respaldos (age) y configs Nginx/systemd
├── ping-web/                        # Submódulo Frontend (Angular 18)
│   ├── src/app/
│   │   ├── admin/                   # Consola administrativa (avisos, visto bueno, cartografía, series, usuarios)
│   │   ├── sig/                     # Visor cartográfico (OpenLayers + LocalBasemapService MapLibre/PMTiles)
│   │   ├── auth/                    # AuthService (OIDC + PKCE S256, Web Locks refresh, control de inactividad)
│   │   ├── api/                     # Clientes HTTP puros por recurso
│   │   ├── facades/ y states/       # Orquestación de vistas y estado reactivo (BehaviorSubject/ReplaySubject)
│   │   ├── interceptors/            # ApiInterceptor (Bearer JWT), ApiSanitizerInterceptor, LoadingInterceptor
│   │   ├── privileges/              # Permisos declarativos por rol y ámbito (permissions.json)
│   │   ├── georegulation/, infosource/, subscription/, survey/, folder/, notification/
│   │   └── components/, shared/, pisac-ui/, pipes/, models/, types/
│   ├── src/assets/i18n/             # Diccionarios de traducción (es.json, en.json)
│   ├── src/environments/            # environment.default.ts, environment.local.ts, environment.prod.ts
│   └── src/styling/pisac/           # Sistema de diseño y tema visual institucional SHN
├── docs-internos/                   # Submódulo privado (auditorías, manuales prod, PKI OHI, planes)
├── scripts-locales/                 # Utilitarios locales no versionados (ignorado en Git)
└── logs_produccion/                 # Volcados diagnósticos locales (ignorado en Git; NO enviar a IA)
```

---

## 3. Puntos de Entrada y Fronteras de Seguridad HTTP

### 3.1 Backend (`fr.shom.ping.PingApiApplication` — escucha en `127.0.0.1:8080`)
Configurado en `PingApiKeycloakSecurityConfig` + `PingApiMethodSecurityConfig`:
- **`/api/**` (Público):** consulta de advertencias/regulaciones vigentes, áreas, subáreas, series, páginas/secciones estáticas, extensiones de bandas cartográficas (`/api/cartography/band-extents`), descarga de Exchange Set S-124 individual (`/api/warnings/{id}/s124`) y alta de cuenta pública (`/api/users`, protegida con `Resilience4j` + anti-enumeración).
- **`/secured-api/**` (Autenticado — `ping-public` o `ping-pro`):** perfil propio, envío de reportes ciudadanos/marítimos (`infosources`), suscripciones geográficas, notificaciones y canal SSE (`/secured-api/events`).
- **`/admin-api/**` (Restringido — autoridades `functional-admin` o `service-user`):** gestión del ciclo de vida de avisos, flujo de visto bueno, administración de organismos/áreas/series/cartografía y usuarios profesionales. Excluido de Swagger público (`springdoc.paths-to-exclude: /admin-api/**`). La autorización por organismo se valida mediante `PingApiPermissionEvaluator` y comprobaciones explícitas de `ServiceRole` (`SERVICE_ADMIN`, `SERVICE_OPERATOR`, `SERVICE_APPROVER`, `SERVICE_VISITOR`).
- **`/nw/v2/**` (Público M2M — `S124Controller`):** API REST estándar OHI S-124 v2.0.0 en `application/xml` (`Get_NW_Messages`, `Get_NW_Message`, `Get_in-force_NW_MessageIdentifiers`). Solo `v2` está habilitada; cualquier otra versión responde `404`.
- **`/secom/{serviceInstanceId}/v1/**` (Público M2M — `SecomController`):** interfaz estándar IEC 63173-2 (`/v1/ping`, `/v1/capability`, `/v1/object`) en `application/json` para entrega de `S100_ExchangeSet` firmados.
- **`/swagger-ui/**` y `/v3/api-docs/{datos,datos-en}`:** documentación OpenAPI pública bilingüe. En producción, Nginx intercepta `/v3/api-docs/swagger-config` para exponer únicamente los grupos `datos` y `datos-en`, ocultando `/v3/api-docs/all`.
- **`/internal/**`:** rutas heredadas de comunicación interna entre microservicios, ignoradas por el filtro OAuth2 pero **bloqueadas hacia el exterior** por Nginx y bind a `127.0.0.1`.

### 3.2 Frontend (`ping-web/src/main.ts` -> `AppModule`)
- En desarrollo corre en `http://localhost:4200` (`environment.local.ts`).
- En producción se compila a archivos estáticos (`dist/ping-web/browser/` -> `/var/www/pisac/browser/`) servidos por Nginx bajo el mismo origen (`https://pisac.shn.gob.ve`), enrutando `/auth` a Keycloak, `/geoserver` a GeoServer, `/map/` a los archivos `.pmtiles` locales y los prefijos API a `127.0.0.1:8080`.
- Sigue el patrón **`Component -> Facade / State -> Api Service -> HttpClient (Interceptors)`**: los componentes visuales no deben construir URLs crudas ni acceder directamente a `localStorage` para tokens.

### 3.3 Jerarquía Estructural del Modelo de Dominio (Orden Estricto en BD)
Las entidades fundacionales mantienen dependencias foráneas estrictas que deben respetarse en cualquier inicialización, prueba o migración:
`1. Area` (región geopolítica raíz) -> `2. SubArea` (división geográfica jerárquica) -> `3. MaritimeService` (autoridad/organismo con jurisdicción) -> `4. MaritimeEntity` (instalación/estación operativa) -> `5. Serie` (canal oficial de emisión atado 1:1 a un `MaritimeService` y N:M a `SubArea`s) -> `Warning` / `Georegulation`.

---

## 4. Restricciones Inviolables (Ningún Agente Debe Romperlas)

1. **Licencia EUPL v1.2 y paquete raíz `fr.shom.ping`:**
   - Conservar siempre las cabeceras/avisos de autoría original (`© Shom`) y la licencia **EUPL v1.2**.
   - **PROHIBIDO** renombrar el paquete raíz `fr.shom.ping` en `ping-api`: rompería mapeos JPA/QueryDSL, clases referenciadas en Liquibase/configuración y la trazabilidad con `upstream` (`shom-fr`).
2. **Regla estricta de 4 ojos (Separación de funciones en Visto Bueno):**
   - Ninguna advertencia/aviso (`Warning`) puede pasar a `PUBLISHED` ni ejecutarse su cancelación sin pasar por solicitud de aprobación (`PENDING_APPROVAL` / `cancellationRequested`).
   - El usuario que aprueba (`SERVICE_APPROVER`) **DEBE ser distinto** del usuario que solicitó la publicación o cancelación (`approver.id != requester.id`). Nunca debilitar ni puentear esta validación en `WarningAdminService.approve` ni permitir `publish()` directo.
3. **Conformidad normativa e institucional OHI S-100 / S-124 v2.0.0 / SECOM:**
   - **Cero asunciones institucionales o criptográficas:** prohibido inventar o alterar MRNs (`urn:mrn:iho:...`), campos `Subject` X.509, archivos `.csr`, códigos de productor OHI o textos legales sin confirmación humana explícita campo por campo.
   - **Higiene de siglas:** prohibido introducir siglas históricas u obsoletas (`DHN`, `urn:mrn:mcp`) en todo el proyecto, y prohibido incluir `OCHINA` dentro de metadatos técnicos S-100, GML S-124, SECOM o certificados digitales (donde el productor exclusivo es el **SHN Venezuela**; `SHN · OCHINA` solo existe en la identidad visual del portal/correos/glosario).
   - Mantener S-124 exclusivamente en versión **`2.0.0`** (`<XC:version>2.0.0</XC:version>`, `/nw/v2/...`) y las firmas digitales S-100 Parte 15 / SECOM en **ECDSA P-384** (`secp384r1`, `SHA384withECDSA` / `SHA2_384_WITH_ECDSA`).
   - Los endpoints M2M `/nw/*` y `/secom/*` jamás deben quedar detrás de CAPTCHAs, desafíos interactivos de WAF ni redirecciones de sesión interactiva.
4. **Inmutabilidad de Liquibase y validación de esquema:**
   - En runtime `spring.jpa.hibernate.ddl-auto` debe permanecer en `validate` (o `none`), nunca en `update` ni `create-drop`.
   - **PROHIBIDO** editar o borrar *changesets* XML existentes en `ping-api/src/main/resources/db/` que ya hayan sido ejecutados (rompe los checksums MD5 de `databasechangelog`). Todo ajuste de esquema o datos se agrega como nuevo archivo incremental al final de `db.schemes.xml`.
5. **Neutralidad geopolítica e invariantes del visor cartográfico (`ping-web`):**
   - En `LocalBasemapService`, **PROHIBIDO** activar capas de fronteras o etiquetas políticas (`boundaries`, `places`, `places_country`, `places_region`, `places_locality`, `places_subplace`).
   - **PROHIBIDO** conservar la capa `background` en la fuente `detail` (`venezuela.pmtiles`) —ocultaría el resto del globo— o cambiar `renderWorldCopies: true` en MapLibre (el encuadre lo gobierna únicamente el `ol/View` de OpenLayers).
   - Al mutar estilos de íconos en OpenLayers, clonar siempre la instancia (`style.clone()`) para no contaminar otras entidades en el mapa. Respetar los CRS: `EPSG:4326` en GML S-124 y geometrías de negocio, `EPSG:3857` (`EPSG:900913`) en el lienzo del visor y `EPSG:3395` en los COG náuticos.
6. **Seguridad defensiva, concurrencia y tiempo UTC:**
   - Toda marca temporal de negocio, vigencia, catálogo S-100 (`<XC:issueDate>`) y publicación GML debe calcularse en **UTC** (`ZoneOffset.UTC` / `-Duser.timezone=UTC`), nunca con `LocalDate.now()` dependiente del huso horario local del servidor.
   - **Prevención XXE:** todo parser/transformador XML nuevo debe deshabilitar explícitamente `DOCTYPE`, DTD externos y entidades externas (usar `XmlUtil`).
   - **Prevención Path Traversal:** toda operación en disco con nombres provenientes de parámetros o cargas debe extraer el nombre base, validar lista blanca de extensiones, aplicar `Path.normalize()` y verificar `target.startsWith(baseDir)`.
   - **Thread-safety:** prohibido guardar escritores o formateadores con estado mutable (ej. `CustomGMLWriter`, `SimpleDateFormat`) en campos `static` o de instancia dentro de beans `@Service`/`@Component` singleton.
   - **Anti-enumeración y opacidad de errores:** mantener `server.error.include-message=never` en producción y preservar la respuesta neutra ante correos duplicados en `/api/users`.
7. **Fronteras de red y de submódulos Git:**
   - En despliegues, `ping-api` y todos los contenedores de soporte (`db`, `geoserver`, `keycloak`, `kafka`, `zookeeper`, `libretranslate`, `clamav`) deben hacer *bind* exclusivamente a `127.0.0.1`.
   - Nunca mezclar commits entre submódulos ni actualizar punteros en el repositorio raíz sin haber confirmado primero el commit limpio dentro del submódulo correspondiente.
