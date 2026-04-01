# Web Implementation - Complete Architecture Guide

## Quick Reference

| Aspect | Technology | Alternative |
|--------|------------|-------------|
| **Frontend** | Next.js 14+ | React 18+, Vue 3, Svelte |
| **Backend** | Node.js + Express/Next.js API Routes | Laravel, FastAPI, Spring Boot |
| **Database** | PostgreSQL | MySQL, MongoDB, MariaDB |
| **ORM** | Prisma / TypeORM | Sequelize, Drizzle |
| **State** | TanStack Query + Zustand | Redux, Pinia, MobX |
| **UI Framework** | Shadcn/ui + Tailwind | Material-UI, Ant Design |
| **PDF Rendering** | PDF.js / react-pdf | react-pdf-viewer, pdfjs-dist |
| **PDF Processing** | pdf-lib / itext-core | jspdf, pdfkit |
| **Real-time** | WebSocket / Server Events | Socket.io, tRPC |
| **Auth** | NextAuth.js | Auth0, Passport.js |
| **Deployment** | Vercel / Docker | AWS, Railway, Render |

## Project Structure (Next.js)

```
pdf-reader-web/
├── app/
│   ├── layout.tsx                    # Root layout
│   ├── page.tsx                      # Home page
│   ├── api/
│   │   ├── auth/                     # Auth routes
│   │   │   ├── [...nextauth].ts      # NextAuth config
│   │   │   └── register.ts
│   │   ├── pdf/
│   │   │   ├── upload.ts             # PDF upload
│   │   │   ├── merge.ts              # Merge PDFs
│   │   │   ├── split.ts              # Split PDFs
│   │   │   ├── compress.ts           # Compress PDFs
│   │   │   ├── search.ts             # Full-text search
│   │   │   └── [id].ts               # Get PDF metadata
│   │   ├── files/
│   │   │   ├── list.ts               # List user files
│   │   │   ├── delete.ts             # Delete file
│   │   │   └── search.ts             # Search files
│   │   ├── bookmarks/
│   │   │   ├── create.ts
│   │   │   ├── delete.ts
│   │   │   └── list.ts
│   │   ├── recent/
│   │   │   ├── list.ts
│   │   │   └── update.ts
│   │   └── settings/
│   │       ├── get.ts
│   │       └── update.ts
│   │
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx
│   │   ├── register/
│   │   │   └── page.tsx
│   │   └── layout.tsx
│   │
│   └── (app)/
│       ├── layout.tsx
│       ├── home/
│       │   └── page.tsx              # Home with file list
│       ├── reader/
│       │   ├── [id]/
│       │   │   └── page.tsx          # PDF reader
│       │   └── layout.tsx
│       ├── tools/
│       │   ├── merge/
│       │   │   └── page.tsx
│       │   ├── split/
│       │   │   └── page.tsx
│       │   ├── compress/
│       │   │   └── page.tsx
│       │   └── layout.tsx
│       ├── files/
│       │   └── page.tsx              # File browser
│       └── settings/
│           └── page.tsx
│
├── components/
│   ├── ui/
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── dialog.tsx
│   │   ├── input.tsx
│   │   ├── dropdown.tsx
│   │   └── ... (shadcn components)
│   │
│   ├── pdf/
│   │   ├── PdfViewer.tsx             # Main PDF viewer
│   │   ├── PdfToolbar.tsx            # Reader toolbar
│   │   ├── BookmarkList.tsx          # Bookmarks panel
│   │   ├── TocPanel.tsx              # Table of contents
│   │   └── SearchPanel.tsx           # Search in PDF
│   │
│   ├── file/
│   │   ├── FileBrowser.tsx           # File manager UI
│   │   ├── FileList.tsx              # File list
│   │   ├── FileCard.tsx              # Single file card
│   │   ├── FileUploader.tsx          # Drag-drop uploader
│   │   └── ContextMenu.tsx           # Right-click menu
│   │
│   ├── tools/
│   │   ├── MergeToolForm.tsx         # Merge UI
│   │   ├── SplitToolForm.tsx         # Split UI
│   │   ├── CompressToolForm.tsx      # Compress UI
│   │   └── ProgressBar.tsx           # Progress indicator
│   │
│   ├── layout/
│   │   ├── Header.tsx                # Top navigation
│   │   ├── Sidebar.tsx               # Side navigation
│   │   ├── TopBar.tsx                # Reader top bar
│   │   └── BottomBar.tsx             # Reader bottom bar
│   │
│   └── common/
│       ├── LoadingSpinner.tsx
│       ├── ErrorBoundary.tsx
│       ├── ConfirmDialog.tsx
│       └── Notifications.tsx
│
├── lib/
│   ├── api/
│   │   ├── client.ts                 # API client (fetch wrapper)
│   │   ├── endpoints.ts              # API endpoint definitions
│   │   └── errors.ts                 # Error handling
│   │
│   ├── services/
│   │   ├── pdfService.ts             # PDF API calls
│   │   ├── fileService.ts            # File operations
│   │   ├── bookmarkService.ts        # Bookmark operations
│   │   ├── userService.ts            # User/auth
│   │   └── settingsService.ts        # Settings
│   │
│   ├── hooks/
│   │   ├── usePdf.ts                 # PDF queries/mutations
│   │   ├── useFiles.ts               # File queries/mutations
│   │   ├── useAuth.ts                # Auth hook
│   │   ├── useBookmarks.ts           # Bookmarks hook
│   │   └── useAsync.ts               # Generic async hook
│   │
│   ├── store/
│   │   ├── readerStore.ts            # Reader state (Zustand)
│   │   ├── fileStore.ts              # File state
│   │   ├── uiStore.ts                # UI state (modals, etc)
│   │   └── authStore.ts              # Auth state
│   │
│   ├── db/
│   │   ├── schema.ts                 # Database schema (Prisma)
│   │   └── client.ts                 # DB client
│   │
│   ├── utils/
│   │   ├── fileOps.ts                # File operations
│   │   ├── pdfOps.ts                 # PDF manipulation
│   │   ├── formatters.ts             # Text formatters
│   │   └── constants.ts              # App constants
│   │
│   └── types/
│       ├── pdf.ts                    # PDF-related types
│       ├── file.ts                   # File types
│       ├── user.ts                   # User types
│       └── api.ts                    # API response types
│
├── styles/
│   ├── globals.css                   # Global styles
│   ├── variables.css                 # CSS variables
│   └── animations.css                # Animations
│
├── db/
│   ├── schema.prisma                 # Prisma schema
│   └── migrations/                   # DB migrations
│
├── public/
│   ├── pdfjs/                        # PDF.js library files
│   ├── icons/                        # App icons
│   └── fonts/                        # Custom fonts
│
├── middleware.ts                     # Next.js middleware
├── next.config.js                    # Next.js config
├── tsconfig.json
├── tailwind.config.js
├── .env.local                        # Environment variables
└── package.json
```

## Architecture Layers

### Layer 1: API Routes (Backend)

```typescript
// app/api/pdf/merge.ts
import { NextRequest, NextResponse } from "next/server";
import { PdfService } from "@/lib/services/pdfService";
import { authenticateUser } from "@/lib/auth/middleware";

export async function POST(request: NextRequest) {
    try {
        // Authenticate
        const user = await authenticateUser(request);
        if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
        
        // Parse request
        const formData = await request.formData();
        const files = formData.getAll("files") as File[];
        
        // Process PDFs
        const pdfService = new PdfService();
        const mergedPdf = await pdfService.mergePdfs(files);
        
        // Save to user's storage
        const fileRecord = await db.file.create({
            data: {
                userId: user.id,
                name: "merged.pdf",
                path: `/uploads/${user.id}/${Date.now()}.pdf`,
                size: mergedPdf.length,
                type: "application/pdf",
            },
        });
        
        return NextResponse.json({
            id: fileRecord.id,
            name: fileRecord.name,
            size: fileRecord.size,
        });
    } catch (error) {
        console.error("Merge error:", error);
        return NextResponse.json(
            { error: "Merge failed" },
            { status: 500 }
        );
    }
}
```

### Layer 2: Services Layer

```typescript
// lib/services/pdfService.ts
import * as pdfjsLib from "pdfjs-dist";
import { PDFDocument, PDFPage } from "pdf-lib";

export class PdfService {
    async mergePdfs(files: File[]): Promise<Uint8Array> {
        const mergedDoc = await PDFDocument.create();
        
        for (const file of files) {
            const bytes = await file.arrayBuffer();
            const sourceDoc = await PDFDocument.load(bytes);
            const pages = await mergedDoc.copyPages(
                sourceDoc,
                sourceDoc.getPageIndices()
            );
            
            pages.forEach((page) => {
                mergedDoc.addPage(page);
            });
        }
        
        return await mergedDoc.save();
    }
    
    async splitPdf(
        file: File,
        pageRanges: number[][]
    ): Promise<Uint8Array[]> {
        const bytes = await file.arrayBuffer();
        const sourceDoc = await PDFDocument.load(bytes);
        const results: Uint8Array[] = [];
        
        for (const [start, end] of pageRanges) {
            const newDoc = await PDFDocument.create();
            const indices = Array.from({ length: end - start + 1 }, (_, i) => start + i - 1);
            
            const pages = await newDoc.copyPages(sourceDoc, indices);
            pages.forEach((page) => newDoc.addPage(page));
            
            results.push(await newDoc.save());
        }
        
        return results;
    }
    
    async compressPdf(file: File): Promise<Uint8Array> {
        const bytes = await file.arrayBuffer();
        const doc = await PDFDocument.load(bytes);
        
        // Remove unused objects, compress streams
        // (Implementation depends on pdf-lib capabilities)
        
        return await doc.save();
    }
    
    async extractMetadata(file: File): Promise<PdfMetadata> {
        const pdf = await pdfjsLib.getDocument(
            await file.arrayBuffer()
        ).promise;
        
        return {
            pages: pdf.numPages,
            title: (await pdf.getMetadata()).info?.Title || file.name,
            author: (await pdf.getMetadata()).info?.Author,
            createdDate: (await pdf.getMetadata()).info?.CreationDate,
        };
    }
    
    async searchInPdf(file: File, query: string): Promise<SearchResult[]> {
        const pdf = await pdfjsLib.getDocument(
            await file.arrayBuffer()
        ).promise;
        
        const results: SearchResult[] = [];
        
        for (let i = 1; i <= pdf.numPages; i++) {
            const page = await pdf.getPage(i);
            const text = await page.getTextContent();
            
            const pageText = text.items
                .map((item) => (item as any).str)
                .join("");
            
            if (pageText.toLowerCase().includes(query.toLowerCase())) {
                results.push({
                    pageNumber: i,
                    text: pageText.substring(0, 200),
                });
            }
        }
        
        return results;
    }
}
```

### Layer 3: Data Layer (Database)

```prisma
// db/schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id            String    @id @default(cuid())
  email         String    @unique
  name          String
  password      String    // hashed
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  
  files         File[]
  favorites     Favorite[]
  bookmarks     Bookmark[]
  annotations   Annotation[]
  recentFiles   RecentFile[]
  preferences   Preferences?
  
  @@index([email])
}

model File {
  id            String    @id @default(cuid())
  userId        String
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  name          String
  path          String    // /uploads/userId/filename
  size          Long      // bytes
  type          String    // mime type
  pages         Int?      // PDF pages
  
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  
  bookmarks     Bookmark[]
  annotations   Annotation[]
  recentFile    RecentFile?
  
  @@unique([userId, path])
  @@index([userId, createdAt])
}

model RecentFile {
  id            String    @id @default(cuid())
  userId        String
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  fileId        String    @unique
  file          File      @relation(fields: [fileId], references: [id], onDelete: Cascade)
  
  currentPage   Int       @default(1)
  totalPages    Int       @default(0)
  lastAccessAt  DateTime  @default(now())
  
  @@index([userId, lastAccessAt])
}

model Favorite {
  id            String    @id @default(cuid())
  userId        String
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  fileId        String
  createdAt     DateTime  @default(now())
  
  @@unique([userId, fileId])
  @@index([userId])
}

model Bookmark {
  id            String    @id @default(cuid())
  userId        String
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  fileId        String
  file          File      @relation(fields: [fileId], references: [id], onDelete: Cascade)
  
  pageNumber    Int
  title         String?
  createdAt     DateTime  @default(now())
  
  @@index([userId, fileId])
}

model Annotation {
  id            String    @id @default(cuid())
  userId        String
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  fileId        String
  file          File      @relation(fields: [fileId], references: [id], onDelete: Cascade)
  
  pageNumber    Int
  type          String    // "highlight", "note", "bookmark"
  content       String    // annotation text
  position      Json?     // x, y coordinates
  
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
  
  @@index([userId, fileId])
}

model Preferences {
  id            String    @id @default(cuid())
  userId        String    @unique
  user          User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  theme         String    @default("system")  // "light", "dark", "system"
  language      String    @default("en")
  defaultZoom   String    @default("fit-page")  // zoom mode
  
  createdAt     DateTime  @default(now())
  updatedAt     DateTime  @updatedAt
}
```

### Layer 4: Frontend Components

```typescript
// components/pdf/PdfViewer.tsx
"use client";

import { useEffect, useRef, useState } from "react";
import * as pdfjsLib from "pdfjs-dist";
import { usePdf } from "@/lib/hooks/usePdf";
import { useReaderStore } from "@/lib/store/readerStore";

pdfjsLib.GlobalWorkerOptions.workerSrc =
    "//cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

interface PdfViewerProps {
    fileId: string;
    filePath: string;
}

export function PdfViewer({ fileId, filePath }: PdfViewerProps) {
    const canvasRef = useRef<HTMLCanvasElement>(null);
    const [pdf, setPdf] = useState<pdfjsLib.PDFDocumentProxy | null>(null);
    
    const {
        currentPage,
        totalPages,
        zoomLevel,
        bookmarks,
        setTotalPages,
        setCurrentPage,
        setZoomLevel,
    } = useReaderStore();
    
    const { updateProgress } = usePdf();
    
    // Load PDF
    useEffect(() => {
        const loadPdf = async () => {
            const pdf = await pdfjsLib.getDocument(filePath).promise;
            setPdf(pdf);
            setTotalPages(pdf.numPages);
        };
        
        loadPdf();
    }, [filePath, setTotalPages]);
    
    // Render current page
    useEffect(() => {
        if (!pdf || !canvasRef.current) return;
        
        const renderPage = async () => {
            const page = await pdf.getPage(currentPage);
            
            const scale = zoomLevel;
            const viewport = page.getViewport({ scale });
            
            const canvas = canvasRef.current!;
            const context = canvas.getContext("2d")!;
            
            canvas.width = viewport.width;
            canvas.height = viewport.height;
            
            await page.render({
                canvasContext: context,
                viewport,
            }).promise;
            
            // Update progress
            updateProgress.mutate({
                fileId,
                currentPage,
                totalPages,
            });
        };
        
        renderPage();
    }, [pdf, currentPage, zoomLevel, fileId, totalPages, updateProgress]);
    
    const handleZoom = (direction: "in" | "out") => {
        const newZoom = direction === "in" ? zoomLevel + 0.2 : zoomLevel - 0.2;
        if (newZoom > 0.5 && newZoom < 3) {
            setZoomLevel(newZoom);
        }
    };
    
    const handlePageChange = (page: number) => {
        if (page >= 1 && page <= totalPages) {
            setCurrentPage(page);
        }
    };
    
    return (
        <div className="flex flex-col h-screen bg-slate-900">
            {/* Toolbar */}
            <div className="flex items-center justify-between p-4 bg-slate-800 border-b border-slate-700">
                <div className="flex items-center gap-4">
                    <button
                        onClick={() => handleZoom("out")}
                        className="p-2 hover:bg-slate-700 rounded"
                    >
                        Zoom Out
                    </button>
                    <span className="text-sm text-gray-300">
                        {Math.round(zoomLevel * 100)}%
                    </span>
                    <button
                        onClick={() => handleZoom("in")}
                        className="p-2 hover:bg-slate-700 rounded"
                    >
                        Zoom In
                    </button>
                </div>
                
                <div className="flex items-center gap-2">
                    <input
                        type="number"
                        value={currentPage}
                        onChange={(e) => handlePageChange(Number(e.target.value))}
                        className="w-12 px-2 py-1 bg-slate-700 text-white rounded"
                    />
                    <span className="text-sm text-gray-300">
                        / {totalPages}
                    </span>
                </div>
            </div>
            
            {/* Canvas */}
            <div className="flex-1 overflow-auto flex items-center justify-center">
                <canvas
                    ref={canvasRef}
                    className="shadow-lg"
                />
            </div>
            
            {/* Bookmarks */}
            {bookmarks.length > 0 && (
                <div className="border-t border-slate-700 p-4 max-h-32 overflow-y-auto">
                    <div className="text-sm font-semibold mb-2">Bookmarks</div>
                    {bookmarks.map((bookmark) => (
                        <button
                            key={bookmark.id}
                            onClick={() => handlePageChange(bookmark.pageNumber)}
                            className="block w-full text-left p-2 text-sm hover:bg-slate-700 rounded"
                        >
                            Page {bookmark.pageNumber}: {bookmark.title || "Untitled"}
                        </button>
                    ))}
                </div>
            )}
        </div>
    );
}
```

### Layer 5: State Management

```typescript
// lib/store/readerStore.ts
import { create } from "zustand";

interface ReaderState {
    // PDF state
    currentPage: number;
    totalPages: number;
    zoomLevel: number;
    
    // UI state
    showBookmarks: boolean;
    showToc: boolean;
    showSearch: boolean;
    
    // Data
    bookmarks: Bookmark[];
    
    // Actions
    setCurrentPage: (page: number) => void;
    setTotalPages: (pages: number) => void;
    setZoomLevel: (zoom: number) => void;
    toggleBookmarks: () => void;
    addBookmark: (pageNumber: number, title?: string) => void;
}

export const useReaderStore = create<ReaderState>((set) => ({
    currentPage: 1,
    totalPages: 0,
    zoomLevel: 1.0,
    showBookmarks: false,
    showToc: false,
    showSearch: false,
    bookmarks: [],
    
    setCurrentPage: (page) => set({ currentPage: page }),
    setTotalPages: (pages) => set({ totalPages: pages }),
    setZoomLevel: (zoom) => set({ zoomLevel: zoom }),
    toggleBookmarks: () =>
        set((state) => ({ showBookmarks: !state.showBookmarks })),
    addBookmark: (pageNumber, title) =>
        set((state) => ({
            bookmarks: [
                ...state.bookmarks,
                { id: Date.now().toString(), pageNumber, title },
            ],
        })),
}));
```

### Layer 6: Custom Hooks

```typescript
// lib/hooks/usePdf.ts
import { useQuery, useMutation, useQueryClient } from "@tanstack/react-query";
import { pdfService } from "@/lib/services/pdfService";

export function usePdf(fileId: string) {
    const queryClient = useQueryClient();
    
    // Get PDF metadata
    const { data: pdf, isLoading, error } = useQuery({
        queryKey: ["pdf", fileId],
        queryFn: () => pdfService.getPdfMetadata(fileId),
    });
    
    // Update progress
    const updateProgress = useMutation({
        mutationFn: (data: { fileId: string; currentPage: number; totalPages: number }) =>
            pdfService.updateProgress(data),
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: ["recent"] });
        },
    });
    
    // Delete PDF
    const deletePdf = useMutation({
        mutationFn: () => pdfService.deletePdf(fileId),
        onSuccess: () => {
            queryClient.invalidateQueries({ queryKey: ["files"] });
        },
    });
    
    return {
        pdf,
        isLoading,
        error,
        updateProgress,
        deletePdf,
    };
}
```

## Key Implementation Patterns

### 1. API Error Handling
```typescript
// lib/api/client.ts
export async function apiCall<T>(
    endpoint: string,
    options?: RequestInit
): Promise<T> {
    const response = await fetch(endpoint, {
        ...options,
        headers: {
            "Content-Type": "application/json",
            ...options?.headers,
        },
    });
    
    if (!response.ok) {
        const error = await response.json();
        throw new ApiError(error.message, response.status);
    }
    
    return response.json();
}
```

### 2. Protected Routes
```typescript
// middleware.ts
export function middleware(request: NextRequest) {
    const token = request.cookies.get("auth-token")?.value;
    
    // Protect /app routes
    if (request.nextUrl.pathname.startsWith("/app")) {
        if (!token) {
            return NextResponse.redirect(new URL("/login", request.url));
        }
    }
    
    return NextResponse.next();
}

export const config = {
    matcher: ["/app/:path*"],
};
```

### 3. Form Handling with Validation
```typescript
// components/tools/MergeToolForm.tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const mergeSchema = z.object({
    files: z.array(z.instanceof(File)).min(2, "Select at least 2 PDFs"),
    fileName: z.string().min(1, "File name required"),
});

type MergeFormData = z.infer<typeof mergeSchema>;

export function MergeToolForm() {
    const {
        register,
        handleSubmit,
        formState: { errors },
    } = useForm<MergeFormData>({
        resolver: zodResolver(mergeSchema),
    });
    
    const { mutate: mergePdfs, isPending } = useMutation({
        mutationFn: (data: MergeFormData) => pdfService.mergePdfs(data.files),
    });
    
    return (
        <form onSubmit={handleSubmit((data) => mergePdfs(data))}>
            <input
                type="file"
                multiple
                accept=".pdf"
                {...register("files")}
            />
            {errors.files && <p>{errors.files.message}</p>}
            
            <input
                placeholder="Output file name"
                {...register("fileName")}
            />
            {errors.fileName && <p>{errors.fileName.message}</p>}
            
            <button type="submit" disabled={isPending}>
                {isPending ? "Merging..." : "Merge PDFs"}
            </button>
        </form>
    );
}
```

## Deployment

### Docker Deployment
```dockerfile
# Dockerfile
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./

EXPOSE 3000
CMD ["npm", "start"]
```

### Vercel Deployment
```bash
npm install -g vercel
vercel # Follow prompts
```

---

**Next Steps**:
- Review `components/` folder for specific component implementations
- Check `patterns/` folder for design patterns
- See `examples/` for actual code examples

---

## QUICK SETUP GUIDE (6 Steps)

### Step 1: Create Next.js Project
```bash
# Using create-next-app
npx create-next-app@latest pdf-reader-web --typescript --tailwind --app

# Or with Vite + React
npm create vite@latest pdf-reader-web -- --template react-ts
cd pdf-reader-web
npm install
```

### Step 2: Install Dependencies
```bash
# Core dependencies
npm install next react react-dom typescript

# UI Framework
npm install tailwindcss postcss autoprefixer
npm install @shadcn/ui

# State Management
npm install zustand @tanstack/react-query axios

# PDF Processing
npm install pdfjs-dist pdf-lib

# Database ORM
npm install @prisma/client
npm install -D prisma

# Authentication
npm install next-auth

# Validation
npm install zod react-hook-form @hookform/resolvers
```

### Step 3: Initialize Prisma
```bash
npx prisma init

# This creates:
# - prisma/schema.prisma (database schema)
# - .env.local (environment variables)
```

### Step 4: Configure Database (prisma/schema.prisma)
```prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
}

// Copy schema from DATABASE_DESIGN.md
model User {
  id        String     @id @default(cuid())
  email     String     @unique
  password  String
  createdAt DateTime   @default(now())
  
  files     File[]
  bookmarks Bookmark[]
  
  @@index([email])
}

model File {
  id        String     @id @default(cuid())
  userId    String
  user      User       @relation(fields: [userId], references: [id], onDelete: Cascade)
  
  name      String
  path      String
  size      BigInt
  
  createdAt DateTime   @default(now())
  bookmarks Bookmark[]
  
  @@unique([userId, path])
  @@index([userId, createdAt])
}

// Add more models...
```

### Step 5: Run Migrations
```bash
# Create initial migration
npx prisma migrate dev --name init

# This:
# 1. Creates migration files
# 2. Applies to database
# 3. Generates Prisma Client
```

### Step 6: Start Development Server
```bash
npm run dev

# Visit http://localhost:3000
```

---

## VISUAL ARCHITECTURE DIAGRAM

```
┌─────────────────────────────────────────────────────────┐
│                  NEXT.JS FULL-STACK                      │
└─────────────────────────────────────────────────────────┘

BROWSER / CLIENT
┌──────────────────────────────────────────────────────┐
│          FRONTEND (React + Tailwind)                 │
│                                                      │
│  pages/                                              │
│  ├── home/           ReaderScreen                    │
│  ├── reader/         FileBrowser                     │
│  └── tools/          SettingsScreen                  │
│                                                      │
│  components/                                         │
│  ├── PdfViewer                                       │
│  ├── FileList                                        │
│  └── Toolbar                                         │
│                                                      │
│  hooks/                                              │
│  ├── usePdf()                                        │
│  ├── useFiles()                                      │
│  └── useAuth()                                       │
│                                                      │
│  store/ (Zustand)                                    │
│  ├── readerStore                                     │
│  ├── fileStore                                       │
│  └── uiStore                                         │
└──────────────────────┬───────────────────────────────┘
                       │ HTTP / TanStack Query
                       ↓
┌──────────────────────────────────────────────────────┐
│      API ROUTES (Next.js Backend)                    │
│                                                      │
│  app/api/                                            │
│  ├── auth/       NextAuth                            │
│  ├── pdf/        PDF operations                      │
│  ├── files/      File management                     │
│  └── bookmarks/  Bookmark CRUD                       │
│                                                      │
│  lib/services/                                       │
│  ├── pdfService      (merge, split, compress)       │
│  ├── fileService     (list, delete, search)         │
│  ├── bookmarkService                                │
│  └── userService                                    │
└──────────────────────┬───────────────────────────────┘
                       │ Prisma ORM
                       ↓
┌──────────────────────────────────────────────────────┐
│         DATABASE (PostgreSQL)                        │
│                                                      │
│  ├── users        (authentication)                   │
│  ├── files        (PDF files)                        │
│  ├── bookmarks    (page bookmarks)                   │
│  ├── annotations  (notes)                            │
│  ├── recent_files (recently opened)                  │
│  └── favorites    (starred files)                    │
└──────────────────────────────────────────────────────┘
```

---

## COMPLETE CODE EXAMPLE: PDF Viewer Component

```typescript
// components/pdf/PdfViewer.tsx
'use client';

import { useEffect, useRef, useState } from 'react';
import * as pdfjsLib from 'pdfjs-dist';
import { usePdf } from '@/lib/hooks/usePdf';
import { useReaderStore } from '@/lib/store/readerStore';

pdfjsLib.GlobalWorkerOptions.workerSrc =
  'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

interface PdfViewerProps {
  fileId: string;
  filePath: string;
}

export function PdfViewer({ fileId, filePath }: PdfViewerProps) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  const [pdf, setPdf] = useState<pdfjsLib.PDFDocumentProxy | null>(null);
  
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
  
  // Load PDF
  useEffect(() => {
    const loadPdf = async () => {
      try {
        const pdf = await pdfjsLib.getDocument(filePath).promise;
        setPdf(pdf);
        setTotalPages(pdf.numPages);
      } catch (error) {
        console.error('Error loading PDF:', error);
      }
    };
    
    loadPdf();
  }, [filePath, setTotalPages]);
  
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
        
        // Update progress in database
        updateProgress.mutate({
          fileId,
          currentPage,
          totalPages,
        });
      } catch (error) {
        console.error('Error rendering page:', error);
      }
    };
    
    renderPage();
  }, [pdf, currentPage, zoomLevel, fileId, totalPages, updateProgress]);
  
  const handleZoom = (direction: 'in' | 'out') => {
    const step = 0.2;
    const newZoom = direction === 'in' 
      ? zoomLevel + step 
      : zoomLevel - step;
    
    if (newZoom >= 0.5 && newZoom <= 3.0) {
      setZoomLevel(newZoom);
    }
  };
  
  const handlePageChange = (page: number) => {
    if (page >= 1 && page <= totalPages) {
      setCurrentPage(page);
    }
  };
  
  return (
    <div className="flex flex-col h-screen bg-slate-900">
      {/* Toolbar */}
      <div className="flex items-center justify-between p-4 bg-slate-800 border-b border-slate-700">
        <div className="flex items-center gap-4">
          <button
            onClick={() => handleZoom('out')}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded"
          >
            −
          </button>
          <span className="text-sm text-gray-300 w-12 text-center">
            {Math.round(zoomLevel * 100)}%
          </span>
          <button
            onClick={() => handleZoom('in')}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded"
          >
            +
          </button>
        </div>
        
        <div className="flex items-center gap-2">
          <button
            onClick={() => handlePageChange(currentPage - 1)}
            disabled={currentPage <= 1}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded disabled:opacity-50"
          >
            ←
          </button>
          
          <input
            type="number"
            value={currentPage}
            onChange={(e) => handlePageChange(Number(e.target.value))}
            className="w-16 px-2 py-1 bg-slate-700 text-white rounded text-center"
          />
          <span className="text-sm text-gray-300">/ {totalPages}</span>
          
          <button
            onClick={() => handlePageChange(currentPage + 1)}
            disabled={currentPage >= totalPages}
            className="px-3 py-2 bg-slate-700 hover:bg-slate-600 rounded disabled:opacity-50"
          >
            →
          </button>
        </div>
      </div>
      
      {/* Canvas */}
      <div className="flex-1 overflow-auto flex items-center justify-center bg-gray-950">
        <canvas
          ref={canvasRef}
          className="shadow-2xl"
        />
      </div>
      
      {/* Bookmarks Panel */}
      {bookmarks.length > 0 && (
        <div className="border-t border-slate-700 bg-slate-800 p-4 max-h-32 overflow-y-auto">
          <div className="text-sm font-semibold mb-2 text-gray-200">
            Bookmarks
          </div>
          {bookmarks.map((bookmark) => (
            <button
              key={bookmark.id}
              onClick={() => handlePageChange(bookmark.pageNumber)}
              className="block w-full text-left p-2 text-sm hover:bg-slate-700 rounded text-gray-300"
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

---

## COMPLETE CODE EXAMPLE: API Route (Merge PDFs)

```typescript
// app/api/pdf/merge.ts
import { NextRequest, NextResponse } from 'next/server';
import { PDFDocument } from 'pdf-lib';
import { authenticateUser } from '@/lib/auth/middleware';
import { db } from '@/lib/db/client';
import { writeFile } from 'fs/promises';
import { join } from 'path';

export async function POST(request: NextRequest) {
  try {
    // Authenticate user
    const user = await authenticateUser(request);
    if (!user) {
      return NextResponse.json(
        { error: 'Unauthorized' },
        { status: 401 }
      );
    }
    
    // Parse form data
    const formData = await request.formData();
    const files = formData.getAll('files') as File[];
    const outputName = formData.get('fileName') as string;
    
    if (!files.length) {
      return NextResponse.json(
        { error: 'No files provided' },
        { status: 400 }
      );
    }
    
    // Merge PDFs
    const mergedDoc = await PDFDocument.create();
    
    for (const file of files) {
      const bytes = await file.arrayBuffer();
      const sourceDoc = await PDFDocument.load(bytes);
      const pages = await mergedDoc.copyPages(
        sourceDoc,
        sourceDoc.getPageIndices()
      );
      
      pages.forEach((page) => {
        mergedDoc.addPage(page);
      });
    }
    
    const mergedPdfBytes = await mergedDoc.save();
    
    // Save to filesystem
    const fileName = `merged_${Date.now()}.pdf`;
    const uploadDir = join(process.cwd(), 'public', 'uploads', user.id);
    const filePath = join(uploadDir, fileName);
    
    await writeFile(filePath, mergedPdfBytes);
    
    // Save to database
    const fileRecord = await db.file.create({
      data: {
        userId: user.id,
        name: outputName || 'merged.pdf',
        path: `/uploads/${user.id}/${fileName}`,
        size: BigInt(mergedPdfBytes.length),
        type: 'application/pdf',
      },
    });
    
    return NextResponse.json({
      id: fileRecord.id,
      name: fileRecord.name,
      path: fileRecord.path,
      size: fileRecord.size.toString(),
    });
    
  } catch (error) {
    console.error('Merge error:', error);
    return NextResponse.json(
      { error: 'Failed to merge PDFs' },
      { status: 500 }
    );
  }
}
```

---

## COMPLETE CODE EXAMPLE: React Hook (usePdf)

```typescript
// lib/hooks/usePdf.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { pdfService } from '@/lib/services/pdfService';

export function usePdf(fileId: string) {
  const queryClient = useQueryClient();
  
  // Get PDF metadata
  const {
    data: pdf,
    isLoading,
    error,
  } = useQuery({
    queryKey: ['pdf', fileId],
    queryFn: () => pdfService.getPdfMetadata(fileId),
  });
  
  // Update progress (reading position)
  const updateProgress = useMutation({
    mutationFn: (data: {
      fileId: string;
      currentPage: number;
      totalPages: number;
    }) => pdfService.updateProgress(data),
    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ['recent'],
      });
    },
  });
  
  // Add bookmark
  const addBookmark = useMutation({
    mutationFn: (data: {
      fileId: string;
      pageNumber: number;
      title?: string;
    }) => pdfService.addBookmark(data),
    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ['bookmarks', fileId],
      });
    },
  });
  
  // Delete PDF
  const deletePdf = useMutation({
    mutationFn: () => pdfService.deletePdf(fileId),
    onSuccess: () => {
      queryClient.invalidateQueries({
        queryKey: ['files'],
      });
    },
  });
  
  return {
    pdf,
    isLoading,
    error,
    updateProgress,
    addBookmark,
    deletePdf,
  };
}
```

---

## TESTING EXAMPLE

```typescript
// __tests__/api/pdf/merge.test.ts
import { POST } from '@/app/api/pdf/merge';
import { NextRequest } from 'next/server';

describe('POST /api/pdf/merge', () => {
  it('should merge multiple PDFs', async () => {
    // Create mock files
    const file1 = new File(['pdf1'], 'file1.pdf', { type: 'application/pdf' });
    const file2 = new File(['pdf2'], 'file2.pdf', { type: 'application/pdf' });
    
    // Create form data
    const formData = new FormData();
    formData.append('files', file1);
    formData.append('files', file2);
    formData.append('fileName', 'merged.pdf');
    
    // Create request
    const request = new NextRequest(
      new URL('http://localhost:3000/api/pdf/merge'),
      { method: 'POST', body: formData }
    );
    
    // Call endpoint
    const response = await POST(request);
    const data = await response.json();
    
    // Assert
    expect(response.status).toBe(200);
    expect(data.id).toBeDefined();
    expect(data.name).toBe('merged.pdf');
  });
});
```
