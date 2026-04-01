# Project Bootstrap Templates

## Android
- Init: `./gradlew wrapper --gradle-version 8.7`, Kotlin 2.3.10, Compose BOM 2026.02.01.
- DI: Koin modules de `01_ANDROID/code/KOIN_DI.md`.
- Imports: copiar `DATABASE_SCHEMA.md`, `NAVIGATION.md`, `PDFJS_INTEGRATION.md`, `RESOURCE_STRUCTURE.md`, `STRINGS_CATALOG.md`.
- Run: `./gradlew :app:assembleDebug`.
- Env: `local.properties` con `sdk.dir`.

## Web (Next.js + TS)
- Init: `pnpm dlx create-next-app@latest --typescript --eslint --tailwind --app`.
- Instalar: `pnpm add pdfjs-dist dexie zustand jotai @tanstack/react-query`.
- Copiar contratos de API y models desde `02_WEB/patterns/*.md`.
- Scripts: `"lint"`, `"test"`, `"build"`, `"preview"`.
- Env: `.env.local` con `NEXT_PUBLIC_API_URL`, `SENTRY_DSN`.

## Desktop (Tauri + React)
- Init: `pnpm create tauri-app@latest`.
- Instalar: `pnpm add @tauri-apps/api zustand react-query pdfjs-dist`.
- Rust crates: `sqlx`, `serde`, `tauri-plugin-store`.
- Commands: ver `03_DESKTOP/patterns/IPC_COMMUNICATION.md`, `RESOURCE_MANAGEMENT.md`.
- Env: `.env` con rutas de base y toggles offline.

## Version pinning
- Android: `libs.versions.toml` centralizado; bloquear mayor updates en CI.
- Web/Desktop: usar `pnpm-lock.yaml` comprometido y Renovate con rangos `~`.
