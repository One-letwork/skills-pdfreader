# XML Configurations - PdfReaderPro

**Complete XML configuration files for FileProvider, backup rules, and data extraction.**

---

## 📁 file_paths.xml (FileProvider Paths)

**Location**: `app/src/main/res/xml/file_paths.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <external-path name="external_files" path="."/>
    <cache-path name="cache" path="."/>
    <external-files-path name="downloads" path="updates/"/>
</paths>
```

### Path Elements Explained

#### 1. external-path
```xml
<external-path name="external_files" path="."/>
```
- **Maps to**: Root of external storage (`/storage/emulated/0/`)
- **Purpose**: Share PDFs from anywhere on device storage
- **Usage**: User-selected PDFs via file picker
- **Security**: Entire storage accessible (use with caution)

#### 2. cache-path
```xml
<cache-path name="cache" path="."/>
```
- **Maps to**: App's cache directory (`/data/data/com.rejowan.pdfreaderpro/cache/`)
- **Purpose**: Temporary PDF files (downloads, previews, exports)
- **Usage**: Sharing recently processed PDFs
- **Lifecycle**: Cleared by system when storage is low

#### 3. external-files-path
```xml
<external-files-path name="downloads" path="updates/"/>
```
- **Maps to**: App's external files directory (`/storage/emulated/0/Android/data/com.rejowan.pdfreaderpro/files/updates/`)
- **Purpose**: Downloaded app updates (.apk files)
- **Usage**: Self-update mechanism (GitHub releases)
- **Security**: Scoped to app's own directory

### All Available Path Types

| Element | Maps To | Example |
|---------|---------|---------|
| `<files-path>` | `Context.getFilesDir()` | `/data/data/.../files/` |
| `<cache-path>` | `Context.getCacheDir()` | `/data/data/.../cache/` |
| `<external-path>` | `Environment.getExternalStorageDirectory()` | `/storage/emulated/0/` |
| `<external-files-path>` | `Context.getExternalFilesDir(null)` | `/storage/.../Android/data/.../files/` |
| `<external-cache-path>` | `Context.getExternalCacheDir()` | `/storage/.../Android/data/.../cache/` |
| `<external-media-path>` | `Context.getExternalMediaDirs()` | `/storage/.../Android/media/...` |

### Usage Example in Code

```kotlin
// Get URI for a PDF file in external storage
val pdfFile = File("/storage/emulated/0/Documents/sample.pdf")
val uri = FileProvider.getUriForFile(
    context,
    "${context.packageName}.provider", // com.rejowan.pdfreaderpro.provider
    pdfFile
)

// Share the PDF
val shareIntent = Intent(Intent.ACTION_SEND).apply {
    type = "application/pdf"
    putExtra(Intent.EXTRA_STREAM, uri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}
startActivity(Intent.createChooser(shareIntent, "Share PDF"))
```

---

## 🔄 backup_rules.xml (Android 6-11 Backup)

**Location**: `app/src/main/res/xml/backup_rules.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<!--
   Sample backup rules file; uncomment and customize as necessary.
   See https://developer.android.com/guide/topics/data/autobackup
   for details.
   Note: This file is ignored for devices older than API 31
   See https://developer.android.com/about/versions/12/backup-restore
-->
<full-backup-content>
    <!--
   <include domain="sharedpref" path="."/>
   <exclude domain="sharedpref" path="device.xml"/>
-->
</full-backup-content>
```

### Current Configuration
- **Backup disabled**: `android:allowBackup="false"` in AndroidManifest.xml
- **Reason**: App manages its own data via Room database and DataStore
- **File intentionally minimal**: No includes/excludes defined

### How to Enable Backup (If Needed)

```xml
<full-backup-content>
    <!-- Include DataStore preferences -->
    <include domain="file" path="datastore/"/>
    
    <!-- Include Room database -->
    <include domain="database" path="pdf_database.db"/>
    
    <!-- Exclude temporary cache -->
    <exclude domain="cache" path="."/>
    
    <!-- Exclude sensitive data -->
    <exclude domain="sharedpref" path="sensitive_prefs.xml"/>
</full-backup-content>
```

### Backup Domains

| Domain | Description | Example Files |
|--------|-------------|---------------|
| `file` | `Context.getFilesDir()` | DataStore, exported PDFs |
| `database` | `Context.getDatabasePath()` | Room SQLite databases |
| `sharedpref` | `SharedPreferences` | User settings (legacy) |
| `cache` | `Context.getCacheDir()` | Temporary files |
| `external` | `Context.getExternalFilesDir()` | PDFs, documents |
| `root` | Root directory | All of the above |

### When to Use

✅ **Enable backup if:**
- User settings should persist across devices
- PDF annotations/bookmarks stored in database
- Recent files list should transfer to new device

❌ **Disable backup if:**
- App data is user-specific (device ID, local paths)
- Large databases (>25MB quota per app)
- Sensitive data (encryption keys, tokens)

---

## 🔐 data_extraction_rules.xml (Android 12+ Backup)

**Location**: `app/src/main/res/xml/data_extraction_rules.xml`

```xml
<?xml version="1.0" encoding="utf-8"?><!--
   Sample data extraction rules file; uncomment and customize as necessary.
   See https://developer.android.com/about/versions/12/backup-restore#xml-changes
   for details.
-->
<data-extraction-rules>
    <cloud-backup>
        <!-- TODO: Use <include> and <exclude> to control what is backed up.
        <include .../>
        <exclude .../>
        -->
    </cloud-backup>
    <!--
    <device-transfer>
        <include .../>
        <exclude .../>
    </device-transfer>
    -->
</data-extraction-rules>
```

### Android 12+ Changes

**Two Backup Types**:
1. **Cloud Backup**: Google Drive backup (automatic, user-controlled)
2. **Device Transfer**: Direct device-to-device transfer (cable, WiFi)

**Key Differences from Old System**:
- More granular control (separate rules for cloud vs. transfer)
- Better performance (incremental backups)
- User visibility (users see what's being backed up)

### How to Enable Cloud Backup

```xml
<data-extraction-rules>
    <cloud-backup>
        <!-- Include Room database -->
        <include domain="database" path="pdf_database.db"/>
        
        <!-- Include DataStore preferences -->
        <include domain="file" path="datastore/"/>
        
        <!-- Exclude cache and temp files -->
        <exclude domain="cache" path="."/>
        <exclude domain="file" path="temp/"/>
    </cloud-backup>
    
    <device-transfer>
        <!-- Transfer everything except cache -->
        <include domain="file" path="."/>
        <include domain="database" path="."/>
        <exclude domain="cache" path="."/>
    </device-transfer>
</data-extraction-rules>
```

### Current Implementation

**Status**: Backup disabled globally in AndroidManifest.xml
```xml
android:allowBackup="false"
```

**Why?**
- App manages its own data lifecycle
- PDFs are large files (exceed 25MB quota)
- User can re-import PDFs manually
- Settings are minimal (dark mode, layout preferences)

### Best Practices

1. **Small App Data Only**: Backup only settings, not large files
2. **Test Restore**: Verify app works after restore on new device
3. **Handle Missing Data**: Don't crash if backup doesn't restore
4. **Respect User Privacy**: Exclude sensitive data (passwords, tokens)
5. **Document Backup**: Inform users what data is backed up

---

## 🌐 Web Equivalent

### Service Worker Cache (Progressive Web App)

```javascript
// public/sw.js
const CACHE_NAME = 'pdf-reader-v1';
const ASSETS_TO_CACHE = [
  '/',
  '/index.html',
  '/styles.css',
  '/app.js',
  '/pdfjs/build/pdf.worker.js',
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME).then((cache) => {
      return cache.addAll(ASSETS_TO_CACHE);
    })
  );
});

// File sharing via Web Share API
async function sharePDF(pdfBlob, filename) {
  const file = new File([pdfBlob], filename, { type: 'application/pdf' });
  
  if (navigator.canShare && navigator.canShare({ files: [file] })) {
    await navigator.share({
      files: [file],
      title: 'Share PDF',
      text: 'Check out this PDF document',
    });
  }
}
```

### IndexedDB Backup Strategy

```typescript
// lib/backup.ts
export async function exportBackup() {
  const db = await openDB('pdf-reader-db');
  const data = {
    pdfs: await db.getAll('pdfs'),
    settings: await db.getAll('settings'),
    annotations: await db.getAll('annotations'),
  };
  
  const blob = new Blob([JSON.stringify(data)], { type: 'application/json' });
  const url = URL.createObjectURL(blob);
  
  const a = document.createElement('a');
  a.href = url;
  a.download = `backup-${Date.now()}.json`;
  a.click();
}

export async function importBackup(file: File) {
  const text = await file.text();
  const data = JSON.parse(text);
  
  const db = await openDB('pdf-reader-db');
  await db.clear('pdfs');
  await db.clear('settings');
  await db.clear('annotations');
  
  for (const pdf of data.pdfs) await db.add('pdfs', pdf);
  for (const setting of data.settings) await db.add('settings', setting);
  for (const annotation of data.annotations) await db.add('annotations', annotation);
}
```

---

## 🖥️ Desktop Equivalent (Tauri)

### File Sharing

```rust
// src-tauri/src/main.rs
use tauri::api::dialog::FileDialogBuilder;

#[tauri::command]
async fn share_pdf(path: String) -> Result<(), String> {
    // Copy file to system share location
    let share_dir = std::env::temp_dir().join("pdf_share");
    std::fs::create_dir_all(&share_dir).map_err(|e| e.to_string())?;
    
    let dest = share_dir.join(std::path::Path::new(&path).file_name().unwrap());
    std::fs::copy(&path, &dest).map_err(|e| e.to_string())?;
    
    // Open system share dialog (platform-specific)
    #[cfg(target_os = "windows")]
    std::process::Command::new("explorer")
        .arg("/select,")
        .arg(&dest)
        .spawn()
        .map_err(|e| e.to_string())?;
    
    Ok(())
}
```

### Backup/Restore

```rust
// src-tauri/src/backup.rs
use serde::{Deserialize, Serialize};
use std::fs;

#[derive(Serialize, Deserialize)]
struct Backup {
    version: String,
    pdfs: Vec<PdfRecord>,
    settings: Settings,
    annotations: Vec<Annotation>,
}

pub fn export_backup(db_path: &str) -> Result<String, Box<dyn std::error::Error>> {
    let backup = Backup {
        version: env!("CARGO_PKG_VERSION").to_string(),
        pdfs: query_all_pdfs(db_path)?,
        settings: query_settings(db_path)?,
        annotations: query_all_annotations(db_path)?,
    };
    
    let json = serde_json::to_string_pretty(&backup)?;
    let backup_path = format!("backup-{}.json", chrono::Utc::now().timestamp());
    fs::write(&backup_path, json)?;
    
    Ok(backup_path)
}

pub fn import_backup(backup_path: &str, db_path: &str) -> Result<(), Box<dyn std::error::Error>> {
    let json = fs::read_to_string(backup_path)?;
    let backup: Backup = serde_json::from_str(&json)?;
    
    // Clear existing data
    clear_database(db_path)?;
    
    // Import backup data
    insert_pdfs(db_path, &backup.pdfs)?;
    insert_settings(db_path, &backup.settings)?;
    insert_annotations(db_path, &backup.annotations)?;
    
    Ok(())
}
```

---

## ✅ Configuration Checklist

### file_paths.xml
- [ ] Copy to `app/src/main/res/xml/`
- [ ] Update paths to match your app's file structure
- [ ] Test FileProvider URIs with `getUriForFile()`
- [ ] Verify file sharing works (email, messaging apps)

### backup_rules.xml
- [ ] Copy to `app/src/main/res/xml/`
- [ ] Decide: enable or disable backup?
- [ ] If enabled: define include/exclude rules
- [ ] Test backup on Android 6-11 devices
- [ ] Test restore on new device

### data_extraction_rules.xml
- [ ] Copy to `app/src/main/res/xml/`
- [ ] Decide: enable or disable backup?
- [ ] If enabled: separate cloud-backup and device-transfer rules
- [ ] Test backup on Android 12+ devices
- [ ] Verify 25MB quota not exceeded

---

## 📚 Related Documentation

- [ANDROID_MANIFEST.md](./ANDROID_MANIFEST.md) - Manifest configuration
- [BUILD_CONFIGURATION.md](./BUILD_CONFIGURATION.md) - Gradle build setup
- [PERMISSIONS_GUIDE.md](../guides/PERMISSIONS_GUIDE.md) - Runtime permissions
