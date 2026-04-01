# Resource Structure - PdfReaderPro

## 📁 Complete Directory Structure

```
res/
├── drawable/           # Vector drawables and images
│   └── img_splash_logo.png (864x864, 28KB)
├── drawable-night/     # Dark mode assets
├── mipmap-mdpi/        # Launcher icons (48x48)
├── mipmap-hdpi/        # Launcher icons (72x72)
├── mipmap-xhdpi/       # Launcher icons (96x96)
├── mipmap-xxhdpi/      # Launcher icons (144x144)
├── mipmap-xxxhdpi/     # Launcher icons (192x192)
├── mipmap-anydpi-v26/  # Adaptive icons (XML)
├── values/             # Default resources
│   ├── colors.xml      # Color definitions
│   ├── strings.xml     # All UI text (1,094 strings)
│   └── themes.xml      # Material 3 themes
├── values-night/       # Dark mode resources
│   ├── colors.xml      # Dark mode colors
│   └── themes.xml      # Dark theme
└── xml/                # Configuration XMLs
    ├── file_paths.xml
    ├── backup_rules.xml
    └── data_extraction_rules.xml
```

## 📝 Key Resource Files

### colors.xml (values/)
```xml
<color name="colorPrimary">#7A59DA</color>
<color name="colorAccent">#7A59DA</color>
<color name="bgColor">#FFFFFF</color>
<color name="ic_launcher_background">#7A59DA</color>
```

### colors.xml (values-night/)
```xml
<color name="colorPrimary">#7372C3</color>
<color name="colorAccent">#7372C3</color>
<color name="bgColor">#121212</color>
```

### themes.xml (Base Theme)
```xml
<style name="Theme.PDFReaderPro" parent="Theme.Material3.DayNight">
    <item name="colorPrimary">@color/colorPrimary</item>
    <item name="android:statusBarColor">@android:color/transparent</item>
</style>

<style name="Theme.PDFReaderPro.Splash" parent="Theme.SplashScreen">
    <item name="windowSplashScreenBackground">@color/bgColor</item>
    <item name="windowSplashScreenAnimatedIcon">@drawable/img_splash_logo</item>
    <item name="postSplashScreenTheme">@style/Theme.PDFReaderPro</item>
</style>
```

## 🎨 Asset Types

### Images
- `drawable/img_splash_logo.png` - 864x864px splash logo

### Icons
- Launcher icons in 5 densities (mdpi, hdpi, xhdpi, xxhdpi, xxxhdpi)
- WebP format for efficiency
- Adaptive icons with XML

### PDF.js Assets (not in res/)
Location: `assets/com/rejowan/mozilla/pdfjs/`
- 68 SVG icons
- pdf.worker.js (1.5 MB)
- viewer.html, viewer.js, viewer.css

## 🌐 Web Equivalent

```
public/
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── favicon.ico
├── images/
│   └── splash-logo.png
└── pdfjs/
    ├── pdf.worker.js
    └── pdf.mjs

app/
└── i18n/
    ├── en.json
    ├── es.json
    └── fr.json
```

## 🖥️ Desktop Equivalent (Tauri)

```
src-tauri/
└── icons/
    ├── icon.png (1024x1024)
    ├── icon.ico (Windows)
    ├── icon.icns (macOS)
    └── 128x128.png (Linux)

public/
├── images/
│   └── splash.png
└── locales/
    ├── en.json
    └── es.json
```

## ✅ Replication Checklist

- [ ] Copy `values/` directory (colors, strings, themes)
- [ ] Copy `values-night/` for dark mode
- [ ] Copy `xml/` configuration files
- [ ] Copy `drawable/` images
- [ ] Generate launcher icons (5 densities)
- [ ] Copy PDF.js assets from `assets/`
- [ ] Test resource loading in code
- [ ] Verify dark mode switching works
- [ ] Test strings in all UI components

**Total Size**: ~400 KB (excluding PDF.js assets ~5 MB)
