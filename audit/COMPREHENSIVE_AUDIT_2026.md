# Auditoría Integral Consolidada — RimCode (2026)

- **Fecha (UTC)**: `2026-12-07`
- **Responsable de verificación y consolidación**: `worker-audit-review` (`TAREA-04`)
- **Fuentes auditadas y verificadas independientemente**:
  - `project-management/AUDIT_PART_A.md` (`TAREA-03A`, `worker-audit-security-api`)
  - `project-management/AUDIT_PART_B.md` (`TAREA-03B`, `worker-audit-frontend-ai`)
  - Código fuente (`src/`, `services/`, `db/`, `qa/`, `next.config.ts`, `package.json`, `docs/`) y documentación oficial de Next.js `16.4.5` (`node_modules/next/dist/docs/`).
- **Línea base verificada**: Next.js `16.4.5` (Turbopack, `cacheComponents: true`, `partialPrefetching: true`), React `19.3.0`, TypeScript `5`, Tailwind CSS `v4`.

---

## 1. Contexto: Hito 1 (Responsive) y Alcance del Hito 2

### 1.1 Resumen del Hito 1 — Diseño Responsive (`TAREA-01` / `TAREA-02`, CERRADO)
El Hito 1 abordó y corrigió el colapso horizontal de tarjetas en `.card-carousel` en móvil y los solapamientos/carreras detectados en la auditoría de navegador. Tras una primera revisión rechazada con bloqueantes (`HANDOFF-2`) y una segunda ronda de correcciones (`HANDOFF-3`), **`TAREA-01` y `TAREA-02` fueron aprobadas en `HANDOFF-4`** con verificación completa en Chrome en los 6 viewports (`320x568`, `390x640`, `768x900`, `844x390`, `1280x900`, `1920x1080`) y en `/projects` (`320x568`, `390x640`, `1280x900`):
- `.card-carousel` (`src/app/globals.css:193`) usa `grid-auto-columns: clamp(244px, 88%, 22rem)`, garantizando tarjetas `>= 240px` (`~250px` en `320px`, `~312px` en `390px`), desplazamiento horizontal efectivo y cero desbordamiento global (`scrollWidth === innerWidth`).
- Se resolvió la carrera de doble `scrollIntoView` en `#mobile-navigation` (`src/components/header/header.tsx`, `src/app/page.tsx`), respetando `prefers-reduced-motion: reduce`, y se aseguró el despeje bajo `.rim-header` en `#hero`, `/projects/[slug]`, `/legal/privacidad` y `/legal/cookies`, además de la separación entre `.bubbleHero` y los CTAs móviles en `390x640` (`RimyHero.tsx`).

### 1.2 Alcance del Hito 2 — Auditoría Integral del Resto del Sistema (`TAREA-03A`, `TAREA-03B`, `TAREA-04`)
Con el responsive cerrado, el Hito 2 audita todo lo ajeno al layout responsive:
1. **Seguridad, APIs, Backend, Validación, Privacidad, Datos y Pruebas** (`next.config.ts`, `src/proxy.ts`, `src/app/api/**`, `src/app/intent/route.ts`, `src/lib/server/**`, `src/lib/contact.ts`, `src/lib/quote.ts`, `src/lib/validation.ts`, `src/lib/urls.ts`, `src/lib/privacy/**`, `db/**`, `qa/**`, `.env.example`, `docs/**`).
2. **Arquitectura Frontend / Next.js 16, Rimy IA/Voz, SEO, Accesibilidad (semántica/contraste/teclado), Rendimiento/Bundle y Código Muerto** (`src/app/**`, `src/components/**`, `src/lib/rimy/**`, `src/lib/seo/**`, `src/lib/db/**`, `src/lib/currency.ts`, `services/intent/**`, `services/tts/**`, `public/**`).
3. **Verificación independiente**: cada hallazgo, ruta, número de línea, tamaño de activo/chunk y brecha respecto a `audit/*.md` fue comprobado directamente contra el repositorio y mediante comandos propios en modo solo lectura.

---

## 2. Resumen Ejecutivo y Conteo Consolidado

De **53 hallazgos brutos** reportados (`24` en Parte A + `29` en Parte B), se deduplicó **1 entrada solapada** (`SEO-05` consolidado en `CODE-01`) y se ajustaron detalles técnicos en 4 hallazgos (`SEC-05`, `DATA-03`, `A11Y-02`, `CODE-02`), resultando **52 hallazgos verificados** (48 accionables + 4 informativos).

### 2.1 Tabla Consolidada por Severidad y Dominio

| Dominio | CRÍTICO | ALTO | MEDIO | BAJO | INFORMATIVO | Total |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Seguridad (`SEC`)** | 0 | 2 | 5 | 3 | 1 | **11** |
| **APIs y Backend (`API`)** | 0 | 0 | 2 | 3 | 0 | **5** |
| **Datos y Documentación (`DATA`)** | 0 | 0 | 3 | 1 | 1 | **5** |
| **Pruebas Automatizadas (`TEST`)** | 0 | 0 | 1 | 1 | 1 | **3** |
| **Arquitectura Next.js 16 (`ARCH`)** | 0 | 1 | 3 | 1 | 0 | **5** |
| **Rimy IA y Voz/TTS (`AI`)** | 0 | 1 | 4 | 1 | 1 | **7** |
| **SEO y Metadatos (`SEO`)** | 0 | 0 | 3 | 1 | 0 | **4** |
| **Accesibilidad (`A11Y`)** | 0 | 2 | 3 | 1 | 0 | **6** |
| **Rendimiento y Bundle (`PERF`)** | 0 | 1 | 1 | 1 | 0 | **3** |
| **Calidad y Código Muerto (`CODE`)** | 0 | 0 | 1 | 2 | 0 | **3** |
| **Total Consolidado** | **0** | **7** | **26** | **15** | **4** | **52** |

> **Nota sobre calibración de severidades y deduplicación:**
> - **0 CRÍTICO en runtime**: `pnpm audit --json` reporta `1` vulnerabilidad `critical` (`cross-spawn@7.0.6`), pero afecta exclusivamente `devDependencies` (`"dev": true` vía `eslint-config-next`), por lo que se consolida bajo `SEC-02` como **`ALTO`** por exposición de desarrollo/CI en Windows y fallo del gate de auditoría.
> - **Deduplicaciones aplicadas**:
>   1. `SEO-05` (`google57c72655c1c83a9c.html` duplicado en raíz) se consolidó dentro de `CODE-01` (también lo listaba en su inventario §3.A).
>   2. `getHomeMetadata()` se mantiene bajo `SEO-01` (consecuencia directa de `ARCH-01`) y se retiró del conteo de exportaciones muertas de `CODE-02` (dejando 13 exportaciones muertas adicionales + 2 clases CSS + 2 `import` al pie de archivo).
> - **Ajustes y hallazgos enriquecidos en revisión independiente**:
>   1. `SEC-05` y `DATA-03`: se corrigieron 3 nombres de claves `sessionStorage` mal citados en Parte A (`rimy_greeted`, `rimy:turn-grant`, `rimy:simulator-grant`); las claves reales en código son `rimy:greeted:v1`, `rimy:contact-turn` y `rimy:simulator-turn`.
>   2. `A11Y-02`: la ejecución independiente de Axe en modo claro a `1280x900` confirmó el fallo de `text-cyan-500` (`2.26:1`) y detectó un fallo adicional no listado en Parte B: `.currency-info > small` (`src/app/globals.css:360-362`, `3.2:1` en los 4 routes probados).
>   3. `CODE-02`: se detectó en `src/lib/server/request.ts:68` un segundo `import` al pie del archivo idéntico al de `src/lib/db/index.ts:353`.

### 2.2 Riesgos Principales (Prioridad `ALTO`)
1. **`SEC-01` — Bypass trivial del control anti-spam `startedAt`**: en `POST /api/contact` (`src/app/api/contact/route.ts:78`), omitir `startedAt` salta por completo la validación temporal (`minimumFillTimeMs` / `maximumFillTimeMs`).
2. **`SEC-02` — 5 vulnerabilidades conocidas en `devDependencies`**: `pnpm audit --json` falla con código `1` (`1` crítica, `3` altas, `1` moderada en `cross-spawn@7.0.6` y `minimatch@11.0.1`), contradiciendo `audit/FINAL_AUDIT.md:12`.
3. **`ARCH-01` + `PERF-01` — Raíz `/` totalmente `"use client"` y barril `src/lib/db/index.ts` filtrando corpus servidor al cliente**: `src/app/page.tsx:1` fuerza hidratación completa del landing y desconecta `getHomeMetadata()`; paralelamente, `src/lib/db/index.ts:1-14` empaqueta los 5 JSON de `db/faq/*.json` (exclusivos de servidor) y `db/projects.json` completo (`33.5 KB`) dentro del chunk cliente `.next/static/chunks/3n26v2s-w66vr.js` (`58,573 bytes`).
4. **`AI-01` — UI de globos `docked` de Rimy inalcanzable**: `RimyController.tsx:742` restringe `<RimySpeechBubble>` a `mode === "hero"`, dejando inoperante el saludo `"Saludar a RIMY"` en modo flotante y todos los mensajes de sección/permanencia en `docked`.
5. **`A11Y-01` — Landmarks semánticos incompletos o ausentes**: faltan `<main>` en `/projects`, `/legal/privacidad`, `/legal/cookies` y `not-found.tsx`; en `/projects/[slug]` `<main>` excluye `<h1>`, migas, imagen y `<aside>`; `ContactSection.tsx:658` usa `<div>` en lugar de `<footer>`; falta skip-link en `layout.tsx`.
6. **`A11Y-02` — Fallos reales de contraste WCAG 2.1 AA en modo claro**: ocultos a `qa/rimcode-browser.mjs` porque Axe solo se ejecuta en modo claro a `390px` sobre `/`. Verificado con Axe en `1280x900` modo claro: `.text-cyan-500` (`2.26:1`) y `.currency-info > small` (`3.2:1`), más `bg-cyan-600 text-white`, `text-red-500` y `.rim-header.theme-light` (`--accent: #65a30d`).

---

## 3. Verificación Independiente: Comandos Ejecutados y Salida Real

Todos los comandos se ejecutaron directamente durante `TAREA-04` en `C:\Users\PC-SAM\Desktop\rim\rimcode\rimcode` (sin modificar `src/`, `qa/`, `db/`, `package.json` ni `services/`):

| Comando / Comprobación | Código salida | Evidencia real observada |
| --- | :---: | --- |
| `pnpm.cmd audit --json` | **1** | `metadata.vulnerabilities`: `info: 0, low: 0, moderate: 1, high: 3, critical: 1` (`dependencies: 58`, `devDependencies: 338`, `optionalDependencies: 95`, `totalDependencies: 447`). Advisories: `1250823` (`cross-spawn@7.0.6`, critical), `1251546` (`cross-spawn@7.0.6`, high), `1251581` (`cross-spawn@7.0.6`, high), `1251016` (`minimatch@11.0.1`, high), `1251034` (`minimatch@11.0.1`, moderate). Todas con `"dev": true`. |
| `pnpm.cmd lint` | **0** | `$ eslint` — sin errores ni advertencias. |
| `pnpm.cmd exec tsc --noEmit` | **0** | Sin errores de tipos TypeScript. |
| `pnpm.cmd test` | **0** | `node --test qa/rimcode-api.test.mjs` — `tests 4, pass 4, fail 0, skipped 0, duration_ms 6171.1924` (`chat_ms=25.6`, `voice_headers_ms=71.7 voice_complete_ms=75.0`). Probado contra `next start` local con dobles HTTP para contacto/voz e `intentSource: "reglas"`. |
| `git ls-files .env*` | **0** | Únicamente `.env.example` está rastreado en Git. |
| Inspección chunk cliente (`.next/static/chunks/3n26v2s-w66vr.js`) | **0** | `58,573 bytes`; `Select-String -SimpleMatch "trazabilidad por lote"` confirma presencia del corpus FAQ servidor en el chunk cliente. |
| Inspección Playwright + Axe en modo claro (`1280x900` y `390x640`, script scratch read-only) | **0** | `/` (`1280x900` light): 2 violaciones `color-contrast` (`.currency-info > small` `3.2:1`, `.text-cyan-500` `"Siguiente mensaje"` `2.26:1`). `/projects` (`1280x900` light): `.currency-info > small` `3.2:1`. `/projects/beeflow-auditor` (`1280x900` light): `.currency-info > small` `3.2:1`, `.text-cyan-500` (`ProjectExplainer`) `2.26:1`, más 9 nodos dentro del `<iframe>` de la demo externa. `/legal/privacidad` (`1280x900` light): `.currency-info > small` `3.2:1`. `/` (`390x640` light): 0 violaciones. |
| `python -m unittest discover -s services/intent -p "test_*.py"` | **1** | No ejecutado en runtime: no hay intérprete `python` instalado en `PATH` en este entorno Windows; `services/intent/*` fue auditado mediante lectura estática completa. |

---

## 4. Catálogo Consolidado de Hallazgos Verificados

### 4.1 Bloque Seguridad (`SEC-01` .. `SEC-11`)

#### `SEC-01` [ALTO] — Bypass del control anti-spam `startedAt` al omitirlo
- **Ubicación**: `src/app/api/contact/route.ts:77-85`, `db/settings.json:40-41`, `qa/rimcode-api.test.mjs:227-230`
- **Evidencia verificada**: `if (startedAt !== undefined && ...)` permite que cualquier petición `POST /api/contact` sin `startedAt` supere la validación temporal y llegue al proveedor (comprobado en `qa/rimcode-api.test.mjs:227-230`, que omite `startedAt` y espera HTTP `200`). Además, `startedAt` no está firmado ni autenticado por el servidor.
- **Impacto**: Evasión trivial de la ventana anti-bot (`2500 ms`–`7200000 ms`) para automatizar envíos hacia Resend o webhook.
- **Remediación**: Hacer obligatorio `typeof startedAt === "number" && Number.isFinite(startedAt)`, actualizar `qa/rimcode-api.test.mjs:227-230` con pruebas positivas y de rechazo `400`, y emitir un token HMAC de sesión de formulario con marca temporal firmada desde el servidor.

#### `SEC-02` [ALTO] — 5 vulnerabilidades conocidas en `devDependencies` (`cross-spawn@7.0.6`, `minimatch@11.0.1`)
- **Ubicación**: `package.json:27` (`eslint-config-next`), `pnpm-lock.yaml`
- **Evidencia verificada**: `pnpm.cmd audit --json` sale con código `1`: `cross-spawn@7.0.6` (`GHSA-ghv9-86vm-4v8m` critical, `GHSA-m6qr-m48x-3xhh` high, `GHSA-w3gc-668g-rf8f` high) y `minimatch@11.0.1` (`GHSA-cf2h-pxjq-68xw` high, `GHSA-c859-jr93-m5j4` moderate). Todas con `"dev": true`; `package.json` carece de `pnpm.overrides`.
- **Impacto**: No afecta al bundle de producción, pero expone entornos de desarrollo/CI en Windows a inyección de comandos/argumentos y ReDoS al ejecutar linting, además de romper gates de CI (`pnpm audit`).
- **Remediación**: Definir `pnpm.overrides` en `package.json` con `"cross-spawn": ">=7.1.1"` y `"minimatch": ">=11.0.8"` (o actualizar `eslint`/`eslint-config-next`), regenerar lockfile y verificar `pnpm audit` + `pnpm lint`.

#### `SEC-03` [MEDIO] — CSP con `'unsafe-inline'`, `frame-src` global ampliado por demos `type: "external"` y `ProjectDemo` sin filtrar `demo.type`
- **Ubicación**: `next.config.ts:10-12,20,24,32,46-48`, `db/projects.json:37,123,305,391,475`, `src/components/projects/ProjectDemo.tsx:81`
- **Evidencia verificada**: `script-src 'self' 'unsafe-inline'` y `style-src 'self' 'unsafe-inline'` se emiten en producción. `frameOrigins` agrega los 5 orígenes de demos activas (`vercel.app`, `netlify.app`) en la CSP global `/:path*`, aunque los 5 proyectos tienen `"type": "external"` en `db/projects.json`, y `ProjectDemo.tsx:81` renderiza `<iframe>` sin validar `demo.type === "iframe"` (comprobado en runtime por nuestro script Axe sobre `/projects/beeflow-auditor`, donde el `<iframe>` externo se monta en el DOM). HSTS (`next.config.ts:47`) omite `includeSubDomains`.
- **Impacto**: Menor defensa en profundidad frente a XSS futuro y superficie de `frame-src` extendida en toda la aplicación hacia subdominios gratuitos de terceros.
- **Remediación**: Restringir `frame-src` a `/projects/:path*` o filtrar `demo.type === "iframe"`, impedir en `ProjectDemo.tsx` el montaje de `<iframe>` cuando `demo.type === "external"`, y evaluar CSP con nonces en `src/proxy.ts` si se asume renderizado dinámico.

#### `SEC-04` [MEDIO] — Validación `Origin`/`Host`/`protocol` frágil tras proxy inverso con terminación TLS
- **Ubicación**: `src/lib/server/request.ts:18-29`
- **Evidencia verificada**: `sameHost` exige `browserOrigin.protocol === target.protocol`. Tras Nginx/Caddy/Traefik con terminación TLS (`docs/DEPLOYMENT.md:74`), Node recibe `http://` mientras el navegador envía `Origin: https://...`. Si `NEXT_PUBLIC_APP_URL` no coincide exactamente con el dominio accedido (p. ej. `www` vs apex o preview), los `POST` desde navegador fallan con `403`. Peticiones sin `Origin` ni `Sec-Fetch-Site` se aceptan.
- **Impacto**: Bloqueo `403` accidental en despliegues tras proxy TLS o subdominios alternativos.
- **Remediación**: Soportar una lista explícita de orígenes permitidos o validar `x-forwarded-proto` únicamente cuando `RIMCODE_TRUSTED_IP_HEADER` / proxy de confianza esté configurado.

#### `SEC-05` [MEDIO] — Categoría `preferences` no restringe `localStorage`/`sessionStorage` en runtime
- **Ubicación**: `src/components/header/header.tsx:30,47` (`rimcode-theme`), `src/lib/currency.ts:49,138` (`rimcode-currency`), `src/components/landing/sections/SimulatorSection.tsx:94` (`rimcode:quote`), `src/components/privacy/CookiePreferences.tsx:58-66`, `db/privacy/cookie-categories.json:5,22-32`, `db/privacy/cookie-registry.json:17-39` *(ajustado respecto a Parte A: las claves `sessionStorage` reales de Rimy/simulador son `rimcode:quote-scenario`, `rimy:greeted:v1`, `rimy:contact-turn` y `rimy:simulator-turn`)*
- **Evidencia verificada**: `cookie-categories.json` y `cookie-registry.json` clasifican `rimcode-theme`, `rimcode-currency` y `rimcode:quote` como opcionales (`preferences`, `required: false`) bajo la regla *"El resto se activa solo con autorización expresa"*. En el código, los tres se escriben sin comprobar `hasConsent("preferences")`, y `CookiePreferences.tsx:58-66` únicamente condiciona Google Analytics (`analytics`).
- **Impacto**: Discrepancia entre la política declarada al usuario (Ley N.º 29733 / D.S. N.º 016-2024-JUS) y la persistencia real en navegador.
- **Remediación**: Condicionar la persistencia de `rimcode-theme`, `rimcode-currency` y `rimcode:quote` a `hasConsent("preferences")` (limpiándolos al rechazar/revocar) o reclasificar explícitamente los estados estrictamente funcionales de sesión en los JSON legales.

#### `SEC-06` [MEDIO] — Idempotencia de `/api/contact` vulnerable a colisión sin `submissionId`, bloqueo global a 2,000 envíos y no compartida entre réplicas
- **Ubicación**: `src/app/api/contact/route.ts:13,101-123`
- **Evidencia verificada**: Si falta `submissionId` o no es UUID, `submission` queda `""` y la clave `key` depende solo de `fields`: un segundo visitante con idénticos campos reutiliza el `entry` previo sin ejecutar `deliver()`, sin registrar `dejo_contacto` y sin consumir cuota. Además, `submissions.size >= 2_000` bloquea globalmente (`429`) a todos los usuarios durante 10 minutos, y el `Map` es por proceso.
- **Impacto**: Colisión de entregas entre usuarios sin UUID, riesgo de DoS global a 2,000 registros y posible duplicación en webhooks si un reintento cae en otra réplica.
- **Remediación**: Incorporar `getVisitorKey(request)` en `key` cuando no haya UUID válido, reemplazar el bloqueo global por evicción LRU/FIFO de entradas antiguas y documentar deduplicación por `Idempotency-Key` en webhooks.

#### `SEC-07` [MEDIO] — `turnGrant` carece de protección anti-replay en eventos y contacto
- **Ubicación**: `src/lib/rimy/turn-log.ts:34-41,61-72`, `src/app/api/rimy/event/route.ts:11-12`, `src/app/api/contact/route.ts:126-129`
- **Evidencia verificada**: `verify(grant)` comprueba firma HMAC con `timingSafeEqual` y expiración (`2 horas`), pero no registra ni invalida `(turn.id, evento, accion)` tras el primer uso.
- **Impacto**: Un cliente con `turnGrant` vigente puede reenviar repetidamente eventos (`36/min` en `/api/rimy/event` o `5/h` en `/api/contact`), inflando métricas y ficheros `turnos-YYYY-MM-DD.jsonl`.
- **Remediación**: Mantener un conjunto acotado (LRU en memoria o Redis) de `(turn.id, evento, accion)` consumidos para ignorar o rechazar replays dentro de la ventana de 2 horas.

#### `SEC-08` [BAJO] — `rate-limit.ts`: bloqueo global a `10_000` buckets, degradación multi-IP a `"shared"` y hash IP sin sal
- **Ubicación**: `src/lib/server/rate-limit.ts:7-45`
- **Evidencia verificada**: Al alcanzar `maximumBuckets = 10_000`, todo nuevo visitante recibe `{ allowed: false, retryAfterSeconds: 15 }`; si la cabecera configurada contiene varias IPs separadas por coma, `isIP(address)` falla y agrupa todo el tráfico en `"shared"`; la clave de IP usa `sha256(address)` sin secreto/sal.
- **Impacto**: Degradación de servicio bajo ráfagas de IPs distintas o proxy mal configurado, y reversibilidad trivial de hashes IPv4 en Redis.
- **Remediación**: Evictar la entrada más antigua o expirada al superar el tope, usar HMAC con clave de servidor cuando exista secreto, y documentar que `RIMCODE_TRUSTED_IP_HEADER` debe contener una sola IP sobrescrita por el proxy.

#### `SEC-09` [BAJO] — `resolveProjectImage` permite rutas `//...` y `http://` con credenciales
- **Ubicación**: `src/lib/db/index.ts:189-197,285-293`
- **Evidencia verificada**: `source.startsWith("/")` deja pasar rutas protocol-relative `//host/img.png` e `isHttpUrl` admite `http://` y `user:pass@`. Con los datos actuales (`db/projects.json` usa `/images/seo/projects/*.png`) no es explotable.
- **Impacto**: Riesgo latente si se agregan URLs externas o malformadas en `db/projects.json`.
- **Remediación**: Rechazar `source.startsWith("//")` y reutilizar `safeExternalUrl(source)` para URLs externas.

#### `SEC-10` [BAJO] — Datos personales en `.env.example` / `db/contact.json`, IPs LAN en `next.config.ts` y regla redundante en `.gitignore`
- **Ubicación**: `.env.example:8-10,28`, `db/contact.json:2-5,19,26-27,38-42`, `next.config.ts:52`, `.gitignore:12,35-36`
- **Evidencia verificada**: `.env.example` y `db/contact.json` incluyen correo personal y teléfono real (`pendingConfirmation`, contradiciendo `docs/DATABASE.md:127`); `next.config.ts:52` contiene `192.168.1.115` y `192.168.56.1` en `allowedDevOrigins`; `.gitignore` lista `.env.example` en línea `12` y `!.env.example` en línea `36`.
- **Impacto**: Exposición de datos personales e IPs locales de desarrollo en el repositorio.
- **Remediación**: Usar placeholders en `.env.example`, leer `allowedDevOrigins` LAN desde variable local, y limpiar `.gitignore:12`.

#### `SEC-11` [INFORMATIVO] — Control de secretos versionados (verificación limpia)
- **Ubicación**: `.gitignore:34-36`, repositorio completo
- **Evidencia verificada**: `git ls-files .env*` devuelve únicamente `.env.example`; no existen claves reales (`RESEND_API_KEY`, `RIMY_TTS_*`, `RIMY_LOG_SIGNING_KEY`, `RIMCODE_REDIS_REST_TOKEN`) en el código.

---

### 4.2 Bloque APIs y Backend (`API-01` .. `API-05`)

#### `API-01` [MEDIO] — Endpoint público `POST /intent` fuera de `/api/**`, sin cliente interno y no documentado
- **Ubicación**: `src/app/intent/route.ts:1-25`
- **Evidencia verificada**: Expone `POST /intent` con tope de `16_384` bytes llamando a `classifyIntent(...)`. Ningún componente en `src/` consume `/intent`; solo se ejercita en `qa/rimcode-api.test.mjs:217-222` y falta en `docs/DEPLOYMENT.md:30-41` y `audit/SECURITY_REPORT.md:3`.
- **Impacto**: Superficie pública adicional fuera de `/api/**` con bucket `"intent"` independiente.
- **Remediación**: Reubicar bajo `/api/rimy/intent` y documentarlo si es contrato público, o restringirlo/eliminarlo si solo sirve para QA interno.

#### `API-02` [MEDIO] — Rate limit únicamente en memoria (`limitLocalRequest`) en chat, compatible, eventos e intenciones
- **Ubicación**: `src/lib/rimy/chat-handler.ts:23`, `src/app/api/rimy/event/route.ts:8`, `src/app/intent/route.ts:17`, `src/lib/server/rate-limit.ts:42-45`
- **Evidencia verificada**: Solo `/api/contact` y `/api/rimy/voice` llaman a `limitRequest(...)` (Redis REST opcional); `/api/rimy/chat`, `/api/rimbot`, `/api/rimy/event` y `/intent` quedan atados al `Map` por proceso vía `limitLocalRequest(...)`.
- **Impacto**: Multiplicación de cuota por réplica y reinicio de contadores en despliegues serverless o multirréplica.
- **Remediación**: Soportar `limitRequest` con Redis REST cuando esté configurado (evaluando fail-open vs fail-closed para disponibilidad del chat).

#### `API-03` [BAJO] — Parseo JSON previo al rate limit y HTTP `403` ambiguo en `/api/rimy/event`
- **Ubicación**: `src/app/api/rimy/event/route.ts:7-12`, `src/app/api/contact/route.ts:71,111`, `src/app/api/rimy/voice/route.ts:14,35`, `src/app/intent/route.ts:8,17`, `src/lib/rimy/chat-handler.ts:17,23`
- **Evidencia verificada**: Todos los route handlers parsean el cuerpo JSON antes de evaluar límites de tasa; además, en `event/route.ts:11-12`, la ausencia de `RIMY_LOG_DIR`/`RIMY_LOG_SIGNING_KEY` retorna `403` igual que un `turnGrant` inválido.
- **Impacto**: Trabajo innecesario ante tráfico bloqueado y diagnósticos HTTP ambiguos.
- **Remediación**: Diferenciar configuración de log desactivada (`503` o `204`) frente a token inválido (`403`), y valorar comprobación temprana de rate limit.

#### `API-04` [BAJO] — Comparación case-sensitive de `Content-Type` en `voice/route.ts` y `GET /api/rimbot` sin `no-store`
- **Ubicación**: `src/app/api/rimy/voice/route.ts:48-50`, `src/app/api/rimbot/route.ts:8-21`
- **Evidencia verificada**: `voice/route.ts:50` compara `type !== "audio/wav"` sin `.toLowerCase()` (`narration.ts:184` en cliente hace la misma comparación exacta); `GET /api/rimbot` responde con `NextResponse.json` sin `Cache-Control: no-store` y mantiene marca legacy `"RimBot"`.
- **Impacto**: Rechazo evitable si un upstream/proxy cambia capitalización de `Content-Type` y metadatos sin cabecera `no-store`.
- **Remediación**: Aplicar `.toLowerCase()` en `voice/route.ts:48` y usar `apiJson(...)` en `GET /api/rimbot`.

#### `API-05` [BAJO] — `validateContact` conserva `\n` y `\t` en campos de una línea
- **Ubicación**: `src/lib/validation.ts:10-18`, `src/lib/contact.ts:18-26`
- **Evidencia verificada**: Solo `subject` (`contact.ts:24`) reemplaza `/[\r\n\t]/g`; `name`, `company`, `service` y `phone` conservan `\n` y `\t` al interpolarse en el texto plano y HTML del correo (`contact/route.ts:38-49`).
- **Impacto**: Posible alteración visual del cuerpo del mensaje de notificación (sin inyección de cabeceras SMTP/HTML porque `subject` y `email` están acotados y HTML usa `escapeHtml`).
- **Remediación**: Normalizar `/[\r\n\t]+/g` a espacio en `name`, `company`, `service` y `phone` dentro de `validateContact`.

---

### 4.3 Bloque Datos, Esquemas y Documentación (`DATA-01` .. `DATA-05`)

#### `DATA-01` [MEDIO] — Contradicción entre `docs/ENVIRONMENT.md` y `src/lib/db/index.ts` sobre desactivar WhatsApp
- **Ubicación**: `docs/ENVIRONMENT.md:45-46`, `docs/DEPLOYMENT.md:147`, `src/lib/db/index.ts:204-211`, `db/contact.json:4-8`
- **Evidencia verificada**: `docs/ENVIRONMENT.md:46` afirma que si falta `NEXT_PUBLIC_WHATSAPP_NUMBER` el canal queda deshabilitado, pero `src/lib/db/index.ts:210` cae a `contactBase.whatsapp.number` (`"51929284937"`), dejando `whatsappEnabled = true` aunque falte o esté vacía la variable.
- **Impacto**: En producción sin variable definida se expone un número marcado en `pendingConfirmation` (`db/contact.json:39`).
- **Remediación**: Vaciar `whatsapp.number` en `db/contact.json` si el canal debe ocultarse sin variable de entorno, o corregir la documentación si el número de `db/` es definitivo.

#### `DATA-02` [MEDIO] — `docs/DATABASE.md` y `docs/DEPLOYMENT.md` desactualizados frente a `db/` y rutas reales
- **Ubicación**: `docs/DATABASE.md:97,132`, `docs/DEPLOYMENT.md:30-41`, `db/projects.json:7-610`, `db/services.json:3-58`
- **Evidencia verificada**: Siguen listando 3 proyectos antiguos (`RimBill Pro`, `DataRim AI`, `NovaStore Global`) frente a los 7 actuales; `docs/DATABASE.md:97` documenta `contactLabel` (inexistente en `db/services.json`, que usa `name`, `id`, `legacyLabels`); `docs/DEPLOYMENT.md:30-41` omite `/api/rimy/event`, `/api/rimy/voice`, `/intent`, `/legal/cookies`, `/legal/privacidad`, `/robots.txt` y `/sitemap.xml`.
- **Impacto**: Documentación operativa y de despliegue obsoleta.
- **Remediación**: Actualizar `docs/DATABASE.md` y `docs/DEPLOYMENT.md` al estado vigente del build y esquemas `db/*.json`.

#### `DATA-03` [MEDIO] — `db/privacy/cookie-registry.json` obsoleto (`Gemini`), con errata tipográfica e incompleto en `sessionStorage`
- **Ubicación**: `db/privacy/cookie-registry.json:71,87-93`, `db/privacy/privacy-config.json:24-29`, `src/lib/quote.ts:7`, `src/components/rimy/rimy-config.ts:37`, `src/lib/rimy/client-events.ts:3-4,25-26` *(ajustado respecto a Parte A con los nombres exactos de clave en código)*
- **Evidencia verificada**:
  1. `cookie-registry.json:87-93` sigue declarando `"Gemini u otro endpoint compatible"` pese a que `docs/ENVIRONMENT.md:54` confirma la obsolescencia de `RIMY_AI_ENABLED` / `AI_*` y no hay LLM externo activo.
  2. `cookie-registry.json:71` contiene un espacio inicial erróneo: `"name": " open.er-api.com"`.
  3. Faltan en el registro 4 claves activas en `sessionStorage`: `rimcode:quote-scenario`, `rimy:greeted:v1`, `rimy:contact-turn` y `rimy:simulator-turn`.
  4. `db/privacy/privacy-config.json:24-29` mantiene `pendingValidation` (razón social, RUC, domicilio fiscal, plazos de conservación, revisión legal).
- **Impacto**: Información inexacta al usuario sobre tratamiento por terceros y almacenamiento local.
- **Remediación**: Retirar la entrada de `Gemini`, corregir `" open.er-api.com"`, documentar las 4 claves `sessionStorage` vigentes y completar `pendingValidation` antes del lanzamiento comercial.

#### `DATA-04` [BAJO] — Campos institucionales vacíos y métricas comerciales aspiracionales en `db/*.json`
- **Ubicación**: `db/company.json:5-9,12,16,41`, `db/contact.json:9-14,38-42`, `db/technologies.json:16,40,48,72,88,92-95`, `db/methodology.json:21,28-29`, `db/projects.json:212-218,340-343,589`
- **Evidencia verificada**: `legalName`, `history`, `founder.bio`, `location` y `hours` están vacíos; `technologies.json` y `methodology.json` publican afirmaciones como `"100/100 Google Lighthouse"`, `"< 0.4s Tiempo de Carga"`, `"99.99% SLA Disponibilidad"`, `"Zero Runtime Bugs"`, `"10k+ req/seg"` y `"SLA 24/7"`.
- **Impacto**: Riesgo reputacional o contractual si se publican sin respaldo medido ni datos legales completos.
- **Remediación**: Completar campos pendientes y ajustar métricas comerciales a valores verificables.

#### `DATA-05` [INFORMATIVO] — `getContact()` no valida sintaxis de `NEXT_PUBLIC_CONTACT_EMAIL`
- **Ubicación**: `src/lib/db/index.ts:199-249`
- **Evidencia verificada**: Interpola `process.env.NEXT_PUBLIC_CONTACT_EMAIL.trim()` directamente en `mailto:${email}` sin comprobar `isValidEmail`.
- **Remediación**: Validar con `isValidEmail` antes de sobrescribir `contactBase.email`.

---

### 4.4 Bloque Pruebas Automatizadas (`TEST-01` .. `TEST-03`)

#### `TEST-01` [MEDIO] — Cobertura insuficiente de rutas negativas y bordes defensivos en `qa/rimcode-api.test.mjs`
- **Ubicación**: `qa/rimcode-api.test.mjs:19-239`
- **Evidencia verificada**: Aunque la suite pasa (`4/4`), no ejercita automáticamente: honeypot `website` relleno, `startedAt` omitido/`<2500ms`/`>2h`, `429` y `502` en `/api/contact`, adaptador Redis REST (`limitRequest`), `Content-Type`/`Content-Length`/stream overflow en `/api/rimy/voice`, JSON malformado/array/UTF-8 inválido/`Sec-Fetch-Site: cross-site` en `readJsonObject`, ni pruebas unitarias directas de `validateContact` y `calculateQuote`.
- **Impacto**: Regresiones silenciosas en controles de seguridad (como `SEC-01`) pasan inadvertidas en `pnpm test`.
- **Remediación**: Añadir casos negativos y unitarios dedicados en `qa/rimcode-api.test.mjs`.

#### `TEST-02` [BAJO] — `qa/production.mjs` pasa `NEXT_PUBLIC_*` en runtime y omite dobles de Redis REST / Resend
- **Ubicación**: `qa/production.mjs:87-99`, `qa/rimcode-api.test.mjs:174,207-208`
- **Evidencia verificada**: `qa/production.mjs:87-88` pasa `NEXT_PUBLIC_WHATSAPP_NUMBER: ""` y `NEXT_PUBLIC_CONTACT_EMAIL: ""` a `next start` (sin efecto sobre valores ya compilados en cliente ni desactivando el fallback de `db/contact.json`), y fija `RIMCODE_REDIS_REST_URL: ""` y `CONTACT_PROVIDER: "webhook"`, sin cubrir Redis REST ni el adaptador Resend.
- **Impacto**: Caminos de Redis REST y Resend quedan sin cobertura automatizada.
- **Remediación**: Documentar el acoplamiento de build de `NEXT_PUBLIC_*` y añadir un doble HTTP local para Redis REST y Resend.

#### `TEST-03` [INFORMATIVO] — Alcance de `qa/voice-bench.mjs`, Firefox sin binario local y `services/intent/test_intent.py` sin runtime Python local
- **Ubicación**: `qa/voice-bench.mjs:6-9`, `qa/rimcode-browser.mjs:9,51`, `project-management/AGENT_HANDOFF.md:94,185`, `services/intent/test_intent.py`
- **Evidencia verificada**: `qa/voice-bench.mjs` exige servidor TTS externo activo; `RIMCODE_TEST_BROWSER=firefox pnpm test:browser` falla en este entorno por ausencia del binario de Firefox en Playwright (`HANDOFF-2`/`HANDOFF-4`); `python` no está instalado en `PATH`, por lo que `services/intent/test_intent.py` no pudo ejecutarse en runtime en este equipo.

---

### 4.5 Bloque Arquitectura Frontend y Next.js 16 (`ARCH-01` .. `ARCH-05`)

#### `ARCH-01` [ALTO] — `src/app/page.tsx` marcado íntegramente como `"use client"`
- **Ubicación**: `src/app/page.tsx:1`, `src/lib/seo/seo-config.ts:168-175`, `node_modules/next/dist/docs/01-app/03-api-reference/04-functions/generate-metadata.md:110-120`
- **Evidencia verificada**: La raíz `/` declara `"use client"` para manejar `activeBlock`, `IntersectionObserver`, `wheel` y `keydown`, lo que impide exportar `metadata`/`generateMetadata` (solo soportados en Server Components según la guía oficial de Next.js 16) y fuerza la hidratación cliente de todas las secciones estáticas (`WelcomeSection`, `TechSection`, `ProjectsSection`, `MethodologySection`).
- **Impacto**: Mayor JavaScript hidratado en `/` y desconexión de `getHomeMetadata()` (`SEO-01`).
- **Remediación**: Convertir `src/app/page.tsx` en Server Component, exportar `export const metadata: Metadata = getHomeMetadata()`, y extraer el manejo de bloques/scroll a un wrapper `"use client"` (`LandingShell`).

#### `ARCH-02` [MEDIO] — `/projects/[slug]` desactiva `instant` (`export const instant = false`) al leer `params` fuera de `<Suspense>`
- **Ubicación**: `src/app/projects/[slug]/page.tsx:30-31,77-82`, `next.config.ts:53-54`, `node_modules/next/dist/docs/01-app/02-guides/adopting-partial-prefetching.md:362-470`
- **Evidencia verificada**: Con `cacheComponents: true` y `partialPrefetching: true`, `page.tsx:78` hace `const { slug } = await params` en el nivel superior, obligando a declarar `export const instant = false;` en la línea `31`.
- **Impacto**: Impide que la ruta comparta un App Shell instantáneo y degrada el prefetch parcial.
- **Remediación**: Pasar `params` sin `await` a un componente hijo `<ProjectContent params={params} />` envuelto en `<Suspense fallback={...}>` y retirar `export const instant = false`.

#### `ARCH-03` [MEDIO] — Efectos secundarios y mutaciones dentro de `getSnapshot` de `useSyncExternalStore`
- **Ubicación**: `src/components/privacy/CookiePreferences.tsx:29-32,40-44`, `src/lib/privacy/consent-manager.ts:69-75`, `src/components/header/header.tsx:24-42,72`
- **Evidencia verificada**: `getConsentClientSnapshot` invoca `initializeConsent()`, que muta variables de módulo y dispara `notify()` en pleno lector de snapshot; análogamente, `getThemeSnapshot()` (`header.tsx:39-40`) ejecuta `document.documentElement.classList.toggle(...)`.
- **Impacto**: Viola la pureza de `getSnapshot` en React 19, arriesgando advertencias o ciclos de render al añadir suscriptores.
- **Remediación**: Ejecutar `initializeConsent()` en `useEffect` (o lectura lazy sin `notify()`) y retirar `classList.toggle` de `getThemeSnapshot` (el script de `layout.tsx:54-74` y `setAppTheme` ya lo gestionan).

#### `ARCH-04` [MEDIO] — Clases `prose dark:prose-invert` usadas sin `@tailwindcss/typography`
- **Ubicación**: `src/app/legal/privacidad/page.tsx:49`, `src/app/legal/cookies/page.tsx:52`, `package.json:20-31`, `src/app/globals.css:1`
- **Evidencia verificada**: Ambos `<article>` usan `prose dark:prose-invert`, pero `@tailwindcss/typography` no figura en `package.json` ni como `@plugin` en `globals.css`.
- **Impacto**: Clases CSS inertes sin efecto tipográfico real.
- **Remediación**: Eliminar `prose dark:prose-invert` o instalar y registrar `@tailwindcss/typography`.

#### `ARCH-05` [BAJO] — Divergencia de tasas de cambio entre Rimy (servidor) y Simulador (cliente)
- **Ubicación**: `src/lib/rimy/commercial.ts:35`, `src/lib/rimy/conversation.ts:51`, `src/lib/rimy/knowledge.ts:183`, `src/lib/currency.ts:64-115`
- **Evidencia verificada**: El cliente consulta `open.er-api.com`, mientras el servidor calcula montos en `USD`/`EUR` únicamente con `fallbackRates` (`PEN: 3.75`).
- **Impacto**: Diferencias numéricas visibles entre la respuesta del chat y `#simulador` cuando el tipo de cambio varía.
- **Remediación**: Indicar que el chat usa tasa referencial o compartir un caché de tasas en servidor con revalidación periódica.

---

### 4.6 Bloque Rimy IA y Voz/TTS (`AI-01` .. `AI-07`)

#### `AI-01` [ALTO] — Mensajes y saludos en modo `docked` de `RimyController` son inalcanzables en UI
- **Ubicación**: `src/components/rimy/RimyController.tsx:415-492,602-611,742-756`, `src/components/rimy/RimyFloating.tsx:24-32`, `src/components/rimy/RimyUI.module.css:108-113,483-517`
- **Evidencia verificada**: `onSectionChange`, `onDwell`, `onDockChange` y `handleWave` (disparado desde `RimyFloating`, que solo existe cuando `mode === "docked"`) llaman a `announce(...)`/`request(...)` con texto de globo, pero la línea `742` restringe `<RimySpeechBubble>` con `mode === "hero"`.
- **Impacto**: El botón `"Saludar a RIMY"` anima sin mostrar su mensaje; el estado `lastAutoMessageRef` se actualiza en vacío y >50 líneas de CSS `.bubbleDocked` nunca se usan.
- **Remediación**: Habilitar `RimySpeechBubble` en `docked` (al menos para interacciones explícitas como `handleWave`) o eliminar `RIMY_MESSAGES.sections`, `.bubbleDocked` y las llamadas `announce` en `docked`.

#### `AI-02` [MEDIO] — Easter egg de doble toque (`fall`) y mensajes `RIMY_MESSAGES.tap` rotos por apertura inmediata del chat
- **Ubicación**: `src/components/rimy/RimyController.tsx:561-600,625`
- **Evidencia verificada**: En el primer clic en `hero`, `handleInteract` dispara `request("happy", ...)` y en la línea `599` ejecuta incondicionalmente `rimy:toggle-chat`, lo que abre el chat y llama a `dismissMessage()` (línea `625`). El segundo clic `<340ms` entra por la línea `562` (`if (chatOpenRef.current ...)`) y cierra el chat sin alcanzar `isDoubleTap` (`line 570`).
- **Impacto**: Los mensajes `tap` nunca se leen y el easter egg `fall`/`trip` es inalcanzable.
- **Remediación**: Separar el disparador de apertura del chat del toque sobre Rimy o podar el código muerto de `isDoubleTap`/`RIMY_MESSAGES.tap`.

#### `AI-03` [MEDIO] — Restricción en `dialogue.ts` rompe seguimientos naturales de cotización de landing
- **Ubicación**: `src/lib/rimy/dialogue.ts:16-24`, `src/lib/rimy/conversation.ts:58-62,120-126`, `services/intent/classifier.py:93-95`, `src/lib/rimy/intent-service.ts:46-47`
- **Evidencia verificada**: Aunque `conversation.ts:124` soporta seguimientos con `priceReference`, `dialogue.ts:16-17` solo activa `ongoingQuote` cuando el texto inicia con `/^(?:y |solo |ya |sin |con |incluye )/` o contiene frases fijas (`con todo|todo incluido|precio de la landing`). Preguntas como `"¿Cuánto sale al mes?"` o `"¿Qué incluye?"` dejan `useLanding = false`, cortando `answerConversation` en la línea `120` y devolviendo la tabla genérica de servicios. *(En `classifier.py:93-95` e `intent-service.ts:46-47` existe una acotación similar para seguimientos directos).*
- **Impacto**: Pérdida de contexto al repreguntar de forma natural tras cotizar una landing.
- **Remediación**: Alinear `ongoingQuote` en `dialogue.ts` (y las reglas de seguimiento en `intent-service.ts`/`classifier.py`) con los patrones `followup` de `conversation.ts` cuando `previous?.topic === "landing"` y no exista `otherService` ni intención explícita de contacto/reunión.

#### `AI-04` [MEDIO] — `RimyAudio` desaparece durante `audio.loading`, impidiendo cancelar TTS lento
- **Ubicación**: `src/components/rimy/RimyController.tsx:720-730`, `src/components/rimy/hooks/useRimyAudio.ts:9-19`
- **Evidencia verificada**: `useRimyAudio.ts:19` devuelve `muted: !speaking && !loading`. En `RimyController.tsx:721`, `RimyAudio` del Hero solo se monta si `(audio.blocked || audio.muted || audio.speaking)`. Durante `loading` (hasta 25s en Qwen), los tres valen `false` y el botón desaparece (lo mismo ocurre en la UI de `RimyAudio` recibida por `RimyFloating` si `loading` es `true`).
- **Impacto**: Imposibilidad de cancelar una solicitud TTS lenta desde el botón del avatar mientras carga.
- **Remediación**: Exponer `loading` en `useRimyAudio()` y renderizar `RimyAudio` también cuando `audio.loading` sea `true`, con etiqueta cancelable.

#### `AI-05` [MEDIO] — `prepareAudioContext()` no espera `audioContext.resume()`, creando carrera con `playAudio()`
- **Ubicación**: `src/lib/rimy/narration.ts:88-96,122-137,169,188`
- **Evidencia verificada**: `prepareAudioContext()` llama `void audioContext.resume().catch(() => {})` sin `await`. Cuando `/api/rimy/voice` responde rápido desde caché, `playAudio()` (`line 126`) comprueba `audioContext?.state === "running"`; si `resume()` aún no resolvió, no crea `AnalyserNode` y `measured` queda en `false`.
- **Impacto**: Sincronización labial (`--rimy-mouth`) intermitente en respuestas cacheadas rápidas.
- **Remediación**: Convertir `prepareAudioContext()` en `async` y hacer `await audioContext.resume()` (con `try/catch`) antes de llamar a `playAudio()`.

#### `AI-06` [BAJO] — Identificación de audio por texto y trabajo redundante en `dialogue.ts` / `knowledge.ts`
- **Ubicación**: `src/components/rimy/RimBotAssistant.tsx:313-317`, `src/lib/rimy/dialogue.ts:14`, `src/lib/rimy/knowledge.ts:103-106,314-322`
- **Evidencia verificada**: `RimBotAssistant.tsx` compara `narration.text === message.text` (empatando mensajes repetidos); `dialogue.ts:14` ejecuta `answerLocally()` en todo turno aunque luego responda por plantilla; `knowledge.ts:103-106` repite `"tu"`, `"su"`, `"sus"` en `STOPWORDS` y mantiene alias de proyectos hardcodeados en `314-322`.
- **Impacto**: Costo innecesario de CPU por turno y estado visual ambiguo en mensajes repetidos.
- **Remediación**: Identificar la narración por ID de mensaje, evaluar `answerLocally()` solo cuando haga falta, limpiar `STOPWORDS` y mover alias a `db/projects.json`.

#### `AI-07` [INFORMATIVO] — Concurrencia unitaria (`BoundedSemaphore(1)`) en TTS y `mkdir` por turno en `turn-log.ts`
- **Ubicación**: `services/tts/server.py:90-91,113,217-218`, `src/lib/rimy/turn-log.ts:16`
- **Evidencia verificada**: `VoiceService` rechaza con `503` toda segunda petición simultánea no cacheada y responde `502` si un segmento genera `<0.1s` de señal; `turn-log.ts:16` llama `await mkdir(directory, ...)` en cada evento registrado. Además, `services/intent/server.py:34,77-78` usa `BoundedSemaphore(2)` (retornando `503`, absorbido por fallback a reglas en Next.js).
- **Remediación**: Mantener `--warm-faq` activo, evaluar una cola corta en `services/tts/server.py` si el hardware lo permite, y cachear el `mkdir` ya creado en `turn-log.ts`.

---

### 4.7 Bloque SEO y Metadatos (`SEO-01` .. `SEO-04`)

#### `SEO-01` [MEDIO] — `getHomeMetadata()` y `db/seo/metadata.json` (`home`) huérfanos
- **Ubicación**: `src/lib/seo/seo-config.ts:168-175`, `db/seo/metadata.json:7-11`, `src/app/page.tsx:1`
- **Evidencia verificada**: `getHomeMetadata()` no tiene ningún importador porque `src/app/page.tsx` es `"use client"`; `/` hereda únicamente `getSiteMetadata()` de `src/app/layout.tsx:32`.
- **Impacto**: Metadatos dedicados de `home` en `db/seo/metadata.json` sin efecto.
- **Remediación**: Exportar `getHomeMetadata()` en `src/app/page.tsx` al migrarlo a Server Component (`ARCH-01`).

#### `SEO-02` [MEDIO] — `publishedAt: "2026"` anula `og:article:published_time` y `datePublished` en las 7 fichas
- **Ubicación**: `db/projects.json:69,157,247,338,421,504,586`, `src/lib/seo/seo-config.ts:211-213`, `src/lib/seo/structured-data.ts:19-22,188-190`
- **Evidencia verificada**: Las 7 entradas tienen `"publishedAt": "2026"`, mientras ambos módulos validan `/^\d{4}-\d{2}-\d{2}/`, omitiendo `publishedTime` y `datePublished` en todas las fichas.
- **Impacto**: Pérdida de fechas ISO-8601 en Open Graph y JSON-LD.
- **Remediación**: Definir fechas `YYYY-MM-DD` válidas en `db/projects.json`.

#### `SEO-03` [MEDIO] — `sitemap.ts` genera `<lastmod>` sintético con `new Date()` en build estático
- **Ubicación**: `src/app/sitemap.ts:7,12,18,24,30,38`, `next.config.ts:53`
- **Evidencia verificada**: Asigna `const now = new Date()` a todas las URLs; con `cacheComponents: true` queda congelado a la fecha del último `next build`.
- **Impacto**: `<lastmod>` impreciso e idéntico para todas las rutas.
- **Remediación**: Derivar `<lastmod>` de las fechas reales de `db/projects.json`, `db/privacy/privacy-config.json` y `db/seo/metadata.json`.

#### `SEO-04` [BAJO] — `og:url` incorrecto en 404 y formato `og:locale` con guion
- **Ubicación**: `src/lib/seo/seo-config.ts:65,101-108,141,145,252-260`, `src/app/not-found.tsx:6`, `db/settings.json:4`
- **Evidencia verificada**: `getNotFoundMetadata()` pasa `canonical: ""`, pero `normalizePath("")` retorna `"/"` y emite `og:url: ${siteUrl}/`; `openGraph.locale` usa `"es-PE"` en lugar de `"es_PE"`.
- **Impacto**: Metadatos OG imprecisos en 404 y posible aviso en validadores OG.
- **Remediación**: Omitir `openGraph.url` cuando `noIndex` o `canonical === ""`, y normalizar `settings.site.locale.replace("-", "_")`.

*(Nota: `SEO-05` — copia duplicada `google57c72655c1c83a9c.html` en raíz — se consolidó en `CODE-01` para evitar doble conteo).*

---

### 4.8 Bloque Accesibilidad (`A11Y-01` .. `A11Y-06`)

#### `A11Y-01` [ALTO] — Ausencia o alcance parcial de `<main>`, ausencia de `<footer>` y skip-link
- **Ubicación**: `src/app/projects/page.tsx:20`, `src/app/legal/privacidad/page.tsx:23`, `src/app/legal/cookies/page.tsx:26`, `src/app/not-found.tsx:10`, `src/app/projects/[slug]/page.tsx:195`, `src/components/landing/sections/ContactSection.tsx:658`, `src/app/layout.tsx:83-85`
- **Evidencia verificada**: `/projects`, `/legal/privacidad`, `/legal/cookies` y `not-found.tsx` carecen de `<main>`; `/projects/[slug]` encierra `<main>` en `lg:col-span-8` dejando fuera migas, `<h1>`, imagen, `<aside>` y relacionados; el pie usa `<div>` en `ContactSection.tsx:658`; no existe enlace `"Saltar al contenido"` en `layout.tsx`.
- **Impacto**: Incumplimiento estructural de landmarks WCAG 1.3.1 y 2.4.1 para lectores de pantalla y teclado.
- **Remediación**: Envolver todo el contenido principal de cada página en `<main id="main-content">`, convertir el pie en `<footer>` y añadir skip-link al principio de `<body>`.

#### `A11Y-02` [ALTO] — Fallos de contraste WCAG 2.1 AA en modo claro no detectados por `qa/rimcode-browser.mjs`
- **Ubicación**: `src/app/globals.css:251-257,360-362`, `src/components/landing/welcome/WelcomeSection.tsx:81,97`, `src/components/projects/ProjectExplainer.tsx:57,106,129`, `src/components/landing/sections/ContactSection.tsx:453,481,599,626`, `qa/rimcode-browser.mjs:276-297`
- **Evidencia verificada**:
  1. **Verificado directamente con Axe en modo claro a `1280x900`**:
     - `.currency-info > small` (`globals.css:360-362`, `opacity-80` sobre `--header-muted: #71717a` -> `#8c8c94` sobre `#fafafc`): **3.2:1** en `/`, `/projects`, `/projects/beeflow-auditor` y `/legal/privacidad` *(hallazgo adicional de `TAREA-04`)*.
     - `WelcomeSection.tsx:97` (`text-cyan-500`, `"Siguiente mensaje"`): **2.26:1** (`#00b8db` sobre `#fafafc`), oculto a `390px` por `hidden sm:block`.
     - `ProjectExplainer.tsx:57` (`text-cyan-500`, `"RIMY · EXPLICACIÓN"`): **2.26:1** (`#00b8db` sobre `#fafafc`).
  2. **Verificado en código fuente**: `ProjectExplainer.tsx:129` (`bg-cyan-600 text-white`, ~3.67:1), `ContactSection.tsx:453,481,599,626` (`text-red-500`, ~3.68:1 frente a `text-red-600 dark:text-red-300` en línea `564`), y `globals.css:254,256` (`.rim-header.theme-light` sobrescribe `--accent: #65a30d` ~3.13:1 y `--header-muted: #71717a`, frente a `#3f6212` y `#52525b` de `:root`).
  3. `qa/rimcode-browser.mjs:283-297` solo corre Axe en modo claro en `390px` sobre `/`.
- **Impacto**: Incumplimiento de WCAG 2.1 AA (1.4.3 Contraste mínimo) en modo claro.
- **Remediación**: Cambiar a `text-cyan-800 dark:text-cyan-300`, `bg-cyan-800`, `text-red-600 dark:text-red-300`; alinear `.rim-header.theme-light` con `:root` y quitar `opacity-80` de `.currency-info small`; ampliar `qa/rimcode-browser.mjs` con Axe claro en `1280px` y en `/projects`, `/projects/[slug]` y `/legal/*`.

#### `A11Y-03` [MEDIO] — Tarjetas interactivas `<div onClick>` sin teclado ni rol en `MethodologySection`
- **Ubicación**: `src/components/landing/sections/MethodologySection.tsx:41-50`
- **Evidencia verificada**: `<div onClick={() => setActiveStep(idx)} ... className="... cursor-pointer ...">` carece de `role`, `tabIndex` y soporte de teclado.
- **Impacto**: Inoperable con teclado y lectores de pantalla (WCAG 2.1.1, 4.1.2).
- **Remediación**: Reemplazar por `<button type="button" aria-pressed={isSelected}>` o eliminar el handler clicable si es solo resaltado hover.

#### `A11Y-04` [MEDIO] — Switches de cookies en `CookieSettings.tsx` sin foco visible
- **Ubicación**: `src/components/privacy/CookieSettings.tsx:128-138`
- **Evidencia verificada**: `<input className="sr-only peer" />` oculta el control real y el `<div>` visual declara `peer-focus:outline-none` sin `peer-focus-visible:ring-*`.
- **Impacto**: Sin indicador visual de foco al tabular en el diálogo (WCAG 2.4.7).
- **Remediación**: Sustituir `peer-focus:outline-none` por `peer-focus-visible:ring-2 peer-focus-visible:ring-[var(--accent)] peer-focus-visible:ring-offset-2`.

#### `A11Y-05` [MEDIO] — Errores de contacto sin `aria-describedby` y salto de encabezados `h2 → h4`
- **Ubicación**: `src/components/landing/sections/ContactSection.tsx:449-456,477-484,595-602,622-629`, `src/components/landing/sections/MethodologySection.tsx:27,89`
- **Evidencia verificada**: `name`, `email`, `subject` y `message` omiten `aria-describedby` (solo `phone` lo usa en línea `553`). `MethodologySection.tsx:89` usa `<h4>` bajo `<h2>` (`line 27`).
- **Impacto**: Mensajes de error no enlazados programáticamente y ruptura jerárquica de headings.
- **Remediación**: Añadir `id` + `aria-describedby` en cada campo con error y cambiar `<h4>` por `<h3>` en `MethodologySection.tsx:89`.

#### `A11Y-06` [BAJO] — Gestión de foco en `#mobile-navigation` y tooltip de `BlockNavigator` solo en hover
- **Ubicación**: `src/components/header/header.tsx:177-215,378-412`, `src/components/landing/navigation/BlockNavigator.tsx:50-71`
- **Evidencia verificada**: Abrir el menú móvil no mueve el foco ni cerrarlo con `Escape` devuelve el foco al botón hamburguesa; el tooltip en `BlockNavigator.tsx:68` usa `group-hover:opacity-100` sin `group-focus-visible:opacity-100`.
- **Impacto**: Fricción menor de navegación por teclado.
- **Remediación**: Enfocar el primer botón al abrir el menú móvil, restaurar foco al cerrar con `Escape`, y añadir `group-focus-visible:opacity-100 group-focus-visible:translate-x-0` en `BlockNavigator.tsx`.

---

### 4.9 Bloque Rendimiento y Bundle (`PERF-01` .. `PERF-03`)

#### `PERF-01` [ALTO] — Barril `src/lib/db/index.ts` empaqueta `db/faq/*.json` (servidor) y `db/projects.json` completo en el bundle cliente
- **Ubicación**: `src/lib/db/index.ts:1-14`, `src/lib/currency.ts:5`, `src/components/header/header.tsx:7`, `src/components/landing/welcome/WelcomeSection.tsx:5`, `src/components/landing/sections/*.tsx`, `src/components/landing/welcome/RimBotAssistant.tsx:9`
- **Evidencia verificada**: `src/lib/db/index.ts` importa estáticamente 14 archivos JSON (`db/faq/*.json` = `14,323 bytes`, `db/projects.json` = `33,532 bytes`, etc.). Como varios Client Components importan utilidades de `@/lib/db`, Turbopack incluye todo el módulo en el chunk cliente `.next/static/chunks/3n26v2s-w66vr.js` (`58,573 bytes`), comprobado por la presencia literal de la cadena `"trazabilidad por lote"` en dicho chunk.
- **Impacto**: Inflación de ~58.5 KB de JS/datos descargados, parseados y retenidos en navegador sin necesidad.
- **Remediación**: Dividir `src/lib/db/` por dominio (manteniendo `faq` exclusivamente server-only) y pasar desde Server Components únicamente los datos requeridos por cada vista.

#### `PERF-02` [MEDIO] — Imágenes `<img>` sin `next/image` sirviendo 7 PNGs de 207–322 KB (`1.74 MB` totales)
- **Ubicación**: `src/components/projects/ProjectCard.tsx:16-19`, `src/app/projects/[slug]/page.tsx:175-185,302-308`, `public/images/seo/projects/*.png`
- **Evidencia verificada**: Se desactiva `@next/next/no-img-element` en los 3 renderizados y se cargan PNGs OpenGraph `1200×630` (`207,517` a `322,223 bytes`; `1,736,940 bytes` en 7 proyectos) en tarjetas de `h-32 sm:h-36`; la galería (`[slug]/page.tsx:303`) omite `width` y `height`.
- **Impacto**: Descarga excesiva en redes móviles y peor LCP.
- **Remediación**: Usar `<Image>` de `next/image` con `sizes` adecuado (o generar miniaturas WebP ligeras separadas de los PNGs OG).

#### `PERF-03` [BAJO] — `src/app/favicon.ico` de `270 KB` y `src/app/favicon.png` redundante
- **Ubicación**: `src/app/favicon.ico` (`270,398 bytes`), `src/app/favicon.png` (`136,414 bytes`), `public/icon.svg` (`394 bytes`)
- **Evidencia verificada**: Tamaños exactos verificados en disco; `favicon.png` no se emite en `<head>`.
- **Impacto**: Transferencia innecesaria para el icono del sitio.
- **Remediación**: Comprimir `favicon.ico` (< 15 KB) y eliminar `src/app/favicon.png`.

---

### 4.10 Bloque Calidad y Código Muerto (`CODE-01` .. `CODE-03`)

#### `CODE-01` [MEDIO] — Componentes huérfanos, archivo raíz duplicado y `~3.12 MB` de activos estáticos sin uso en `public/` y `db/`
- **Ubicación**: `src/components/home/Home.tsx`, `src/components/tecnologias/tecnologias.tsx`, `src/components/landing/welcome/RimBot.tsx`, `db/faq.json`, `google57c72655c1c83a9c.html`, `public/*` *(incluye `SEO-05` deduplicado)*
- **Evidencia verificada**: Búsqueda global (`rg`) confirma 0 consumidores activos en `src/` y `qa/` (ver inventario completo en Sección 5). Destacan `RimBot.tsx` (505 líneas con `/* eslint-disable react-hooks/immutability */` e import de `@rive-app/react-webgl2`) y `public/Mano_dibujando_logo_y_código_be54b763_1080p.mp4` (`2,999,037 bytes`).
- **Impacto**: Ruido de mantenimiento, falsos positivos y ~3.12 MB de activos huérfanos servidos en despliegue.
- **Remediación**: Eliminar los archivos verificados en el inventario de la Sección 5.

#### `CODE-02` [BAJO] — `import` al pie en 2 módulos servidor/db, 13 exportaciones muertas y 2 clases CSS sin uso
- **Ubicación**: `src/lib/db/index.ts:353`, `src/lib/server/request.ts:68` *(detectado en `TAREA-04`)*, más exportaciones y CSS listados en Sección 5.C
- **Evidencia verificada**: Tanto `src/lib/db/index.ts:353` (`import { safeExternalUrl } from "../urls";`) como `src/lib/server/request.ts:68` (`import { parseUrl } from "../urls";`) colocan el `import` en la última línea del archivo. Se verificaron por `rg` 13 exportaciones sin consumidores en `src/` ni `qa/` (además de `getHomeMetadata` ya rastreada en `SEO-01`) y `.no-scrollbar` / `.mobile-nav-footer` en `src/app/globals.css:232-239,455-458`.
- **Impacto**: Superficie interna inflada y menor legibilidad.
- **Remediación**: Mover ambos `import` a la cabecera del archivo y limpiar símbolos/clases CSS sin uso.

#### `CODE-03` [BAJO] — Duplicación de `prefers-reduced-motion` y fallo silencioso de ONNX
- **Ubicación**: `src/app/page.tsx:31,110,165`, `src/components/landing/welcome/WelcomeSection.tsx:25`, `src/components/landing/sections/MethodologySection.tsx:101`, `src/components/landing/sections/ContactSection.tsx:727`, `src/components/landing/navigation/CardCarousel.tsx:54`, `src/lib/rimy/intent-service.ts:93`
- **Evidencia verificada**: Cinco componentes repiten `window.matchMedia("(prefers-reduced-motion: reduce)").matches`; `intent-service.ts:93` silencia errores de conexión o HTTP != 2xx al proceso ONNX cuando `RIMY_INTENT_ENABLED=1`.
- **Impacto**: Repetición menor y falta de trazabilidad operativa si el clasificador ONNX cae.
- **Remediación**: Extraer un helper `prefersReducedMotion()`/`scrollToElement()` y registrar un `console.warn` acotado (sin datos de usuario) cuando el servicio ONNX falle estando habilitado.

---

## 5. Inventario Verificado de Código Muerto y Activos Huérfanos

### 5.1 Componentes, páginas y datos sin uso activo
| Archivo | Tamaño / Líneas | Verificación (`rg` en `src/`, `db/`, `qa/`) | Acción recomendada |
| --- | ---: | --- | --- |
| `src/components/home/Home.tsx` | 11 líneas | 0 imports (placeholder inicial) | Eliminar |
| `src/components/tecnologias/tecnologias.tsx` | 7 líneas | 0 imports (placeholder inicial) | Eliminar |
| `src/components/landing/welcome/RimBot.tsx` | 505 líneas | 0 imports (reemplazado por `RimyController` + `RimyMascot` + `RiveRimy`) | Eliminar |
| `db/faq.json` | 4,344 bytes | 0 imports (reemplazado por `db/faq/*.json`) | Eliminar |
| `google57c72655c1c83a9c.html` (raíz) | 53 bytes | Duplicado de `public/google57c72655c1c83a9c.html` (no servido desde raíz) | Eliminar |
| `src/app/favicon.png` | 136,414 bytes | No emitido en `<head>` (reemplazado por `favicon.ico`) | Eliminar |

### 5.2 Activos estáticos en `public/` sin referencias activas (`3,120,700 bytes` / `~3.12 MB`)
| Archivo | Tamaño (bytes) | Verificación en código |
| --- | ---: | --- |
| `public/Mano_dibujando_logo_y_código_be54b763_1080p.mp4` | 2,999,037 | 0 referencias en `src/`, `db/`, `qa/` |
| `public/mascot/rimy-welcome.wav` | 99,274 | Solo citado en `db/rimy.json:13` (`greeting.audioFile`), nunca leído en `src/`; `qa/rimcode-browser.mjs:97` verifica que NO se descargue |
| `public/mascot/rimbot-poster.webp` | 72 | 0 referencias (stub inválido) |
| `public/mascot/rimbot.riv` | 8 | Solo citado en el archivo muerto `RimBot.tsx:10` (stub de 8 bytes) |
| `public/images/projects/datarim-ai.svg` | 4,003 | 0 referencias en `db/projects.json` ni `src/` |
| `public/images/projects/novastore-global.svg` | 4,226 | 0 referencias en `db/projects.json` ni `src/` |
| `public/images/projects/posfarma.svg` | 6,126 | 0 referencias en `db/projects.json` ni `src/` |
| `public/images/projects/rimbill-pro.svg` | 4,640 | 0 referencias en `db/projects.json` ni `src/` |
| `public/{file,globe,next,vercel,window}.svg` (5 archivos) | 3,314 | 0 referencias (plantilla inicial `create-next-app`) |

### 5.3 Exportaciones internas y reglas CSS sin consumidores (`rg` en `src/` y `qa/`)
- **Exportaciones (`13` + `getHomeMetadata` en `SEO-01`)**:
  - `src/lib/rimy/knowledge.ts:470,489,497`: `getKnowledgeEntries`, `getOutOfScopeReply`, `getRimyTtsConfig`
  - `src/lib/projects/presentation.ts:12`: `getProjectUrlPath`
  - `src/lib/privacy/config.ts:92,102`: `functionalServices`, `getCookiesByCategory`
  - `src/lib/privacy/consent-manager.ts:92,135,148`: `getConsentState`, `revokeConsent`, `resetConsent`
  - `src/lib/privacy/script-manager.ts:58,70`: `subscribeToConsentChanges`, `isDoNotTrackEnabled`
  - `src/components/rimy/rimy-config.ts:38`: `RIMY_MUTED_KEY`
  - `src/components/rimy/types.ts:37`: `RimyAudioState`
- **Reglas CSS sin uso (`src/app/globals.css`)**: `.no-scrollbar` (`232-239`) y `.mobile-nav-footer` (`455-458`).

---

## 6. Brechas Reales Detectadas frente a `audit/*.md`

| Documento histórico | Afirmación contrastada | Realidad verificada en el repositorio | Hallazgos vinculados |
| --- | --- | --- | --- |
| `audit/FINAL_AUDIT.md:12` & `audit/SECURITY_REPORT.md:16` | *"La auditoría de dependencias pnpm quedó sin avisos"* y *"Se fijó `11.0.1` para `minimatch`"* | `pnpm audit --json` falla (exit `1`) con **5 avisos** (`1` crítico, `3` altos, `1` moderado) en `devDependencies` (`cross-spawn@7.0.6` y `minimatch@11.0.1`). No existen `pnpm.overrides` en `package.json`. | `SEC-02` |
| `audit/FINAL_AUDIT.md:11` | *"Chrome y Firefox pasaron los seis tamaños de la matriz"* | Firefox no puede ejecutarse en el entorno actual por falta de binario en Playwright (`HANDOFF-2`/`HANDOFF-4`). | `TEST-03` |
| `audit/SECURITY_REPORT.md:3,11,15` | Alcance solo en contacto/chat/voz, tiempo mínimo/máximo, idempotencia por UUID y consentimiento | Faltan `POST /api/rimy/event` y `POST /intent` en el alcance; `startedAt` es opcional (bypass); sin UUID la idempotencia colisiona y bloquea a 2,000; `preferences` se guarda sin consentimiento y `cookie-registry.json` conserva `Gemini`. | `SEC-01`, `SEC-05`, `SEC-06`, `SEC-07`, `API-01`, `DATA-03` |
| `audit/UX_RESPONSIVE_REPORT.md:4,12` | *"El globo se limita al Hero"* y *"Axe devolvió cero incidencias para 390 px en ambos temas y 1280 px en tema oscuro"* | `RimyController` mantiene lógica/mensajes muertos en `docked` y doble toque `fall` roto; al omitir `1280px` claro y rutas secundarias en Axe, quedaron ocultos fallos reales de contraste en modo claro (`2.26:1`, `3.2:1`) y la ausencia/mal alcance de `<main>`. | `AI-01`, `AI-02`, `A11Y-01`, `A11Y-02` |
| `audit/RIMY_AI_ANALYSIS.md:13-15` | Describe el flujo histórico previo (búsqueda léxica primero y proveedor externo con 5 candidatos) | El código ejecuta primero el clasificador de 9 intenciones (ONNX o reglas en `intent-service.ts`/`classifier.py`) y cae a `answerLocally()` si no aplican plantillas (con restricción de seguimiento en `dialogue.ts`). *(Nota: la línea 3 de `RIMY_AI_ANALYSIS.md` ya advierte que es una auditoría histórica).* | `AI-03`, `API-01` |
| `audit/PERFORMANCE_RESULTS.md:7-12` | Mide `~198 KB` en `/` tras la optimización inicial | Corresponde a `NEXT_PUBLIC_RIMY_RIVE_SRC` vacío; no detecta que `src/lib/db/index.ts` filtra `db/faq/*.json` servidor al chunk cliente `3n26v2s-w66vr.js` (`58.5 KB`), los `1.74 MB` en PNGs sin `next/image` ni los `3.12 MB` de activos muertos. | `PERF-01`, `PERF-02`, `CODE-01` |

---

## 7. Plan de Remediación Priorizado

### P0 — Inmediato (Seguridad crítica de formularios, CI, privacidad y A11Y bloqueante)
1. **Validación anti-spam obligatoria (`SEC-01`)**: exigir `startedAt` numérico finito (y token HMAC emitido en servidor) en `POST /api/contact`, añadiendo pruebas negativas en `qa/rimcode-api.test.mjs` (`TEST-01`).
2. **Parche de dependencias CI (`SEC-02`)**: añadir `pnpm.overrides` (`cross-spawn >= 7.1.1`, `minimatch >= 11.0.8`) en `package.json` y verificar `pnpm audit`, `pnpm lint` y `pnpm test`.
3. **Accesibilidad estructural y contraste en modo claro (`A11Y-01`, `A11Y-02`)**:
   - Añadir skip-link en `layout.tsx`, `<main id="main-content">` envolviendo el contenido íntegro (incluido `<h1>`) en `/projects`, `/projects/[slug]`, `/legal/*` y `not-found.tsx`, y `<footer>` en `ContactSection.tsx:658`.
   - Corregir `text-cyan-500` (`WelcomeSection.tsx`, `ProjectExplainer.tsx`), `bg-cyan-600`, `text-red-500` (`ContactSection.tsx`), `.rim-header.theme-light` y `.currency-info small` (`globals.css`), y ampliar `qa/rimcode-browser.mjs` con Axe en `1280px` modo claro y rutas secundarias.
4. **Higiene de privacidad y consentimiento (`SEC-05`, `DATA-03`)**: alinear persistencia de `preferences` (`rimcode-theme`, `rimcode-currency`, `rimcode:quote`) con `hasConsent("preferences")`, limpiar `Gemini` y `" open.er-api.com"` en `cookie-registry.json` y registrar las 4 claves `sessionStorage` activas (`rimcode:quote-scenario`, `rimy:greeted:v1`, `rimy:contact-turn`, `rimy:simulator-turn`).

### P1 — Corto plazo (Arquitectura Next.js 16, Rimy IA/Voz, APIs y SEO)
1. **Desacoplar `src/lib/db/index.ts` y migrar `src/app/page.tsx` a Server Component (`PERF-01`, `ARCH-01`, `SEO-01`)**: separar el acceso a `db/faq/*.json` como módulo server-only, mover el estado de scroll/navegación de `/` a un wrapper `"use client"` y exportar `getHomeMetadata()` en `page.tsx`.
2. **Hardening de APIs e idempotencia (`SEC-03`, `SEC-04`, `SEC-06`, `SEC-07`, `API-01`, `API-02`)**:
   - Acotar `frame-src` y evitar montar `<iframe>` cuando `demo.type === "external"` (`ProjectDemo.tsx`).
   - Corregir detección TLS tras proxy en `request.ts`, aislar `key` de idempotencia sin UUID con `getVisitorKey`, sustituir topes duros de `2_000`/`10_000` por evicción LRU, y añadir anti-replay a `turnGrant`.
   - Decidir futuro de `POST /intent` (mover a `/api/rimy/intent` o retirar) y habilitar `limitRequest` con Redis REST en chat/eventos/intent.
3. **Correcciones de Rimy IA y Voz (`AI-01`, `AI-02`, `AI-03`, `AI-04`, `AI-05`)**: definir o podar globos `docked` y doble toque `fall`; alinear seguimiento de landing en `dialogue.ts`; mantener visible/cancelable `RimyAudio` durante `loading`; esperar `await audioContext.resume()` en `narration.ts`.
4. **React 19, Next.js 16 y SEO (`ARCH-02`, `ARCH-03`, `SEO-02`, `SEO-03`, `A11Y-03`, `A11Y-04`, `A11Y-05`, `DATA-01`, `DATA-02`)**: envolver `params` en `<Suspense>` en `/projects/[slug]` para retirar `instant = false`; sacar efectos secundarios de `getSnapshot`; completar fechas `YYYY-MM-DD` en `db/projects.json` y `<lastmod>` real en `sitemap.ts`; corregir `<button>` en metodología, foco visible en switches de cookies y `aria-describedby` en contacto; alinear `docs/` con `src/lib/db/index.ts`.

### P2 — Limpieza y Optimización (Peso de assets, código muerto y pulido)
1. **Poda de código y ~3.12 MB de activos muertos (`CODE-01`, `CODE-02`, `PERF-03`)**: eliminar `Home.tsx`, `tecnologias.tsx`, `RimBot.tsx`, `db/faq.json`, `google57c72655c1c83a9c.html` raíz, `src/app/favicon.png`, el MP4 de 3 MB y los WAV/SVG/RIV huérfanos en `public/`, las 13 exportaciones muertas, las 2 clases CSS y mover los `import` finales en `db/index.ts:353` y `server/request.ts:68`. Optimizar `favicon.ico` (< 15 KB).
2. **Optimización de imágenes y detalle (`PERF-02`, `ARCH-04`, `ARCH-05`, `AI-06`, `SEO-04`, `A11Y-06`, `API-03..05`, `SEC-08..10`, `DATA-04`, `CODE-03`, `TEST-02`)**: migrar portadas/galerías de proyecto a `next/image` o WebP ligero, retirar clases `prose` inertes, normalizar `og:locale` (`es_PE`) y `og:url` en 404, pulir foco en `#mobile-navigation` y `BlockNavigator`, limpiar datos personales en `.env.example`/`db/contact.json` y ampliar cobertura de tests.
