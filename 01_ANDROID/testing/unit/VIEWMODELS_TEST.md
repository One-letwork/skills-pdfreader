## Template: ViewModel tests

**Objetivo**: Validar estados y efectos secundarios.

### Setup
```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class HomeViewModelTest {
  private val repo = mockk<PdfRepository>()
  private val dispatcher = StandardTestDispatcher()
  private lateinit var sut: HomeViewModel

  @Before fun setUp() {
    Dispatchers.setMain(dispatcher)
    every { repo.getRecent() } returns flowOf(listOf(item()))
    sut = HomeViewModel(repo, ...)
  }
}
```

### Pruebas clave
- `init` emite `isLoading=false` y datos.
- `onQueryChange` usa debounce (avanza `dispatcher.scheduler.advanceTimeBy(300)`).
- `deleteSelected` limpia selección tras éxito y emite snackbar.
