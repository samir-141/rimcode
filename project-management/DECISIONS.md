# Decisions — Registro de decisiones técnicas

## DEC-01 — Causa raíz del colapso de tarjetas en móvil (2026-12-07)
- **Contexto**: En las capturas móviles (`~390px`), todos los carruseles (`Soluciones`, `Proyectos`, `Tecnologías`) muestran todas las tarjetas comprimidas lado a lado en columnas estrechas (`~30-50px`) con texto envuelto palabra por palabra.
- **Causa observada**: En `src/app/globals.css` línea 187, `.card-carousel` define `grid-auto-columns: minmax(0, 88%)`. Al tener límite inferior `0`, CSS Grid distribuye únicamente el ancho disponible del contenedor entre todas las columnas generadas en lugar de desbordar horizontalmente hacia el carrusel desplazable. En `>=640px` funcionaba porque usa `calc((100% - var(--carousel-gap)) / 2)` sin `minmax(0, ...)`.
- **Decisión**: Reemplazar `minmax(0, 88%)` por un tamaño fijo/porcentual sin mínimo cero (p. ej. `86%` o `min(86%, 22rem)` con ancho mínimo explícito), validar también `320px` y `390px`, revisar todo el resto de breakpoints/componentes responsive y reforzar `qa/rimcode-browser.mjs` para verificar anchos reales de tarjeta y `scrollWidth > clientWidth` en móvil.

## DEC-02 — Uso de Orca Orchestration + Protocolo Multiagente (2026-12-07)
- **Decisión**: Ejecutar cada tarea mediante workers supervisados de Orca (`--agent antigravity`), manteniendo separación estricta entre ejecutor y revisor independiente y registrando transferencias en `project-management/AGENT_HANDOFF.md`.
