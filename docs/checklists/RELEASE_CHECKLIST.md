# Release Checklist (Android/Web/Desktop)

## Pre-release
- Versioning: semver, bump en app/build.gradle, package.json, tauri.conf.json.
- Changelog actualizado.
- Licencias de terceros revisadas.

## Android
- `./gradlew lint detekt test assembleRelease`.
- Baseline Profiles actualizadas; shrink/obfuscate activado.
- Signing con keystore y passwords en secrets.
- Play integrity: asset delivery listo.

## Web
- `pnpm lint && pnpm test && pnpm build`.
- Env `NODE_ENV=production`, Sentry DSN configurado.
- Lighthouse ≥ 80 en FCP, TTI.

## Desktop
- `pnpm build:tauri` en los 3 OS.
- Firma de binarios (AppImage/dmg/msi) con claves.
- Verificar permisos de fs y sandbox.

## Post-release
- Monitoreo: Crashlytics/Sentry dashboards vigilados 24-48h.
- Rollback plan documentado.
- Etiquetas git y artefactos guardados.

## Gate
- No publicar si tests rojos, coverage <70% o crash-free <99% en beta.
