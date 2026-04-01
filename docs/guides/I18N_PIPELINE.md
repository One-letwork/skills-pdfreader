# I18n Pipeline

- Catálogo base: usar `01_ANDROID/resources/STRINGS_CATALOG.md` como fuente canónica (1,094 strings).
- Formatos:
  - Android: `strings.xml` generados desde catálogo.
  - Web/Desktop: JSON por locale (`en.json`, `es.json`) alineados a las claves de Android.
- Tooling: script de sync que exporta CSV/JSON y rehidrata Android/Web/Desktop.
- Proceso:
  1) Añadir clave en catálogo → run sync → generar archivos por plataforma.
  2) Validar placeholders y plurales.
  3) QA lingüístico en escenarios críticos (abrir PDF, buscar, anotar).
- Fallback: `en` como default; marcar faltantes en build.
- RTL: probar layout en Web y Android con `android:supportsRtl="true"`.
