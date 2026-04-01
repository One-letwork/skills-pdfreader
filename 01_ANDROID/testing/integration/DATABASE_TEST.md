## Template: Database integration test

**Objetivo**: Validar migraciones y relaciones.

### Setup
```kotlin
@RunWith(AndroidJUnit4::class)
class MigrationTest {
  @get:Rule val helper = MigrationTestHelper(
    InstrumentationRegistry.getInstrumentation(),
    AppDatabase::class.java.canonicalName,
    FrameworkSQLiteOpenHelperFactory()
  )
}
```

### Pruebas
- Cargar schema v4, aplicar migraciones a v7 y verificar tablas.
- Insertar bookmarks y annotations y leerlos con DAOs reales.
