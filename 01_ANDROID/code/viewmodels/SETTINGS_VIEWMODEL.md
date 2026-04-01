## SettingsViewModel (implementación completa)

Responsabilidad: gestionar preferencias (tema, idioma, rotación, zoom por defecto, opt‑in de analytics). Usa `StateFlow<SettingsUiState>` con DataStore.

### Estado
```kotlin
data class SettingsUiState(
    val theme: ThemeMode = ThemeMode.SYSTEM,
    val language: String = "system",
    val autoRotate: Boolean = true,
    val defaultZoom: Float = 1.0f,
    val analyticsEnabled: Boolean = true,
    val saving: Boolean = false,
    val error: UiError? = null
)
```

### Dependencias
- `SettingsRepository`: lectura/escritura en DataStore.
- `Analytics`: respeta opt‑in antes de enviar eventos.
- `DispatcherProvider`: IO para persistir.

### Código completo
```kotlin
package com.rejowan.pdfreaderpro.presentation.settings

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import com.rejowan.pdfreaderpro.domain.model.ThemeMode
import com.rejowan.pdfreaderpro.domain.repository.AnalyticsRepository
import com.rejowan.pdfreaderpro.domain.repository.SettingsRepository
import com.rejowan.pdfreaderpro.util.DispatcherProvider
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import timber.log.Timber

class SettingsViewModel(
    private val settingsRepository: SettingsRepository,
    private val analyticsRepository: AnalyticsRepository,
    private val dispatchers: DispatcherProvider
) : ViewModel() {

    private val _uiState = MutableStateFlow(SettingsUiState())
    val uiState: StateFlow<SettingsUiState> = _uiState.asStateFlow()

    init {
        observeSettings()
    }

    private fun observeSettings() {
        viewModelScope.launch(dispatchers.io) {
            settingsRepository.settings().collect { prefs ->
                _uiState.value = _uiState.value.copy(
                    theme = prefs.theme,
                    language = prefs.language,
                    autoRotate = prefs.autoRotate,
                    defaultZoom = prefs.defaultZoom,
                    analyticsEnabled = prefs.analyticsEnabled,
                    saving = false,
                    error = null
                )
            }
        }
    }

    fun updateTheme(mode: ThemeMode) = persist { settingsRepository.setTheme(mode) }
    fun updateLanguage(lang: String) = persist { settingsRepository.setLanguage(lang) }
    fun setAutoRotate(enabled: Boolean) = persist { settingsRepository.setAutoRotate(enabled) }
    fun setDefaultZoom(zoom: Float) = persist { settingsRepository.setDefaultZoom(zoom) }

    fun toggleAnalytics(enabled: Boolean) = persist {
        settingsRepository.setAnalytics(enabled)
        if (!enabled) analyticsRepository.clearUserId()
    }

    fun resetDefaults() = persist { settingsRepository.resetDefaults() }

    private fun persist(block: suspend () -> Unit) {
        viewModelScope.launch(dispatchers.io) {
            _uiState.value = _uiState.value.copy(saving = true, error = null)
            try {
                block()
            } catch (e: Exception) {
                Timber.e(e, "Settings update failed")
                _uiState.value = _uiState.value.copy(error = UiError(e.message ?: "Settings error"))
            } finally {
                _uiState.value = _uiState.value.copy(saving = false)
            }
        }
    }
}
```

### Cross‑platform equivalentes
- Web: `localStorage` o `IndexedDB` + Context/Zustand; respetar opt‑in de analytics antes de enviar eventos.
- Desktop: `tauri-plugin-store` para persistir preferencias y reenviar cambios a frontend React. 
