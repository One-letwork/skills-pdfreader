## Template: Repository tests

**Objetivo**: Validar persistencia Room + DataStore.

### Setup
```kotlin
@RunWith(AndroidJUnit4::class)
class BookmarkRepositoryTest {
  private val db = Room.inMemoryDatabaseBuilder(
    context, AppDatabase::class.java
  ).allowMainThreadQueries().build()
  private val repo = BookmarkRepository(db.bookmarkDao())
}
```

### Pruebas clave
- Insertar y leer bookmark.
- `deleteByDocId` elimina todos los de un documento.
- Migraciones: usar `MigrationTestHelper` v4→v7.
