# Sistema de Colores - PDF Reader Pro

## 🎨 Paleta de Colores Principal

### Colores Primarios

```xml
<!-- Light Mode -->
<color name="colorPrimary">#7A59DA</color>
<color name="colorAccent">#7A59DA</color>
<color name="bgColor">#FFFFFF</color>

<!-- Dark Mode -->
<color name="colorPrimary">#7372C3</color>
<color name="colorAccent">#7372C3</color>
<color name="bgColor">#121212</color>
```

### Análisis de Colores

#### Primary Color (Light): `#7A59DA`
- **RGB**: (122, 89, 218)
- **HSL**: (255°, 63%, 60%)
- **Nombre**: Purple/Violet
- **Uso**: Brand identity, botones principales, splash screen

#### Primary Color (Dark): `#7372C3`
- **RGB**: (115, 114, 195)
- **HSL**: (241°, 40%, 61%)
- **Nombre**: Muted Purple
- **Uso**: Brand identity en modo oscuro (menos intenso para OLED)

#### Background (Light): `#FFFFFF`
- **RGB**: (255, 255, 255)
- **Uso**: Fondo principal, superficies

#### Background (Dark): `#121212`
- **RGB**: (18, 18, 18)
- **Uso**: Fondo principal en modo oscuro (Material Design 3 standard)

---

## 🎭 Material Design 3 Color Scheme

### Generación de Paleta Completa

Basado en el color primario `#7A59DA`, aquí está la paleta Material Design 3 completa:

```kotlin
// ui/theme/Color.kt
val md_theme_light_primary = Color(0xFF7A59DA)
val md_theme_light_onPrimary = Color(0xFFFFFFFF)
val md_theme_light_primaryContainer = Color(0xFFEADDFF)
val md_theme_light_onPrimaryContainer = Color(0xFF21005E)

val md_theme_light_secondary = Color(0xFF625B71)
val md_theme_light_onSecondary = Color(0xFFFFFFFF)
val md_theme_light_secondaryContainer = Color(0xFFE8DEF8)
val md_theme_light_onSecondaryContainer = Color(0xFF1E192B)

val md_theme_light_tertiary = Color(0xFF7D5260)
val md_theme_light_onTertiary = Color(0xFFFFFFFF)
val md_theme_light_tertiaryContainer = Color(0xFFFFD8E4)
val md_theme_light_onTertiaryContainer = Color(0xFF370B1E)

val md_theme_light_error = Color(0xFFB3261E)
val md_theme_light_errorContainer = Color(0xFFF9DEDC)
val md_theme_light_onError = Color(0xFFFFFFFF)
val md_theme_light_onErrorContainer = Color(0xFF8C1D18)

val md_theme_light_background = Color(0xFFFFFFFF)
val md_theme_light_onBackground = Color(0xFF1C1B1F)
val md_theme_light_surface = Color(0xFFFFFFFF)
val md_theme_light_onSurface = Color(0xFF1C1B1F)

val md_theme_light_surfaceVariant = Color(0xFFE7E0EC)
val md_theme_light_onSurfaceVariant = Color(0xFF49454F)
val md_theme_light_outline = Color(0xFF79747E)
val md_theme_light_inverseOnSurface = Color(0xFFF4EFF4)
val md_theme_light_inverseSurface = Color(0xFF313033)
val md_theme_light_inversePrimary = Color(0xFFD0BCFF)

// Dark Theme
val md_theme_dark_primary = Color(0xFF7372C3)
val md_theme_dark_onPrimary = Color(0xFF3700B3)
val md_theme_dark_primaryContainer = Color(0xFF4F378B)
val md_theme_dark_onPrimaryContainer = Color(0xFFEADDFF)

val md_theme_dark_secondary = Color(0xFFCCC2DC)
val md_theme_dark_onSecondary = Color(0xFF332D41)
val md_theme_dark_secondaryContainer = Color(0xFF4A4458)
val md_theme_dark_onSecondaryContainer = Color(0xFFE8DEF8)

val md_theme_dark_tertiary = Color(0xFFEFB8C8)
val md_theme_dark_onTertiary = Color(0xFF492532)
val md_theme_dark_tertiaryContainer = Color(0xFF633B48)
val md_theme_dark_onTertiaryContainer = Color(0xFFFFD8E4)

val md_theme_dark_error = Color(0xFFF2B8B5)
val md_theme_dark_errorContainer = Color(0xFF8C1D18)
val md_theme_dark_onError = Color(0xFF601410)
val md_theme_dark_onErrorContainer = Color(0xFFF9DEDC)

val md_theme_dark_background = Color(0xFF121212)
val md_theme_dark_onBackground = Color(0xFFE6E1E5)
val md_theme_dark_surface = Color(0xFF121212)
val md_theme_dark_onSurface = Color(0xFFE6E1E5)

val md_theme_dark_surfaceVariant = Color(0xFF49454F)
val md_theme_dark_onSurfaceVariant = Color(0xFFCAC4D0)
val md_theme_dark_outline = Color(0xFF938F99)
val md_theme_dark_inverseOnSurface = Color(0xFF1C1B1F)
val md_theme_dark_inverseSurface = Color(0xFFE6E1E5)
val md_theme_dark_inversePrimary = Color(0xFF7A59DA)
```

---

## 🌓 Implementación de Temas

### Light Theme Definition

```kotlin
// ui/theme/Theme.kt
private val LightColorScheme = lightColorScheme(
    primary = md_theme_light_primary,
    onPrimary = md_theme_light_onPrimary,
    primaryContainer = md_theme_light_primaryContainer,
    onPrimaryContainer = md_theme_light_onPrimaryContainer,
    
    secondary = md_theme_light_secondary,
    onSecondary = md_theme_light_onSecondary,
    secondaryContainer = md_theme_light_secondaryContainer,
    onSecondaryContainer = md_theme_light_onSecondaryContainer,
    
    tertiary = md_theme_light_tertiary,
    onTertiary = md_theme_light_onTertiary,
    tertiaryContainer = md_theme_light_tertiaryContainer,
    onTertiaryContainer = md_theme_light_onTertiaryContainer,
    
    error = md_theme_light_error,
    errorContainer = md_theme_light_errorContainer,
    onError = md_theme_light_onError,
    onErrorContainer = md_theme_light_onErrorContainer,
    
    background = md_theme_light_background,
    onBackground = md_theme_light_onBackground,
    surface = md_theme_light_surface,
    onSurface = md_theme_light_onSurface,
    
    surfaceVariant = md_theme_light_surfaceVariant,
    onSurfaceVariant = md_theme_light_onSurfaceVariant,
    outline = md_theme_light_outline,
    inverseOnSurface = md_theme_light_inverseOnSurface,
    inverseSurface = md_theme_light_inverseSurface,
    inversePrimary = md_theme_light_inversePrimary,
)
```

### Dark Theme Definition

```kotlin
private val DarkColorScheme = darkColorScheme(
    primary = md_theme_dark_primary,
    onPrimary = md_theme_dark_onPrimary,
    primaryContainer = md_theme_dark_primaryContainer,
    onPrimaryContainer = md_theme_dark_onPrimaryContainer,
    
    secondary = md_theme_dark_secondary,
    onSecondary = md_theme_dark_onSecondary,
    secondaryContainer = md_theme_dark_secondaryContainer,
    onSecondaryContainer = md_theme_dark_onSecondaryContainer,
    
    tertiary = md_theme_dark_tertiary,
    onTertiary = md_theme_dark_onTertiary,
    tertiaryContainer = md_theme_dark_tertiaryContainer,
    onTertiaryContainer = md_theme_dark_onTertiaryContainer,
    
    error = md_theme_dark_error,
    errorContainer = md_theme_dark_errorContainer,
    onError = md_theme_dark_onError,
    onErrorContainer = md_theme_dark_onErrorContainer,
    
    background = md_theme_dark_background,
    onBackground = md_theme_dark_onBackground,
    surface = md_theme_dark_surface,
    onSurface = md_theme_dark_onSurface,
    
    surfaceVariant = md_theme_dark_surfaceVariant,
    onSurfaceVariant = md_theme_dark_onSurfaceVariant,
    outline = md_theme_dark_outline,
    inverseOnSurface = md_theme_dark_inverseOnSurface,
    inverseSurface = md_theme_dark_inverseSurface,
    inversePrimary = md_theme_dark_inversePrimary,
)
```

### Theme Composable

```kotlin
@Composable
fun PDFReaderProTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) 
            else dynamicLightColorScheme(context)
        }
        darkTheme -> DarkColorScheme
        else -> LightColorScheme
    }
    
    val view = LocalView.current
    if (!view.isInEditMode) {
        SideEffect {
            val window = (view.context as Activity).window
            window.statusBarColor = Color.Transparent.toArgb()
            WindowCompat.getInsetsController(window, view).isAppearanceLightStatusBars = !darkTheme
        }
    }
    
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,
        content = content
    )
}
```

---

## 📱 Uso en Componentes

### Botones

```kotlin
@Composable
fun PrimaryButton(text: String, onClick: () -> Unit) {
    Button(
        onClick = onClick,
        colors = ButtonDefaults.buttonColors(
            containerColor = MaterialTheme.colorScheme.primary,
            contentColor = MaterialTheme.colorScheme.onPrimary
        )
    ) {
        Text(text)
    }
}
```

### Cards

```kotlin
@Composable
fun FileCard(file: PdfFile) {
    Card(
        colors = CardDefaults.cardColors(
            containerColor = MaterialTheme.colorScheme.surface,
            contentColor = MaterialTheme.colorScheme.onSurface
        ),
        elevation = CardDefaults.cardElevation(defaultElevation = 2.dp)
    ) {
        // Content
    }
}
```

### Backgrounds

```kotlin
@Composable
fun HomeScreen() {
    Scaffold(
        containerColor = MaterialTheme.colorScheme.background
    ) { padding ->
        // Content with MaterialTheme.colorScheme.onBackground for text
    }
}
```

---

## 🎨 Guía de Uso

### Colores por Contexto

| Contexto | Color | Uso |
|----------|-------|-----|
| **Acción principal** | `primary` | Botones FAB, acciones importantes |
| **Texto sobre primary** | `onPrimary` | Texto en botones primarios |
| **Contenedor primary** | `primaryContainer` | Chips, botones secundarios |
| **Acción secundaria** | `secondary` | Iconos, acciones menos importantes |
| **Fondo** | `background` | Fondo principal de la app |
| **Superficies** | `surface` | Cards, dialogs, bottom sheets |
| **Texto principal** | `onSurface` | Texto sobre superficies |
| **Texto secundario** | `onSurfaceVariant` | Subtítulos, metadata |
| **Bordes** | `outline` | Dividers, borders |
| **Errores** | `error` | Mensajes de error, validación |

### Elevación y Sombras

```kotlin
// Sin elevación
elevation = 0.dp

// Elevación ligera (cards)
elevation = 2.dp

// Elevación media (dialogs)
elevation = 6.dp

// Elevación alta (FAB)
elevation = 8.dp
```

---

## 🌐 Cross-Platform Colors

### Web (CSS/Tailwind)

```css
:root {
  --color-primary: #7A59DA;
  --color-primary-dark: #7372C3;
  --color-accent: #7A59DA;
  --color-background-light: #FFFFFF;
  --color-background-dark: #121212;
}

/* Tailwind config */
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#7A59DA',
        'primary-dark': '#7372C3',
        accent: '#7A59DA',
      }
    }
  }
}
```

### Desktop (Rust/Tauri)

```rust
// src-tauri/src/theme.rs
pub struct AppColors {
    pub primary: &'static str,
    pub primary_dark: &'static str,
    pub accent: &'static str,
    pub background_light: &'static str,
    pub background_dark: &'static str,
}

pub const COLORS: AppColors = AppColors {
    primary: "#7A59DA",
    primary_dark: "#7372C3",
    accent: "#7A59DA",
    background_light: "#FFFFFF",
    background_dark: "#121212",
};
```

---

## 🔗 Referencias

- [Material Design 3 Color System](https://m3.material.io/styles/color/system/overview)
- [Material Theme Builder](https://material-foundation.github.io/material-theme-builder/)
- [Android Color Resources](https://developer.android.com/guide/topics/resources/more-resources#Color)

---

## ✅ Checklist de Implementación

- [x] Definir colores primarios
- [x] Crear paleta Material Design 3 completa
- [x] Implementar Light theme
- [x] Implementar Dark theme
- [x] Configurar dynamic colors (Android 12+)
- [x] Documentar uso por contexto
- [x] Proveer ejemplos de componentes
- [x] Cross-platform color definitions
