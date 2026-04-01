# Navigation - PdfReaderPro

## Type-Safe Navigation with Kotlin Serialization

### Routes Definition
```kotlin
@Serializable sealed class Screen {
    @Serializable object Home : Screen()
    @Serializable object Onboarding : Screen()
    @Serializable object Permission : Screen()
    @Serializable object Search : Screen()
    @Serializable object Settings : Screen()
    @Serializable data class FolderDetail(val folderPath: String) : Screen()
    @Serializable data class Reader(val pdfPath: String) : Screen()
    @Serializable data class PdfTool(val toolType: String) : Screen()
}
```

### Navigation Graph
```kotlin
@Composable
fun AppNavigation(navController: NavHostController) {
    NavHost(navController, startDestination = Screen.Onboarding) {
        composable<Screen.Onboarding> {
            OnboardingScreen(
                onComplete = { navController.navigate(Screen.Home) }
            )
        }
        
        composable<Screen.Home> {
            HomeScreen(
                onPdfClick = { path -> navController.navigate(Screen.Reader(path)) },
                onFolderClick = { path -> navController.navigate(Screen.FolderDetail(path)) },
                onSearchClick = { navController.navigate(Screen.Search) }
            )
        }
        
        composable<Screen.Reader> { backStackEntry ->
            val args = backStackEntry.toRoute<Screen.Reader>()
            ReaderScreen(pdfPath = args.pdfPath)
        }
        
        composable<Screen.Settings> {
            SettingsScreen()
        }
    }
}
```

### MainActivity Setup
```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        installSplashScreen()
        
        setContent {
            PDFReaderProTheme {
                val navController = rememberNavController()
                AppNavigation(navController)
            }
        }
        
        // Handle intent (file opened from external app)
        handleIntent(intent)
    }
    
    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        handleIntent(intent)
    }
    
    private fun handleIntent(intent: Intent?) {
        when (intent?.action) {
            Intent.ACTION_VIEW -> {
                val uri = intent.data
                // Navigate to reader with PDF URI
            }
            Intent.ACTION_SEND -> {
                val uri = intent.getParcelableExtra<Uri>(Intent.EXTRA_STREAM)
                // Navigate to reader with shared PDF
            }
        }
    }
}
```

## 🌐 Web Equivalent (Next.js App Router)

```typescript
// app/layout.tsx
export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <Providers>
          {children}
        </Providers>
      </body>
    </html>
  );
}

// app/page.tsx (Home)
export default function HomePage() {
  return <HomeScreen />;
}

// app/reader/[pdfId]/page.tsx
export default function ReaderPage({ params }) {
  return <ReaderScreen pdfId={params.pdfId} />;
}

// app/folder/[path]/page.tsx
export default function FolderPage({ params }) {
  return <FolderScreen path={decodeURIComponent(params.path)} />;
}
```

## 🖥️ Desktop Equivalent (Tauri Router)

```typescript
// src/router.tsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

export function AppRouter() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/reader/:pdfPath" element={<ReaderPage />} />
        <Route path="/folder/:folderPath" element={<FolderPage />} />
        <Route path="/settings" element={<SettingsPage />} />
        <Route path="/tools/:toolType" element={<ToolPage />} />
      </Routes>
    </BrowserRouter>
  );
}

// src/App.tsx
function App() {
  useEffect(() => {
    // Handle file open from OS
    listen('open-file', (event) => {
      const pdfPath = event.payload;
      navigate(`/reader/${encodeURIComponent(pdfPath)}`);
    });
  }, []);
  
  return <AppRouter />;
}
```

## Deep Linking

### Android Intent Filter (Already in Manifest)
```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="application/pdf" />
</intent-filter>
```

### Handling Deep Links
```kotlin
// In MainActivity
when (intent.action) {
    Intent.ACTION_VIEW -> {
        val pdfUri = intent.data
        navController.navigate(Screen.Reader(pdfUri.toString()))
    }
}
```
