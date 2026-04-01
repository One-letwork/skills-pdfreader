## SettingsScreen Composable

**Propósito**: Preferencias de tema, idioma, zoom y analytics opt‑in.

### Firma
```kotlin
@Composable
fun SettingsScreen(
  state: SettingsUiState,
  onThemeChange: (ThemeMode) -> Unit,
  onLanguageChange: (String) -> Unit,
  onAnalyticsToggle: (Boolean) -> Unit,
  onReset: () -> Unit
)
```

### Claves
- `LazyColumn` con `ListItem` para cada preferencia.
- `SegmentedButton` para `ThemeMode`.
- `Switch` para analytics.
- Botón “Restablecer” con `AlertDialog` de confirmación.

### Cross‑platform
- Web: reutilizar UI en Next.js con Radix/Material.
- Desktop: Compose MPP con mismo layout.
