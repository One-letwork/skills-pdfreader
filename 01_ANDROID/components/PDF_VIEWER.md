# Android PDF Viewer Component

## Overview

El componente PDF Viewer en PdfReaderPro es responsable de renderizar y mostrar archivos PDF en la pantalla del usuario. Utiliza Mozilla PDF.js mediante WebView para proporcionar una experiencia de lectura suave y responsiva.

## Architecture

```
ReaderScreen (Composable)
    ↓
PdfViewerComponent (Composable)
    ↓
WebView (Android)
    ↓
PDF.js Library
    ↓
PDF Rendering Engine
```

## Implementation

### Basic Component Structure

```kotlin
@Composable
fun PdfViewerComponent(
    pdfPath: String,
    currentPage: Int = 1,
    zoomLevel: Float = 1.0f,
    bookmarks: List<Bookmark> = emptyList(),
    onPageChange: (Int) -> Unit = {},
    onBookmarkClick: (Int) -> Unit = {},
    modifier: Modifier = Modifier
) {
    var webViewClient: PdfWebViewClient? = null
    
    AndroidView(
        factory = { context ->
            WebView(context).apply {
                webViewClient = PdfWebViewClient(
                    onPageLoaded = { totalPages ->
                        // Handle page load
                    }
                )
                settings.apply {
                    javaScriptEnabled = true
                    domStorageEnabled = true
                    mixedContentMode = WebSettings.MIXED_CONTENT_ALWAYS_ALLOW
                }
                
                // Load PDF.js viewer
                loadUrl("file:///android_asset/pdf.js/viewer.html?file=$pdfPath")
            }
        },
        modifier = modifier.fillMaxSize()
    )
}
```

### WebView Client for PDF Interception

```kotlin
class PdfWebViewClient(
    val onPageLoaded: (Int) -> Unit = {}
) : WebViewClient() {
    
    private val resourceLoaders = listOf(
        AssetResourceLoader(),
        FileResourceLoader(),
        ContentResourceLoader(),
        NetworkResourceLoader()
    )
    
    override fun shouldInterceptRequest(
        view: WebView?,
        request: WebResourceRequest
    ): WebResourceResponse? {
        return resourceLoaders
            .firstOrNull { it.canHandle(request.url) }
            ?.shouldInterceptRequest(request.url)
    }
    
    override fun onPageFinished(view: WebView?, url: String?) {
        super.onPageFinished(view, url)
        onPageLoaded(0)
    }
}
```

### Resource Loaders

```kotlin
interface ResourceLoader {
    fun canHandle(url: Uri): Boolean
    fun shouldInterceptRequest(url: Uri): WebResourceResponse?
}

class FileResourceLoader : ResourceLoader {
    override fun canHandle(url: Uri): Boolean {
        return url.scheme == "file" && url.path?.endsWith(".pdf") == true
    }
    
    override fun shouldInterceptRequest(url: Uri): WebResourceResponse? {
        return try {
            val file = File(url.path!!)
            val inputStream = file.inputStream()
            
            WebResourceResponse(
                "application/pdf",
                "UTF-8",
                inputStream
            )
        } catch (e: Exception) {
            null
        }
    }
}

class ContentResourceLoader : ResourceLoader {
    override fun canHandle(url: Uri): Boolean {
        return url.scheme == "content"
    }
    
    override fun shouldInterceptRequest(url: Uri): WebResourceResponse? {
        return try {
            val context = /* get context */
            val inputStream = context.contentResolver.openInputStream(url)
            
            WebResourceResponse(
                "application/pdf",
                "UTF-8",
                inputStream
            )
        } catch (e: Exception) {
            null
        }
    }
}
```

## Features

### Zoom Controls
- Fit Page
- Fit Width
- Actual Size
- Custom Zoom Levels (0.5x - 3.0x)

### Navigation
- Previous/Next Page
- Direct Page Input
- Keyboard Shortcuts
- Swipe Navigation

### Search
- Full-text search
- Highlight results
- Navigate between results

### Bookmarks
- Add bookmark to page
- Remove bookmark
- List all bookmarks
- Jump to bookmark

## Performance Considerations

1. **Lazy Loading**: PDFs large são carregados gradualmente
2. **Memory Management**: Descartar páginas não visíveis
3. **Caching**: Cache de páginas renderizadas
4. **Threading**: Usar IO dispatcher para operações de arquivo

## Testing

```kotlin
@RunWith(AndroidJUnit4::class)
class PdfViewerComponentTest {
    
    @get:Rule
    val composeTestRule = createComposeRule()
    
    @Test
    fun testPdfViewerLoads() {
        composeTestRule.setContent {
            PdfViewerComponent(pdfPath = "/test.pdf")
        }
        
        composeTestRule
            .onNodeWithTag("PdfViewer")
            .assertIsDisplayed()
    }
}
```

## Related Components

- ReaderScreen - Container for PDF viewer
- BookmarkList - Display bookmarks
- SearchPanel - Full-text search UI
- PdfToolbar - Controls and navigation

## See Also

- ARCHITECTURE.md - Complete architecture overview
- patterns/REACTIVE_PROGRAMMING.md - StateFlow and Coroutines
- examples/viewer-screen.kt - Full screen example
