# Tipografía - PDF Reader Pro

## 📝 Sistema Tipográfico

### Font Family

**Sistema de fuentes**: **Default System Font** (Android Roboto / iOS San Francisco)

PdfReaderPro utiliza las fuentes del sistema para garantizar:
- ✅ Consistencia con el OS
- ✅ Mejor rendimiento (no cargar fuentes custom)
- ✅ Accesibilidad optimizada
- ✅ Soporte multi-idioma automático

```kotlin
// ui/theme/Type.kt
import androidx.compose.material3.Typography
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.sp

val Typography = Typography(
    // Display - Títulos muy grandes (raramente usado)
    displayLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 57.sp,
        lineHeight = 64.sp,
        letterSpacing = (-0.25).sp,
    ),
    displayMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 45.sp,
        lineHeight = 52.sp,
        letterSpacing = 0.sp,
    ),
    displaySmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 36.sp,
        lineHeight = 44.sp,
        letterSpacing = 0.sp,
    ),
    
    // Headline - Títulos de sección
    headlineLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 32.sp,
        lineHeight = 40.sp,
        letterSpacing = 0.sp,
    ),
    headlineMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 28.sp,
        lineHeight = 36.sp,
        letterSpacing = 0.sp,
    ),
    headlineSmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 24.sp,
        lineHeight = 32.sp,
        letterSpacing = 0.sp,
    ),
    
    // Title - Títulos de tarjetas, diálogos
    titleLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 22.sp,
        lineHeight = 28.sp,
        letterSpacing = 0.sp,
    ),
    titleMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.15.sp,
    ),
    titleSmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Bold,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.1.sp,
    ),
    
    // Body - Texto principal
    bodyLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp,
        lineHeight = 24.sp,
        letterSpacing = 0.5.sp,
    ),
    bodyMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.25.sp,
    ),
    bodySmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.Normal,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.4.sp,
    ),
    
    // Label - Botones, tabs
    labelLarge = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 14.sp,
        lineHeight = 20.sp,
        letterSpacing = 0.1.sp,
    ),
    labelMedium = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 12.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp,
    ),
    labelSmall = TextStyle(
        fontFamily = FontFamily.Default,
        fontWeight = FontWeight.SemiBold,
        fontSize = 11.sp,
        lineHeight = 16.sp,
        letterSpacing = 0.5.sp,
    ),
)
```

---

## 📏 Escala de Tamaños

| Categoría | Tamaño | Line Height | Peso | Uso |
|-----------|--------|-------------|------|-----|
| **Display Large** | 57sp | 64sp | Normal | Splash, onboarding |
| **Display Medium** | 45sp | 52sp | Normal | Títulos hero |
| **Display Small** | 36sp | 44sp | Normal | Títulos grandes |
| **Headline Large** | 32sp | 40sp | SemiBold | Pantallas principales |
| **Headline Medium** | 28sp | 36sp | SemiBold | Secciones importantes |
| **Headline Small** | 24sp | 32sp | SemiBold | Subsecciones |
| **Title Large** | 22sp | 28sp | SemiBold | Títulos de cards |
| **Title Medium** | 16sp | 24sp | SemiBold | Títulos de diálogos |
| **Title Small** | 14sp | 20sp | Bold | Títulos pequeños |
| **Body Large** | 16sp | 24sp | Normal | Texto principal grande |
| **Body Medium** | 14sp | 20sp | Normal | Texto principal |
| **Body Small** | 12sp | 16sp | Normal | Texto secundario |
| **Label Large** | 14sp | 20sp | SemiBold | Botones grandes |
| **Label Medium** | 12sp | 16sp | SemiBold | Botones, tabs |
| **Label Small** | 11sp | 16sp | SemiBold | Chips, badges |

---

## 🎯 Uso por Contexto

### Pantallas Principales

```kotlin
@Composable
fun HomeScreen() {
    Column {
        // Título de pantalla
        Text(
            text = "PDF Files",
            style = MaterialTheme.typography.headlineLarge,
            color = MaterialTheme.colorScheme.onBackground
        )
        
        // Subtítulo o descripción
        Text(
            text = "Recent documents",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant
        )
    }
}
```

### Tarjetas de Archivo

```kotlin
@Composable
fun FileCard(file: PdfFile) {
    Card {
        Column {
            // Nombre del archivo
            Text(
                text = file.name,
                style = MaterialTheme.typography.titleMedium,
                maxLines = 2,
                overflow = TextOverflow.Ellipsis
            )
            
            // Metadata (tamaño, fecha)
            Text(
                text = "${file.size} • ${file.date}",
                style = MaterialTheme.typography.bodySmall,
                color = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    }
}
```

### Botones

```kotlin
@Composable
fun PrimaryButton(text: String, onClick: () -> Unit) {
    Button(onClick = onClick) {
        Text(
            text = text,
            style = MaterialTheme.typography.labelLarge
        )
    }
}
```

### Diálogos

```kotlin
@Composable
fun DeleteDialog() {
    AlertDialog(
        title = {
            Text(
                text = "Delete File?",
                style = MaterialTheme.typography.titleLarge
            )
        },
        text = {
            Text(
                text = "This action cannot be undone",
                style = MaterialTheme.typography.bodyMedium
            )
        },
        confirmButton = {
            Text(
                text = "DELETE",
                style = MaterialTheme.typography.labelLarge
            )
        }
    )
}
```

---

## 🔤 Pesos de Fuente

```kotlin
FontWeight.Normal     // 400 - Texto regular
FontWeight.Medium     // 500 - Énfasis ligero
FontWeight.SemiBold   // 600 - Títulos y labels
FontWeight.Bold       // 700 - Énfasis fuerte
```

### Uso Recomendado

- **Normal (400)**: Todo el body text
- **Medium (500)**: Énfasis en párrafos (raramente usado)
- **SemiBold (600)**: Todos los headlines y labels
- **Bold (700)**: Muy raramente, solo para énfasis crítico

---

## 🌐 Soporte Multi-Idioma

El uso de `FontFamily.Default` garantiza:

```
Inglés:    Roboto (Android) / San Francisco (iOS)
Español:   Roboto (Android) / San Francisco (iOS)
中文:       Noto Sans CJK (Android) / PingFang (iOS)
العربية:   Noto Naskh Arabic (Android) / SF Arabic (iOS)
हिन्दी:     Noto Sans Devanagari (Android) / SF Devanagari (iOS)
```

---

## 💻 Implementación Completa

### Theme Setup

```kotlin
// ui/theme/Theme.kt
@Composable
fun PDFReaderProTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    content: @Composable () -> Unit
) {
    val colorScheme = if (darkTheme) DarkColorScheme else LightColorScheme
    
    MaterialTheme(
        colorScheme = colorScheme,
        typography = Typography,  // ← Aplica tipografía
        content = content
    )
}
```

### Uso en Composables

```kotlin
// Acceder a la tipografía del tema
MaterialTheme.typography.headlineLarge
MaterialTheme.typography.bodyMedium
MaterialTheme.typography.labelLarge
```

---

## 🎨 Personalización Avanzada (Opcional)

### Fuente Custom (Si se necesita)

```kotlin
// 1. Añadir fuentes a res/font/
// res/font/
//   ├── roboto_regular.ttf
//   ├── roboto_medium.ttf
//   ├── roboto_bold.ttf

// 2. Definir FontFamily
val RobotoFontFamily = FontFamily(
    Font(R.font.roboto_regular, FontWeight.Normal),
    Font(R.font.roboto_medium, FontWeight.Medium),
    Font(R.font.roboto_bold, FontWeight.Bold)
)

// 3. Aplicar en Typography
val CustomTypography = Typography(
    bodyLarge = TextStyle(
        fontFamily = RobotoFontFamily,
        fontWeight = FontWeight.Normal,
        fontSize = 16.sp
    )
    // ... resto de estilos
)
```

**Nota**: El proyecto actual NO usa fuentes custom, usa `FontFamily.Default`.

---

## 📱 Accesibilidad

### Text Scale

```kotlin
// Material Design respeta las preferencias de tamaño de texto del sistema
// Los valores en 'sp' (scale-independent pixels) se ajustan automáticamente

// Usuario con texto grande (1.3x):
// 16sp → 20.8sp
// 14sp → 18.2sp

// Usuario con texto pequeño (0.85x):
// 16sp → 13.6sp
// 14sp → 11.9sp
```

### Contraste Mínimo

- **Body text (14sp+)**: Ratio 4.5:1 mínimo
- **Large text (18sp+)**: Ratio 3:1 mínimo
- Usa `MaterialTheme.colorScheme.onSurface` para garantizar contraste

---

## 🌐 Cross-Platform

### Web (CSS/Tailwind)

```css
/* global.css */
:root {
  --font-family-default: -apple-system, BlinkMacSystemFont, "Segoe UI", 
                         Roboto, "Helvetica Neue", Arial, sans-serif;
}

.text-headline-large {
  font-family: var(--font-family-default);
  font-size: 32px;
  font-weight: 600;
  line-height: 40px;
}

.text-body-medium {
  font-family: var(--font-family-default);
  font-size: 14px;
  font-weight: 400;
  line-height: 20px;
  letter-spacing: 0.25px;
}
```

```typescript
// tailwind.config.ts
export default {
  theme: {
    fontSize: {
      'headline-lg': ['32px', { lineHeight: '40px', fontWeight: '600' }],
      'body-md': ['14px', { lineHeight: '20px', letterSpacing: '0.25px' }],
    }
  }
}
```

### Desktop (CSS in Tauri)

```css
/* src/styles.css */
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 
               'Roboto', 'Oxygen', 'Ubuntu', 'Cantarell', 
               'Fira Sans', 'Droid Sans', 'Helvetica Neue', 
               sans-serif;
}

.headline-large {
  font-size: 32px;
  font-weight: 600;
  line-height: 40px;
}
```

---

## ✅ Checklist de Implementación

- [x] Typography object definido
- [x] Todas las escalas Material Design 3 cubiertas
- [x] FontFamily.Default (system fonts)
- [x] Line heights apropiados
- [x] Letter spacing según guidelines
- [x] Accesibilidad con 'sp' units
- [ ] Fuentes custom (opcional, NO usado actualmente)

---

## 📚 Referencias

- [Material Design 3 Type Scale](https://m3.material.io/styles/typography/type-scale-tokens)
- [Compose Typography](https://developer.android.com/jetpack/compose/text#typography)
- [Accessibility Font Scaling](https://m3.material.io/foundations/accessible-design/overview#a28a3f9b-ed51-47a8-87fc-c6b36c0e2c9c)

---

## 📝 Resumen

**Sistema tipográfico simple y eficiente**:
- ✅ System fonts (sin overhead de fuentes custom)
- ✅ Material Design 3 completo (13 estilos)
- ✅ Accesible y escalable
- ✅ Multi-idioma automático
- ✅ Consistente con el OS
