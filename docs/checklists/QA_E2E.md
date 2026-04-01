# QA End-to-End Flows

## Flujos críticos
1) Abrir PDF grande (100+ páginas), navegar, zoom, volver a home.
2) Buscar por nombre y contenido; filtrar por carpeta; abrir resultado.
3) Añadir/remover favorito; verificar en lista y en lector.
4) Anotar (resaltar + nota), guardar, reabrir y persistencia.
5) Eliminar archivo desde app; validar que desaparece de recientes/favoritos.
6) Modo offline: abrir PDF cacheado, registrar progreso, re-sync al volver online.

## Fixtures
- PDFs: pequeño (5p), mediano (50p), grande (300p), protegido con password, con bookmarks.
- Datos: recientes con timestamps, favoritos, anotaciones de ejemplo.

## Herramientas
- Android: Compose UI Test + Hilt/Koin, MockWebServer si aplica.
- Web: Playwright con storage state; lighthouse para regresiones.
- Desktop: Playwright/Tauri driver; mocks de file system en tmp.

## Salidas
- Capturas de pantalla, vídeos de flows, reportes HTML de tests.
- Gate: no release si flujos 1-6 fallan.
