# Android - MVVM Implementation

## Overview

Model-View-ViewModel (MVVM) es el patrón arquitectónico principal en PdfReaderPro Android. Separa la lógica de presentación de la lógica de negocio mediante ViewModels que proporcionan datos observables.

## Architecture Layers

```
View (Activity/Fragment)
    ↓ (Observa)
ViewModel (StateFlow)
    ↓ (Utiliza)
Repository (Data Abstraction)
    ↓
Data Sources (Room, API, Files)
```

## ViewModel Base Class

```kotlin
// presentation/base/BaseViewModel.kt
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow

abstract class BaseViewModel : ViewModel() {
    
    protected val _uiState = MutableStateFlow<UiState>(UiState.Idle)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()
    
    sealed class UiState {
        object Idle : UiState()
        object Loading : UiState()
        data class Success<T>(val data: T) : UiState()
        data class Error(val message: String, val exception: Throwable? = null) : UiState()
    }
    
    protected fun emitLoading() {
        _uiState.value = UiState.Loading
    }
    
    protected fun <T> emitSuccess(data: T) {
        _uiState.value = UiState.Success(data)
    }
    
    protected fun emitError(message: String, exception: Throwable? = null) {
        _uiState.value = UiState.Error(message, exception)
    }
}
```

## HomeViewModel Example

```kotlin
// presentation/screens/home/HomeViewModel.kt
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import com.example.pdfreaderpro.domain.model.PdfFile
import com.example.pdfreaderpro.domain.usecase.GetFilesUseCase
import com.example.pdfreaderpro.domain.usecase.DeleteFileUseCase
import com.example.pdfreaderpro.domain.usecase.SearchFilesUseCase

data class HomeUiState(
    val files: List<PdfFile> = emptyList(),
    val filteredFiles: List<PdfFile> = emptyList(),
    val isLoading: Boolean = false,
    val error: String? = null,
    val searchQuery: String = "",
    val selectedFile: PdfFile? = null,
)

class HomeViewModel(
    private val getFilesUseCase: GetFilesUseCase,
    private val deleteFileUseCase: DeleteFileUseCase,
    private val searchFilesUseCase: SearchFilesUseCase,
) : BaseViewModel() {
    
    private val _uiState = MutableStateFlow(HomeUiState())
    val uiState: StateFlow<HomeUiState> = _uiState.asStateFlow()
    
    init {
        loadFiles()
    }
    
    fun loadFiles() {
        viewModelScope.launch {
            try {
                emitLoading()
                val files = getFilesUseCase()
                _uiState.value = _uiState.value.copy(
                    files = files,
                    filteredFiles = files,
                    isLoading = false,
                    error = null
                )
            } catch (e: Exception) {
                emitError(e.message ?: "Unknown error", e)
                _uiState.value = _uiState.value.copy(
                    isLoading = false,
                    error = e.message
                )
            }
        }
    }
    
    fun searchFiles(query: String) {
        _uiState.value = _uiState.value.copy(searchQuery = query)
        viewModelScope.launch {
            val results = searchFilesUseCase(query)
            _uiState.value = _uiState.value.copy(filteredFiles = results)
        }
    }
    
    fun deleteFile(file: PdfFile) {
        viewModelScope.launch {
            try {
                deleteFileUseCase(file)
                _uiState.value = _uiState.value.copy(
                    files = _uiState.value.files.filter { it.id != file.id }
                )
                loadFiles()
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(error = e.message)
            }
        }
    }
    
    fun selectFile(file: PdfFile) {
        _uiState.value = _uiState.value.copy(selectedFile = file)
    }
    
    fun clearError() {
        _uiState.value = _uiState.value.copy(error = null)
    }
}
```

## Fragment Implementation

```kotlin
// presentation/screens/home/HomeScreen.kt
import androidx.fragment.app.Fragment
import androidx.fragment.app.viewModels
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import kotlinx.coroutines.launch
import com.example.pdfreaderpro.databinding.FragmentHomeBinding
import com.example.pdfreaderpro.presentation.screens.home.adapter.FileAdapter

class HomeFragment : Fragment() {
    
    private var _binding: FragmentHomeBinding? = null
    private val binding get() = _binding!!
    
    private val viewModel: HomeViewModel by viewModels()
    private lateinit var fileAdapter: FileAdapter
    
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentHomeBinding.inflate(inflater, container, false)
        return binding.root
    }
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        
        setupRecyclerView()
        setupSearchListener()
        observeUiState()
        setupFabListener()
    }
    
    private fun setupRecyclerView() {
        fileAdapter = FileAdapter(
            onFileClicked = { file ->
                viewModel.selectFile(file)
                navigateToPdfViewer(file)
            },
            onDeleteClicked = { file ->
                viewModel.deleteFile(file)
            }
        )
        
        binding.rvFiles.apply {
            layoutManager = LinearLayoutManager(context)
            adapter = fileAdapter
        }
    }
    
    private fun setupSearchListener() {
        binding.searchView.setOnQueryTextListener(
            object : SearchView.OnQueryTextListener {
                override fun onQueryTextSubmit(query: String?): Boolean = true
                
                override fun onQueryTextChange(newText: String?): Boolean {
                    viewModel.searchFiles(newText ?: "")
                    return true
                }
            }
        )
    }
    
    private fun observeUiState() {
        viewLifecycleOwner.lifecycleScope.launch {
            viewModel.uiState.collect { state ->
                when {
                    state.isLoading -> binding.progressBar.visibility = View.VISIBLE
                    state.error != null -> {
                        binding.progressBar.visibility = View.GONE
                        showError(state.error)
                    }
                    else -> {
                        binding.progressBar.visibility = View.GONE
                        fileAdapter.submitList(state.filteredFiles)
                    }
                }
            }
        }
    }
    
    private fun setupFabListener() {
        binding.fabUpload.setOnClickListener {
            startFilePicker()
        }
    }
    
    private fun navigateToPdfViewer(file: PdfFile) {
        val bundle = Bundle().apply {
            putString("file_id", file.id)
        }
        findNavController().navigate(R.id.action_home_to_viewer, bundle)
    }
    
    private fun showError(message: String) {
        Snackbar.make(binding.root, message, Snackbar.LENGTH_SHORT).show()
    }
    
    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
}
```

## Event Handling Pattern

```kotlin
// presentation/base/Event.kt
open class Event<out T>(private val content: T) {
    var hasBeenHandled = false
        private set
    
    fun getContentIfNotHandled(): T? =
        if (hasBeenHandled) {
            null
        } else {
            hasBeenHandled = true
            content
        }
    
    fun peekContent(): T = content
}

// presentation/base/UiEvent.kt
sealed class UiEvent {
    data class ShowMessage(val message: String) : UiEvent()
    data class Navigate(val screen: String) : UiEvent()
    object OpenFileDialog : UiEvent()
    object CloseDialog : UiEvent()
}
```

## ViewModel with Events

```kotlin
// presentation/screens/viewer/PdfViewerViewModel.kt
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.asSharedFlow

class PdfViewerViewModel(
    private val pdfRepository: PdfRepository,
) : BaseViewModel() {
    
    private val _uiEvents = MutableSharedFlow<UiEvent>()
    val uiEvents = _uiEvents.asSharedFlow()
    
    private val _viewerState = MutableStateFlow<ViewerState>(ViewerState.Idle)
    val viewerState: StateFlow<ViewerState> = _viewerState.asStateFlow()
    
    fun loadPdf(fileId: String) {
        viewModelScope.launch {
            try {
                _viewerState.value = ViewerState.Loading
                val pdf = pdfRepository.getPdf(fileId)
                _viewerState.value = ViewerState.Success(pdf)
            } catch (e: Exception) {
                _viewerState.value = ViewerState.Error(e.message ?: "Unknown error")
                _uiEvents.emit(UiEvent.ShowMessage(e.message ?: "Failed to load PDF"))
            }
        }
    }
    
    fun goToPage(page: Int) {
        viewModelScope.launch {
            try {
                pdfRepository.updateProgress(pageNumber = page)
                _uiEvents.emit(UiEvent.ShowMessage("Navigated to page $page"))
            } catch (e: Exception) {
                _uiEvents.emit(UiEvent.ShowMessage("Navigation failed"))
            }
        }
    }
    
    sealed class ViewerState {
        object Idle : ViewerState()
        object Loading : ViewerState()
        data class Success(val pdf: PdfFile) : ViewerState()
        data class Error(val message: String) : ViewerState()
    }
}
```

## Fragment Observing Events

```kotlin
// presentation/screens/viewer/PdfViewerFragment.kt
class PdfViewerFragment : Fragment() {
    
    private val viewModel: PdfViewerViewModel by viewModels()
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        
        observeEvents()
        observeState()
    }
    
    private fun observeEvents() {
        viewLifecycleOwner.lifecycleScope.launch {
            viewModel.uiEvents.collect { event ->
                when (event) {
                    is UiEvent.ShowMessage -> {
                        Snackbar.make(requireView(), event.message, Snackbar.LENGTH_SHORT).show()
                    }
                    is UiEvent.Navigate -> {
                        // Handle navigation
                    }
                    is UiEvent.OpenFileDialog -> {
                        // Open dialog
                    }
                    is UiEvent.CloseDialog -> {
                        // Close dialog
                    }
                }
            }
        }
    }
    
    private fun observeState() {
        viewLifecycleOwner.lifecycleScope.launch {
            viewModel.viewerState.collect { state ->
                when (state) {
                    is PdfViewerViewModel.ViewerState.Loading -> showLoading()
                    is PdfViewerViewModel.ViewerState.Success -> showPdf(state.pdf)
                    is PdfViewerViewModel.ViewerState.Error -> showError(state.message)
                    else -> {}
                }
            }
        }
    }
}
```

## ViewModel Factory

```kotlin
// di/ViewModelFactory.kt
class ViewModelFactory(
    private val getFilesUseCase: GetFilesUseCase,
    private val deleteFileUseCase: DeleteFileUseCase,
    private val searchFilesUseCase: SearchFilesUseCase,
) : ViewModelProvider.Factory {
    
    @Suppress("UNCHECKED_CAST")
    override fun <T : ViewModel> create(modelClass: Class<T>): T {
        return when (modelClass) {
            HomeViewModel::class.java -> HomeViewModel(
                getFilesUseCase,
                deleteFileUseCase,
                searchFilesUseCase
            )
            else -> throw IllegalArgumentException("Unknown ViewModel class")
        } as T
    }
}
```

## Testing ViewModels

```kotlin
// tests/presentation/HomeViewModelTest.kt
import androidx.arch.core.executor.testing.InstantTaskExecutorRule
import kotlinx.coroutines.test.runTest
import org.junit.Rule
import org.junit.Test

class HomeViewModelTest {
    
    @get:Rule
    val instantTaskExecutorRule = InstantTaskExecutorRule()
    
    @Test
    fun loadFiles_emitsSuccess() = runTest {
        val mockFiles = listOf(
            PdfFile("1", "test.pdf", 1024, 10)
        )
        val useCase = mockk<GetFilesUseCase> {
            coEvery { invoke() } returns mockFiles
        }
        
        val viewModel = HomeViewModel(useCase, mockk(), mockk())
        
        assertEquals(
            HomeUiState(
                files = mockFiles,
                filteredFiles = mockFiles
            ),
            viewModel.uiState.value
        )
    }
}
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/REPOSITORY_PATTERN.md - Data abstraction
- patterns/REACTIVE_PROGRAMMING.md - Coroutines and Flow
