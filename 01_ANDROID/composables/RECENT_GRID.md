## RecentGrid Composable

**Propósito**: Vista de cuadrícula para recientes/favoritos con soporte de selección múltiple.

### Firma
```kotlin
@Composable
fun RecentGrid(
  items: List<PdfItem>,
  selection: Set<String>,
  onOpen: (PdfItem) -> Unit,
  onToggleSelect: (String) -> Unit
)
```

### Claves
- `LazyVerticalGrid(GridCells.Adaptive(minSize = 140.dp))`.
- Overlay de selección con `Checkbox`.
- Soporta `combinedClickable` para abrir vs seleccionar.

### Cross‑platform
- Web: CSS grid + checkbox overlay.
- Desktop: Compose MPP `LazyVerticalGrid`.
