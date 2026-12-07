# Auditoría Integral — Parte A (Seguridad, APIs, Backend, Validación, Datos y Pruebas)

- **Tarea**: `TAREA-03A`
- **Responsable**: `worker-audit-security-api`
- **Fecha (UTC)**: `2026-12-07T18:14Z`
- **Alcance**: Configuración (`next.config.ts`, `src/proxy.ts`, `package.json`, `tsconfig.json`, `eslint.config.mjs`, `.env.example`, `.gitignore`), documentación (`README.md`, `docs/ENVIRONMENT.md`, `docs/DEPLOYMENT.md`, `docs/DATABASE.md`), rutas API y backend (`src/app/api/**`, `src/app/intent/route.ts`, `src/lib/server/**`, `src/lib/rimy/chat-handler.ts`, `src/lib/rimy/turn-log.ts`, `src/lib/rimy/intent-service.ts`), validación/privacidad/datos (`src/lib/contact.ts`, `src/lib/quote.ts`, `src/lib/validation.ts`, `src/lib/urls.ts`, `src/lib/privacy/**`, `src/lib/db/**`, `db/**`), pruebas (`qa/**`) y contraste contra `audit/SECURITY_REPORT.md` y `audit/FINAL_AUDIT.md`.

---

## 1. Resumen ejecutivo de hallazgos

Se identificaron **24 hallazgos** en el bloque auditado (sin tocar diseño responsive ni el motor conversacional/frontend asignado a `TAREA-03B`):

| Severidad | Cantidad | IDs |
| --- | ---: | --- |
| **CRITICO** | **0** | — *(ver nota en `SEC-02`: `pnpm audit` reporta 1 aviso crítico en `cross-spawn@7.0.6` como `devDependency` exclusivamente de ESLint; no llega al runtime de producción)* |
| **ALTO** | **2** | `SEC-01`, `SEC-02` |
| **MEDIO** | **11** | `SEC-03`, `SEC-04`, `SEC-05`, `SEC-06`, `SEC-07`, `API-01`, `API-02`, `DATA-01`, `DATA-02`, `DATA-03`, `TEST-01` |
| **BAJO** | **8** | `SEC-08`, `SEC-09`, `SEC-10`, `API-03`, `API-04`, `API-05`, `DATA-04`, `TEST-02` |
| **INFORMATIVO** | **3** | `SEC-11`, `DATA-05`, `TEST-03` |
| **Total** | **24** | |

### Lectura ejecutiva

1. **Controles sólidos ya presentes**:
   - No hay archivos `.env` ni `.env.local` rastreados en Git ni secretos duros en el repositorio (`SEC-11`).
   - El parseo de peticiones en `readJsonObject` (`src/lib/server/request.ts`) aplica lectura en streaming acotada en bytes reales (`1200`–`36000` bytes) con `TextDecoder("utf-8", { fatal: true })`, rechazo estricto de `Content-Type` no JSON y validación de `Origin`/`Sec-Fetch-Site` cuando están presentes.
   - Las firmas HMAC de `voiceGrant` (`src/lib/server/voice.ts`) y `turnGrant` (`src/lib/rimy/turn-log.ts`) usan `timingSafeEqual` antes de confiar en los datos, validan longitudes/formato base64url y `voice/route.ts` valida el stream `audio/wav` con tope estricto de `Content-Length` y `redirect: "error"`.
   - `StructuredData.tsx`, `layout.tsx` y `contact/route.ts` escapan adecuadamente `<` (`\u003c`) y HTML (`escapeHtml`).

2. **Riesgos principales abiertos**:
   - **`SEC-01` (ALTO)**: El control anti-spam de tiempo de llenado (`startedAt`) en `POST /api/contact` es opcional (`if (startedAt !== undefined ...)`), permitiendo que cualquier bot lo evada por completo omitiendo el campo (de hecho una prueba en `qa/rimcode-api.test.mjs:227-230` lo omite y obtiene `200`).
   - **`SEC-02` (ALTO)**: `pnpm audit --json` falla (exit code `1`) con **5 vulnerabilidades** (`1 critical`, `3 high`, `1 moderate`) en `devDependencies` (`cross-spawn@7.0.6` y `minimatch@11.0.1`), contradiciendo la afirmación *"La auditoría de dependencias pnpm quedó sin avisos"* de `audit/FINAL_AUDIT.md:12`.
   - **Privacidad, idempotencia y consistencia (`SEC-05`, `SEC-06`, `SEC-07`, `API-01`, `DATA-01..03`)**:
     - Las preferencias `rimcode-theme`, `rimcode-currency` y `rimcode:quote` (declaradas en `db/privacy/cookie-registry.json` bajo la categoría opcional `preferences`) se persisten sin comprobar `hasConsent("preferences")`.
     - La idempotencia de `/api/contact` sin `submissionId` comparte clave entre distintos visitantes y bloquea toda la API si `submissions.size >= 2_000`.
     - `turnGrant` no tiene protección anti-replay para `/api/rimy/event` ni `/api/contact`.
     - `POST /intent` (`src/app/intent/route.ts`) está expuesto públicamente fuera de `/api/**` sin documentación en `docs/DEPLOYMENT.md` ni `audit/SECURITY_REPORT.md`.
     - `docs/ENVIRONMENT.md` contradice `src/lib/db/index.ts:210` respecto a ocultar WhatsApp cuando falta `NEXT_PUBLIC_WHATSAPP_NUMBER`; `docs/DATABASE.md` y `db/privacy/cookie-registry.json` contienen referencias obsoletas (`RimBill Pro`, `contactLabel`, `Gemini`).

---

## 2. Resultados reales de comandos ejecutados

Todos los comandos se ejecutaron en el directorio raíz del repositorio (`C:\Users\PC-SAM\Desktop\rim\rimcode\rimcode`) durante esta auditoría:

| Comando | Estado / Código salida | Salida real resumida |
| --- | --- | --- |
| `pnpm.cmd audit --json` | **Exit 1** (fallo por avisos) | `metadata.vulnerabilities`: `info: 0`, `low: 0`, `moderate: 1`, `high: 3`, `critical: 1` (`dependencies: 58`, `devDependencies: 338`, `optionalDependencies: 95`, `totalDependencies: 447`). Advisories: `1250823` (`cross-spawn@7.0.6`, critical, `GHSA-ghv9-86vm-4v8m`), `1251546` (`cross-spawn@7.0.6`, high, `GHSA-m6qr-m48x-3xhh`), `1251581` (`cross-spawn@7.0.6`, high, `GHSA-w3gc-668g-rf8f`), `1251016` (`minimatch@11.0.1`, high, `GHSA-cf2h-pxjq-68xw`), `1251034` (`minimatch@11.0.1`, moderate, `GHSA-c859-jr93-m5j4`). Todas marcadas `"dev": true`. |
| `pnpm.cmd test` | **Exit 0** (aprobado) | `node --test qa/rimcode-api.test.mjs` — `tests 4`, `pass 4`, `fail 0`, `skipped 0`, `duration_ms 3872.3076` (`chat_ms=13.9`, `voice_headers_ms=59.0 voice_complete_ms=60.1`). Probado automáticamente contra servidor local `next start` con dobles HTTP para contacto y voz (y `intentSource: "reglas"`). |
| `pnpm.cmd lint` | **Exit 0** (aprobado) | `$ eslint` — sin errores ni advertencias. |
| `pnpm.cmd exec tsc --noEmit` | **Exit 0** (aprobado) | Sin errores de tipos TypeScript. |
| `git ls-files .env*` | **Exit 0** | Únicamente `.env.example` está versionado; no hay `.env` ni `.env.local` rastreados. |

*(Nota: `pnpm test:browser` y `pnpm bench:voice` no forman parte del contrato de `TAREA-03A`; la verificación en navegador fue ejecutada en `TAREA-02` / `HANDOFF-4` en Chrome y se referencia como tal en `TEST-03`).*

---

## 3. Hallazgos detallados

### Bloque Seguridad (`SEC-xx`)

#### `SEC-01` — Bypass del control anti-spam `startedAt` al omitir el campo o enviar valores no finitos
- **Severidad**: `ALTO`
- **Ubicación**: `src/app/api/contact/route.ts:77-85`
- **Evidencia observada**:
  ```ts
  const startedAt = payload.startedAt;
  if (startedAt !== undefined && (typeof startedAt !== "number" ||
      Date.now() - startedAt < settings.minimumFillTimeMs ||
      Date.now() - startedAt > settings.maximumFillTimeMs)) {
      return apiJson({
          ok: false,
          error: "El formulario se envió demasiado rápido o caducó. Revisa los campos y vuelve a intentarlo.",
      }, 400);
  }
  ```
  Cuando `payload.startedAt` se omite (`undefined`), la condición completa evalúa a `false` y el servidor procesa y envía el formulario con normalidad. Esto queda demostrado en `qa/rimcode-api.test.mjs:227-230`, donde una petición válida omite `startedAt` y recibe HTTP `200`. Además no se verifica `Number.isFinite(startedAt)`, ni se valida integridad del timestamp (un cliente automatizado puede enviar `Date.now() - 5000`).
- **Riesgo / Impacto**: Un atacante o bot puede eludir trivialmente la protección temporal anti-spam (`minimumFillTimeMs: 2500`, `maximumFillTimeMs: 7200000` en `db/settings.json:40-41`), automatizando envíos contra Resend o el webhook de contacto.
- **Remediación concreta**:
  1. Exigir `typeof startedAt === "number" && Number.isFinite(startedAt)` de forma obligatoria en `POST /api/contact` (y actualizar `qa/rimcode-api.test.mjs:227-230` para enviar `startedAt` válido y probar el rechazo `400` cuando falta o está fuera de rango).
  2. Para evitar falsificación trivial del timestamp en cliente, emitir un token HMAC corto firmado por el servidor (ej. al cargar o solicitar sesión de formulario) que certifique el instante de emisión sin depender del reloj del cliente.

---

#### `SEC-02` — 5 vulnerabilidades conocidas en `devDependencies` (`cross-spawn@7.0.6` y `minimatch@11.0.1`)
- **Severidad**: `ALTO` *(clasificación de proyecto considerando severidad `critical` + `high` de `pnpm audit` en cadena de desarrollo Windows)*
- **Ubicación**: `package.json:27` (`eslint-config-next`), `pnpm-lock.yaml` (verificado vía `pnpm.cmd audit --json`)
- **Evidencia observada**:
  `pnpm.cmd audit --json` devuelve exit code `1` con:
  - `cross-spawn@7.0.6` (transitiva de `eslint-config-next` / `eslint`):
    - Advisory `1250823` (**critical**, CWE-78, `GHSA-ghv9-86vm-4v8m`): *Command injection on Windows when spawning batch files* (`<7.1.0`, parcheado `>=7.1.0`).
    - Advisory `1251546` (**high**, CWE-88, `GHSA-m6qr-m48x-3xhh`): *Argument injection on Windows via backslashes before a double quote* (`<7.1.0`, parcheado `>=7.1.0`).
    - Advisory `1251581` (**high**, CWE-78, `GHSA-w3gc-668g-rf8f`): *Command injection on Windows when the command is not a plain program name or path* (`<7.1.1`, parcheado `>=7.1.1`).
  - `minimatch@11.0.1` (transitiva de `eslint-config-next` / `@typescript-eslint/typescript-estree`):
    - Advisory `1251016` (**high**, CWE-407, `GHSA-cf2h-pxjq-68xw`): *Quadratic compile time for long wildcard patterns* (`<=11.0.6`, parcheado `>=11.0.7`).
    - Advisory `1251034` (**moderate**, CWE-116, `GHSA-c859-jr93-m5j4`): *minimatch.escape() output matches more or less than the literal input* (`<=11.0.7`, parcheado `>=11.0.8`).
  En `package.json` no existen `pnpm.overrides` ni fijaciones vigentes, pese a que `audit/SECURITY_REPORT.md:16` menciona que anteriormente se fijó `minimatch@11.0.1`.
- **Riesgo / Impacto**: Aunque todas las rutas vulnerables están marcadas `"dev": true` y no forman parte del bundle de producción de Next.js, exponen a desarrolladores y pipelines de CI en Windows a inyección de comandos/argumentos y ReDoS al ejecutar herramientas de linting/análisis, además de romper gates de seguridad en CI (`pnpm audit` falla con código `1`).
- **Remediación concreta**: Agregar `pnpm.overrides` en `package.json` fijando `"cross-spawn": ">=7.1.1"` y `"minimatch": ">=11.0.8"` (o actualizar `eslint` / `eslint-config-next` cuando publiquen árbol limpio), ejecutar `pnpm install`, `pnpm audit` y `pnpm lint` para confirmar cero avisos.

---

#### `SEC-03` — CSP con `'unsafe-inline'` en `script-src` y `style-src` y `frame-src` ampliado por demos `type: "external"`
- **Severidad**: `MEDIO`
- **Ubicación**: `next.config.ts:10-33` (líneas `10-12`, `20-24`, `32`, `46-48`)
- **Evidencia observada**:
  - `next.config.ts:20`: `"script-src 'self' 'unsafe-inline'"` permanece activo también en producción (`!isDev`).
  - `next.config.ts:24`: `"style-src 'self' 'unsafe-inline'"`.
  - `next.config.ts:10-12`:
    ```ts
    const frameOrigins = [...new Set(projects.projects
      .filter(({ demo }) => demo.enabled && safeExternalUrl(demo.url))
      .map(({ demo }) => new URL(demo.url).origin))];
    ```
    Se incluyen los orígenes de las 5 demos activas (`vercel.app`, `netlify.app`) en el encabezado `Content-Security-Policy` global (`source: "/:path*"`), aunque en `db/projects.json:37,123,305,391,475` todas están declaradas con `"type": "external"` (mientras que `src/components/projects/ProjectDemo.tsx:81` renderiza `<iframe>` sin comprobar `demo.type`).
  - `next.config.ts:46-48`: HSTS se emite con `max-age=31536000` (sin `includeSubDomains`).
- **Riesgo / Impacto**: `'unsafe-inline'` en `script-src` reduce el valor de defensa en profundidad de la CSP frente a un XSS futuro; habilitar orígenes externos en `frame-src` en toda la web amplía innecesariamente la superficie de enmarcado si alguno de esos subdominios gratuitos de terceros caduca o es comprometido.
- **Remediación concreta**:
  1. Mantener la evaluación de CSP basada en nonces por petición en `src/proxy.ts` si se decide prescindir de prerenderizado estático puro (como se reconoce en `audit/SECURITY_REPORT.md:10` y `audit/FINAL_AUDIT.md:23`).
  2. Emitir `frame-src` con los orígenes de demo únicamente en `/projects/:path*` (o filtrar por `demo.type === "iframe"` y no renderizar `<iframe>` cuando `demo.type === "external"`).

---

#### `SEC-04` — Validación de `Origin`/`Host`/`protocol` sensible a terminación TLS en proxy inverso y sin barrera CSRF ante ausencia de cabeceras
- **Severidad**: `MEDIO`
- **Ubicación**: `src/lib/server/request.ts:18-29`
- **Evidencia observada**:
  ```ts
  const origin = request.headers.get("origin");
  const fetchSite = request.headers.get("sec-fetch-site");
  const target = new URL(request.url);
  const browserOrigin = origin && parseUrl(origin);
  const sameHost = browserOrigin && browserOrigin.host === request.headers.get("host") &&
      browserOrigin.protocol === target.protocol;
  if ((fetchSite && !["same-origin", "none"].includes(fetchSite)) ||
      (origin && !sameHost && origin !== target.origin &&
          origin !== parseUrl(process.env.NEXT_PUBLIC_APP_URL ?? "")?.origin)) {
      throw new RequestError(403, "Origen de la solicitud no permitido.");
  }
  ```
- **Riesgo / Impacto**:
  - En un despliegue Node propio detrás de Nginx/Caddy/Traefik con terminación TLS (`docs/DEPLOYMENT.md:74`), Node recibe tráfico interno por `http://` (`target.protocol === "http:"`) mientras el navegador envía `Origin: https://...` (`browserOrigin.protocol === "https:"`). Esto hace que `sameHost` sea siempre `false` y `origin !== target.origin`. Si `NEXT_PUBLIC_APP_URL` no coincide exactamente con el dominio accedido (ej. dominio preview, `www.` vs apex, o staging sin reconstruir), todas las solicitudes `POST` de navegador fallan con `403`.
  - Por otro lado, las peticiones sin `Origin` ni `Sec-Fetch-Site` son aceptadas sin restricción adicional (decisión documentada para clientes API).
- **Remediación concreta**: Permitir una lista explícita de orígenes confiables (o comparar `x-forwarded-proto` únicamente cuando `RIMCODE_TRUSTED_IP_HEADER` / proxy de confianza esté configurado) y documentar que `NEXT_PUBLIC_APP_URL` debe coincidir con el origen exacto en producción.

---

#### `SEC-05` — Categoría de privacidad `preferences` no restringe `localStorage`/`sessionStorage` y omite claves activas
- **Severidad**: `MEDIO`
- **Ubicación**:
  - `src/components/header/header.tsx:30,47` (`rimcode-theme`)
  - `src/lib/currency.ts:49,138` (`rimcode-currency`)
  - `src/components/landing/sections/SimulatorSection.tsx:94` (`rimcode:quote`)
  - `src/components/landing/welcome/RimBotAssistant.tsx:268` (`rimcode:quote-scenario`)
  - `src/components/rimy/RimyController.tsx:509,525` (`rimy_greeted`)
  - `src/lib/rimy/client-events.ts:7,25-26` (`rimy:turn-grant`, `rimy:simulator-grant`)
  - `src/components/privacy/CookiePreferences.tsx:58-66`
  - `db/privacy/cookie-categories.json:5,22-32`, `db/privacy/cookie-registry.json:17-39`
- **Evidencia observada**:
  `db/privacy/cookie-categories.json:5,22-32` y `db/privacy/cookie-registry.json:17-39` declaran explícitamente que `rimcode-theme`, `rimcode-currency` y `rimcode:quote` pertenecen a la categoría opcional `preferences` (`required: false`) y que *"El resto se activa solo con autorización expresa"*. Sin embargo:
  1. `setAppTheme` (`header.tsx:47`), `setAppCurrency` (`currency.ts:138`) y `transferToContact` (`SimulatorSection.tsx:94`) escriben directamente en `localStorage`/`sessionStorage` sin consultar `hasConsent("preferences")`.
  2. `CookiePreferences.tsx:58-66` solo controla `enableGoogleAnalytics` / `disableGoogleAnalytics` según `consent?.categories.analytics`, sin impedir ni limpiar claves `preferences` cuando el usuario rechaza cookies opcionales o revoca su consentimiento.
  3. Las claves `rimcode:quote-scenario`, `rimy_greeted`, `rimy:turn-grant` y `rimy:simulator-grant` escritas en `sessionStorage` no figuran en `db/privacy/cookie-registry.json`.
- **Riesgo / Impacto**: Discrepancia verificable entre lo informado al visitante en `/legal/cookies` y el banner de privacidad (Ley N.º 29733 y D.S. N.º 016-2024-JUS citados en `db/privacy/privacy-config.json:14-15`) y el almacenamiento persistente real en el navegador.
- **Remediación concreta**: Consultar `hasConsent("preferences")` antes de persistir `rimcode-theme`, `rimcode-currency` y `rimcode:quote` (limpiándolos al revocar/rechazar), o bien reclasificar explícitamente los elementos de sesión estrictamente funcionales si corresponde, manteniendo coherencia total entre código y `db/privacy/cookie-registry.json`.

---

#### `SEC-06` — Idempotencia en `/api/contact` vulnerable a colisión sin `submissionId`, agotamiento global a 2,000 envíos y no compartida entre réplicas
- **Severidad**: `MEDIO`
- **Ubicación**: `src/app/api/contact/route.ts:13,101-123`
- **Evidencia observada**:
  ```ts
  const submission = typeof payload.submissionId === "string" && /^[\da-f-]{36}$/i.test(payload.submissionId)
      ? payload.submissionId : "";
  const key = "contact-" + createHash("sha256").update(JSON.stringify([submission, fields])).digest("hex");
  ...
  let entry = submissions.get(key);
  if (!entry) {
      const limit = await limitRequest(request, "contact", settings.rateLimitPerHour, 3_600_000, 20);
      entry = submissions.get(key);
      if (!entry) {
          if (!limit.allowed || submissions.size >= 2_000) { ... }
          entry = { answer: deliver(config, fields, key), until: now + 600_000 };
          submissions.set(key, entry);
      }
  }
  ```
- **Riesgo / Impacto**:
  1. Si se omite `submissionId` (o no cumple formato UUID), `submission` pasa a `""`: un visitante B que envíe los mismos `fields` dentro de 10 minutos reutiliza el `entry` de otro visitante A sin ejecutar `deliver()`, sin registrar un nuevo `rimyTurnGrant` (`entry.rimyRecorded` ya es `true`) y sin consumir su propio `limitRequest()`.
  2. Si `submissions.size >= 2_000` dentro de la ventana de 10 minutos, **todos** los usuarios legítimos del formulario reciben HTTP `429` aunque su IP no haya alcanzado el límite.
  3. Al vivir en un `Map` por proceso, en entornos multirréplica un reintento que aterriza en otra instancia vuelve a ejecutar `deliver()` (Resend lo mitiga con `Idempotency-Key`, pero un webhook personalizado podría duplicar el envío).
- **Remediación concreta**: Incorporar `getVisitorKey(request)` dentro del cálculo de `key` cuando no haya `submissionId` válido (o exigir `submissionId` UUID), evaluar `limitRequest` o controlar el tamaño de `submissions` con evicción LRU/FIFO del más antiguo en vez de bloqueo global, y documentar el requisito de deduplicación por `Idempotency-Key` en webhooks.

---

#### `SEC-07` — `turnGrant` sin protección anti-replay permite inflar registros JSONL de eventos y contacto
- **Severidad**: `MEDIO`
- **Ubicación**: `src/lib/rimy/turn-log.ts:34-41,61-72`, `src/app/api/rimy/event/route.ts:11-12`, `src/app/api/contact/route.ts:126-129`
- **Evidencia observada**:
  `verify(grant)` en `src/lib/rimy/turn-log.ts:34-41` comprueba únicamente firma HMAC y expiración (`until = Date.now() + 2 * 60 * 60_000`). Ni `recordChatEvent` ni `/api/contact` invalidan o deduplican el `turn.id` tras su uso.
- **Riesgo / Impacto**: Cualquier cliente con un `turnGrant` vigente puede reenviar repetidamente eventos `boton_clic`, `simulador_abierto` (hasta 36/min en `/api/rimy/event`) o `dejo_contacto` (`5/hora` por IP en `/api/contact` variando `submissionId`) generando líneas duplicadas en `turnos-YYYY-MM-DD.jsonl` y distorsionando métricas o consumiendo disco en `RIMY_LOG_DIR`.
- **Remediación concreta**: Mantener un registro acotado (LRU en memoria o Redis) de `(turn.id, evento, accion)` ya consumidos para ignorar/rechazar duplicados dentro de la ventana de 2 horas.

---

#### `SEC-08` — `rate-limit.ts`: bloqueo global a los `10_000` buckets, degradación a `"shared"` en listas multi-IP y hash IP sin sal
- **Severidad**: `BAJO`
- **Ubicación**: `src/lib/server/rate-limit.ts:7-45`
- **Evidencia observada**:
  - Líneas `8,22`: `if (!bucket && buckets.size >= maximumBuckets) return { allowed: false, retryAfterSeconds: 15 };`. Con ventanas de 1 hora en contacto (`3_600_000 ms`), 10,000 IPs distintas saturan el mapa y bloquean a todo nuevo visitante.
  - Líneas `38-39`: `request.headers.get(header)?.trim()` exige `isIP(address)` exacto. Si el proxy envía más de una IP separada por comas (p. ej. `X-Forwarded-For`), `isIP` retorna `0` y todos los usuarios caen al único bucket `"shared"`.
  - Línea `39`: `createHash("sha256").update(address).digest("hex")` calcula SHA-256 sin sal ni secreto sobre la IP antes de enviarla a Redis REST o usarla como clave.
- **Riesgo / Impacto**: Denegación de servicio ante ráfagas de IPs distintas o mala configuración de cabecera multi-hop, y reversibilidad trivial de claves IPv4 si se filtra el almacenamiento Redis.
- **Remediación concreta**: Evictar la entrada más antigua (o expiradas bajo demanda) en lugar de denegar globalmente al llegar a `10_000`; usar HMAC con clave de servidor cuando exista secreto disponible; documentar que `RIMCODE_TRUSTED_IP_HEADER` debe ser una cabecera de IP única sobrescrita por el proxy.

---

#### `SEC-09` — `resolveProjectImage` permite rutas protocol-relative `//...` y URLs `http://` con credenciales
- **Severidad**: `BAJO`
- **Ubicación**: `src/lib/db/index.ts:189-197,285-293`
- **Evidencia observada**:
  ```ts
  export function resolveProjectImage(source: string | undefined): string {
      if (!source) return FALLBACK_IMAGE;
      if (source.startsWith("/")) {
          return /\.(png|jpe?g|webp|svg|avif)(\?.*)?$/i.test(source)
              ? source
              : FALLBACK_IMAGE;
      }
      return isHttpUrl(source) ? source : FALLBACK_IMAGE;
  }
  ```
  A diferencia de `safeExternalUrl` (`src/lib/urls.ts:9-13`), `source.startsWith("/")` deja pasar cadenas `"//host/img.png"` y `isHttpUrl` permite `http://` y credenciales (`user:pass@`) en la URL. Actualmente los 7 proyectos de `db/projects.json` usan rutas `/images/seo/projects/*.png`, por lo que no es explotable con los datos actuales.
- **Riesgo / Impacto**: Posible carga de recursos inseguros (`http://` o `//`) si en el futuro se incorporan URLs externas o mal formateadas en `db/projects.json`.
- **Remediación concreta**: Validar `!source.startsWith("//")` para rutas locales y usar `safeExternalUrl(source)` para URLs externas.

---

#### `SEC-10` — Datos personales de contacto en `.env.example` y `db/contact.json` + IPs locales en `next.config.ts` + regla redundante en `.gitignore`
- **Severidad**: `BAJO`
- **Ubicación**: `.env.example:8-10,28`, `db/contact.json:2-5,19,26-27,38-42`, `next.config.ts:52`, `.gitignore:12,35-36`
- **Evidencia observada**:
  - `.env.example` contiene `jhonergomez20@gmail.com` y `929284937` en lugar de valores de ejemplo (`contacto@example.com`).
  - `db/contact.json` almacena correo personal y `+51929284937` marcados como `pendingConfirmation`, contradiciendo `docs/DATABASE.md:127` (*"No guardes secretos, correos privados ni credenciales en `db/`"*).
  - `next.config.ts:52`: `allowedDevOrigins: ["192.168.1.115", "192.168.56.1", "localhost", "127.0.0.1"]` incluye direcciones privadas LAN/VirtualBox del entorno de desarrollo del autor.
  - `.gitignore:12` incluye `.env.example` y la línea `36` añade `!.env.example`.
- **Riesgo / Impacto**: Exposición de información de contacto personal e infraestructura local de desarrollo en el historial público y confusión de mantenimiento.
- **Remediación concreta**: Usar placeholders genéricos en `.env.example`, mover IPs LAN de desarrollo fuera de `next.config.ts` (o leerlas de variable de entorno local) y limpiar la línea `12` de `.gitignore`.

---

#### `SEC-11` — Control de secretos versionados (verificación limpia)
- **Severidad**: `INFORMATIVO`
- **Ubicación**: `.gitignore:34-36`, repositorio completo (verificado vía `git ls-files .env*`)
- **Evidencia observada**: `git ls-files .env*` devuelve únicamente `.env.example`. No se observaron claves reales (`RESEND_API_KEY`, `RIMY_TTS_TOKEN`, `RIMY_TTS_SIGNING_KEY`, `RIMY_LOG_SIGNING_KEY`, `RIMCODE_REDIS_REST_TOKEN`) en código, pruebas ni documentación.

---

### Bloque APIs y Backend (`API-xx`)

#### `API-01` — Endpoint público `POST /intent` fuera de `/api/**`, sin autenticación y no documentado
- **Severidad**: `MEDIO`
- **Ubicación**: `src/app/intent/route.ts:1-25`
- **Evidencia observada**: `src/app/intent/route.ts` expone `POST /intent` con límite de `16_384` bytes, invocando `classifyIntent(...)` (que a su vez llama al proceso ONNX local en `127.0.0.1:8820/intent` cuando `RIMY_INTENT_ENABLED=1`). Búsqueda en `src/` confirma que ningún componente cliente llama a `/intent`; solo es invocado en `qa/rimcode-api.test.mjs:217-222`. No aparece listado en `docs/DEPLOYMENT.md:30-41` ni en `audit/SECURITY_REPORT.md:3`.
- **Riesgo / Impacto**: Superficie pública adicional fuera del espacio `/api/**` que permite consultar directamente el clasificador ONNX con un cubo de rate limit independiente (`"intent"` vs `"chat"`).
- **Remediación concreta**: Moverlo bajo `/api/rimy/intent` si forma parte del contrato público (y documentarlo en `docs/DEPLOYMENT.md` y `audit/SECURITY_REPORT.md`) o restringirlo/eliminarlo si solo se diseñó para pruebas internas.

---

#### `API-02` — Rate limit únicamente en memoria (`limitLocalRequest`) en chat, compatible, eventos e intenciones
- **Severidad**: `MEDIO`
- **Ubicación**: `src/lib/rimy/chat-handler.ts:23`, `src/app/api/rimy/event/route.ts:8`, `src/app/intent/route.ts:17`, `src/lib/server/rate-limit.ts:42-45`
- **Evidencia observada**: A diferencia de `/api/contact` (`route.ts:111`) y `/api/rimy/voice` (`route.ts:35`), que invocan `limitRequest(...)` con soporte Redis REST, `/api/rimy/chat`, `/api/rimbot`, `/api/rimy/event` y `/intent` usan `limitLocalRequest(...)`, ligado exclusivamente al `Map` en memoria de cada proceso Node.
- **Riesgo / Impacto**: En despliegues serverless o multirréplica (Vercel, Kubernetes, múltiples contenedores), el límite de peticiones por minuto se multiplica por el número de réplicas y se pierde en cada reinicio o cold start, habilitando mayor consumo de inferencia ONNX o escritura de logs.
- **Remediación concreta**: Permitir el uso opcional de `limitRequest` con Redis REST en estos endpoints cuando `RIMCODE_REDIS_REST_URL` esté configurado (evaluando estrategia fail-open vs fail-closed según criticidad de disponibilidad del chat).

---

#### `API-03` — Parseo JSON previo al rate limit y código `403` ambiguo en `/api/rimy/event`
- **Severidad**: `BAJO`
- **Ubicación**: `src/app/api/rimy/event/route.ts:7-12`, `src/app/api/contact/route.ts:71,111`, `src/app/api/rimy/voice/route.ts:14,35`, `src/app/intent/route.ts:8,17`, `src/lib/rimy/chat-handler.ts:17,23`
- **Evidencia observada**:
  1. Todos los endpoints leen y parsean el cuerpo JSON (`readJsonObject`) antes de consultar `limitLocalRequest` / `limitRequest`.
  2. En `src/app/api/rimy/event/route.ts:11-12`, cuando `RIMY_LOG_DIR` o `RIMY_LOG_SIGNING_KEY` no están definidos, `recordChatEvent` devuelve `false` y la ruta responde HTTP `403` indistinguible de un token HMAC inválido.
- **Riesgo / Impacto**: Trabajo innecesario de parseo JSON ante ráfagas bloqueadas y códigos HTTP confusos (`403` por configuración ausente en lugar de `503` o `204`).
- **Remediación concreta**: Diferenciar respuesta cuando el logging está deshabilitado (`503` o estado explícito) respecto a `turnGrant` inválido (`403`), y valorar verificación temprana de rate limit tras comprobar `Origin`/`Content-Type`.

---

#### `API-04` — Comparación case-sensitive de `Content-Type` en `voice/route.ts` y metadatos legados sin `no-store` en `GET /api/rimbot`
- **Severidad**: `BAJO`
- **Ubicación**: `src/app/api/rimy/voice/route.ts:48-50`, `src/app/api/rimbot/route.ts:8-21`
- **Evidencia observada**:
  - `voice/route.ts:48`: `const type = response.headers.get("content-type")?.split(";")[0].trim();` se compara en línea `50` con `type !== "audio/wav"` sin `.toLowerCase()`.
  - `GET /api/rimbot` (`rimbot/route.ts:8-21`) usa `NextResponse.json(...)` sin `Cache-Control: no-store` (a diferencia de `apiJson`) y conserva `name: "RimBot Assistant API"` / `bot.name: "RimBot"`.
- **Riesgo / Impacto**: Rechazo evitable si un proxy/upstream TTS normaliza mayúsculas en `Content-Type` y divergencia menor de nomenclatura/caché en el endpoint legacy.
- **Remediación concreta**: Normalizar `.toLowerCase()` en `voice/route.ts:48` y devolver `apiJson(...)` en `GET /api/rimbot`.

---

#### `API-05` — `validateContact` preserva saltos de línea `\n` y tabulaciones `\t` en campos de una línea
- **Severidad**: `BAJO`
- **Ubicación**: `src/lib/validation.ts:10-18`, `src/lib/contact.ts:18-26`
- **Evidencia observada**: `cleanText` (`validation.ts:14`) conserva `\n` y `\t`. En `src/lib/contact.ts:24`, solo `subject` limpia `/[\r\n\t]/g`; `name`, `company`, `service` y `phone` permiten `\n` que se interpolan en el cuerpo plano y HTML del correo en `src/app/api/contact/route.ts:38-49` (aunque `subject` está sanitizado, `email` se valida con regex sin `\n` y el HTML pasa por `escapeHtml`).
- **Riesgo / Impacto**: Posibilidad de desestructurar visualmente el cuerpo de texto plano/HTML del correo de notificación o del payload de webhook con saltos de línea arbitrarios en `name`/`company`.
- **Remediación concreta**: Reemplazar `/[\r\n\t]+/g` por espacio en `name`, `company`, `service` y `phone` dentro de `validateContact`.

---

### Bloque Datos, Esquemas y Documentación (`DATA-xx`)

#### `DATA-01` — Contradicción entre `docs/ENVIRONMENT.md` y `src/lib/db/index.ts` sobre desactivar WhatsApp
- **Severidad**: `MEDIO`
- **Ubicación**: `docs/ENVIRONMENT.md:45-46`, `docs/DEPLOYMENT.md:147`, `src/lib/db/index.ts:204-211`, `db/contact.json:4-8`
- **Evidencia observada**:
  - `docs/ENVIRONMENT.md:46` indica: *"Si falta (`NEXT_PUBLIC_WHATSAPP_NUMBER`), el canal de WhatsApp queda **deshabilitado** y no se muestra el número placeholder."*
  - `src/lib/db/index.ts:210` ejecuta: `const whatsappNumber = envWhatsapp || contactBase.whatsapp.number;` usando el número de `db/contact.json` (`"51929284937"`). Por tanto, aunque la variable falte o esté vacía, WhatsApp permanece habilitado (`whatsappEnabled = Boolean(whatsappNumber)` -> `true`).
  - Además `qa/production.mjs:87` establece `NEXT_PUBLIC_WHATSAPP_NUMBER: ""` en runtime (ineficaz sobre un build `NEXT_PUBLIC_*` ya compilado) y `qa/rimcode-api.test.mjs:207-208` asume que el número de `db/contact.json` sí está activo.
- **Riesgo / Impacto**: En despliegue de producción sin configurar `NEXT_PUBLIC_WHATSAPP_NUMBER`, el sitio muestra un número marcado como `pendingConfirmation` en `db/contact.json:39` creyendo el operador que el canal está oculto.
- **Remediación concreta**: Alinear comportamiento y documentación: si WhatsApp debe ocultarse sin variable de entorno, dejar `whatsapp.number: ""` en `db/contact.json` (o exigir `NEXT_PUBLIC_WHATSAPP_NUMBER`); si el número de `db/contact.json` es definitivo, actualizar `docs/ENVIRONMENT.md` y `docs/DEPLOYMENT.md`.

---

#### `DATA-02` — `docs/DATABASE.md` y `docs/DEPLOYMENT.md` desactualizados frente a `db/projects.json`, `db/services.json` y rutas reales
- **Severidad**: `MEDIO`
- **Ubicación**: `docs/DATABASE.md:97,132`, `docs/DEPLOYMENT.md:30-41`, `db/projects.json:7-610`, `db/services.json:3-58`
- **Evidencia observada**:
  - `docs/DATABASE.md:132` y `docs/DEPLOYMENT.md:38-40` siguen describiendo 3 proyectos antiguos (`RimBill Pro`, `DataRim AI`, `NovaStore Global`), mientras `db/projects.json` contiene **7 proyectos reales** (`donde-florecen-los-sentimientos`, `beeflow-auditor`, `angibotica`, `elecciones-municipio-escolar`, `edu-dental`, `cincit-2026`, `mototaxi`).
  - `docs/DATABASE.md:97` documenta la propiedad `services.services[].contactLabel`, inexistente en `db/services.json` y en `src/lib/db/types.ts:169-177` (se validan `name`, `id` y `legacyLabels` en `src/lib/contact.ts:11-15`).
  - `docs/DEPLOYMENT.md:30-41` omite rutas activas como `/api/rimy/event`, `/api/rimy/voice`, `/intent`, `/legal/cookies`, `/legal/privacidad`, `/robots.txt` y `/sitemap.xml`.
- **Riesgo / Impacto**: Guías operativas engañosas para mantenimiento del catálogo, despliegue y verificación de rutas.
- **Remediación concreta**: Actualizar `docs/DATABASE.md` y `docs/DEPLOYMENT.md` con los 7 proyectos actuales, los campos reales de `db/services.json` y el mapa completo de rutas del build actual.

---

#### `DATA-03` — `db/privacy/cookie-registry.json` obsoleto (`Gemini`) e incompleto respecto a `sessionStorage`
- **Severidad**: `MEDIO`
- **Ubicación**: `db/privacy/cookie-registry.json:71,87-93`, `docs/ENVIRONMENT.md:54`, `src/lib/quote.ts:7`, `src/components/rimy/RimyController.tsx:509,525`, `src/lib/rimy/client-events.ts:25-26`
- **Evidencia observada**:
  - `db/privacy/cookie-registry.json:87-93` declara `"Proveedor de IA para el chat"` / `"Gemini u otro endpoint compatible"`, aunque `docs/ENVIRONMENT.md:54` confirma que `RIMY_AI_ENABLED` y `AI_*` quedaron obsoletos (el chat no envía datos a Gemini ni a un LLM externo).
  - `db/privacy/cookie-registry.json:71` contiene un espacio inicial erróneo: `"name": " open.er-api.com"`.
  - No aparecen registradas las claves `rimcode:quote-scenario`, `rimy_greeted`, `rimy:turn-grant` ni `rimy:simulator-grant`.
  - `db/privacy/privacy-config.json:24-29` mantiene pendientes de validación legal: Razón social y RUC, Domicilio fiscal, Plazos de conservación y Revisión profesional.
- **Riesgo / Impacto**: La página legal `/legal/cookies` informa al usuario de un tratamiento por terceros (`Gemini`) que ya no ocurre y omite almacenamiento real en `sessionStorage`.
- **Remediación concreta**: Limpiar la entrada de `Gemini`, corregir `" open.er-api.com"`, añadir las claves de `sessionStorage` vigentes y completar `pendingValidation` legal antes de lanzamiento comercial.

---

#### `DATA-04` — Campos institucionales vacíos/pendientes y afirmaciones aspiracionales en `db/*.json`
- **Severidad**: `BAJO`
- **Ubicación**: `db/company.json:5-9,12,16,41`, `db/contact.json:9-14,38-42`, `db/technologies.json:16,40,48,72,88,92-95`, `db/methodology.json:21,28-29`, `db/projects.json:212-218,340-343,589`
- **Evidencia observada**:
  - `db/company.json` tiene vacíos `legalName`, `history` y `founder.bio` (listados en `meta.pendingConfirmation`).
  - `db/contact.json` tiene vacíos `location` (`city`, `country`, `display`) y `hours`.
  - `db/technologies.json` y `db/methodology.json` incluyen cifras comerciales como `"100/100 Google Lighthouse"`, `"< 0.4s Tiempo de Carga"`, `"99.99% SLA Disponibilidad"`, `"Zero Runtime Bugs"`, `"10k+ req/seg"` y `"SLA 24/7"`.
  - `db/projects.json` documenta pendientes abiertos en fichas publicadas (p. ej. prop deprecated `exitBeforeEnter` en `cincit-2026`, título `'dentista'` en `edu-dental`, enlace pendiente en `mototaxi`).
- **Riesgo / Impacto**: Riesgo reputacional o contractual si se publica comercialmente con promesas de SLA/latencia no respaldadas o datos legales vacíos.
- **Remediación concreta**: Completar o moderar las afirmaciones métricas y resolver los campos en `pendingConfirmation` previo a producción.

---

#### `DATA-05` — `getContact()` no valida sintaxis de `NEXT_PUBLIC_CONTACT_EMAIL`
- **Severidad**: `INFORMATIVO`
- **Ubicación**: `src/lib/db/index.ts:199-249`
- **Evidencia observada**: `getContact()` toma `process.env.NEXT_PUBLIC_CONTACT_EMAIL.trim()` directamente y genera `href: mailto:${email}` sin comprobar `isValidEmail(email)` (a diferencia de `getSettings()`, que valida `NEXT_PUBLIC_APP_URL` con `isHttpUrl`).
- **Remediación concreta**: Validar `envEmail` con `isValidEmail` antes de sobrescribir `contactBase.email`.

---

### Bloque Pruebas Automatizadas (`TEST-xx`)

#### `TEST-01` — Cobertura insuficiente de rutas negativas y controles defensivos en `qa/rimcode-api.test.mjs`
- **Severidad**: `MEDIO`
- **Ubicación**: `qa/rimcode-api.test.mjs:19-239`
- **Evidencia observada**:
  La suite (`4/4` en verde) valida el flujo feliz y ciertos rechazos (`403` en Origin, `415`, `413`, `422`, `403` en `voiceGrant`, `429` en `voice`, `503` sin proveedor), pero **no** cubre automáticamente:
  1. `/api/contact` con honeypot `website` relleno (confirmar `200` sin llamada al proveedor).
  2. `/api/contact` con `startedAt` omitido, menor a `minimumFillTimeMs` (`< 2500 ms`) o caducado (`> 2 h`).
  3. `/api/contact` al superar `rateLimitPerHour` (`429` con `Retry-After`) ni error del proveedor externo (`502`).
  4. `limitRequest` con Redis REST (`RIMCODE_REDIS_REST_URL` / `TOKEN`): éxito y modo fail-closed `503`.
  5. `/api/rimy/voice` ante `Content-Type` distinto de `audio/wav`, `Content-Length` inválido/excedido o streaming superior al tamaño declarado.
  6. `readJsonObject` ante JSON malformado (`400`), arreglo JSON (`400`), UTF-8 inválido (`400`) y `Sec-Fetch-Site: cross-site` (`403`).
  7. Pruebas unitarias directas para `validateContact` y `calculateQuote` (p. ej. montos no finitos o bordes de teléfono).
- **Riesgo / Impacto**: Fallos silenciosos en controles defensivos críticos (como `SEC-01`) no son detectados al ejecutar `pnpm test`.
- **Remediación concreta**: Agregar casos dedicados en `qa/rimcode-api.test.mjs` (y/o tests unitarios en `node --test`) cubriendo todos los bordes anteriores.

---

#### `TEST-02` — `qa/production.mjs` pasa `NEXT_PUBLIC_WHATSAPP_NUMBER: ""` en runtime y omite mocks de Redis REST / Resend
- **Severidad**: `BAJO`
- **Ubicación**: `qa/production.mjs:87-99`, `qa/rimcode-api.test.mjs:174,207-208`
- **Evidencia observada**: `qa/production.mjs:87-88` inyecta `NEXT_PUBLIC_WHATSAPP_NUMBER: ""` y `NEXT_PUBLIC_CONTACT_EMAIL: ""` al proceso `next start` (aunque `NEXT_PUBLIC_*` se incrusta en `pnpm build`), mientras que `qa/rimcode-api.test.mjs:207-208` valida la respuesta del chat contra `db/contact.json` (`contactCatalog.whatsapp.number`). Asimismo, fija `RIMCODE_REDIS_REST_URL: ""` y solo usa `CONTACT_PROVIDER: "webhook"`, dejando sin ejercitar el camino de código de Redis REST (salvo configuración manual externa).
- **Remediación concreta**: Documentar la dependencia de build de `NEXT_PUBLIC_*` en `qa/production.mjs` y añadir un doble local para probar el adaptador Redis REST y las validaciones del proveedor `resend` hasta el borde HTTP.

---

#### `TEST-03` — Alcance de `qa/voice-bench.mjs` y cobertura Firefox pendiente
- **Severidad**: `INFORMATIVO`
- **Ubicación**: `qa/voice-bench.mjs:6-9`, `qa/rimcode-browser.mjs:9,51`, `project-management/AGENT_HANDOFF.md:94,185`
- **Evidencia observada**: `qa/voice-bench.mjs` requiere un servidor TTS externo activo con `RIMY_TTS_TOKEN`. Respecto a navegador, según `HANDOFF-2` y `HANDOFF-4`, Chrome está validado en toda la matriz, mientras que `RIMCODE_TEST_BROWSER=firefox pnpm test:browser` no pudo ejecutarse en el entorno actual por ausencia del binario de Firefox en Playwright.

---

## 4. Brechas o diferencias respecto a `audit/SECURITY_REPORT.md` y `audit/FINAL_AUDIT.md`

| Afirmación en `audit/SECURITY_REPORT.md` / `audit/FINAL_AUDIT.md` | Estado real observado en el código actual | Clasificación |
| --- | --- | --- |
| `FINAL_AUDIT.md:12`: *"La auditoría de dependencias pnpm quedó sin avisos."* <br>`SECURITY_REPORT.md:16`: *"Se fijó `11.0.1` para esa dependencia transitiva (`minimatch`)..."* | `pnpm audit --json` falla (exit `1`) con **5 vulnerabilidades** en `devDependencies`: `cross-spawn@7.0.6` (`1` crítica, `2` altas) y `minimatch@11.0.1` (`1` alta, `1` moderada). No existen `pnpm.overrides` en `package.json`. | **Regresión / Desactualizado** (`SEC-02`) |
| `SECURITY_REPORT.md:3`: *"la revisión cubre... las APIs de contacto, chat principal, chat compatible y voz."* | Existen dos rutas activas adicionales no mencionadas en el alcance de seguridad: `POST /api/rimy/event` (`src/app/api/rimy/event/route.ts`) y `POST /intent` (`src/app/intent/route.ts`), esta última fuera de `/api/**`. | **Brecha de alcance** (`API-01`, `SEC-07`) |
| `SECURITY_REPORT.md:11` + `docs/ENVIRONMENT.md:110-111`: validación y tiempo mínimo/máximo de envío en contacto. | `startedAt` es opcional en `src/app/api/contact/route.ts:78` (`startedAt !== undefined`), permitiendo bypass completo del control temporal. | **Brecha de implementación** (`SEC-01`) |
| `SECURITY_REPORT.md:11`: *"una clave de idempotencia con hash de campos normalizados y UUID de envío."* | Si no se aporta UUID (`submissionId`), la clave solo depende de `fields` y colisiona entre distintos usuarios; además `submissions.size >= 2_000` bloquea globalmente el formulario. | **Brecha de diseño** (`SEC-06`) |
| `SECURITY_REPORT.md:15`: control de consentimiento y GA condicionado. | Solo Analytics respeta el consentimiento; `rimcode-theme`, `rimcode-currency` y `rimcode:quote` (declarados opcionales en categoría `preferences`) se guardan sin verificar `hasConsent("preferences")`, y `cookie-registry.json` cita a `Gemini` (obsoleto) mientras omite 4 claves de `sessionStorage`. | **Brecha de privacidad/datos** (`SEC-05`, `DATA-03`) |
| `FINAL_AUDIT.md:11`: *"Chrome y Firefox pasaron los seis tamaños de la matriz."* | En el entorno local actual solo Chrome está disponible y verificado (`HANDOFF-4`); Firefox no tiene binario instalado en Playwright (`TEST-03`). | **Brecha de reproducibilidad** (`TEST-03`) |
| `SECURITY_REPORT.md:7-14`: cabeceras HTTP, CSP `frame-ancestors 'none'`, `nosniff`, `X-Frame-Options: DENY`, lectura acotada en bytes, `escapeHtml`, `\u003c` en JSON-LD, HMAC en `voiceGrant` y fail-closed en Redis. | **Confirmado vigente** en `next.config.ts`, `src/lib/server/request.ts`, `src/lib/server/voice.ts`, `src/lib/server/rate-limit.ts`, `src/components/seo/StructuredData.tsx` y `src/app/api/contact/route.ts`. | **Verificado conforme** |

---

## 5. Bloque HANDOFF-3A

## HANDOFF-3A — 2026-12-07T18:14Z — worker-audit-security-api (TAREA-03A) → worker-audit-review / Coordinador

- Tarea: `TAREA-03A`
- Objetivo declarado: Auditar en profundidad el bloque de Seguridad, APIs, Backend, Validación, Datos y Pruebas automatizadas (`next.config.ts`, `src/proxy.ts`, `package.json`, `tsconfig.json`, `eslint.config.mjs`, `.env.example`, `docs/**`, `src/app/api/**`, `src/app/intent/route.ts`, `src/lib/server/**`, `src/lib/contact.ts`, `quote.ts`, `validation.ts`, `urls.ts`, `privacy/**`, `db/**`, `qa/**`) y comparar el estado actual frente a `audit/SECURITY_REPORT.md` y `audit/FINAL_AUDIT.md`.
- Resultado: `COMPLETADO`

### Archivos creados
- `project-management/AUDIT_PART_A.md` — Informe completo de la auditoría de Seguridad, APIs, Backend, Validación, Datos y Pruebas (24 hallazgos con evidencias y remediaciones) + comparativa con `audit/SECURITY_REPORT.md` y `audit/FINAL_AUDIT.md`.

### Archivos modificados
- Ninguno (`src/`, `qa/`, `db/`, `audit/` y `project-management/AGENT_HANDOFF.md` permanecieron intactos conforme al alcance autorizado).

### Decisiones tomadas
- No se aplicaron cambios ni parches de código (tarea exclusivamente de auditoría y reporte).
- Se clasificaron las vulnerabilidades de `pnpm audit` (`1` crítica, `3` altas, `1` moderada) bajo `SEC-02` con severidad consolidada `ALTO` al afectar exclusivamente `devDependencies` (`cross-spawn@7.0.6` y `minimatch@11.0.1` en ESLint) y no al runtime de producción, dejando explícito el desglose literal de `pnpm audit --json`.

### Pruebas ejecutadas
- `pnpm.cmd audit --json` (automática) → exit 1 (`critical: 1`, `high: 3`, `moderate: 1`, `low: 0`, `info: 0`; 5 advisories en `devDependencies`: `cross-spawn@7.0.6` y `minimatch@11.0.1`).
- `pnpm.cmd test` (automática) → exit 0 (`node --test qa/rimcode-api.test.mjs`: `tests 4`, `pass 4`, `fail 0`, `3872.3076 ms`, contra servidor local con dobles HTTP para contacto y voz).
- `pnpm.cmd lint` (automática) → exit 0 (`$ eslint`, sin errores ni advertencias).
- `pnpm.cmd exec tsc --noEmit` (automática) → exit 0 (sin errores de tipos).
- `git ls-files .env*` (automática) → exit 0 (únicamente `.env.example` versionado).
- `pnpm test:browser` y `pnpm bench:voice` → no ejecutados en `TAREA-03A` (fuera de su contrato; `qa/rimcode-browser.mjs` verificado recientemente en `HANDOFF-4` en Chrome, con Firefox pendiente por falta de binario local).

### Problemas pendientes
- **2 hallazgos `ALTO`**: bypass de `startedAt` al omitirlo en `/api/contact` (`SEC-01`) y 5 avisos de `pnpm audit` en `devDependencies` (`SEC-02`).
- **11 hallazgos `MEDIO`**: CSP `'unsafe-inline'` y `frame-src` con demos `external` (`SEC-03`), verificación `Origin`/`protocol` tras proxy TLS (`SEC-04`), persistencia de `preferences` sin verificar consentimiento (`SEC-05`), colisión/límite global de idempotencia en `/api/contact` (`SEC-06`), falta de anti-replay en `turnGrant` (`SEC-07`), ruta `/intent` fuera de `/api/**` no documentada (`API-01`), `limitLocalRequest` sin Redis en chat/eventos/intent (`API-02`), contradicción de WhatsApp entre `docs/ENVIRONMENT.md` y `db/index.ts` (`DATA-01`), `docs/DATABASE.md` y `docs/DEPLOYMENT.md` desactualizados (`DATA-02`), `db/privacy/cookie-registry.json` con `Gemini` obsoleto y claves de `sessionStorage` faltantes (`DATA-03`), y brechas de cobertura defensiva en `qa/rimcode-api.test.mjs` (`TEST-01`).
- **8 hallazgos `BAJO`** y **3 `INFORMATIVO`** detallados en `project-management/AUDIT_PART_A.md`.

### Recomendación del siguiente paso
- Ejecutar `TAREA-04` (`worker-audit-review`) una vez finalizada `TAREA-03B` para verificar de forma independiente los hallazgos de `project-management/AUDIT_PART_A.md` y `project-management/AUDIT_PART_B.md`, consolidar en `audit/COMPREHENSIVE_AUDIT_2026.md` y priorizar la remediación inmediata de `SEC-01` y `SEC-02`.
