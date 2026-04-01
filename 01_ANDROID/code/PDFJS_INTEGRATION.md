# PDF.js Integration - PdfReaderPro

## WebView-based PDF Rendering

### Why PDF.js?
- Cross-platform consistency (same rendering on Android, web, desktop)
- Rich feature set (annotations, search, zoom, rotate)
- Active maintenance by Mozilla
- JavaScript API for customization

### Assets Location
```
app/src/main/assets/com/rejowan/mozilla/pdfjs/
├── pdf.worker.js (1.5 MB - PDF parsing engine)
├── viewer.html (PDF viewer UI)
├── viewer.js (Viewer logic)
├── viewer.css (Styles)
├── images/ (68 SVG icons)
│   ├── toolbarButton-*.svg
│   ├── annotation-*.svg
│   └── secondaryToolbarButton-*.svg
└── locale/ (i18n files)
```

### WebView Configuration
```kotlin
@Composable
fun PdfViewer(pdfUri: Uri) {
    AndroidView(
        factory = { context ->
            WebView(context).apply {
                settings.apply {
                    javaScriptEnabled = true
                    allowFileAccess = true
                    allowContentAccess = true
                    domStorageEnabled = true
                    builtInZoomControls = true
                    displayZoomControls = false
                }
                
                // JavaScript bridge for communication
                addJavascriptInterface(
                    PdfJsInterface(onPageChanged, onZoomChanged),
                    "Android"
                )
                
                val pdfUrl = "file:///android_asset/pdfjs/viewer.html?file=${pdfUri}"
                loadUrl(pdfUrl)
            }
        },
        modifier = Modifier.fillMaxSize()
    )
}
```

### JavaScript Bridge
```kotlin
class PdfJsInterface(
    private val onPageChanged: (Int) -> Unit,
    private val onZoomChanged: (Float) -> Unit
) {
    @JavascriptInterface
    fun onPageChange(pageNumber: Int) {
        onPageChanged(pageNumber)
    }
    
    @JavascriptInterface
    fun onZoomChange(zoom: Float) {
        onZoomChanged(zoom)
    }
    
    @JavascriptInterface
    fun log(message: String) {
        Timber.d("PDF.js: $message")
    }
}
```

### Controlling PDF.js from Kotlin
```kotlin
// Jump to page
webView.evaluateJavascript("PDFViewerApplication.page = $pageNumber", null)

// Set zoom level
webView.evaluateJavascript("PDFViewerApplication.pdfViewer.currentScaleValue = '$zoomLevel'", null)

// Rotate page
webView.evaluateJavascript("PDFViewerApplication.rotatePages($degrees)", null)

// Search text
webView.evaluateJavascript("""
    PDFViewerApplication.findController.executeCommand('find', {
        query: '$searchQuery',
        caseSensitive: false,
        highlightAll: true
    })
""", null)
```

## 🌐 Web Equivalent (Native PDF.js)

```typescript
// lib/pdfjs.ts
import * as pdfjsLib from 'pdfjs-dist';

pdfjsLib.GlobalWorkerOptions.workerSrc = '/pdfjs/pdf.worker.mjs';

export async function loadPdf(url: string) {
  const pdf = await pdfjsLib.getDocument(url).promise;
  return pdf;
}

// components/PdfViewer.tsx
export function PdfViewer({ url }: { url: string }) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [pdf, setPdf] = useState<any>(null);
  const [page, setPage] = useState(1);
  
  useEffect(() => {
    loadPdf(url).then(setPdf);
  }, [url]);
  
  useEffect(() => {
    if (!pdf || !canvasRef.current) return;
    
    pdf.getPage(page).then((pdfPage: any) => {
      const viewport = pdfPage.getViewport({ scale: 1.5 });
      const canvas = canvasRef.current!;
      const context = canvas.getContext('2d')!;
      
      canvas.height = viewport.height;
      canvas.width = viewport.width;
      
      pdfPage.render({ canvasContext: context, viewport });
    });
  }, [pdf, page]);
  
  return (
    <div>
      <canvas ref={canvasRef} />
      <button onClick={() => setPage(p => p - 1)}>Previous</button>
      <button onClick={() => setPage(p => p + 1)}>Next</button>
    </div>
  );
}
```

## 🖥️ Desktop Equivalent (Tauri + PDF.js)

```rust
// src-tauri/src/pdf.rs
use tauri::Manager;

#[tauri::command]
async fn open_pdf(path: String) -> Result<String, String> {
    // Read PDF file
    let pdf_data = std::fs::read(&path).map_err(|e| e.to_string())?;
    
    // Convert to base64 for passing to frontend
    let base64 = base64::encode(&pdf_data);
    Ok(base64)
}

#[tauri::command]
async fn get_pdf_info(path: String) -> Result<PdfInfo, String> {
    // Use pdf-lib crate to extract metadata
    let info = PdfInfo {
        pages: 10,
        title: "Sample PDF".to_string(),
        author: "John Doe".to_string(),
    };
    Ok(info)
}
```

```typescript
// src/components/PdfViewer.tsx (Frontend)
import { invoke } from '@tauri-apps/api/tauri';

export function PdfViewer({ path }: { path: string }) {
  const [pdfData, setPdfData] = useState<string>('');
  
  useEffect(() => {
    invoke<string>('open_pdf', { path }).then(base64 => {
      const blob = base64ToBlob(base64, 'application/pdf');
      const url = URL.createObjectURL(blob);
      setPdfData(url);
    });
  }, [path]);
  
  return (
    <iframe src={`/pdfjs/web/viewer.html?file=${encodeURIComponent(pdfData)}`} />
  );
}
```

## Features Implemented

### Core Features
- ✅ Page navigation (next, previous, jump to page)
- ✅ Zoom (fit width, fit page, custom zoom)
- ✅ Rotate (90°, 180°, 270°, 360°)
- ✅ Search text with highlighting
- ✅ Bookmarks (saved to Room database)
- ✅ Annotations (highlight, underline, notes)

### UI Controls
- ✅ Toolbar with 68 icon buttons
- ✅ Page thumbnails sidebar
- ✅ Outline/TOC navigation
- ✅ Brightness adjustment
- ✅ Dark mode

### Performance
- ✅ Lazy loading pages
- ✅ Caching rendered pages
- ✅ Background worker thread (pdf.worker.js)

## Custom Modifications

```javascript
// viewer.js modifications
window.addEventListener('DOMContentLoaded', () => {
  PDFViewerApplication.eventBus.on('pagechanging', (evt) => {
    // Send page change to Android
    if (typeof Android !== 'undefined') {
      Android.onPageChange(evt.pageNumber);
    }
  });
  
  PDFViewerApplication.eventBus.on('scalechanging', (evt) => {
    // Send zoom change to Android
    if (typeof Android !== 'undefined') {
      Android.onZoomChange(evt.scale);
    }
  });
});
```
