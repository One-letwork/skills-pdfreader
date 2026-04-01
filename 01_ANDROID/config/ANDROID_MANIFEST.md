# AndroidManifest.xml - PdfReaderPro Configuration

**Complete manifest configuration with permissions, FileProvider, and intent filters.**

---

## 📋 Complete AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <!-- ===== PERMISSIONS ===== -->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
    <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
    <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
    <uses-permission
        android:name="android.permission.MANAGE_EXTERNAL_STORAGE"
        tools:ignore="ScopedStorage" />

    <application
        android:name=".appClasses.MyApplication"
        android:allowBackup="false"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:fullBackupOnly="false"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:largeHeap="true"
        android:requestLegacyExternalStorage="true"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:hardwareAccelerated="true"
        android:theme="@style/Theme.PDFReaderPro"
        tools:targetApi="31">

        <!-- ===== FILE PROVIDER ===== -->
        <provider
            android:name="androidx.core.content.FileProvider"
            android:authorities="${applicationId}.provider"
            android:exported="false"
            android:grantUriPermissions="true">
            <meta-data
                android:name="android.support.FILE_PROVIDER_PATHS"
                android:resource="@xml/file_paths" />
        </provider>

        <!-- ===== MAIN ACTIVITY ===== -->
        <activity
            android:name=".presentation.MainActivity"
            android:exported="true"
            android:configChanges="orientation|screenSize"
            android:screenOrientation="fullUser"
            android:theme="@style/Theme.PDFReaderPro.Splash">

            <!-- View PDF files from other apps -->
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />

                <data android:mimeType="application/pdf" />
                <data android:scheme="content" />
                <data android:scheme="file" />
            </intent-filter>

            <!-- Receive PDF files from other apps (Share) -->
            <intent-filter>
                <action android:name="android.intent.action.SEND" />
                <category android:name="android.intent.category.DEFAULT" />
                <data android:mimeType="application/pdf" />
            </intent-filter>

            <!-- App launcher -->
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <!-- ===== ERROR ACTIVITY ===== -->
        <activity
            android:name=".presentation.ErrorActivity"
            android:exported="false"
            android:theme="@style/Theme.PDFReaderPro"
            android:configChanges="orientation|screenSize" />

    </application>

</manifest>
```

---

## 🔑 Permissions Explained

### INTERNET
```xml
<uses-permission android:name="android.permission.INTERNET" />
```
- **Purpose**: Download PDF files, check for updates, fetch open-source licenses
- **Required**: Yes (for GitHub API and remote PDFs)
- **Runtime**: No (granted at install time)

### REQUEST_INSTALL_PACKAGES
```xml
<uses-permission android:name="android.permission.REQUEST_INSTALL_PACKAGES" />
```
- **Purpose**: Install app updates downloaded from GitHub releases
- **Required**: Optional (only if supporting self-updates)
- **Runtime**: No (granted at install time)

### READ_EXTERNAL_STORAGE
```xml
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```
- **Purpose**: Access PDF files in external storage (Android 10 and below)
- **Required**: Yes (for file access on older devices)
- **Runtime**: Yes (request at runtime for Android 6+)
- **Notes**: Not needed on Android 11+ with scoped storage

### WRITE_EXTERNAL_STORAGE
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```
- **Purpose**: Save edited PDFs to external storage (Android 10 and below)
- **Required**: Yes (for file operations on older devices)
- **Runtime**: Yes (request at runtime for Android 6+)
- **Notes**: Not needed on Android 11+ with scoped storage

### MANAGE_EXTERNAL_STORAGE
```xml
<uses-permission
    android:name="android.permission.MANAGE_EXTERNAL_STORAGE"
    tools:ignore="ScopedStorage" />
```
- **Purpose**: Full file system access (Android 11+)
- **Required**: Yes (for accessing all PDFs on device)
- **Runtime**: Yes (special permission, requires Settings screen)
- **Notes**: 
  - Must be justified in Play Store listing
  - User redirected to Settings to grant manually
  - Alternative: Use `ACTION_OPEN_DOCUMENT` (no permission needed)

---

## 📂 Application Configuration

### Custom Application Class
```kotlin
android:name=".appClasses.MyApplication"
```
- **Purpose**: Initialize Koin DI, Timber logging, and global app state
- **Location**: `app/src/main/java/com/rejowan/pdfreaderpro/appClasses/MyApplication.kt`

### Backup Configuration
```kotlin
android:allowBackup="false"
android:fullBackupOnly="false"
android:dataExtractionRules="@xml/data_extraction_rules"
android:fullBackupContent="@xml/backup_rules"
```
- **allowBackup="false"**: Disables auto-backup (app manages its own data)
- **fullBackupOnly="false"**: Supports legacy backup methods
- **dataExtractionRules**: Android 12+ backup/restore rules
- **fullBackupContent**: Pre-Android 12 backup rules

### Performance Optimizations
```kotlin
android:largeHeap="true"
android:hardwareAccelerated="true"
android:requestLegacyExternalStorage="true"
```
- **largeHeap**: Allows app to use more memory (important for large PDFs)
- **hardwareAccelerated**: Enables GPU rendering (smoother UI and PDF rendering)
- **requestLegacyExternalStorage**: Uses legacy file access on Android 10 (deprecated on 11+)

### Internationalization
```kotlin
android:supportsRtl="true"
```
- Supports right-to-left languages (Arabic, Hebrew, etc.)
- UI automatically mirrors for RTL locales

---

## 📁 FileProvider Configuration

### Provider Declaration
```xml
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.provider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
```

**Purpose**: Share PDF files securely with other apps (email, messaging, etc.)

**Key Attributes**:
- `authorities`: Unique identifier (uses app's package name + ".provider")
- `exported="false"`: Not accessible by other apps directly
- `grantUriPermissions="true"`: Grants temporary access to shared files

### file_paths.xml
```xml
<?xml version="1.0" encoding="utf-8"?>
<paths>
    <external-path name="external_files" path="."/>
    <cache-path name="cache" path="."/>
    <external-files-path name="downloads" path="updates/"/>
</paths>
```

**Path Types**:
- `external-path`: Entire external storage (`/storage/emulated/0/`)
- `cache-path`: App's cache directory (`/data/data/.../cache/`)
- `external-files-path`: App's external files directory (`/storage/emulated/0/Android/data/.../files/`)

**Usage Example**:
```kotlin
val uri = FileProvider.getUriForFile(
    context,
    "${context.packageName}.provider",
    pdfFile
)
val shareIntent = Intent(Intent.ACTION_SEND).apply {
    type = "application/pdf"
    putExtra(Intent.EXTRA_STREAM, uri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}
startActivity(Intent.createChooser(shareIntent, "Share PDF"))
```

---

## 🎯 Intent Filters

### 1. View PDF Files (Default PDF Viewer)
```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="application/pdf" />
    <data android:scheme="content" />
    <data android:scheme="file" />
</intent-filter>
```

**Triggers**:
- User taps PDF file in file manager
- Browser downloads PDF and user taps "Open"
- Email app opens PDF attachment

**Handles**:
- `content://` URIs (from FileProvider, MediaStore)
- `file://` URIs (legacy, deprecated on Android 7+)

### 2. Receive Shared PDFs
```xml
<intent-filter>
    <action android:name="android.intent.action.SEND" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="application/pdf" />
</intent-filter>
```

**Triggers**:
- User shares PDF from another app (Share Sheet)
- Email app forwards PDF attachment

**Code to Handle**:
```kotlin
// In MainActivity.onCreate()
if (intent?.action == Intent.ACTION_SEND) {
    val uri = intent.getParcelableExtra<Uri>(Intent.EXTRA_STREAM)
    // Open PDF from shared URI
}
```

### 3. App Launcher
```xml
<intent-filter>
    <action android:name="android.intent.action.MAIN" />
    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

**Triggers**:
- User taps app icon in launcher

---

## 🎨 Activity Configuration

### MainActivity
```xml
<activity
    android:name=".presentation.MainActivity"
    android:exported="true"
    android:configChanges="orientation|screenSize"
    android:screenOrientation="fullUser"
    android:theme="@style/Theme.PDFReaderPro.Splash">
```

**Key Attributes**:
- `exported="true"`: Can be launched by other apps (required for intent filters)
- `configChanges="orientation|screenSize"`: Activity handles rotation manually (prevents restart)
- `screenOrientation="fullUser"`: Supports all orientations (portrait, landscape, reverse)
- `theme="@style/Theme.PDFReaderPro.Splash"`: Uses splash screen theme on launch

### ErrorActivity
```xml
<activity
    android:name=".presentation.ErrorActivity"
    android:exported="false"
    android:theme="@style/Theme.PDFReaderPro"
    android:configChanges="orientation|screenSize" />
```

**Purpose**: Global error handler (crashes, uncaught exceptions)

**Key Attributes**:
- `exported="false"`: Cannot be launched by other apps
- Standard theme (no splash screen)

---

## 🌐 Web Equivalent (Next.js)

```typescript
// next.config.js
module.exports = {
  // Equivalent to largeHeap
  experimental: {
    largePageDataBytes: 128 * 1024, // 128KB
  },
  
  // Equivalent to hardwareAccelerated
  compiler: {
    reactRemoveProperties: false,
  },
  
  // Equivalent to permissions
  headers: async () => [
    {
      source: '/:path*',
      headers: [
        { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
      ],
    },
  ],
}

// app/manifest.ts (PWA manifest)
export default function manifest() {
  return {
    name: 'PDF Reader Pro',
    short_name: 'PDF Pro',
    icons: [
      { src: '/icon-192.png', sizes: '192x192', type: 'image/png' },
      { src: '/icon-512.png', sizes: '512x512', type: 'image/png' },
    ],
    file_handlers: [
      {
        action: '/open',
        accept: { 'application/pdf': ['.pdf'] },
      },
    ],
  }
}
```

---

## 🖥️ Desktop Equivalent (Tauri)

```json
// tauri.conf.json
{
  "tauri": {
    "allowlist": {
      "all": false,
      "fs": {
        "all": true,
        "scope": ["$DOCUMENT/*"]
      },
      "dialog": {
        "all": true,
        "open": true,
        "save": true
      },
      "http": {
        "all": true,
        "scope": ["https://**"]
      }
    },
    "bundle": {
      "identifier": "com.rejowan.pdfreaderpro",
      "icon": ["icons/icon.png"],
      "targets": ["msi", "deb"],
      "windows": {
        "allowDowngrades": false,
        "webviewInstallMode": {
          "type": "embedBootstrapper"
        }
      }
    },
    "windows": [
      {
        "title": "PDF Reader Pro",
        "width": 1200,
        "height": 800,
        "fileDropEnabled": true,
        "resizable": true
      }
    ]
  }
}
```

---

## ✅ Manifest Checklist

- [ ] Update `namespace` to match your package name
- [ ] Update `applicationId` in build.gradle.kts
- [ ] Copy FileProvider configuration and `file_paths.xml`
- [ ] Copy backup rules (`backup_rules.xml`, `data_extraction_rules.xml`)
- [ ] Update app icon (`ic_launcher`, `ic_launcher_round`)
- [ ] Update `app_name` string resource
- [ ] Implement `MyApplication.kt` custom application class
- [ ] Handle intent data in `MainActivity` (VIEW, SEND actions)
- [ ] Request runtime permissions (MANAGE_EXTERNAL_STORAGE on Android 11+)
- [ ] Test all intent filters (file open, share, launcher)
- [ ] Justify MANAGE_EXTERNAL_STORAGE if publishing to Play Store

---

## 📚 Related Documentation

- [BUILD_CONFIGURATION.md](./BUILD_CONFIGURATION.md) - Gradle build configuration
- [XML_CONFIGS.md](./XML_CONFIGS.md) - Backup rules and FileProvider paths
- [PERMISSIONS_GUIDE.md](../guides/PERMISSIONS_GUIDE.md) - Runtime permission handling
