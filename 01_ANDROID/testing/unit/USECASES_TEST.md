## Template: UseCase tests

**Objetivo**: Lógica pura de dominio.

### Setup
```kotlin
class SearchUseCaseTest {
  private val repo = mockk<SearchRepository>()
  private val sut = SearchUseCase(repo)
}
```

### Pruebas clave
- Filtra por query vacío (retorna lista completa).
- Aplica filtros (tipo PDF, tamaño, fecha).
- Controla errores y los propaga.
