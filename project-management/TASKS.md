# Tasks — Contratos de tarea

## TAREA-01 — Corrección integral de diseño responsive y pruebas de navegador

- Estado: CERRADA (aprobada en HANDOFF-4)
- Asignada a: worker-responsive-fix (Orca antigravity)
- Revisor: worker-responsive-review (Orca antigravity, independiente)
- Origen: solicitud directa + capturas móviles + ampliación por HANDOFF-2
- Prioridad: P0

### Ampliación de contrato (2026-12-07 — HANDOFF-2)
- Resolver BLOQUEANTE 1: carrera de scroll entre `src/components/header/header.tsx` y `src/app/page.tsx` al navegar desde `#mobile-navigation`, respetar `prefers-reduced-motion: reduce` y estabilizar `qa/rimcode-browser.mjs`.
- Resolver BLOQUEANTE 2: asegurar que `#hero` (`WelcomeSection`) despeja `.rim-header` en `768x900` y `844x390` (y toda la matriz).
- Resolver MENOR 3 y 4: despejar `.bubbleHero` del CTA en `390x640` (`RimyHero.tsx`) y agregar aserciones en `qa/rimcode-browser.mjs` para `#hero` y `/projects` en `320x568`.

### Objetivo
Corregir el colapso horizontal de tarjetas en `.card-carousel` en móvil y cualquier otro defecto responsive en landing, portafolio, fichas de proyecto, páginas legales, header, Rimy y formularios; agregar verificación automatizada de geometría responsive móvil en `qa/rimcode-browser.mjs`.

### Alcance autorizado
- `src/app/globals.css`
- `src/app/page.tsx`
- `src/app/layout.tsx`
- `src/app/projects/**`
- `src/app/legal/**`
- `src/components/**`
- `qa/rimcode-browser.mjs`
- `project-management/AGENT_HANDOFF.md` (solo anexar transferencia)

### Fuera de alcance
- `src/app/api/**`, `src/lib/rimy/**`, `src/lib/server/**`, `db/*.json`, `next.config.ts`, `package.json` (sin cambios funcionales fuera de responsive)
- Instalar dependencias nuevas

### Dependencias
- DEC-01 aprobada

### Entregables
- Código responsive corregido y verificado en `src/` y `qa/rimcode-browser.mjs`
- Entrada `HANDOFF-1` anexada al final de `project-management/AGENT_HANDOFF.md`

### Criterios de aceptación
- [ ] En `320x568` y `390x640`, cada tarjeta dentro de `#solution-cards`, `#project-cards`, `#technology-cards` (y `#portfolio-cards` en `/projects`) tiene ancho >= 240px (sin compresión ni solapamiento), el carrusel hace scroll horizontal (`scrollWidth > clientWidth`) y `document.documentElement.scrollWidth === window.innerWidth` (sin desbordamiento global).
- [ ] Sin solapamientos ni recortes en header, menú móvil, filtros, simulador, metodología, contacto, `/projects/[slug]`, `/legal/*`, Rimy flotante/chat y modal de cookies en `320x568`, `390x640`, `768x900`, `844x390`, `1280x900`, `1920x1080`.
- [ ] `qa/rimcode-browser.mjs` verifica explícitamente el ancho mínimo de tarjetas del carrusel y scroll horizontal en móvil.

### Validaciones requeridas
- `pnpm lint` -> exit 0
- `pnpm test` -> todas las pruebas pasan
- `pnpm build` -> compilación exitosa
- `pnpm test:browser` -> pasa en toda la matriz sin errores de consola/CSP ni aserciones fallidas

### Riesgos conocidos
- Afectar el cálculo de `step()` o el conteo `first–last de N` en `CardCarousel.tsx` o solapar el widget flotante de Rimy con contenido en pantallas pequeñas.

---

## TAREA-02 — Revisión independiente del fix responsive

- Estado: CERRADA (APROBADO en HANDOFF-4)
- Asignada a: worker-responsive-review (Orca antigravity)
- Revisor: Coordinador
- Origen: workflow multiagente §7
- Prioridad: P0

### Objetivo
Verificar de forma independiente los cambios de TAREA-01 inspeccionando el diff, ejecutando los checks y comprobando en navegador headless (con capturas reales en móvil y escritorio) que el responsive quedó resuelto sin regresiones.

### Alcance autorizado
- Solo lectura en todo el repositorio excepto anexar en `project-management/AGENT_HANDOFF.md` (y guardar capturas temporales en `.gemini/.../scratch/` si aplica).

### Fuera de alcance
- Modificar código de `src/` o `qa/` (si hay bloqueantes se devuelven al ejecutor).

### Dependencias
- TAREA-01 entregada con `HANDOFF-1`

### Entregables
- Veredicto estructurado con hallazgos (`BLOQUEANTE`, `IMPORTANTE`, `MENOR`, `SUGERENCIA`)
- Entrada `HANDOFF-2` anexada en `project-management/AGENT_HANDOFF.md`

### Criterios de aceptación
- [ ] Diff revisado línea por línea y comprobado contra criterios de TAREA-01.
- [ ] Evidencia real de `pnpm lint`, `pnpm test`, `pnpm build`, `pnpm test:browser` y mediciones DOM en `320x568` y `390x640`.

---

## TAREA-03A — Auditoría integral: Seguridad, APIs, Backend, Dependencias y Pruebas

- Estado: CERRADA (verificada en TAREA-04 / HANDOFF-6)
- Asignada a: worker-audit-security-api
- Revisor: worker-audit-review
- Prioridad: P1

### Objetivo
Auditar en profundidad todo lo no responsive del bloque servidor/seguridad/calidad de tests: `next.config.ts`, `src/proxy.ts`, `src/app/api/**`, `src/app/intent/**`, `src/lib/server/**`, `src/lib/contact.ts`, `src/lib/quote.ts`, `src/lib/validation.ts`, `src/lib/urls.ts`, `src/lib/privacy/**`, `db/**`, `qa/**`, variables de entorno y dependencias (`pnpm audit`).

### Alcance autorizado
- Solo lectura del código; escribir informe parcial en `project-management/AUDIT_PART_A.md` y anexar `HANDOFF-3A` en `project-management/AGENT_HANDOFF.md`.

### Criterios de aceptación
- [ ] Cada hallazgo cita ruta exacta, símbolo/línea verificada, severidad (`CRITICO/ALTO/MEDIO/BAJO`), impacto y remediación concreta.
- [ ] Ejecuta pruebas y auditoría reales (`pnpm test`, `pnpm audit`, revisión de `.env.example`, CSP, rate limit, validación de inputs).

---

## TAREA-03B — Auditoría integral: Rimy IA/Voz, SEO, Accesibilidad, Rendimiento y Arquitectura Frontend

- Estado: CERRADA (verificada en TAREA-04 / HANDOFF-6)
- Asignada a: worker-audit-frontend-ai
- Revisor: worker-audit-review
- Prioridad: P1

### Objetivo
Auditar en profundidad `src/lib/rimy/**`, `src/components/rimy/**`, `services/**`, `src/lib/seo/**`, `src/app/robots.ts`, `src/app/sitemap.ts`, `src/app/layout.tsx`, `src/app/not-found.tsx`, `src/components/privacy/**`, `src/lib/currency.ts`, `src/lib/db/**`, código muerto/no usado (p. ej. `RimBot.tsx`, `Home.tsx`, `tecnologias.tsx`), Next.js 16 conventions (`node_modules/next/dist/docs/`), rendimiento y a11y.

### Alcance autorizado
- Solo lectura del código; escribir informe parcial en `project-management/AUDIT_PART_B.md` y anexar `HANDOFF-3B` en `project-management/AGENT_HANDOFF.md`.

### Criterios de aceptación
- [ ] Hallazgos verificados con rutas y líneas exactas, cobertura de código muerto, Next.js 16 deprecations/conventions, Rimy IA/voz, SEO y a11y.

---

## TAREA-04 — Consolidación en `audit/` y revisión independiente de la auditoría

- Estado: CERRADA (verificada en HANDOFF-6; informe en audit/COMPREHENSIVE_AUDIT_2026.md)
- Asignada a: worker-audit-review
- Revisor: Coordinador
- Prioridad: P1

### Objetivo
Verificar independientemente los hallazgos de `AUDIT_PART_A.md` y `AUDIT_PART_B.md` contra el código real y publicar el informe consolidado en `audit/COMPREHENSIVE_AUDIT_2026.md` + `HANDOFF-4`.
