# SettingsViewModel Test - Complete Implementation

Pruebas de flujo para actualización de preferencias y manejo de opt‑in de analytics.

```kotlin
package com.example.pdfreader.viewmodel

import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import app.cash.turbine.test
import com.example.pdfreader.data.repository.AnalyticsRepository
import com.example.pdfreader.data.repository.SettingsRepository
import com.example.pdfreader.domain.ThemeMode
import com.example.pdfreader.presentation.settings.SettingsUiState
import com.example.pdfreader.presentation.settings.SettingsViewModel
import com.example.pdfreader.util.DispatcherProvider
import com.google.common.truth.Truth.assertThat
import io.mockk.coEvery
import io.mockk.coVerify
import io.mockk.every
import io.mockk.mockk
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.test.StandardTestDispatcher
import kotlinx.coroutines.test.TestScope
import kotlinx.coroutines.test.runTest
import org.junit.Rule
import org.junit.Test

@OptIn(ExperimentalCoroutinesApi::class)
class SettingsViewModelTest {

    @get:Rule val instant = InstantTaskExecutorRule()

    private val dispatcher = StandardTestDispatcher()
    private val scope = TestScope(dispatcher)

    private val settingsRepo = mockk<SettingsRepository>()
    private val analyticsRepo = mockk<AnalyticsRepository>(relaxed = true)
    private val dispatchers = object : DispatcherProvider {
        override val io = dispatcher
        override val main = dispatcher
        override val default = dispatcher
    }

    @Test
    fun `observes settings and updates state`() = scope.runTest {
        every { settingsRepo.settings() } returns flowOf(
            SettingsUiState(theme = ThemeMode.DARK)
        )

        val vm = SettingsViewModel(settingsRepo, analyticsRepo, dispatchers)

        vm.uiState.test {
            val state = awaitItem()
            assertThat(state.theme).isEqualTo(ThemeMode.DARK)
            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun `toggle analytics clears user id when disabled`() = scope.runTest {
        every { settingsRepo.settings() } returns flowOf(SettingsUiState())
        coEvery { settingsRepo.setAnalytics(false) } returns Unit

        val vm = SettingsViewModel(settingsRepo, analyticsRepo, dispatchers)

        vm.toggleAnalytics(false)

        coVerify { analyticsRepo.clearUserId() }
        coVerify { settingsRepo.setAnalytics(false) }
    }

    @Test
    fun `update theme persists and clears saving flag`() = scope.runTest {
        every { settingsRepo.settings() } returns flowOf(SettingsUiState())
        coEvery { settingsRepo.setTheme(ThemeMode.DARK) } returns Unit

        val vm = SettingsViewModel(settingsRepo, analyticsRepo, dispatchers)
        vm.updateTheme(ThemeMode.DARK)

        vm.uiState.test {
            val state = awaitItem()
            assertThat(state.saving).isFalse()
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```
