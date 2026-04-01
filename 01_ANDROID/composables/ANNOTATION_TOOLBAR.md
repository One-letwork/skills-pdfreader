## AnnotationToolbar Composable

**Propósito**: Barra de acciones para anotar (texto, resaltado, dibujo).

### Firma
```kotlin
@Composable
fun AnnotationToolbar(
  onHighlight: () -> Unit,
  onNote: () -> Unit,
  onDraw: () -> Unit,
  onUndo: () -> Unit
)
```

### Claves
- `Row` con `IconToggleButton` para modo actual.
- Usa `AnimatedVisibility` para mostrar/ocultar según panel.
- Integra con `ReaderViewModel.addAnnotation`.

### Cross‑platform
- Web: toolbar React con hotkeys (`h`, `n`, `d`).
- Desktop: Compose MPP `Row` + shortcuts.
