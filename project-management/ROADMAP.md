# Roadmap — RimCode Responsive & Auditoría Integral

## Hito 1: Diagnóstico y corrección responsive (P0)
- **TAREA-01**: Corregir `CardCarousel` en móvil (`<640px`, donde `grid-auto-columns: minmax(0, 88%)` colapsa las tarjetas en tiras estrechas) y revisar/corregir todo el layout responsive (landing, `/projects`, `/projects/[slug]`, `/legal/*`, header, Rimy, simulador, contacto), añadiendo aserciones responsive reales en `qa/rimcode-browser.mjs`.
- **TAREA-02**: Revisión independiente del fix responsive en múltiples viewports (`320x568`, `390x640`, `768x900`, `844x390`, `1280x900`, `1920x1080`) y validación de gates (`build`, `lint`, `test`, `test:browser`).

## Hito 2: Auditoría integral de todo lo demás (P1)
- **TAREA-03A**: Auditoría técnica de Seguridad, APIs, Backend, Validación, Rate-Limiting, CSP/Headers, Dependencias y Pruebas automatizadas.
- **TAREA-03B**: Auditoría técnica de Arquitectura, Rimy IA/Voz, SEO/Metadata/JSON-LD, Accesibilidad (a11y), Rendimiento y Calidad de Código.
- **TAREA-04**: Consolidación en `audit/COMPREHENSIVE_AUDIT_2026.md` y revisión independiente contra evidencia verificable del repositorio y comandos reales.
