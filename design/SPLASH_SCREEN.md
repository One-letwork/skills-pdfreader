# Splash Screen - PDF Reader Pro

## 🚀 Configuración Android 12+ Splash Screen API

### Recursos Necesarios

#### Logo Splash
**Archivo**: `app/src/main/res/drawable/img_splash_logo.png`  
**Dimensiones**: 864x864 px  
**Formato**: PNG con transparencia (RGBA)  
**Tamaño**: 28 KB  
**Propósito**: Icono animado que aparece durante el splash

### Configuración en themes.xml

#### Light Mode

```xml
<!-- app/src/main/res/values/themes.xml -->
<?xml version="1.0" encoding="utf-8"?>
<resources>

    <!-- Base app theme - minimal for Compose app -->
    <style name="Theme.PDFReaderPro" parent="android:Theme.Material.Light.NoActionBar">
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:windowLightStatusBar">true</item>
    </style>

    <!-- Splash screen theme for Android 12+ Splash Screen API -->
    <style name="Theme.PDFReaderPro.Splash" parent="Theme.SplashScreen">
        <item name="windowSplashScreenBackground">@color/bgColor</item>
        <item name="windowSplashScreenAnimatedIcon">@drawable/img_splash_logo</item>
        <item name="postSplashScreenTheme">@style/Theme.PDFReaderPro</item>
    </style>

</resources>
```

**Propiedades**:
- `windowSplashScreenBackground`: Color de fondo (`#FFFFFF` en light)
- `windowSplashScreenAnimatedIcon`: Logo central
- `postSplashScreenTheme`: Tema después del splash

#### Dark Mode

```xml
<!-- app/src/main/res/values-night/themes.xml -->
<?xml version="1.0" encoding="utf-8"?>
<resources>

    <!-- Base app theme - minimal for Compose app (night) -->
    <style name="Theme.PDFReaderPro" parent="android:Theme.Material.NoActionBar">
        <item name="android:statusBarColor">@android:color/transparent</item>
        <item name="android:navigationBarColor">@android:color/transparent</item>
        <item name="android:windowLightStatusBar">false</item>
    </style>

    <!-- Splash screen theme for Android 12+ Splash Screen API (night) -->
    <style name="Theme.PDFReaderPro.Splash" parent="Theme.SplashScreen">
        <item name="windowSplashScreenBackground">@color/bgColor</item>
        <item name="windowSplashScreenAnimatedIcon">@drawable/img_splash_logo</item>
        <item name="postSplashScreenTheme">@style/Theme.PDFReaderPro</item>
    </style>

</resources>
```

**Propiedades**:
- `windowSplashScreenBackground`: Color de fondo (`#121212` en dark)
- Status bar icons en blanco (`windowLightStatusBar: false`)

---

## 📱 Configuración en AndroidManifest.xml

```xml
<application
    android:name=".appClasses.MyApplication"
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:theme="@style/Theme.PDFReaderPro.Splash"
    android:allowBackup="true"
    android:supportsRtl="true">
    
    <activity
        android:name=".presentation.MainActivity"
        android:exported="true"
        android:theme="@style/Theme.PDFReaderPro.Splash"
        android:launchMode="singleTop">
        
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
    
</application>
```

**Importante**: El tema `Theme.PDFReaderPro.Splash` se aplica tanto en `<application>` como en `<activity>`.

---

## 💻 Implementación en MainActivity

```kotlin
// presentation/MainActivity.kt
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        // Instalar splash screen ANTES de super.onCreate()
        val splashScreen = installSplashScreen()
        
        super.onCreate(savedInstanceState)
        
        // Mantener splash screen hasta que la app esté lista
        var keepSplashScreen = true
        splashScreen.setKeepOnScreenCondition { keepSplashScreen }
        
        setContent {
            PDFReaderProTheme {
                // Tu app content
                NavHost(...)
            }
        }
        
        // Opcional: Simular carga inicial
        lifecycleScope.launch {
            delay(500) // Tiempo mínimo de splash
            keepSplashScreen = false
        }
    }
}
```

### Con ViewModel de Inicialización

```kotlin
class MainActivity : ComponentActivity() {
    private val initViewModel: InitViewModel by viewModels()
    
    override fun onCreate(savedInstanceState: Bundle?) {
        val splashScreen = installSplashScreen()
        super.onCreate(savedInstanceState)
        
        // Mantener splash hasta que se complete la inicialización
        splashScreen.setKeepOnScreenCondition { 
            !initViewModel.isReady.value 
        }
        
        setContent {
            val isReady by initViewModel.isReady.collectAsState()
            
            PDFReaderProTheme {
                if (isReady) {
                    // Main content
                    AppNavigation()
                } else {
                    // Loading fallback (no debería verse)
                    Box(modifier = Modifier.fillMaxSize())
                }
            }
        }
    }
}

// InitViewModel.kt
class InitViewModel : ViewModel() {
    private val _isReady = MutableStateFlow(false)
    val isReady: StateFlow<Boolean> = _isReady.asStateFlow()
    
    init {
        viewModelScope.launch {
            // Cargar datos necesarios
            delay(100) // Simular carga
            _isReady.value = true
        }
    }
}
```

---

## 🎨 Personalización del Splash

### Animación Personalizada

```kotlin
splashScreen.setOnExitAnimationListener { splashScreenView ->
    val slideUp = ObjectAnimator.ofFloat(
        splashScreenView.view,
        View.TRANSLATION_Y,
        0f,
        -splashScreenView.view.height.toFloat()
    )
    slideUp.interpolator = AnticipateInterpolator()
    slideUp.duration = 400L
    
    slideUp.doOnEnd { 
        splashScreenView.remove() 
    }
    
    slideUp.start()
}
```

### Duración Mínima

```kotlin
private var splashScreenDismissed = false
private val minSplashTime = 1000L // 1 segundo

splashScreen.setKeepOnScreenCondition { 
    !splashScreenDismissed 
}

lifecycleScope.launch {
    delay(minSplashTime)
    splashScreenDismissed = true
}
```

---

## 🖼️ Especificaciones del Logo

### Dimensiones Recomendadas

| Versión | Tamaño | Uso |
|---------|--------|-----|
| **Estándar** | 864x864 px | Dispositivos normales |
| **Grande** | 1200x1200 px | Tablets |
| **Pequeño** | 432x432 px | Dispositivos low-end |

### Directrices de Diseño

1. **Forma**: Circular o cuadrada con bordes redondeados
2. **Margen interno**: 25% del tamaño total (safe zone)
3. **Fondo**: Transparente (el color viene del tema)
4. **Formato**: PNG con canal alpha
5. **Colores**: Usar colores del brand (#7A59DA)

### Crear Variantes

```
drawable/
  └── img_splash_logo.png (864x864)

drawable-mdpi/
  └── img_splash_logo.png (432x432)

drawable-hdpi/
  └── img_splash_logo.png (648x648)

drawable-xhdpi/
  └── img_splash_logo.png (864x864)

drawable-xxhdpi/
  └── img_splash_logo.png (1296x1296)

drawable-xxxhdpi/
  └── img_splash_logo.png (1728x1728)
```

**Nota**: En el proyecto actual solo hay una versión (drawable).

---

## 📦 Dependencias Necesarias

```kotlin
// build.gradle.kts (app level)
dependencies {
    implementation("androidx.core:core-splashscreen:1.0.1")
}
```

---

## 🔧 Compatibilidad

### Android 12+ (API 31+)
- Usa SplashScreen API nativa
- Splash system-managed
- Animaciones automáticas

### Android 11 y anterior (API 30-)
- Usa tema legacy con `windowBackground`
- No tiene animaciones nativas
- La librería `core-splashscreen` proporciona compatibilidad

```xml
<!-- Para API < 31 (legacy) -->
<style name="Theme.PDFReaderPro.Splash.Legacy" parent="Theme.PDFReaderPro">
    <item name="android:windowBackground">@drawable/splash_background</item>
</style>
```

```xml
<!-- drawable/splash_background.xml -->
<?xml version="1.0" encoding="utf-8"?>
<layer-list xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:drawable="@color/bgColor"/>
    <item>
        <bitmap
            android:gravity="center"
            android:src="@drawable/img_splash_logo"/>
    </item>
</layer-list>
```

---

## 🌐 Cross-Platform Equivalentes

### Web (Next.js)

```tsx
// app/loading.tsx
export default function Loading() {
  return (
    <div className="fixed inset-0 flex items-center justify-center bg-white dark:bg-[#121212]">
      <img 
        src="/images/splash-logo.png" 
        alt="Loading" 
        className="w-64 h-64 animate-pulse"
      />
    </div>
  );
}
```

### Desktop (Tauri)

```rust
// src-tauri/tauri.conf.json
{
  "tauri": {
    "windows": [{
      "splashscreen": {
        "src": "assets/splash-logo.png",
        "background": "#FFFFFF",
        "position": "center",
        "duration": 1000
      }
    }]
  }
}
```

---

## ✅ Checklist de Implementación

- [x] Logo splash creado (864x864 px)
- [x] Tema splash configurado (light/dark)
- [x] AndroidManifest actualizado
- [x] Dependencia core-splashscreen agregada
- [x] MainActivity con installSplashScreen()
- [x] Condición de retención configurada
- [ ] Animación de salida personalizada (opcional)
- [ ] Variantes de densidad del logo (opcional)

---

## 🎯 Mejores Prácticas

1. **Duración**: Mantener splash por 500-1000ms mínimo
2. **Logo simple**: No sobrecargar con detalles
3. **Transición suave**: Animar la salida del splash
4. **Cargar datos**: Usar el tiempo de splash para inicializar
5. **Consistencia**: Mismo logo en launcher icon y splash

---

## 📸 Resultado Visual

```
┌─────────────────────────────┐
│                             │
│         (Estado bar)        │
│                             │
│                             │
│                             │
│        ┌─────────┐          │
│        │         │          │
│        │  LOGO   │          │
│        │ 864x864 │          │
│        │         │          │
│        └─────────┘          │
│                             │
│                             │
│                             │
│                             │
│    (Background: #FFFFFF)    │
│                             │
└─────────────────────────────┘
```

---

## 📝 Notas Importantes

- El logo debe funcionar tanto en fondo blanco como negro
- Android 12+ muestra el splash automáticamente al lanzar
- El splash desaparece cuando la app llama a `setContent()`
- Usar `setKeepOnScreenCondition` para control fino
- No crear splash screens custom (deprecated en Android 12+)

---

## 🔗 Referencias

- [Android Splash Screens Guide](https://developer.android.com/develop/ui/views/launch/splash-screen)
- [Core SplashScreen Library](https://developer.android.com/jetpack/androidx/releases/core)
- [Material Design - Launch Screen](https://m3.material.io/foundations/layout/applying-layout/window-size-classes)
