# Performance, Accesibilidad y Monitoreo

## Performance
- Android: Baseline Profiles, caching de páginas PDF (LruCache), prefetch 2 páginas, índices Room.
- Web: Lighthouse budgets (<1.5s FCP), memo de renders, `next/image`, `react-query` cache.
- Desktop: pdf.js en WebView con lazy pages, pooling de comandos Tauri, SQLite índices.

## Accesibilidad
- Android: TalkBack labels, focus order, contraste WCAG AA, tamaños dinámicos.
- Web: ARIA roles, focus trap en modales, keyboard nav, colores MD3.
- Desktop: reusar Web A11y; shortcuts configurables.

## Monitoreo
- Crashlytics/Sentry: eventos `app_start`, `pdf_open`, `search`, `annotation_add`.
- Métricas: startup < 1s (cold), load PDF < 1.5s, ANR <0.1%.
- Logging: Timber/console con niveles; PII redacted.
- Traces: medir render de página, búsquedas y file I/O.

## Alertas
- Error rate >1% en 15 min.
- Crash-free sessions <99% → bloqueo de release.

## Scripts
- Android: `./gradlew :app:benchmark`.
- Web: `pnpm lint && pnpm test && pnpm build && pnpm exec lighthouse http://localhost:3000`.
- Desktop: `pnpm build:tauri --profile release && cargo bench` (si aplica).
