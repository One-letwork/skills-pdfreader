# Launcher Icons - PdfReaderPro

## 📱 Icon Sizes & Densities

### Adaptive Icons (Android 8.0+)
- **Format**: WebP (smaller size, better quality)
- **Shape**: Adaptive (round, squircle, square based on device)

| Density | Size | Files |
|---------|------|-------|
| mdpi | 48x48 | ic_launcher.webp, ic_launcher_foreground.webp |
| hdpi | 72x72 | ic_launcher.webp, ic_launcher_foreground.webp |
| xhdpi | 96x96 | ic_launcher.webp, ic_launcher_foreground.webp |
| xxhdpi | 144x144 | ic_launcher.webp, ic_launcher_foreground.webp |
| xxxhdpi | 192x192 | ic_launcher.webp, ic_launcher_foreground.webp |

### Adaptive Icon XML (mipmap-anydpi-v26/)
```xml
<!-- ic_launcher.xml -->
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/ic_launcher_background"/>
    <foreground android:drawable="@mipmap/ic_launcher_foreground"/>
</adaptive-icon>

<!-- ic_launcher_round.xml -->
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/ic_launcher_background"/>
    <foreground android:drawable="@mipmap/ic_launcher_foreground"/>
</adaptive-icon>
```

## 🎨 Icon Design

**Background Color**: `#7A59DA` (Primary purple)

**Foreground**: PDF icon with transparent background (864x864px safe zone)

## 🌐 Web Equivalent

```json
// public/manifest.json
{
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/icon-maskable-192.png", "sizes": "192x192", "type": "image/png", "purpose": "maskable" },
    { "src": "/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

## 🖥️ Desktop Equivalent

**Tauri**: Generate from single 1024x1024 PNG
- Windows ICO: 16, 32, 48, 64, 128, 256
- Linux PNG: 32, 128, 256, 512
- macOS ICNS: Multiple sizes

## ✅ Checklist
- [ ] Design 432x432 foreground (108px safe zone padding)
- [ ] Set background color (#7A59DA)
- [ ] Generate 5 densities (mdpi to xxxhdpi)
- [ ] Test on different device shapes
- [ ] Export as WebP for smaller size
- [ ] Create adaptive-icon XML files

**Icon Generator**: Use Android Studio Image Asset tool
