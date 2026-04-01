# CI/CD Templates (Android/Web/Desktop)

## Android (GitHub Actions)
- Trigger: `push`, `pull_request`.
- Jobs: `lint` (`./gradlew lint ktlint detekt`), `test` (`./gradlew test`), `build` (`./gradlew assembleDebug`), `bundle` (`./gradlew bundleRelease` on tag).
- Matrix: sdk 34/35/36, Java 21.
- Cache: `~/.gradle/caches`, `~/.gradle/wrapper`.
- Artifacts: `app/build/outputs/apk/debug/*.apk`, `app/build/outputs/bundle/release/*.aab`.
- Secrets: `SIGNING_KEY`, `KEYSTORE_PASSWORD`, `ALIAS_PASSWORD`.

## Web (Next.js)
- Trigger: `push`, `pull_request`.
- Steps: `pnpm i --frozen-lockfile`, `pnpm lint`, `pnpm test`, `pnpm build`.
- Matrix: node 20/22.
- Cache: `~/.pnpm-store`, `.next/cache`.
- Artifacts: `.next/static`, `coverage/`.
- Env: `NEXT_PUBLIC_API_URL`, `SENTRY_DSN`.

## Desktop (Tauri)
- Trigger: `push`, `pull_request`, `tag`.
- Steps: `pnpm i`, `pnpm test`, `pnpm build:tauri`.
- Matrix: `os: [ubuntu-latest, windows-latest, macos-latest]`.
- Cache: `~/.cargo/registry`, `~/.pnpm-store`.
- Artifacts: `src-tauri/target/release/*.msi|*.dmg|*.AppImage`.
- Codesign: usar `TAURI_PRIVATE_KEY`, `TAURI_KEY_PASSWORD`.

## Quality gates
- Fail on: tests red, lint red, coverage < 70% (Android), < 60% (Web/Desktop) hasta subir a 80%.
- Optional jobs: `performance-bench` (baseline profiles, Lighthouse), `security` (Gradle dependencyCheck, npm audit --production).
