## PdfPageViewer Composable

**Propósito**: Vista de página PDF en Compose usando WebView puenteado.

### Firma
```kotlin
@Composable
fun PdfPageViewer(
  page: Int,
  zoom: Float,
  onReady: (Int) -> Unit,
  onError: (Throwable) -> Unit
)
```

### Claves
- `AndroidView` con WebView `setInitialScale((zoom*100).toInt())`.
- Maneja `onSizeChanged` para recalcular scale.
- Recibe `pageRendered(pageCount)` desde JS y llama `onReady`.

### Cross‑platform
- Web: componente React con `pdfjsLib.getDocument`.
- Desktop: Tauri WebView y `invoke("render_page")`.
