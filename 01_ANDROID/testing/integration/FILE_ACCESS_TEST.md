## Template: File access integration test

**Objetivo**: Validar permisos y lectura de archivos con SAF/MediaStore.

### Setup
```kotlin
class FileAccessTest {
  @get:Rule val compose = createAndroidComposeRule<MainActivity>()
}
```

### Pruebas
- Simular permiso denegado → mostrar diálogo y no crashear.
- Permiso otorgado → lista PDFs y abre documento de muestra.
