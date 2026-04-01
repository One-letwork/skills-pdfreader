## UI Test: HomeScreen

**Objetivo**: Verificar búsqueda, selección y eliminación.

### Setup
```kotlin
@RunWith(AndroidJUnit4::class)
class HomeScreenTest {
  @get:Rule val compose = createAndroidComposeRule<MainActivity>()
}
```

### Pruebas
- Escribir query y verificar filtrado.
- Long-press activa selección y muestra checkboxes.
- Botón eliminar borra ítems seleccionados y muestra snackbar.
