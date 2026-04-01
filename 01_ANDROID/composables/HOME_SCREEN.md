## HomeScreen Composable

**Propósito**: Mostrar recientes, favoritos y búsqueda con selección múltiple.

### Firma
```kotlin
@Composable
fun HomeScreen(
  state: HomeUiState,
  onQueryChange: (String) -> Unit,
  onOpen: (PdfItem) -> Unit,
  onFavorite: (String) -> Unit,
  onDeleteSelected: () -> Unit,
  onToggleSelect: (String) -> Unit
)
```

### Claves de implementación
- `Scaffold` + `TopAppBar` con `TextField` para búsqueda.
- `LazyColumn` para recientes y favoritos con `items(state.recent, key=id)`.
- `PullRefresh` para `refresh()`.
- Muestra `Checkbox` si `selection` no está vacío.
- Snackbars con `SnackbarHostState`.

### Cross‑platform
- Web (Next.js): reutilizar componentes con Chakra/Material UI.
- Desktop (Tauri + Compose Multiplatform): misma firma con `LazyColumn`.
