## SearchBar Composable

**Propósito**: Entrada de texto con debounce y acciones de limpiar/filtrar.

### Firma
```kotlin
@Composable
fun SearchBar(
  query: String,
  onQueryChange: (String) -> Unit,
  onClear: () -> Unit,
  onFilter: () -> Unit
)
```

### Claves
- `OutlinedTextField` con `leadingIcon = Icons.Search`.
- `LaunchedEffect(query)` + `snapshotFlow { query }` + `debounce(300)` para notificar.
- Botón de limpiar visible si `query.isNotEmpty()`.

### Cross‑platform
- Web: usar `useDeferredValue` en React.
- Desktop: Compose MPP con mismos eventos.
