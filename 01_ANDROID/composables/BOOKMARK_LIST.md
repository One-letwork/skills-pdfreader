## BookmarkList Composable

**Propósito**: Listar marcadores con navegación rápida y eliminación.

### Firma
```kotlin
@Composable
fun BookmarkList(
  bookmarks: Set<Int>,
  onClick: (Int) -> Unit,
  onDelete: (Int) -> Unit
)
```

### Claves
- `LazyColumn` con `key = { it }`.
- `IconButton(Icons.Delete)` para quitar.
- Soporta empty state con `Text("Sin marcadores")`.

### Cross‑platform
- Web: lista simple en React/Next.js.
- Desktop: Compose MPP `LazyColumn`.
