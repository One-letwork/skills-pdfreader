# Build Configuration - PdfReaderPro Android

**Complete Gradle build configuration for replicating the PDF Reader Pro application.**

## 📋 Table of Contents
- [Project Structure](#project-structure)
- [Build Configuration](#build-configuration)
- [Dependencies Catalog](#dependencies-catalog)
- [Cross-Platform Equivalents](#cross-platform-equivalents)

---

## Project Structure

```
PdfReaderPro/
├── build.gradle.kts (project level)
├── settings.gradle.kts
├── gradle/
│   └── libs.versions.toml (version catalog)
├── app/
│   ├── build.gradle.kts (app level)
│   ├── proguard-rules.pro
│   └── schemas/ (Room database schemas)
└── keystore.properties (not in VCS)
```

---

## Build Configuration

### ⚙️ Project-level build.gradle.kts

```kotlin
// Top-level build file - keeps dependencies centralized in version catalog
plugins {
    alias(libs.plugins.androidApplication) apply false
    alias(libs.plugins.jetbrainsKotlinAndroid) apply false
    alias(libs.plugins.kotlinSerialization) apply false
    alias(libs.plugins.ksp) apply false
    alias(libs.plugins.compose.compiler) apply false
}
```

### 📱 App-level build.gradle.kts

```kotlin
import java.io.FileInputStream
import java.util.Properties

plugins {
    alias(libs.plugins.androidApplication)
    alias(libs.plugins.kotlinSerialization)
    alias(libs.plugins.ksp)
    alias(libs.plugins.compose.compiler)
}

// Load signing config from keystore.properties or environment variables
val keystorePropertiesFile = rootProject.file("keystore.properties")
val keystoreProperties = Properties()
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(FileInputStream(keystorePropertiesFile))
}

android {
    namespace = "com.rejowan.pdfreaderpro"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.rejowan.pdfreaderpro"
        minSdk = 24
        targetSdk = 36
        versionCode = 6
        versionName = "2.1.3"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    signingConfigs {
        create("release") {
            storeFile = file(
                keystoreProperties.getProperty("storeFile")
                    ?: System.getenv("KEYSTORE_FILE")
                    ?: "release.keystore"
            )
            storePassword = keystoreProperties.getProperty("storePassword")
                ?: System.getenv("KEYSTORE_PASSWORD") ?: ""
            keyAlias = keystoreProperties.getProperty("keyAlias")
                ?: System.getenv("KEY_ALIAS") ?: ""
            keyPassword = keystoreProperties.getProperty("keyPassword")
                ?: System.getenv("KEY_PASSWORD") ?: ""
        }
    }

    buildTypes {
        debug {
            buildConfigField("boolean", "ENABLE_LOGGING", "true")
        }
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
            buildConfigField("boolean", "ENABLE_LOGGING", "false")
            
            if (keystorePropertiesFile.exists() || System.getenv("KEYSTORE_FILE") != null) {
                signingConfig = signingConfigs.getByName("release")
            }
        }
    }

    buildFeatures {
        compose = true
        buildConfig = true
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_21
        targetCompatibility = JavaVersion.VERSION_21
    }

    packaging {
        resources {
            excludes += "/META-INF/{AL2.0,LGPL2.1}"
            excludes += "/META-INF/versions/9/OSGI-INF/MANIFEST.MF"
            excludes += "/META-INF/DEPENDENCIES"
            excludes += "/META-INF/LICENSE.md"
            excludes += "/META-INF/LICENSE-notice.md"
        }
    }
}

kotlin {
    compilerOptions {
        jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_21)
    }
}

ksp {
    arg("room.schemaLocation", "$projectDir/schemas")
}

dependencies {
    // Core Android
    implementation(libs.androidx.core.ktx)

    // Compose
    implementation(platform(libs.compose.bom))
    implementation(libs.compose.ui)
    implementation(libs.compose.ui.graphics)
    implementation(libs.compose.ui.tooling.preview)
    implementation(libs.compose.material3)
    implementation(libs.compose.material.icons)
    implementation(libs.activity.compose)
    implementation(libs.lifecycle.runtime.compose)
    implementation(libs.lifecycle.viewmodel.compose)
    implementation(libs.navigation.compose)
    debugImplementation(libs.compose.ui.tooling)

    // Room Database
    implementation(libs.room.runtime)
    implementation(libs.room.ktx)
    ksp(libs.room.compiler)

    // DataStore
    implementation(libs.datastore.preferences)

    // Koin DI
    implementation(libs.koin.android)
    implementation(libs.koin.compose)
    implementation(libs.koin.compose.navigation)

    // Kotlin Serialization (for type-safe navigation)
    implementation(libs.kotlinx.serialization.json)

    // Ktor HTTP Client (for GitHub API)
    implementation(libs.ktor.client.android)
    implementation(libs.ktor.client.content.negotiation)
    implementation(libs.ktor.serialization.json)

    // Image Loading
    implementation(libs.coil.compose)

    // Logging
    implementation(libs.timber)

    // Animation
    implementation(libs.lottie.compose)

    // Reorderable List (drag-to-reorder)
    implementation(libs.reorderable)

    // Licensy (open source licenses display)
    implementation(libs.licensy.compose)

    // Splash Screen
    implementation(libs.splashscreen)

    // WebKit for PDF rendering
    implementation(libs.androidx.webkit)

    // iText PDF processing
    implementation(libs.itext.core) {
        exclude(group = "org.bouncycastle")
    }
    implementation(libs.itext.bcadapter) {
        exclude(group = "org.bouncycastle")
    }
    implementation(libs.bouncycastle.provider)
    implementation(libs.bouncycastle.pkix)

    // Testing
    testImplementation(libs.junit)
    testImplementation(libs.kotlinx.coroutines.test)
    testImplementation(libs.mockk)
    testImplementation(libs.turbine)
    testImplementation(libs.arch.core.testing)
    testImplementation(libs.room.testing)

    androidTestImplementation(libs.androidx.junit)
    androidTestImplementation(libs.androidx.espresso.core)
    androidTestImplementation(libs.mockk.android)
    androidTestImplementation(libs.room.testing)
    androidTestImplementation(libs.kotlinx.coroutines.test)
    androidTestImplementation(libs.turbine)
}
```

---

## Dependencies Catalog

### 📦 libs.versions.toml (Complete)

```toml
[versions]
# Android SDK
compileSdk = "36"
targetSdk = "36"
minSdk = "24"

# Core Android
agp = "9.1.0"
kotlin = "2.3.10"
coreKtx = "1.17.0"

# Compose
composeBom = "2026.02.01"
activityCompose = "1.12.4"
lifecycleRuntimeCompose = "2.10.0"
navigationCompose = "2.9.7"

# Room
room = "2.8.4"

# DataStore
datastore = "1.2.0"

# Koin
koin = "4.1.1"
koinCompose = "4.1.1"

# Kotlin Serialization
kotlinxSerialization = "1.10.0"

# Ktor HTTP Client
ktor = "3.4.1"

# Image Loading
coil = "2.7.0"

# Logging
timber = "5.0.1"

# Animation
lottieCompose = "6.7.1"

# Reorderable List
reorderable = "3.0.0"

# Licensy
licensy = "1.1.0"

# Splash Screen
splashscreen = "1.2.0"

# WebKit
webkit = "1.15.0"

# iText PDF
itext = "9.5.0"
bouncycastle = "1.83"

# Testing
junit = "4.13.2"
junitVersion = "1.3.0"
espressoCore = "3.7.0"
coroutinesTest = "1.10.2"
mockk = "1.14.9"
turbine = "1.2.1"
archCoreTesting = "2.2.0"

[libraries]
# Core Android
androidx-core-ktx = { module = "androidx.core:core-ktx", version.ref = "coreKtx" }

# Compose
compose-bom = { module = "androidx.compose:compose-bom", version.ref = "composeBom" }
compose-ui = { module = "androidx.compose.ui:ui" }
compose-ui-graphics = { module = "androidx.compose.ui:ui-graphics" }
compose-ui-tooling = { module = "androidx.compose.ui:ui-tooling" }
compose-ui-tooling-preview = { module = "androidx.compose.ui:ui-tooling-preview" }
compose-material3 = { module = "androidx.compose.material3:material3" }
compose-material-icons = { module = "androidx.compose.material:material-icons-extended" }
activity-compose = { module = "androidx.activity:activity-compose", version.ref = "activityCompose" }
lifecycle-runtime-compose = { module = "androidx.lifecycle:lifecycle-runtime-compose", version.ref = "lifecycleRuntimeCompose" }
lifecycle-viewmodel-compose = { module = "androidx.lifecycle:lifecycle-viewmodel-compose", version.ref = "lifecycleRuntimeCompose" }
navigation-compose = { module = "androidx.navigation:navigation-compose", version.ref = "navigationCompose" }

# Room
room-runtime = { module = "androidx.room:room-runtime", version.ref = "room" }
room-ktx = { module = "androidx.room:room-ktx", version.ref = "room" }
room-compiler = { module = "androidx.room:room-compiler", version.ref = "room" }

# DataStore
datastore-preferences = { module = "androidx.datastore:datastore-preferences", version.ref = "datastore" }

# Koin
koin-android = { module = "io.insert-koin:koin-android", version.ref = "koin" }
koin-compose = { module = "io.insert-koin:koin-androidx-compose", version.ref = "koinCompose" }
koin-compose-navigation = { module = "io.insert-koin:koin-androidx-compose-navigation", version.ref = "koinCompose" }

# Kotlin Serialization
kotlinx-serialization-json = { module = "org.jetbrains.kotlinx:kotlinx-serialization-json", version.ref = "kotlinxSerialization" }

# Ktor HTTP Client
ktor-client-android = { module = "io.ktor:ktor-client-android", version.ref = "ktor" }
ktor-client-content-negotiation = { module = "io.ktor:ktor-client-content-negotiation", version.ref = "ktor" }
ktor-serialization-json = { module = "io.ktor:ktor-serialization-kotlinx-json", version.ref = "ktor" }

# Image Loading
coil-compose = { module = "io.coil-kt:coil-compose", version.ref = "coil" }

# Logging
timber = { module = "com.jakewharton.timber:timber", version.ref = "timber" }

# Animation
lottie-compose = { module = "com.airbnb.android:lottie-compose", version.ref = "lottieCompose" }

# Reorderable List
reorderable = { module = "sh.calvin.reorderable:reorderable", version.ref = "reorderable" }

# Licensy
licensy-compose = { module = "com.rejowan:licensy-compose", version.ref = "licensy" }

# Splash Screen
splashscreen = { module = "androidx.core:core-splashscreen", version.ref = "splashscreen" }

# WebKit
androidx-webkit = { module = "androidx.webkit:webkit", version.ref = "webkit" }

# iText PDF
itext-core = { module = "com.itextpdf:itext-core", version.ref = "itext" }
itext-bcadapter = { module = "com.itextpdf:bouncy-castle-adapter", version.ref = "itext" }
bouncycastle-provider = { module = "org.bouncycastle:bcprov-jdk18on", version.ref = "bouncycastle" }
bouncycastle-pkix = { module = "org.bouncycastle:bcpkix-jdk18on", version.ref = "bouncycastle" }

# Testing
junit = { module = "junit:junit", version.ref = "junit" }
androidx-junit = { module = "androidx.test.ext:junit", version.ref = "junitVersion" }
androidx-espresso-core = { module = "androidx.test.espresso:espresso-core", version.ref = "espressoCore" }
kotlinx-coroutines-test = { module = "org.jetbrains.kotlinx:kotlinx-coroutines-test", version.ref = "coroutinesTest" }
mockk = { module = "io.mockk:mockk", version.ref = "mockk" }
mockk-android = { module = "io.mockk:mockk-android", version.ref = "mockk" }
turbine = { module = "app.cash.turbine:turbine", version.ref = "turbine" }
arch-core-testing = { module = "androidx.arch.core:core-testing", version.ref = "archCoreTesting" }
room-testing = { module = "androidx.room:room-testing", version.ref = "room" }

[plugins]
androidApplication = { id = "com.android.application", version.ref = "agp" }
androidLibrary = { id = "com.android.library", version.ref = "agp" }
jetbrainsKotlinAndroid = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
kotlinSerialization = { id = "org.jetbrains.kotlin.plugin.serialization", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version = "2.3.6" }
compose-compiler = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
```

---

## Cross-Platform Equivalents

### 🌐 Web (Next.js/React)

```json
// package.json
{
  "dependencies": {
    "next": "^14.0.0",
    "react": "^18.2.0",
    "pdfjs-dist": "^4.0.0",
    "@tanstack/react-query": "^5.0.0",
    "zustand": "^4.4.0",
    "tailwindcss": "^3.4.0"
  }
}
```

| Android | Web Equivalent | Purpose |
|---------|----------------|---------|
| Jetpack Compose | React/Next.js | UI framework |
| Room Database | IndexedDB + Dexie.js | Local database |
| DataStore | localStorage / sessionStorage | Key-value storage |
| Koin DI | React Context / Zustand | Dependency injection |
| Ktor Client | fetch API / axios | HTTP client |
| Coil | next/image | Image loading |
| Timber | console / Winston | Logging |
| Lottie Compose | lottie-web | Animations |
| WebView PDF.js | pdfjs-dist (native) | PDF rendering |

### 🖥️ Desktop (Tauri/Rust)

```toml
# Cargo.toml
[dependencies]
tauri = "2.0"
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
sqlx = { version = "0.7", features = ["sqlite"] }
pdf-lib = "0.8"
```

| Android | Desktop Equivalent | Purpose |
|---------|-------------------|---------|
| Jetpack Compose | Tauri + React/Svelte | UI framework |
| Room Database | SQLx + SQLite | Local database |
| DataStore | serde + JSON files | Key-value storage |
| Koin DI | Rust modules/traits | Dependency injection |
| Ktor Client | reqwest | HTTP client |
| Coil | image crate | Image loading |
| Timber | log + env_logger | Logging |
| Lottie Compose | lottie-player (web) | Animations |
| WebView PDF.js | pdf-lib + pdf.js | PDF rendering |

---

## 🔐 Signing Configuration

### keystore.properties Template
```properties
storeFile=release.keystore
storePassword=your_store_password
keyAlias=your_key_alias
keyPassword=your_key_password
```

**Security Notes:**
- Never commit keystore.properties to VCS
- Use environment variables in CI/CD pipelines
- Store keystore securely (encrypted backup)

---

## 🔧 Build Commands

```bash
# Debug build
./gradlew assembleDebug

# Release build (requires keystore)
./gradlew assembleRelease

# Run tests
./gradlew test

# Install on device
./gradlew installDebug

# Clean build
./gradlew clean build
```

---

## 📝 Key Build Features

1. **Java 21 Compatibility** - Uses latest LTS version
2. **ProGuard Enabled** - Code minification for release builds
3. **Room Schema Export** - Database migrations tracked in `schemas/`
4. **BuildConfig Fields** - `ENABLE_LOGGING` for debug/release differentiation
5. **Flexible Signing** - Supports both local keystore and CI/CD environment variables
6. **Resource Exclusions** - Prevents duplicate META-INF files from causing build failures

---

## 🎯 Replication Checklist

- [ ] Copy `build.gradle.kts` (both project and app level)
- [ ] Copy `libs.versions.toml` version catalog
- [ ] Copy `settings.gradle.kts`
- [ ] Create `keystore.properties` (local dev only)
- [ ] Copy `proguard-rules.pro`
- [ ] Update package name (`namespace` and `applicationId`)
- [ ] Adjust version code/name as needed
- [ ] Run `./gradlew build` to verify configuration
