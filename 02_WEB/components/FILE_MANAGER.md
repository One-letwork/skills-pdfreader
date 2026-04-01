# Web - File Manager Component

## Overview

El componente File Manager proporciona interfaz para gestionar archivos PDF en la aplicación web, incluyendo carga, eliminación, favoritos y búsqueda con interfaz drag-and-drop.

## React Component

```typescript
// src/components/FileManager/FileManager.tsx
import React, { useEffect, useState } from 'react';
import { useBrowser } from '@/hooks/useFileBrowser';
import { useMutation, useQuery } from '@tanstack/react-query';
import { fileService } from '@/lib/services/fileService';
import {
  Upload,
  Trash2,
  Star,
  Search,
  Grid,
  List as ListIcon,
} from 'lucide-react';

export function FileManager() {
  const {
    files,
    loading,
    error,
    selectedFile,
    searchQuery,
    loadFiles,
    selectFile,
    deleteFile,
    uploadFile,
    setSearchQuery,
  } = useBrowser();

  const [viewMode, setViewMode] = useState<'grid' | 'list'>('grid');
  const [dragActive, setDragActive] = useState(false);

  const uploadMutation = useMutation({
    mutationFn: uploadFile,
    onSuccess: () => loadFiles(),
  });

  const deleteMutation = useMutation({
    mutationFn: deleteFile,
    onSuccess: () => loadFiles(),
  });

  const handleDrag = (e: React.DragEvent) => {
    e.preventDefault();
    e.stopPropagation();
    setDragActive(e.type === 'dragenter' || e.type === 'dragover');
  };

  const handleDrop = async (e: React.DragEvent) => {
    e.preventDefault();
    e.stopPropagation();
    setDragActive(false);

    const files = e.dataTransfer.files;
    for (let i = 0; i < files.length; i++) {
      if (files[i].type === 'application/pdf') {
        await uploadMutation.mutateAsync(files[i]);
      }
    }
  };

  const handleFileInputChange = async (
    e: React.ChangeEvent<HTMLInputElement>
  ) => {
    if (e.target.files) {
      for (let i = 0; i < e.target.files.length; i++) {
        await uploadMutation.mutateAsync(e.target.files[i]);
      }
    }
  };

  if (loading) {
    return <div className="p-4">Loading files...</div>;
  }

  return (
    <div className="flex flex-col h-full gap-4">
      {/* Header with Search and Controls */}
      <div className="flex items-center gap-4 p-4 bg-gray-50 rounded-lg">
        <div className="flex-1 relative">
          <Search className="absolute left-3 top-1/2 transform -translate-y-1/2 text-gray-400" />
          <input
            type="text"
            placeholder="Search files..."
            value={searchQuery}
            onChange={(e) => setSearchQuery(e.target.value)}
            className="w-full pl-10 pr-4 py-2 border rounded-lg"
          />
        </div>

        <div className="flex gap-2">
          <button
            onClick={() => setViewMode('grid')}
            className={`p-2 rounded ${
              viewMode === 'grid' ? 'bg-blue-500 text-white' : 'bg-gray-200'
            }`}
          >
            <Grid size={20} />
          </button>
          <button
            onClick={() => setViewMode('list')}
            className={`p-2 rounded ${
              viewMode === 'list' ? 'bg-blue-500 text-white' : 'bg-gray-200'
            }`}
          >
            <ListIcon size={20} />
          </button>
        </div>
      </div>

      {/* Upload Area */}
      <div
        onDragEnter={handleDrag}
        onDragLeave={handleDrag}
        onDragOver={handleDrag}
        onDrop={handleDrop}
        className={`p-8 border-2 border-dashed rounded-lg text-center transition ${
          dragActive
            ? 'border-blue-500 bg-blue-50'
            : 'border-gray-300 bg-white'
        }`}
      >
        <Upload className="mx-auto mb-2" size={24} />
        <p className="text-gray-600">
          Drag and drop PDFs here or{' '}
          <label className="text-blue-500 cursor-pointer">
            click to select
            <input
              type="file"
              multiple
              accept=".pdf"
              onChange={handleFileInputChange}
              className="hidden"
            />
          </label>
        </p>
        {uploadMutation.isPending && (
          <p className="text-sm text-gray-500 mt-2">Uploading...</p>
        )}
      </div>

      {error && (
        <div className="p-4 bg-red-50 text-red-700 rounded-lg">{error}</div>
      )}

      {/* Files Grid/List */}
      <div
        className={
          viewMode === 'grid'
            ? 'grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4'
            : 'flex flex-col gap-2'
        }
      >
        {files.map((file) => (
          <FileCard
            key={file.id}
            file={file}
            isSelected={selectedFile?.id === file.id}
            onSelect={() => selectFile(file)}
            onDelete={() => deleteMutation.mutate(file.id)}
            viewMode={viewMode}
          />
        ))}
      </div>

      {files.length === 0 && !loading && (
        <div className="text-center py-8 text-gray-500">
          No PDF files found
        </div>
      )}
    </div>
  );
}

interface FileCardProps {
  file: FileInfo;
  isSelected: boolean;
  onSelect: () => void;
  onDelete: () => void;
  viewMode: 'grid' | 'list';
}

function FileCard({
  file,
  isSelected,
  onSelect,
  onDelete,
  viewMode,
}: FileCardProps) {
  if (viewMode === 'list') {
    return (
      <div
        className={`flex items-center justify-between p-4 border rounded-lg cursor-pointer ${
          isSelected ? 'bg-blue-50 border-blue-500' : 'hover:bg-gray-50'
        }`}
        onClick={onSelect}
      >
        <div className="flex-1">
          <h3 className="font-medium">{file.name}</h3>
          <p className="text-sm text-gray-500">
            {file.pages} pages • {formatFileSize(file.size)}
          </p>
        </div>
        <button
          onClick={(e) => {
            e.stopPropagation();
            onDelete();
          }}
          className="p-2 text-red-500 hover:bg-red-50 rounded"
        >
          <Trash2 size={18} />
        </button>
      </div>
    );
  }

  return (
    <div
      className={`p-4 border rounded-lg cursor-pointer transition ${
        isSelected ? 'bg-blue-50 border-blue-500' : 'hover:shadow-md'
      }`}
      onClick={onSelect}
    >
      <div className="aspect-video bg-gray-200 rounded mb-2 flex items-center justify-center">
        <span className="text-gray-500 text-sm">{file.pages} pages</span>
      </div>
      <h3 className="font-medium truncate">{file.name}</h3>
      <p className="text-xs text-gray-500 mt-1">
        {formatFileSize(file.size)}
      </p>
      <button
        onClick={(e) => {
          e.stopPropagation();
          onDelete();
        }}
        className="mt-2 w-full p-2 text-red-500 hover:bg-red-50 rounded text-sm"
      >
        <Trash2 size={16} className="inline mr-1" />
        Delete
      </button>
    </div>
  );
}

function formatFileSize(bytes: number): string {
  if (bytes < 1024) return `${bytes} B`;
  if (bytes < 1024 * 1024) return `${(bytes / 1024).toFixed(1)} KB`;
  return `${(bytes / (1024 * 1024)).toFixed(1)} MB`;
}
```

## API Route for File Upload

```typescript
// src/app/api/files/upload/route.ts
import { NextRequest, NextResponse } from 'next/server';
import { prisma } from '@/lib/prisma';
import { writeFile } from 'fs/promises';
import { join } from 'path';
import { v4 as uuidv4 } from 'uuid';

export async function POST(request: NextRequest) {
  try {
    const formData = await request.formData();
    const file = formData.get('file') as File;

    if (!file) {
      return NextResponse.json(
        { error: 'No file provided' },
        { status: 400 }
      );
    }

    if (file.type !== 'application/pdf') {
      return NextResponse.json(
        { error: 'Only PDF files are allowed' },
        { status: 400 }
      );
    }

    const bytes = await file.arrayBuffer();
    const buffer = Buffer.from(bytes);

    // Save file
    const fileId = uuidv4();
    const fileName = `${fileId}.pdf`;
    const filePath = join(process.cwd(), 'public', 'uploads', fileName);

    await writeFile(filePath, buffer);

    // Create database record
    const pdfFile = await prisma.file.create({
      data: {
        name: file.name,
        size: buffer.length,
        path: `/uploads/${fileName}`,
        userId: request.headers.get('x-user-id') || 'anonymous',
      },
    });

    return NextResponse.json(pdfFile);
  } catch (error) {
    console.error('Upload error:', error);
    return NextResponse.json(
      { error: 'Upload failed' },
      { status: 500 }
    );
  }
}
```

## Related

- ARCHITECTURE.md - Complete architecture
- patterns/SERVICE_LAYER.md - API services
- patterns/HOOKS_PATTERN.md - Custom hooks for file management
