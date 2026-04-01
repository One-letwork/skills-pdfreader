## ErrorState Composable

**Propósito**: Mostrar errores consistentes con reintento.

### Firma
```kotlin
@Composable
fun ErrorState(
  message: String,
  onRetry: () -> Unit
)
```

### Claves
- `Column` centrada con ícono `Icons.Outlined.Error`.
- Botón primario “Reintentar”.
- Pensado para `UiError.FullScreen`.

### Cross‑platform
- Web: componente React reutilizable con los mismos props.
- Desktop: Compose MPP.
