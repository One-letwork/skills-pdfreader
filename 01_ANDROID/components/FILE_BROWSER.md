# Android - File Browser Component

## Overview

El componente File Browser proporciona navegación, búsqueda y gestión de archivos PDF con soporte para ordenamiento, filtrado y operaciones de batch (eliminación múltiple, selección).

## Architecture

```
FileBrowserFragment
    ├── FileAdapter (RecyclerView)
    ├── SearchView
    ├── FileViewModel
    └── FileRepository
```

## Fragment Implementation

```kotlin
// presentation/screens/filebrowser/FileBrowserFragment.kt
import androidx.fragment.app.Fragment
import androidx.fragment.app.viewModels
import androidx.lifecycle.lifecycleScope
import androidx.recyclerview.widget.LinearLayoutManager
import androidx.recyclerview.widget.GridLayoutManager
import android.os.Bundle
import android.view.LayoutInflater
import android.view.View
import android.view.ViewGroup
import kotlinx.coroutines.launch
import com.example.pdfreaderpro.databinding.FragmentFileBrowserBinding

class FileBrowserFragment : Fragment() {
    
    private var _binding: FragmentFileBrowserBinding? = null
    private val binding get() = _binding!!
    
    private val viewModel: FileViewModel by viewModels()
    private lateinit var fileAdapter: FileAdapter
    private var isGridView = false
    
    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?
    ): View {
        _binding = FragmentFileBrowserBinding.inflate(inflater, container, false)
        return binding.root
    }
    
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        
        setupRecyclerView()
        setupSearchListener()
        setupSortMenu()
        setupViewToggle()
        observeUiState()
        setupFabListener()
    }
    
    private fun setupRecyclerView() {
        fileAdapter = FileAdapter(
            onFileClicked = { file ->
                navigateToPdfViewer(file)
            },
            onFileLongClicked = { file ->
                toggleFileSelection(file)
            },
            onDeleteClicked = { file ->
                showDeleteConfirmation(file)
            },
            onFavoriteClicked = { file ->
                viewModel.toggleFavorite(file)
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
                override fun onQueryTextSubmit(query: String?): Boolean {
                    viewModel.searchFiles(query ?: "")
                    return true
                }
                
                override fun onQueryTextChange(newText: String?): Boolean {
                    viewModel.searchFiles(newText ?: "")
                    return true
                }
            }
        )
    }
    
    private fun setupSortMenu() {
        binding.btnSort.setOnClickListener {
            showSortDialog()
        }
    }
    
    private fun showSortDialog() {
        MaterialAlertDialogBuilder(requireContext())
            .setTitle("Sort by")
            .setSingleChoiceItems(
                arrayOf("Name", "Date", "Size"),
                viewModel.currentSort.value.ordinal
            ) { dialog, which ->
                val sortBy = when (which) {
                    0 -> SortBy.NAME
                    1 -> SortBy.DATE
                    2 -> SortBy.SIZE
                    else -> SortBy.NAME
                }
                viewModel.setSortOrder(sortBy)
                dialog.dismiss()
            }
            .show()
    }
    
    private fun setupViewToggle() {
        binding.btnToggleView.setOnClickListener {
            isGridView = !isGridView
            val layoutManager = if (isGridView) {
                GridLayoutManager(context, 2)
            } else {
                LinearLayoutManager(context)
            }
            binding.rvFiles.layoutManager = layoutManager
        }
    }
    
    private fun toggleFileSelection(file: PdfFile) {
        viewModel.toggleSelection(file)
    }
    
    private fun showDeleteConfirmation(file: PdfFile) {
        MaterialAlertDialogBuilder(requireContext())
            .setTitle("Delete File?")
            .setMessage("${file.name} will be permanently deleted")
            .setPositiveButton("Delete") { _, _ ->
                viewModel.deleteFile(file)
            }
            .setNegativeButton("Cancel", null)
            .show()
    }
    
    private fun observeUiState() {
        viewLifecycleOwner.lifecycleScope.launch {
            viewModel.uiState.collect { state ->
                fileAdapter.submitList(state.files)
                binding.progressBar.visibility = if (state.isLoading) View.VISIBLE else View.GONE
                
                if (state.error != null) {
                    Snackbar.make(binding.root, state.error, Snackbar.LENGTH_SHORT).show()
                }
                
                updateSelectionBar(state.selectedFiles.size)
            }
        }
    }
    
    private fun updateSelectionBar(count: Int) {
        if (count > 0) {
            binding.selectionBar.visibility = View.VISIBLE
            binding.tvSelectionCount.text = "$count selected"
            binding.btnDeleteSelected.setOnClickListener {
                viewModel.deleteSelected()
            }
        } else {
            binding.selectionBar.visibility = View.GONE
        }
    }
    
    private fun setupFabListener() {
        binding.fabUpload.setOnClickListener {
            startFilePicker()
        }
    }
    
    private fun startFilePicker() {
        val intent = Intent(Intent.ACTION_GET_CONTENT).apply {
            type = "application/pdf"
        }
        startActivityForResult(intent, PICK_PDF_REQUEST)
    }
    
    override fun onActivityResult(
        requestCode: Int,
        resultCode: Int,
        data: Intent?
    ) {
        super.onActivityResult(requestCode, resultCode, data)
        
        if (requestCode == PICK_PDF_REQUEST && resultCode == Activity.RESULT_OK) {
            val uri = data?.data
            if (uri != null) {
                viewModel.uploadFile(uri)
            }
        }
    }
    
    private fun navigateToPdfViewer(file: PdfFile) {
        val bundle = Bundle().apply {
            putString("file_id", file.id)
        }
        findNavController().navigate(R.id.action_files_to_viewer, bundle)
    }
    
    override fun onDestroyView() {
        super.onDestroyView()
        _binding = null
    }
    
    companion object {
        private const val PICK_PDF_REQUEST = 1001
    }
}
```

## FileAdapter

```kotlin
// presentation/screens/filebrowser/FileAdapter.kt
import androidx.recyclerview.widget.DiffUtil
import androidx.recyclerview.widget.ListAdapter
import androidx.recyclerview.widget.RecyclerView
import com.example.pdfreaderpro.databinding.ItemFileBinding

class FileAdapter(
    private val onFileClicked: (PdfFile) -> Unit,
    private val onFileLongClicked: (PdfFile) -> Unit,
    private val onDeleteClicked: (PdfFile) -> Unit,
    private val onFavoriteClicked: (PdfFile) -> Unit,
) : ListAdapter<PdfFile, FileAdapter.FileViewHolder>(FileDiffCallback()) {
    
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): FileViewHolder {
        val binding = ItemFileBinding.inflate(
            LayoutInflater.from(parent.context),
            parent,
            false
        )
        return FileViewHolder(binding)
    }
    
    override fun onBindViewHolder(holder: FileViewHolder, position: Int) {
        val file = getItem(position)
        holder.bind(file)
    }
    
    inner class FileViewHolder(private val binding: ItemFileBinding) :
        RecyclerView.ViewHolder(binding.root) {
        
        fun bind(file: PdfFile) {
            binding.apply {
                tvFileName.text = file.name
                tvFileSize.text = formatFileSize(file.size)
                tvPageCount.text = "${file.pages} pages"
                
                ivFavorite.setImageResource(
                    if (file.isFavorite) R.drawable.ic_favorite_filled
                    else R.drawable.ic_favorite_outline
                )
                
                root.setOnClickListener {
                    onFileClicked(file)
                }
                
                root.setOnLongClickListener {
                    onFileLongClicked(file)
                    true
                }
                
                ivFavorite.setOnClickListener {
                    onFavoriteClicked(file)
                }
                
                ivDelete.setOnClickListener {
                    onDeleteClicked(file)
                }
            }
        }
        
        private fun formatFileSize(bytes: Long): String {
            return when {
                bytes < 1024 -> "$bytes B"
                bytes < 1024 * 1024 -> "${bytes / 1024} KB"
                else -> "${bytes / (1024 * 1024)} MB"
            }
        }
    }
}

class FileDiffCallback : DiffUtil.ItemCallback<PdfFile>() {
    override fun areItemsTheSame(old: PdfFile, new: PdfFile) = old.id == new.id
    override fun areContentsTheSame(old: PdfFile, new: PdfFile) = old == new
}
```

## ViewModel with Selection

```kotlin
// presentation/screens/filebrowser/FileViewModel.kt
data class FileBrowserUiState(
    val files: List<PdfFile> = emptyList(),
    val selectedFiles: Set<String> = emptySet(),
    val isLoading: Boolean = false,
    val error: String? = null,
    val sortBy: SortBy = SortBy.DATE,
)

enum class SortBy {
    NAME, DATE, SIZE
}

class FileViewModel(
    private val fileRepository: FileRepository,
) : BaseViewModel() {
    
    private val _uiState = MutableStateFlow(FileBrowserUiState())
    val uiState: StateFlow<FileBrowserUiState> = _uiState.asStateFlow()
    
    val currentSort = MutableStateFlow(SortBy.DATE)
    
    init {
        loadFiles()
    }
    
    fun loadFiles() {
        viewModelScope.launch {
            try {
                _uiState.value = _uiState.value.copy(isLoading = true)
                val files = fileRepository.getAllFiles()
                _uiState.value = _uiState.value.copy(
                    files = files,
                    isLoading = false
                )
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(
                    isLoading = false,
                    error = e.message
                )
            }
        }
    }
    
    fun searchFiles(query: String) {
        viewModelScope.launch {
            if (query.isEmpty()) {
                loadFiles()
            } else {
                val results = fileRepository.searchFiles(query)
                _uiState.value = _uiState.value.copy(files = results)
            }
        }
    }
    
    fun setSortOrder(sortBy: SortBy) {
        currentSort.value = sortBy
        val sorted = when (sortBy) {
            SortBy.NAME -> _uiState.value.files.sortedBy { it.name }
            SortBy.DATE -> _uiState.value.files.sortedByDescending { it.createdAt }
            SortBy.SIZE -> _uiState.value.files.sortedByDescending { it.size }
        }
        _uiState.value = _uiState.value.copy(files = sorted)
    }
    
    fun toggleSelection(file: PdfFile) {
        val selected = _uiState.value.selectedFiles.toMutableSet()
        if (file.id in selected) {
            selected.remove(file.id)
        } else {
            selected.add(file.id)
        }
        _uiState.value = _uiState.value.copy(selectedFiles = selected)
    }
    
    fun toggleFavorite(file: PdfFile) {
        viewModelScope.launch {
            try {
                fileRepository.updateFile(file.copy(isFavorite = !file.isFavorite))
                loadFiles()
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(error = e.message)
            }
        }
    }
    
    fun deleteFile(file: PdfFile) {
        viewModelScope.launch {
            try {
                fileRepository.deleteFile(file.id)
                loadFiles()
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(error = e.message)
            }
        }
    }
    
    fun deleteSelected() {
        viewModelScope.launch {
            try {
                _uiState.value.selectedFiles.forEach { id ->
                    fileRepository.deleteFile(id)
                }
                _uiState.value = _uiState.value.copy(selectedFiles = emptySet())
                loadFiles()
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(error = e.message)
            }
        }
    }
    
    fun uploadFile(uri: Uri) {
        viewModelScope.launch {
            try {
                fileRepository.importFile(uri)
                loadFiles()
            } catch (e: Exception) {
                _uiState.value = _uiState.value.copy(error = e.message)
            }
        }
    }
}
```

## Related

- ARCHITECTURE.md - Complete architecture
- components/PDF_VIEWER.md - PDF viewer component
- patterns/MVVM_IMPLEMENTATION.md - ViewModel patterns
