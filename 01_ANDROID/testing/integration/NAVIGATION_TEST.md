## Template: Navigation integration test

**Objetivo**: Validar rutas seguras y argumentos serializados.

### Setup
```kotlin
@RunWith(AndroidJUnit4::class)
class NavigationTest {
  @get:Rule val compose = createAndroidComposeRule<MainActivity>()
  // usa navigation-testing artifact
}
```

### Pruebas
- Home → Reader con `navController.assertCurrentRouteName("reader/{docId}")`.
- Verifica restauración tras rotación (usa `compose.activityRule.scenario.recreate()`).
