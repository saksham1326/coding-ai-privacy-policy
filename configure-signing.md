# 🔐 Signing Configuration Guide

## Step 1: Generate Your Keystore

Run this command in your project root directory:

### For Windows (CMD):
```cmd
keytool -genkey -v -keystore coding-ai-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias coding-ai-key
```

### For Windows (PowerShell):
```powershell
keytool -genkey -v -keystore coding-ai-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias coding-ai-key
```

### You'll be asked:
1. **Enter keystore password**: Choose a strong password (remember it!)
2. **Re-enter password**: Confirm it
3. **What is your first and last name?**: Your name or company name
4. **What is the name of your organizational unit?**: e.g., "Development"
5. **What is the name of your organization?**: Your company/organization
6. **What is the name of your City or Locality?**: Your city
7. **What is the name of your State or Province?**: Your state
8. **What is the two-letter country code?**: e.g., US, IN, UK
9. **Is this correct?**: Type "yes"
10. **Enter key password**: Press Enter to use same as keystore, or enter different password

**⚠️ CRITICAL**: Write down these passwords! You cannot recover them!

---

## Step 2: Create keystore.properties

Create a file named `keystore.properties` in your project root with this content:

```properties
storePassword=YOUR_KEYSTORE_PASSWORD_HERE
keyPassword=YOUR_KEY_PASSWORD_HERE
keyAlias=coding-ai-key
storeFile=coding-ai-release.jks
```

**Replace**:
- `YOUR_KEYSTORE_PASSWORD_HERE` with your keystore password
- `YOUR_KEY_PASSWORD_HERE` with your key password (same as keystore if you pressed Enter)

---

## Step 3: Update build.gradle.kts

Add this code to your `app/build.gradle.kts` file:

### Add before the `android` block:

```kotlin
// Load keystore properties
val keystorePropertiesFile = rootProject.file("keystore.properties")
val keystoreProperties = java.util.Properties()
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(java.io.FileInputStream(keystorePropertiesFile))
}
```

### Add inside the `android` block (before `buildTypes`):

```kotlin
android {
    // ... existing config ...
    
    signingConfigs {
        create("release") {
            if (keystorePropertiesFile.exists()) {
                storeFile = file(keystoreProperties["storeFile"] as String)
                storePassword = keystoreProperties["storePassword"] as String
                keyAlias = keystoreProperties["keyAlias"] as String
                keyPassword = keystoreProperties["keyPassword"] as String
            }
        }
    }
    
    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
            // ... rest of your release config ...
        }
    }
}
```

---

## Step 4: Verify .gitignore

Make sure these lines are in your `.gitignore`:

```
*.jks
*.keystore
keystore.properties
```

This prevents accidentally committing your keystore!

---

## Step 5: Build Signed Release

### Build AAB (for Play Store):
```bash
./gradlew bundleRelease
```

Output location: `app/build/outputs/bundle/release/app-release.aab`

### Build APK (for testing):
```bash
./gradlew assembleRelease
```

Output location: `app/build/outputs/apk/release/app-release.apk`

---

## Step 6: Verify Signing

Check if your APK/AAB is properly signed:

```bash
jarsigner -verify -verbose -certs app/build/outputs/apk/release/app-release.apk
```

You should see: "jar verified."

---

## Complete build.gradle.kts Example

Here's how your complete `app/build.gradle.kts` should look:

```kotlin
plugins {
    alias(libs.plugins.android.application)
    id("com.google.gms.google-services")
}

// Load keystore properties
val keystorePropertiesFile = rootProject.file("keystore.properties")
val keystoreProperties = java.util.Properties()
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(java.io.FileInputStream(keystorePropertiesFile))
}

android {
    namespace = "com.example.codingai"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.example.codingai"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    signingConfigs {
        create("release") {
            if (keystorePropertiesFile.exists()) {
                storeFile = file(keystoreProperties["storeFile"] as String)
                storePassword = keystoreProperties["storePassword"] as String
                keyAlias = keystoreProperties["keyAlias"] as String
                keyPassword = keystoreProperties["keyPassword"] as String
            }
        }
    }

    buildTypes {
        debug {
            buildConfigField("String", "GEMINI_API_KEY", "\"AIzaSyD0x_rnCiMl-qINmhaRuzahaw1RDElXIdM\"")
            isDebuggable = true
        }
        release {
            signingConfig = signingConfigs.getByName("release")
            
            // Enable code shrinking, obfuscation, and optimization
            isMinifyEnabled = true
            isShrinkResources = true
            isDebuggable = false
            
            buildConfigField("String", "GEMINI_API_KEY", "\"AIzaSyD0x_rnCiMl-qINmhaRuzahaw1RDElXIdM\"")
            
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
    
    buildFeatures {
        buildConfig = true
        viewBinding = true
    }
    
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }
}

dependencies {
    // Core Android
    implementation(libs.appcompat)
    implementation(libs.material)
    implementation(libs.activity)
    implementation(libs.constraintlayout)
    
    // Firebase
    implementation("com.google.firebase:firebase-auth:23.1.0")
    implementation("com.google.firebase:firebase-bom:33.6.0")
    
    // Networking
    implementation("com.squareup.retrofit2:retrofit:2.11.0")
    implementation("com.squareup.retrofit2:converter-gson:2.11.0")
    implementation("com.squareup.okhttp3:logging-interceptor:4.12.0")
    
    // UI Components
    implementation("androidx.cardview:cardview:1.0.0")
    implementation("androidx.recyclerview:recyclerview:1.3.2")
    
    // Testing
    testImplementation(libs.junit)
    androidTestImplementation(libs.ext.junit)
    androidTestImplementation(libs.espresso.core)
}
```

---

## Troubleshooting

### Error: "keystore.properties not found"
- Make sure the file is in your project root (same level as `build.gradle.kts`)
- Check the filename is exactly `keystore.properties`

### Error: "Keystore was tampered with, or password was incorrect"
- Double-check your passwords in `keystore.properties`
- Make sure there are no extra spaces

### Error: "storeFile not found"
- Verify `coding-ai-release.jks` is in your project root
- Check the path in `keystore.properties`

### Build succeeds but app won't install
- Uninstall the debug version first
- Make sure you're installing the release APK

---

## Security Reminders

✅ **DO**:
- Keep keystore file backed up in a secure location
- Store passwords in a password manager
- Add keystore files to .gitignore

❌ **DON'T**:
- Commit keystore to git
- Share keystore passwords
- Lose your keystore (you can't update your app without it!)

---

## Next Steps

After successful signing:
1. Test the release APK on a device
2. Verify all features work
3. Proceed to Play Store setup (see PLAY_STORE_PUBLISHING_GUIDE.md)

**You're ready to publish! 🚀**
