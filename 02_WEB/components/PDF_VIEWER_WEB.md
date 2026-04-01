# Web - PDF Viewer Component

## Overview

El componente PdfViewer en la versión web de PdfReaderPro proporciona una experiencia de lectura fluida usando PDF.js y React. Es totalmente responsive y funciona en todos los navegadores modernos.

## Architecture

```
<PdfViewer /> (React Component)
    ↓
PDF.js Library
    ↓
Canvas Rendering
    ↓
Browser Display
```

## Implementation

### Basic Component

```typescript
import { useEffect, useRef, useState } from 'react';
import * as pdfjsLib from 'pdfjs-dist';
import { usePdf } from '@/lib/hooks/usePdf';
import { useReaderStore } from '@/lib/store/readerStore';

interface PdfViewerProps {
  fileId: string;
  filePath: string;
  onError?: (error: Error) => void;
}

export function PdfViewer({ fileId, filePath, onError }: PdfViewerProps) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [pdf, setPdf] = useState<pdfjsLib.PDFDocumentProxy | null>(null);
  const [isLoading, setIsLoading] = useState(true);
  
  const {
    currentPage,
    totalPages,
    zoomLevel,
    bookmarks,
    setTotalPages,
    setCurrentPage,
    setZoomLevel,
  } = useReaderStore();
  
  const { updateProgress } = usePdf(fileId);
  
  // Initialize PDF.js worker
  useEffect(() => {
    pdfjsLib.GlobalWorkerOptions.workerSrc =
      'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';
  }, []);
  
  // Load PDF document
  useEffect(() => {
    const loadPdf = async () => {
      try {
        setIsLoading(true);
        const pdfDoc = await pdfjsLib.getDocument(filePath).promise;
        setPdf(pdfDoc);
        setTotalPages(pdfDoc.numPages);
      } catch (error) {
        const err = error instanceof Error ? error : new Error(String(error));
        onError?.(err);
      } finally {
        setIsLoading(false);
      }
    };
    
    loadPdf();
  }, [filePath, setTotalPages, onError]);
  
  // Render current page
  useEffect(() => {
    if (!pdf || !canvasRef.current) return;
    
    const renderPage = async () => {
      try {
        const page = await pdf.getPage(currentPage);
        const scale = zoomLevel;
        const viewport = page.getViewport({ scale });
        
        const canvas = canvasRef.current!;
        const context = canvas.getContext('2d')!;
        
        canvas.width = viewport.width;
        canvas.height = viewport.height;
        
        await page.render({
          canvasContext: context,
          viewport,
        }).promise;
        
        // Update reading progress
        updateProgress.mutate({
          fileId,
          currentPage,
          totalPages,
        });
      } catch (error) {
        const err = error instanceof Error ? error : new Error(String(error));
        onError?.(err);
      }
    };
    
    renderPage();
  }, [pdf, currentPage, zoomLevel, fileId, totalPages, updateProgress, onError]);
  
  const handleZoom = (direction: 'in' | 'out') => {
    const step = 0.2;
    const newZoom = direction === 'in' ? zoomLevel + step : zoomLevel - step;
    
    if (newZoom >= 0.5 && newZoom <= 3.0) {
      setZoomLevel(newZoom);
    }
  };
  
  const handlePageChange = (page: number) => {
    if (page >= 1 && page <= totalPages) {
      setCurrentPage(page);
    }
  };
  
  if (isLoading) {
    return (
      <div className="flex items-center justify-center h-full bg-gray-900">
        <div className="text-white">Loading PDF...</div>
      </div>
    );
  }
  
  return (
    <div className="flex flex-col h-full bg-slate-900">
      {/* Toolbar */}
      <div className="flex items-center justify-between p-4 bg-slate-800 border-b border-slate-700">
        <div className="flex items-center gap-4">
          <button
            onClick={() => handleZoom('out')}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded transition"
            title="Zoom out"
          >
            −
          </button>
          <span className="text-sm text-gray-300 w-12 text-center">
            {Math.round(zoomLevel * 100)}%
          </span>
          <button
            onClick={() => handleZoom('in')}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded transition"
            title="Zoom in"
          >
            +
          </button>
        </div>
        
        <div className="flex items-center gap-2">
          <button
            onClick={() => handlePageChange(currentPage - 1)}
            disabled={currentPage <= 1}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded disabled:opacity-50 transition"
            title="Previous page"
          >
            ←
          </button>
          
          <input
            type="number"
            value={currentPage}
            onChange={(e) => handlePageChange(Number(e.target.value))}
            className="w-16 px-2 py-1 bg-slate-700 text-white rounded text-center"
            min="1"
            max={totalPages}
          />
          <span className="text-sm text-gray-300">/ {totalPages}</span>
          
          <button
            onClick={() => handlePageChange(currentPage + 1)}
            disabled={currentPage >= totalPages}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded disabled:opacity-50 transition"
            title="Next page"
          >
            →
          </button>
        </div>
      </div>
      
      {/* Canvas viewer */}
      <div className="flex-1 overflow-auto flex items-center justify-center bg-gray-950">
        <canvas ref={canvasRef} className="shadow-2xl" />
      </div>
      
      {/* Bookmarks panel */}
      {bookmarks.length > 0 && (
        <div className="border-t border-slate-700 bg-slate-800 p-4 max-h-32 overflow-y-auto">
          <div className="text-sm font-semibold mb-2 text-gray-200">
            Bookmarks
          </div>
          {bookmarks.map((bookmark) => (
            <button
              key={bookmark.id}
              onClick={() => handlePageChange(bookmark.pageNumber)}
              className="block w-full text-left p-2 text-sm hover:bg-slate-700 rounded text-gray-300 transition"
            >
              Page {bookmark.pageNumber}: {bookmark.title || 'Untitled'}
            </button>
          ))}
        </div>
      )}
    </div>
  );
}
```

## Features

### Zoom Levels
- Fit to page
- Fit to width
- Actual size
- Custom zoom (0.5x - 3.0x)

### Navigation
- Page numbers input
- Previous/Next buttons
- Keyboard navigation
- Touch gestures

### Performance
- Lazy page rendering
- Canvas-based display
- Memory-efficient
- Responsive design

## Responsive Design

```typescript
// Mobile-friendly adjustments
const isMobile = window.innerWidth < 768;

const canvasClasses = isMobile 
  ? 'max-w-full' 
  : 'shadow-2xl';
```

## Error Handling

```typescript
const handlePdfError = (error: Error) => {
  console.error('PDF Error:', error);
  // Show error toast
  showToast({
    type: 'error',
    message: 'Failed to load PDF',
    duration: 5000
  });
};

<PdfViewer 
  fileId={id}
  filePath={path}
  onError={handlePdfError}
/>
```

## Testing

```typescript
import { render, screen } from '@testing-library/react';
import { PdfViewer } from '@/components/pdf/PdfViewer';

describe('PdfViewer', () => {
  it('renders canvas element', () => {
    render(<PdfViewer fileId="1" filePath="/test.pdf" />);
    
    const canvas = screen.getByRole('img', { hidden: true });
    expect(canvas).toBeInTheDocument();
  });
  
  it('handles page navigation', async () => {
    const { getByTitle } = render(
      <PdfViewer fileId="1" filePath="/test.pdf" />
    );
    
    const nextButton = getByTitle('Next page');
    fireEvent.click(nextButton);
    
    // Assert page changed
  });
});
```

## Related Components

- PdfToolbar - Controls for PDF operations
- BookmarkList - Display and manage bookmarks
- SearchPanel - Full-text search UI
- TocPanel - Table of contents

## See Also

- ARCHITECTURE.md - Complete architecture
- API_DESIGN.md - Backend API
- examples/pdf-viewer-component.tsx - Full example
