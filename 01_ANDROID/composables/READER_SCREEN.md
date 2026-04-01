## ReaderScreen Composable

**Propósito**: Contener WebView PDF.js, barra de acciones (zoom, páginas, modo noche) y panel de anotaciones.

### Firma
```kotlin
@Composable
fun ReaderScreen(
  state: ReaderUiState,
  onPageChange: (Int) -> Unit,
  onZoom: (Float) -> Unit,
  onToggleNight: () -> Unit,
  onToggleBookmark: (Int) -> Unit,
  onAddAnnotation: (Annotation) -> Unit
)
```

### Claves
- `AndroidView` host de WebView con `rememberWebView` y canal `postMessage`.
- `BottomAppBar` con slider de páginas y controles de zoom.
- `ModalBottomSheet` para anotaciones.
- Manejo de back con `BackHandler` para cerrar sheet antes de salir.

### Cross‑platform
- Web: componente React con `<iframe>` y `postMessage`.
- Desktop: Tauri WebView + Rust commands para anotaciones.
