# Auditoría Técnica — Parte B (Frontend, Next.js 16, Rimy IA/Voz, SEO, A11Y, Rendimiento y Calidad)

Fecha: 2026-12-07 UTC  
Ejecutor: `worker-audit-frontend-ai` (`TAREA-03B`)  
Base verificada: Next.js `16.4.5` (Turbopack), React `19.3.0`, TypeScript `5`

---

## 1. Resumen Ejecutivo de Hallazgos

| Severidad | Cantidad | Resumen |
| --- | ---: | --- |
| **CRÍTICO** | 0 | No se detectaron fallos críticos que impidan el arranque o corrompan datos en producción. |
| **ALTO** | 5 | `page.tsx` íntegramente `"use client"` (`ARCH-01`), mensajes/globos `docked` de Rimy inalcanzables (`AI-01`), ausencia o alcance parcial de `<main>`/`<footer>`/skip-link (`A11Y-01`), fallos de contraste WCAG AA en modo claro no cubiertos por Axe (`A11Y-02`) y barril `src/lib/db/index.ts` que empaqueta `db/faq/*.json` y `db/projects.json` completo en el bundle cliente (`PERF-01`). |
| **MEDIO** | 15 | Desactivación de `instant` en `/projects/[slug]` (`ARCH-02`), efectos/mutaciones dentro de `getSnapshot` (`ARCH-03`), clases `prose` sin plugin (`ARCH-04`), doble toque `fall`/tap inalcanzable (`AI-02`), pérdida de contexto en seguimientos landing (`AI-03`), botón `RimyAudio` ausente durante `loading` (`AI-04`), `audioContext.resume()` sin `await` (`AI-05`), `getHomeMetadata()` huérfano (`SEO-01`), `publishedAt: "2026"` anula fechas SEO (`SEO-02`), `sitemap.ts` con `new Date()` congelado (`SEO-03`), `<div onClick>` en metodología (`A11Y-03`), switches de cookies sin foco visible (`A11Y-04`), errores de contacto sin `aria-describedby` y salto `h2→h4` (`A11Y-05`), imágenes `<img>` sin `next/image` con PNGs pesados (`PERF-02`) y código/activos muertos (`CODE-01`). |
| **BAJO** | 8 | Divergencia de tasas entre Rimy servidor y Simulador (`ARCH-05`), comparación de audio por texto y trabajo redundante en `dialogue.ts`/`knowledge.ts` (`AI-06`), `og:url` en 404 y `og:locale` con guion (`SEO-04`), verificación Google duplicada en raíz (`SEO-05`), foco de menú móvil y tooltip lateral (`A11Y-06`), `favicon.ico` de 270 KB + `favicon.png` sin uso (`PERF-03`), `import` al pie de archivo y 14 exports/clases CSS sin uso (`CODE-02`), duplicación `prefers-reduced-motion` y fallo ONNX silencioso (`CODE-03`). |
| **INFORMATIVO** | 1 | Concurrencia unitaria (`BoundedSemaphore(1)`) y segmentos sin fonemas en `services/tts/server.py` + `mkdir` por turno en `turn-log.ts` (`AI-07`). |
| **Total** | **29** | — |

### Comprobaciones ejecutadas durante la auditoría (solo lectura)
- `pnpm.cmd exec tsc --noEmit` → exit 0 (sin errores de tipos).
- `pnpm.cmd lint` → exit 0 (`eslint`, 0 errores).
- `pnpm.cmd build` → exit 0 (`next build` Next.js `16.4.5` Turbopack, 23/23 páginas generadas; `cacheComponents` y `partialPrefetching` habilitados).
- `pnpm.cmd test` → exit 0 (`node --test qa/rimcode-api.test.mjs`, 4/4 pruebas pasaron en `6077.78ms`).
- Inspección de artefactos de build en `.next/static/chunks/` y `.next/server/app/index.html`, más revisión de `node_modules/next/dist/docs/`.

---

## 2. Hallazgos Detallados

### Bloque ARCH — Arquitectura Frontend y Next.js 16

#### `ARCH-01` [ALTO] — `src/app/page.tsx` marcado íntegramente como `"use client"`
- **Ubicación**: `src/app/page.tsx:1`, `src/lib/seo/seo-config.ts:168-175`
- **Evidencia**: `src/app/page.tsx:1` declara `"use client"` en la raíz de `/` para gestionar `activeBlock`, `IntersectionObserver`, `wheel` y `keydown`. De acuerdo con `node_modules/next/dist/docs/01-app/03-api-reference/04-functions/generate-metadata.md:110-120`, `metadata` y `generateMetadata` solo son válidos en Server Components, por lo que `page.tsx` no exporta metadata propia y deja sin uso `getHomeMetadata()`. Además fuerza la hidratación cliente de todas las secciones estáticas (`WelcomeSection`, `TechSection`, `ProjectsSection`, `MethodologySection`).
- **Riesgo/Impacto**: Incrementa el JavaScript enviado e hidratado en la landing, impide aprovechar Server Components en la ruta principal y desconecta `db/seo/metadata.json` (`home`) de `/`.
- **Remediación**: Convertir `src/app/page.tsx` en Server Component, exportar `export const metadata: Metadata = getHomeMetadata()`, y extraer el comportamiento de scroll/navegación por bloques a un wrapper `"use client"` (`LandingShell`) que envuelva `<main>{children}</main>`.

#### `ARCH-02` [MEDIO] — `/projects/[slug]` desactiva validación `instant` (`instant = false`) al leer `params` fuera de `<Suspense>`
- **Ubicación**: `src/app/projects/[slug]/page.tsx:30-31,77-82`, `next.config.ts:53-54`
- **Evidencia**: `next.config.ts:53-54` activa `cacheComponents: true` y `partialPrefetching: true`. En `src/app/projects/[slug]/page.tsx:31` se exporta `export const instant = false;` porque la línea `78` ejecuta `const { slug } = await params;` en el nivel superior sin `<Suspense>` (patrón explicado en `node_modules/next/dist/docs/01-app/02-guides/adopting-partial-prefetching.md:362-470`). El build marca la ruta como `◐ /projects/[slug]` (Partial Prerender).
- **Riesgo/Impacto**: Impide que la ruta comparta un App Shell instantáneo y degrada la navegación con prefetch parcial.
- **Remediación**: Pasar `params` sin `await` a un subcomponente `<ProjectContent params={params} />` envuelto en `<Suspense fallback={...}>` (y cachear con `'use cache'` si procede) para retirar `export const instant = false`.

#### `ARCH-03` [MEDIO] — Mutaciones y notificaciones dentro de `getSnapshot` de `useSyncExternalStore`
- **Ubicación**: `src/components/privacy/CookiePreferences.tsx:29-32,40-44`, `src/lib/privacy/consent-manager.ts:69-75`, `src/components/header/header.tsx:24-42,72`
- **Evidencia**:
  1. `CookiePreferences.tsx:40-44` usa `getConsentClientSnapshot`, que invoca `initializeConsent()` dentro del lector de snapshot de `useSyncExternalStore`; `initializeConsent()` muta `initialized`/`currentConsent` y ejecuta `notify()` (`consent-manager.ts:74`), contradiciendo su propio JSDoc (`"Se llama desde un efecto para evitar diferencias de hidratación"`).
  2. `header.tsx:39-40` muta `document.documentElement.classList` dentro de `getThemeSnapshot()` (pasado a `useSyncExternalStore` en la línea `72`).
- **Riesgo/Impacto**: Rompe el contrato de pureza de `getSnapshot` en React 19 y puede causar advertencias o re-renders síncronos si se añaden otros suscriptores al store.
- **Remediación**: Llamar `initializeConsent()` desde `useEffect` (o lectura lazy pura sin `notify()`) y eliminar `classList.toggle` de `getThemeSnapshot` (ya cubierto por el script de `layout.tsx:54-74` y `setAppTheme`).

#### `ARCH-04` [MEDIO] — Clases `prose dark:prose-invert` de `@tailwindcss/typography` sin plugin instalado
- **Ubicación**: `src/app/legal/privacidad/page.tsx:49`, `src/app/legal/cookies/page.tsx:52`, `package.json:20-31`, `src/app/globals.css:1`
- **Evidencia**: Ambas rutas legales aplican `className="prose dark:prose-invert max-w-none ..."` sobre `<article>`, pero `@tailwindcss/typography` no está instalado en `package.json` ni cargado con `@plugin` en `globals.css`.
- **Riesgo/Impacto**: Clases inertes que no producen reglas CSS; riesgo de asumir estilos tipográficos inexistentes al editar contenido legal.
- **Remediación**: Retirar `prose dark:prose-invert` de ambos archivos o instalar y registrar `@tailwindcss/typography` si se requiere.

#### `ARCH-05` [BAJO] — Desfase de tipos de cambio entre el chat de Rimy (servidor) y el Simulador (cliente)
- **Ubicación**: `src/lib/rimy/commercial.ts:35`, `src/lib/rimy/conversation.ts:51`, `src/lib/rimy/knowledge.ts:183`, `src/lib/currency.ts:64-115`
- **Evidencia**: El cliente (`useCurrency`) consulta tasas en vivo desde `https://open.er-api.com/v6/latest/USD`, mientras que el motor de Rimy en servidor calcula conversiones a `USD`/`EUR` únicamente con `getSettings().currency.fallbackRates` (`PEN: 3.75, USD: 1, EUR: 0.92`).
- **Riesgo/Impacto**: Diferencias numéricas visibles entre la cotización dada por Rimy en el chat y la calculada en `#simulador` cuando la tasa de mercado difiere de `3.75`.
- **Remediación**: Indicar en los mensajes en moneda extranjera que la conversión usa tasa referencial o compartir un caché de tasas en servidor (`use cache` con revalidación periódica).

---

### Bloque AI — Rimy IA, Máquina de Estados y Voz/TTS

#### `AI-01` [ALTO] — Mensajes y saludos en modo `docked` de `RimyController` son inalcanzables en UI (`mode === "hero"`)
- **Ubicación**: `src/components/rimy/RimyController.tsx:415-492,602-611,742-756`, `src/components/rimy/RimyFloating.tsx:24-32`, `src/components/rimy/RimyUI.module.css:108-113,483-517`
- **Evidencia**: `RimyController.tsx` dispara `announce(...)` / `request(..., { message })` en `onSectionChange`, `onDwell`, `onDockChange` y `handleWave` (invocado únicamente desde `RimyFloating`, que solo se renderiza cuando `mode === "docked"`). Sin embargo, la línea `742` limita el globo a `{message && !chatOpen && mode === "hero" && (<RimySpeechBubble ... />)}`.
- **Riesgo/Impacto**: El botón `"Saludar a RIMY"` en modo flotante anima a la mascota pero nunca muestra su globo de saludo; además todos los mensajes de sección/permanencia actualizan `lastAutoMessageRef` y estado sin mostrarse, dejando >50 líneas de CSS `.bubbleDocked` sin efecto.
- **Remediación**: Permitir `RimySpeechBubble` en `docked` (p. ej. al menos para interacciones explícitas como `handleWave`) o eliminar `RIMY_MESSAGES.sections`/`.bubbleDocked`/llamadas `announce` en `docked` si el globo debe restringirse estrictamente al Hero.

#### `AI-02` [MEDIO] — Easter egg de doble toque (`fall`) y mensajes `RIMY_MESSAGES.tap` rotos por apertura inmediata del chat
- **Ubicación**: `src/components/rimy/RimyController.tsx:561-600`
- **Evidencia**: En `handleInteract`, cuando `modeRef.current === "hero"` y `!chatOpenRef.current`, el código calcula `isDoubleTap` (`lines 569-581`) y solicita `request("happy", { message: RIMY_MESSAGES.tap[...] })` (`lines 583-597`), pero en la línea `599` ejecuta incondicionalmente `window.dispatchEvent(new CustomEvent("rimy:toggle-chat"))`. Esto abre el chat en el primer clic (`chatOpenRef.current = true` y `dismissMessage()` en línea `625`), impidiendo ver el globo del tap y haciendo que el segundo toque (`< 340ms`) cierre el chat en línea `562` en lugar de activar `fall` (`RIMY_MESSAGES.trip`).
- **Riesgo/Impacto**: Funcionalidad de interacción directa y easter egg completamente inoperantes.
- **Remediación**: Separar los disparadores (o retirar la lógica inalcanzable de `isDoubleTap`/`RIMY_MESSAGES.tap` si la intención definitiva es que cualquier clic en Rimy abra el chat).

#### `AI-03` [MEDIO] — Restricción excesiva en `dialogue.ts` rompe seguimientos naturales de cotización de landing
- **Ubicación**: `src/lib/rimy/dialogue.ts:16-24`, `src/lib/rimy/conversation.ts:58-62,120-126`
- **Evidencia**: `conversation.ts:124` habilita seguimientos cuando `priorLanding && followup` (`followup` cubre cualquier `priceReference` como `"cuanto"`, `"mensual"`, `"al mes"`). No obstante, `dialogue.ts:16-17` solo activa `ongoingQuote` si el mensaje empieza por `/^(?:y |solo |ya |sin |con |incluye )/` o contiene frases literales como `con todo|todo incluido|precio de la landing`. Una consulta natural como `"¿Cuánto sale al mes?"` o `"¿Qué incluye?"` tras cotizar una landing deja `useLanding = false` y devuelve la tabla genérica de servicios.
- **Riesgo/Impacto**: Ruptura del hilo conversacional contextual sobre la landing elegida.
- **Remediación**: Alinear la condición de `useLanding` en `dialogue.ts` con los patrones `followup` de `conversation.ts` mientras `previous?.topic === "landing"` y no exista `otherService` ni intención explícita de contacto/reunión.

#### `AI-04` [MEDIO] — `RimyAudio` en el Hero desaparece durante la síntesis (`audio.loading`), impidiendo cancelar TTS lento
- **Ubicación**: `src/components/rimy/RimyController.tsx:720-730`, `src/components/rimy/hooks/useRimyAudio.ts:9-19`
- **Evidencia**: En `useRimyAudio.ts:19`, `muted` se calcula como `!speaking && !loading`. En `RimyController.tsx:721`, el botón `RimyAudio` del Hero solo se renderiza cuando `(audio.blocked || audio.muted || audio.speaking)`. Mientras `loading` es `true` (hasta 25s con Qwen TTS), los tres booleanos valen `false` y el botón desaparece del Hero.
- **Riesgo/Impacto**: El visitante no puede pulsar para cancelar una petición TTS pendiente desde el Hero hasta que termine o falle.
- **Remediación**: Añadir `audio.loading` a la condición (`audio.blocked || audio.muted || audio.speaking || audio.loading`) y exponer etiqueta/estado visual de carga cancelable en `RimyAudio`.

#### `AI-05` [MEDIO] — `prepareAudioContext()` no espera `audioContext.resume()`, creando carrera con `playAudio()`
- **Ubicación**: `src/lib/rimy/narration.ts:88-96,122-137,169,188`
- **Evidencia**: `speakNaturally` llama `prepareAudioContext()` (`line 169`), que invoca `void audioContext.resume().catch(() => {})` sin `await`. Cuando `/api/rimy/voice` responde rápido desde caché, `playAudio()` (`line 126`) evalúa `if (audioContext?.state === "running")`; si `resume()` aún no resolvió, no conecta `AnalyserNode` y `measured` queda en `false`.
- **Riesgo/Impacto**: Sincronización de amplitud labial (`--rimy-mouth`) intermitente en respuestas rápidas cacheadas.
- **Remediación**: Convertir `prepareAudioContext()` en `async` con `await audioContext.resume()` (envuelto en `try/catch`) antes de invocar `playAudio()`.

#### `AI-06` [BAJO] — Identificación de audio por texto y trabajo redundante en `dialogue.ts` / `knowledge.ts`
- **Ubicación**: `src/components/rimy/RimBotAssistant.tsx:313-317`, `src/lib/rimy/dialogue.ts:14`, `src/lib/rimy/knowledge.ts:103-106,314-322`
- **Evidencia**: `RimBotAssistant.tsx:313,315` compara `narration.text === message.text`, de modo que mensajes repetidos en el chat activan simultáneamente el estado `"Volver a escuchar"` / `"Cambiar a voz del dispositivo"`. Además `dialogue.ts:14` ejecuta `answerLocally()` (tokenización y ranking completo de FAQ) en todo turno aunque se resuelva por plantilla (`saludo`, `charla_social`, `hosting`, `agendar_reunion`), `knowledge.ts:103-106` duplica `"tu"`, `"su"`, `"sus"` en `STOPWORDS`, y `knowledge.ts:314-322` mantiene alias de proyectos hardcodeados en lugar de en `db/projects.json`.
- **Riesgo/Impacto**: Ligero costo innecesario de CPU por turno y ambigüedad visual ante respuestas repetidas.
- **Remediación**: Asociar un identificador de mensaje/fuente a la narración activa, diferir `answerLocally()` hasta después del switch de intenciones deterministas, limpiar `STOPWORDS` y mover alias a `db/projects.json`.

#### `AI-07` [INFORMATIVO] — Concurrencia unitaria (`BoundedSemaphore(1)`) en TTS y `mkdir` por turno en `turn-log.ts`
- **Ubicación**: `services/tts/server.py:86-91,217-218`, `src/lib/rimy/turn-log.ts:16`
- **Evidencia**: `VoiceService` rechaza inmediatamente con HTTP `503` una segunda síntesis simultánea no cacheada (`acquire(blocking=False)`), y si un segmento de `split_text` no genera señal de audio (`< 0.1s`), lanza `ValueError` y responde `502`. Asimismo, `turn-log.ts:16` ejecuta `await mkdir(directory, ...)` en cada escritura JSONL.
- **Riesgo/Impacto**: Con respuestas largas no cacheadas en Qwen (14–24s), peticiones concurrentes fallan sin cola.
- **Remediación**: Mantener caché precargada (`--warm-faq`) como exige `VOICE_ARCHITECTURE.md` y evaluar una cola corta acotada en `services/tts/server.py`; cachear la creación del directorio en `turn-log.ts`.

---

### Bloque SEO — Metadata, Sitemap, Robots y JSON-LD

#### `SEO-01` [MEDIO] — `getHomeMetadata()` y `db/seo/metadata.json` (`home`) huérfanos
- **Ubicación**: `src/lib/seo/seo-config.ts:168-175`, `db/seo/metadata.json:7-11`, `src/app/page.tsx:1`
- **Evidencia**: `getHomeMetadata()` está definido y exportado en `seo-config.ts:168`, pero nunca se importa porque `src/app/page.tsx` es `"use client"`. La página `/` hereda únicamente `getSiteMetadata()` desde `src/app/layout.tsx:32`.
- **Riesgo/Impacto**: Configuración duplicada y muerta entre `db/seo/seo-config.json` y `db/seo/metadata.json` (`home`).
- **Remediación**: Exportar `getHomeMetadata()` desde `src/app/page.tsx` tras convertirlo a Server Component (verificando el título final con `titleTemplate`).

#### `SEO-02` [MEDIO] — `publishedAt: "2026"` anula `og:article:published_time` y `datePublished` en las 7 fichas
- **Ubicación**: `db/projects.json:69,157,247,338,421,504,586`, `src/lib/seo/seo-config.ts:211-213`, `src/lib/seo/structured-data.ts:19-22,188-190`
- **Evidencia**: Todos los proyectos en `db/projects.json` tienen `"publishedAt": "2026"`, mientras que `seo-config.ts:211` y `structured-data.ts:20` validan `/^\d{4}-\d{2}-\d{2}/`. Ninguna ficha emite `publishedTime` ni `datePublished`.
- **Riesgo/Impacto**: Pérdida de fecha estructurada ISO-8601 en OpenGraph (`article`) y Schema.org (`SoftwareApplication`/`CreativeWork`).
- **Remediación**: Especificar fechas `YYYY-MM-DD` reales en `db/projects.json`.

#### `SEO-03` [MEDIO] — `sitemap.ts` genera `<lastmod>` sintético con `new Date()` en build estático
- **Ubicación**: `src/app/sitemap.ts:7,12,18,24,30,38`, `next.config.ts:53`
- **Evidencia**: `sitemap.ts:7` asigna `const now = new Date()` a todas las URLs; con `cacheComponents: true`, `/sitemap.xml` se prerenderiza estáticamente (`○`), dejando la marca de tiempo del último `next build` como fecha de modificación de todo el sitio.
- **Riesgo/Impacto**: `<lastmod>` inexacto e idéntico en rutas legales, landing y fichas de proyecto.
- **Remediación**: Usar fechas reales por recurso (`publishedAt` ISO en proyectos, `lastUpdated` de `privacy-config.json` en `/legal/*` y `metadata.json` en `/`).

#### `SEO-04` [BAJO] — `og:url` incorrecto en 404 y formato de `og:locale` con guion
- **Ubicación**: `src/lib/seo/seo-config.ts:65,101-108,141,145,252-260`, `src/app/not-found.tsx:6`, `db/settings.json:4`
- **Evidencia**: `getNotFoundMetadata()` pasa `canonical: ""` a `buildPageMetadata()`, pero `path` cae por defecto en `"/"`, emitiendo `og:url: siteUrl + "/"` en páginas 404. Además `openGraph.locale` usa `"es-PE"` en vez de `"es_PE"`.
- **Riesgo/Impacto**: Etiquetas OG imprecisas en 404 y posible advertencia de formato en validadores Open Graph.
- **Remediación**: Omitir `openGraph.url` cuando `noIndex` o `canonical === ""`, y formatear `og:locale` con guion bajo (`settings.site.locale.replace("-", "_")`).

#### `SEO-05` [BAJO] — Archivo `google57c72655c1c83a9c.html` duplicado en raíz del repositorio
- **Ubicación**: `google57c72655c1c83a9c.html` (raíz) y `public/google57c72655c1c83a9c.html`
- **Evidencia**: Existen dos copias idénticas de `53 bytes`. Next.js solo sirve archivos estáticos desde `public/`.
- **Riesgo/Impacto**: Archivo redundante en raíz que puede generar confusión operativa.
- **Remediación**: Eliminar `google57c72655c1c83a9c.html` de la raíz del repositorio.

---

### Bloque A11Y — Accesibilidad (Semántica, ARIA, Contraste y Foco)

#### `A11Y-01` [ALTO] — Ausencia o alcance incorrecto de landmark `<main>`, ausencia de `<footer>` y skip-link
- **Ubicación**: `src/app/projects/page.tsx:20`, `src/app/legal/privacidad/page.tsx:23`, `src/app/legal/cookies/page.tsx:26`, `src/app/not-found.tsx:10`, `src/app/projects/[slug]/page.tsx:195`, `src/components/landing/sections/ContactSection.tsx:658`, `src/app/layout.tsx:83-85`
- **Evidencia**:
  - `/projects`, `/legal/privacidad`, `/legal/cookies` y `not-found.tsx` no renderizan ningún `<main>`.
  - `/projects/[slug]` coloca `<main>` dentro del grid inferior (`línea 195`), dejando fuera breadcrumbs, `<header>` con `<h1>`, imagen principal, `<aside>` y proyectos relacionados.
  - El pie de página en `ContactSection.tsx:658` usa `<div>` en lugar de `<footer>`.
  - No existe enlace `"Saltar al contenido"` en `layout.tsx`.
- **Riesgo/Impacto**: Degradación de navegación por landmarks para tecnologías de asistencia y usuarios de teclado (WCAG 1.3.1, 2.4.1).
- **Remediación**: Envolver el contenido principal completo (con `<h1>`) en `<main id="main-content">` en todas las rutas, usar `<footer>` en `ContactSection.tsx` y añadir skip-link al inicio del `<body>`.

#### `A11Y-02` [ALTO] — Fallos de contraste WCAG 2.1 AA en modo claro no detectados por la suite Axe
- **Ubicación**: `src/components/landing/welcome/WelcomeSection.tsx:81,97`, `src/components/projects/ProjectExplainer.tsx:57,106,129`, `src/components/landing/sections/ContactSection.tsx:453,481,599,626`, `src/app/globals.css:251-257`
- **Evidencia**:
  - `WelcomeSection.tsx:81,97`: `text-cyan-500` (`#06b6d4`) sobre fondo claro (~2.4:1 < 4.5:1); omitido por Axe porque la caja tiene `hidden sm:block` y `qa/rimcode-browser.mjs:283` solo ejecuta Axe en modo claro a `390px`.
  - `ProjectExplainer.tsx:57,106,129`: `text-cyan-500` (~2.4:1) y botón `bg-cyan-600 text-white` (`#0891b2` vs `#ffffff`, ~3.7:1 < 4.5:1 en `text-xs`); Axe no se ejecuta en `/projects/[slug]`.
  - `ContactSection.tsx:453,481,599,626`: `text-red-500` (`#ef4444`, ~3.68:1 en claro) en vez de `text-red-600 dark:text-red-300` (ya usado en línea `564`).
  - `globals.css:254,256`: `.rim-header.theme-light` sobrescribe `--accent` a `#65a30d` (~3.13:1 sobre `#fafafc`, aplicado a `.mobile-nav button.active` en `14px`) y `--header-muted` a `#71717a`, frente a los valores accesibles de `:root` (`--accent: #3f6212`, `--header-muted: #52525b`).
- **Riesgo/Impacto**: Incumplimiento directo de WCAG 2.1 AA (1.4.3) en modo claro.
- **Remediación**: Sustituir por `text-cyan-800 dark:text-cyan-300`, `bg-cyan-800`, `text-red-600 dark:text-red-300`, alinear `.rim-header.theme-light` con `:root`, y ampliar `qa/rimcode-browser.mjs` con Axe en modo claro a `1280px` y sobre `/projects` y `/projects/[slug]`.

#### `A11Y-03` [MEDIO] — Tarjetas interactivas `<div onClick>` sin teclado ni rol en `MethodologySection`
- **Ubicación**: `src/components/landing/sections/MethodologySection.tsx:41-50`
- **Evidencia**: `<div onClick={() => setActiveStep(idx)} onMouseEnter={...} className="... cursor-pointer ...">` carece de `role="button"`, `tabIndex={0}` y manejador de teclado (`Enter`/`Space`).
- **Riesgo/Impacto**: Inoperante para usuarios de solo teclado y lectores de pantalla (WCAG 2.1.1, 4.1.2).
- **Remediación**: Convertir la interacción en `<button type="button" aria-pressed={isSelected}>` o retirar el estado clicable si es solo un resaltado visual.

#### `A11Y-04` [MEDIO] — Controles switch en `CookieSettings.tsx` sin indicador de foco visible
- **Ubicación**: `src/components/privacy/CookieSettings.tsx:128-138`
- **Evidencia**: El checkbox `<input className="sr-only peer" />` tiene dimensiones 1×1px ocultas y el `<div>` visual declara `peer-focus:outline-none` sin clase `peer-focus-visible:ring-*`.
- **Riesgo/Impacto**: Al navegar con `Tab` dentro del diálogo de cookies, los interruptores no muestran foco visual (WCAG 2.4.7).
- **Remediación**: Reemplazar `peer-focus:outline-none` por `peer-focus-visible:ring-2 peer-focus-visible:ring-[var(--accent)] peer-focus-visible:ring-offset-2`.

#### `A11Y-05` [MEDIO] — Errores de formulario sin `aria-describedby` y salto de jerarquía `h2 → h4`
- **Ubicación**: `src/components/landing/sections/ContactSection.tsx:449-456,477-484,595-602,622-629`, `src/components/landing/sections/MethodologySection.tsx:27,89`
- **Evidencia**: `name`, `email`, `subject` y `message` en `ContactSection.tsx` omiten `aria-describedby` hacia su `<span>` de error (solo `phone` lo implementa en línea `553`). En `MethodologySection.tsx:89`, la tarjeta de garantía usa `<h4>` directamente bajo el `<h2>` de sección (`line 27`).
- **Riesgo/Impacto**: Mensajes de error no anunciados automáticamente al enfocar el campo inválido y ruptura en el esquema de encabezados.
- **Remediación**: Vincular cada error con `id` + `aria-describedby` y cambiar `<h4>` por `<h3>` en `MethodologySection.tsx:89`.

#### `A11Y-06` [BAJO] — Foco en `#mobile-navigation` y tooltip de `BlockNavigator` solo por `:hover`
- **Ubicación**: `src/components/header/header.tsx:177-215,378-412`, `src/components/landing/navigation/BlockNavigator.tsx:50-71`
- **Evidencia**: Abrir `#mobile-navigation` no traslada foco al menú ni cerrarlo con `Escape` devuelve explícitamente el foco al botón hamburguesa; en `BlockNavigator.tsx:68`, el tooltip de cada punto usa `group-hover:opacity-100` sin `group-focus-visible:opacity-100`.
- **Riesgo/Impacto**: Fricción menor de usabilidad en navegación por teclado.
- **Remediación**: Gestionar foco al abrir/cerrar menú móvil y añadir `group-focus-visible:opacity-100 group-focus-visible:translate-x-0` en `BlockNavigator.tsx`.

---

### Bloque PERF — Rendimiento y Tamaño de Bundle

#### `PERF-01` [ALTO] — Barril monolítico `src/lib/db/index.ts` empaqueta el corpus servidor `db/faq/*.json` y `db/projects.json` completo en el bundle cliente
- **Ubicación**: `src/lib/db/index.ts:1-14`, `src/lib/currency.ts:5`, `src/components/header/header.tsx:7`, `src/components/landing/welcome/WelcomeSection.tsx:5`, `src/components/landing/sections/*.tsx`, `src/components/landing/welcome/RimBotAssistant.tsx:9`
- **Evidencia**: `src/lib/db/index.ts` importa estáticamente 14 JSON (`db/faq/*.json`, `db/projects.json` de `33.5 KB`, `db/rimy.json`, etc.). Como varios Client Components importan utilidades de `@/lib/db`, Turbopack incluye todo el módulo y los 5 JSON de FAQ (exclusivos del API servidor `/api/rimy/chat`) dentro del chunk cliente `.next/static/chunks/3n26v2s-w66vr.js` (`58,573 bytes` sin comprimir), verificado por la presencia de cadenas servidor como `"trazabilidad por lote"` en dicho chunk.
- **Riesgo/Impacto**: Inflación innecesaria del JavaScript descargado, parseado y retenido en memoria por el navegador en todas las rutas.
- **Remediación**: Segmentar `src/lib/db/` por dominio (separando `faq` exclusivamente en servidor) e inyectar datos públicos mínimos desde Server Components.

#### `PERF-02` [MEDIO] — Uso de `<img>` sin optimización con PNGs de 207–322 KB en tarjetas y fichas
- **Ubicación**: `src/components/projects/ProjectCard.tsx:16-19`, `src/app/projects/[slug]/page.tsx:175-185,302-308`
- **Evidencia**: Los 3 renderizados de imágenes desactivan `@next/next/no-img-element` y sirven archivos `/images/seo/projects/*.png` de `1200×630` (`207.5 KB` a `322.2 KB` cada uno; ~1.7 MB totales para 7 tarjetas) en tarjetas pequeñas `h-32 sm:h-36`. Además, las imágenes de galería (`[slug]/page.tsx:303`) omiten atributos `width` y `height`.
- **Riesgo/Impacto**: Consumo excesivo de datos en móvil y peor LCP/tiempo de descarga frente a formatos modernos (`WebP`/`AVIF`) y `srcset`.
- **Remediación**: Utilizar `next/image` (`<Image>` con `sizes`) o miniaturas WebP dedicadas distintas de los assets OpenGraph de `1200×630`.

#### `PERF-03` [BAJO] — `src/app/favicon.ico` de `270 KB` y `src/app/favicon.png` redundante
- **Ubicación**: `src/app/favicon.ico` (`270,398 bytes`), `src/app/favicon.png` (`136,414 bytes`), `public/icon.svg` (`394 bytes`)
- **Evidencia**: `favicon.ico` pesa `270 KB` y `favicon.png` (`136 KB`) permanece en `src/app/` sin emitirse en el `<head>` generado.
- **Riesgo/Impacto**: Carga inicial innecesariamente pesada del icono del sitio.
- **Remediación**: Optimizar `favicon.ico` (< 15 KB), eliminar `src/app/favicon.png` y aprovechar `public/icon.svg`.

---

### Bloque CODE — Calidad de Código y Código Muerto

#### `CODE-01` [MEDIO] — Componentes huérfanos y ~3.1 MB de activos estáticos sin uso en `public/` y `db/`
- **Ubicación**: `src/components/home/Home.tsx`, `src/components/tecnologias/tecnologias.tsx`, `src/components/landing/welcome/RimBot.tsx`, `db/faq.json`, `public/*`
- **Evidencia**: Verificado mediante búsqueda global en `src/` y `qa/`:
  - `Home.tsx`, `tecnologias.tsx` y `RimBot.tsx` (505 líneas, con `/* eslint-disable react-hooks/immutability */` e import estático de `@rive-app/react-webgl2`) no son importados en ningún archivo.
  - `public/Mano_dibujando_logo_y_código_be54b763_1080p.mp4` (`2,999,037 bytes`), `public/mascot/rimy-welcome.wav` (`99,274 bytes`), `rimbot-poster.webp` (`72 bytes`), `rimbot.riv` (`8 bytes`), 4 SVGs heredados en `public/images/projects/`, 5 SVGs plantilla en `public/` y `db/faq.json` (`4,344 bytes`) carecen de uso en ejecución.
- **Riesgo/Impacto**: Ruido de mantenimiento, falsos positivos en búsquedas y ~3.1 MB de activos huérfanos servidos en despliegue.
- **Remediación**: Eliminar todos los archivos huérfanos verificados en el inventario de la Sección 3.

#### `CODE-02` [BAJO] — `import` al pie de `src/lib/db/index.ts`, exportaciones internas y reglas CSS sin uso
- **Ubicación**: `src/lib/db/index.ts:353`, `src/lib/seo/seo-config.ts:168`, `src/lib/rimy/knowledge.ts:470,489,497`, `src/lib/projects/presentation.ts:12`, `src/lib/privacy/config.ts:92,102`, `src/lib/privacy/consent-manager.ts:92,135,148`, `src/lib/privacy/script-manager.ts:58,70`, `src/components/rimy/rimy-config.ts:38`, `src/components/rimy/types.ts:37`, `src/app/globals.css:232-239,455-458`
- **Evidencia**: `src/lib/db/index.ts:353` coloca `import { safeExternalUrl } from "../urls";` en la última línea del módulo. Existen 14 símbolos exportados y 2 clases CSS (`.no-scrollbar`, `.mobile-nav-footer`) sin ningún consumidor en `src/` ni `qa/`.
- **Riesgo/Impacto**: Superficie interna inflada y menor legibilidad.
- **Remediación**: Mover el `import` a la cabecera de `src/lib/db/index.ts` y limpiar símbolos y clases CSS muertos.

#### `CODE-03` [BAJO] — Duplicación de lógica `prefers-reduced-motion` y captura silenciosa de fallo ONNX
- **Ubicación**: `src/app/page.tsx:31,110,165`, `src/components/landing/welcome/WelcomeSection.tsx:25`, `src/components/landing/sections/MethodologySection.tsx:101`, `src/components/landing/sections/ContactSection.tsx:727`, `src/components/landing/navigation/CardCarousel.tsx:54`, `src/lib/rimy/intent-service.ts:93`
- **Evidencia**: Cinco componentes repiten `window.matchMedia("(prefers-reduced-motion: reduce)").matches ? "instant" : "smooth"` pese a existir `usePrefersReducedMotion`; por otro lado, `intent-service.ts:93` (`catch {}`) silencia fallos de conexión o HTTP != 2xx del clasificador ONNX cuando `RIMY_INTENT_ENABLED=1`.
- **Riesgo/Impacto**: Código repetido y falta de trazabilidad operativa si el daemon ONNX cae.
- **Remediación**: Extraer helper `getScrollBehavior()`/`scrollToElement()` y añadir advertencia acotada (sin PII) en `intent-service.ts` cuando `RIMY_INTENT_ENABLED=1` falle.

---

## 3. Inventario de Código Muerto / Archivos Huérfanos (Verificado con `rg`)

### A. Componentes, páginas y datos sin imports activos
| Ruta | Tamaño / Líneas | Verificación (`rg` en `src/` y `qa/`) | Estado |
| --- | --- | --- | --- |
| `src/components/home/Home.tsx` | 11 líneas | 0 imports | Huérfano (placeholder inicial) |
| `src/components/tecnologias/tecnologias.tsx` | 7 líneas | 0 imports | Huérfano (placeholder inicial) |
| `src/components/landing/welcome/RimBot.tsx` | 505 líneas | 0 imports | Huérfano (reemplazado por `RimyController` + `RimyMascot` + `RiveRimy`) |
| `db/faq.json` | 4,344 bytes | 0 imports | Huérfano (reemplazado por `db/faq/*.json`) |
| `google57c72655c1c83a9c.html` (raíz) | 53 bytes | No servido por Next.js | Duplicado de `public/google57c72655c1c83a9c.html` |
| `src/app/favicon.png` | 136,414 bytes | No emitido en `<head>` | Reemplazado por `src/app/favicon.ico` |

### B. Activos estáticos en `public/` sin referencias activas en runtime
| Ruta | Tamaño | Observación verificada |
| --- | ---: | --- |
| `public/Mano_dibujando_logo_y_código_be54b763_1080p.mp4` | 2,999,037 bytes | 0 referencias en `src/`, `db/`, `qa/` |
| `public/mascot/rimy-welcome.wav` | 99,274 bytes | Solo citado en `db/rimy.json:13` (`greeting.audioFile`), campo nunca leído en código; la suite `qa/rimcode-browser.mjs:97` verifica que NO se descargue |
| `public/mascot/rimbot-poster.webp` | 72 bytes | 0 referencias; stub inválido |
| `public/mascot/rimbot.riv` | 8 bytes | Solo citado en archivo muerto `RimBot.tsx:10`; stub de 8 bytes |
| `public/images/projects/datarim-ai.svg` | 4,003 bytes | 0 referencias en `db/projects.json` ni `src/` |
| `public/images/projects/novastore-global.svg` | 4,226 bytes | 0 referencias en `db/projects.json` ni `src/` |
| `public/images/projects/posfarma.svg` | 6,126 bytes | 0 referencias en `db/projects.json` ni `src/` |
| `public/images/projects/rimbill-pro.svg` | 4,640 bytes | 0 referencias en `db/projects.json` ni `src/` |
| `public/file.svg`, `globe.svg`, `next.svg`, `vercel.svg`, `window.svg` | 3,314 bytes (total) | 0 referencias; plantilla inicial `create-next-app` |

### C. Exportaciones y reglas CSS sin consumidores verificados
- `src/lib/seo/seo-config.ts:168` (`getHomeMetadata`)
- `src/lib/rimy/knowledge.ts:470,489,497` (`getKnowledgeEntries`, `getOutOfScopeReply`, `getRimyTtsConfig`)
- `src/lib/projects/presentation.ts:12` (`getProjectUrlPath`)
- `src/lib/privacy/config.ts:92,102` (`functionalServices`, `getCookiesByCategory`)
- `src/lib/privacy/consent-manager.ts:92,135,148` (`getConsentState`, `revokeConsent`, `resetConsent`)
- `src/lib/privacy/script-manager.ts:58,70` (`subscribeToConsentChanges`, `isDoNotTrackEnabled`)
- `src/components/rimy/rimy-config.ts:38` (`RIMY_MUTED_KEY`)
- `src/components/rimy/types.ts:37` (`RimyAudioState`)
- `src/app/globals.css:232-239,455-458` (`.no-scrollbar`, `.mobile-nav-footer`)

---

## 4. Brechas o Diferencias respecto a `audit/*.md`

1. **Respecto a `audit/FINAL_AUDIT.md` y `audit/UX_RESPONSIVE_REPORT.md`**:
   - Ambos informes reportan `"cero incidencias automáticas"` con Axe, pero `qa/rimcode-browser.mjs:276-297` solo ejecuta Axe sobre `/` en `390px` (oscuro/claro) y `1280px` (oscuro). Al quedar excluidos `1280px` modo claro, `/projects`, `/projects/[slug]`, `/legal/*` y `404`, pasaron inadvertidos los fallos reales de contraste en modo claro (`A11Y-02`, oculto en `390px` por `hidden sm:block` en `WelcomeSection.tsx`) y la ausencia/mal alcance de `<main>` en rutas secundarias (`A11Y-01`).
   - El código de `RimyController` conserva llamadas de mensajes de sección/permanencia/saludo en modo `docked` aunque `UX_RESPONSIVE_REPORT.md:4` indica `"El globo se limita al Hero"` (`AI-01`), y la lógica de doble toque (`AI-02`) quedó rota.
2. **Respecto a `audit/RIMY_AI_ANALYSIS.md`**:
   - La sección `"Flujo actual"` (`RIMY_AI_ANALYSIS.md:13-15`) sigue describiendo el diseño anterior donde la búsqueda léxica FAQ se ejecutaba primero y un proveedor externo recibía hasta 5 candidatos con títulos/IDs. En el código actual (`intent-service.ts`, `services/intent/classifier.py`, `dialogue.ts`), el flujo ejecuta primero el clasificador de 9 intenciones (ONNX o reglas) y solo recurre a `answerLocally` cuando las plantillas por intención no aplican (y con el desvío menor de `AI-03` en seguimientos de landing).
3. **Respecto a `audit/VOICE_ARCHITECTURE.md`**:
   - La arquitectura de concesión HMAC (`voice.ts`), límites (`/api/rimy/voice`), caché LRU de 32 MiB (`services/tts/server.py`), Web Audio y cancelación al cambiar de ruta coincide fielmente con el código real, con la brecha de UI en `RimyController.tsx:721` donde el botón `RimyAudio` desaparece mientras `loading` está en curso (`AI-04`) y el `resume()` no esperado en `narration.ts` (`AI-05`).
4. **Respecto a `audit/PERFORMANCE_RESULTS.md`**:
   - Los `~198 KB` medidos en `/` corresponden al estado con `NEXT_PUBLIC_RIMY_RIVE_SRC` vacío (donde el chunk `@rive-app/react-webgl2` de `358.9 KB` no se descarga). Sin embargo, `PERFORMANCE_RESULTS.md` no identifica que el barril `src/lib/db/index.ts` empaqueta el corpus FAQ de servidor y `db/projects.json` completo en el chunk cliente `3n26v2s-w66vr.js` (`58.5 KB`, `PERF-01`), ni audita los ~1.7 MB en PNGs sin `next/image` en `/projects` (`PERF-02`) o los `3.1 MB` de activos huérfanos en `public/` (`CODE-01`).

---

## HANDOFF-3B — 2026-12-07T18:20Z — worker-audit-frontend-ai (TAREA-03B) → worker-audit-review / Coordinador

- Tarea: TAREA-03B
- Objetivo declarado: Auditar en profundidad Frontend, Next.js `16.4.5`, Rimy IA/Voz, SEO/Metadata/JSON-LD, Accesibilidad (más allá del responsive), Privacidad/Cookies UI, Rendimiento, Código Muerto y Calidad de Código, contrastando contra `audit/*.md` y registrando el resultado exclusivamente en `project-management/AUDIT_PART_B.md`.
- Resultado: COMPLETADO

### Archivos creados
- `project-management/AUDIT_PART_B.md` — Informe completo de auditoría Parte B con 29 hallazgos clasificados (0 críticos, 5 altos, 15 medios, 8 bajos, 1 informativo), inventario de código/activos muertos y comparación frente a `audit/*.md`.

### Archivos modificados
- Ninguno (se respetaron las restricciones sobre `src/`, `qa/`, `db/`, `audit/` y `project-management/AGENT_HANDOFF.md`).

### Decisiones tomadas
- No se modificó ningún archivo fuente; se contrastaron todas las convenciones de Next.js 16 (`cacheComponents`, `partialPrefetching`, `proxy.ts`, `metadata`, `Image`, `not-found`, `robots`, `sitemap`) directamente contra `node_modules/next/dist/docs/`.
- Se mantuvo la calibración de severidades diferenciando impacto real en producción (`ALTO` en arquitectura/a11y/bundle/UI muerta de Rimy) frente a deuda o inconsistencias menores (`MEDIO`/`BAJO`).

### Pruebas ejecutadas
- `pnpm.cmd exec tsc --noEmit` (automática) → exit 0.
- `pnpm.cmd lint` (automática) → exit 0 (`eslint`).
- `pnpm.cmd build` (automática) → exit 0 (`next build` Next.js 16.4.5 Turbopack, 23/23 páginas).
- `pnpm.cmd test` (automática) → exit 0 (`node --test qa/rimcode-api.test.mjs`, 4/4 pruebas pasaron en `6077.78ms`).
- Inspección directa de chunks generados en `.next/static/chunks/` y HTML prerenderizado en `.next/server/app/index.html` + búsqueda de referencias con `rg` en `src/`, `db/`, `qa/` (automática).
- `services/intent/test_intent.py` y `services/tts/server.py` → inspeccionados estáticamente (no ejecutados en runtime Python durante esta auditoría).

### Problemas pendientes
- Consolidar `project-management/AUDIT_PART_A.md` y `project-management/AUDIT_PART_B.md` en `TAREA-04` (`worker-audit-review`) tras verificar independientemente cada hallazgo contra el repositorio, y anexar el ledger oficial en `project-management/AGENT_HANDOFF.md` una vez cerrado el paralelismo con `TAREA-03A`.

### Recomendación del siguiente paso
- Ejecutar `TAREA-04` (`worker-audit-review`) en cuanto finalice `TAREA-03A`, priorizando para el roadmap de remediación los 5 hallazgos `ALTO`: `PERF-01`/`ARCH-01` (desacoplar `src/lib/db/index.ts` y pasar `src/app/page.tsx` a Server Component), `A11Y-01` (`<main>`/`<footer>`/skip-link), `A11Y-02` (contraste en modo claro y cobertura Axe completa) y `AI-01` (resolver o podar la UI de globos `docked` de Rimy).
