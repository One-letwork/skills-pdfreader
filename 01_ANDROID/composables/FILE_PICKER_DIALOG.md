## FilePickerDialog Composable

**Propósito**: Selección de archivos/carpetas con permisos.

### Firma
```kotlin
@Composable
fun FilePickerDialog(
  visible: Boolean,
  entries: List<FileEntry>,
  onSelect: (FileEntry) -> Unit,
  onDismiss: () -> Unit
)
```

### Claves
- `AlertDialog` con `LazyColumn`.
- Mostrar icono por tipo (folder/pdf).
- Indicar permiso faltante y botón “Otorgar”.

### Cross‑platform
- Web: usar File System Access API en modal.
- Desktop: Tauri `dialog::FileDialog` invocado desde UI.
