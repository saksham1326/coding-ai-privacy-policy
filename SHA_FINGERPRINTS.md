# 🔐 SHA Fingerprints for Coding Mentor AI

## 📋 Your App's SHA Fingerprints

### Debug Build (Development)
```
SHA1: 75:CD:7C:1F:0F:DB:88:B5:C5:98:A1:C5:6D:0C:74:70:71:C1:87:17
SHA-256: 59:09:EF:89:44:74:A1:2B:57:E9:C8:FA:5E:4A:DC:14:25:33:79:40:0D:97:13:A8:5D:2B:AE:33:2D:55:A6:87
MD5: FD:55:F2:95:EB:85:61:69:DB:A8:11:C6:DC:C0:83:EF
```

### Release Build (Production)
```
Status: Not configured yet
Note: You'll need to create a release keystore for production builds
```

## 🔧 How to Use These Fingerprints

### 1. Firebase Console Setup
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project
3. Go to **Project Settings** (gear icon)
4. Select **Your apps** tab
5. Find your Android app
6. Click **Add fingerprint**
7. Add the **SHA1** fingerprint: `75:CD:7C:1F:0F:DB:88:B5:C5:98:A1:C5:6D:0C:74:70:71:C1:87:17`
8. Add the **SHA-256** fingerprint: `59:09:EF:89:44:74:A1:2B:57:E9:C8:FA:5E:4A:DC:14:25:33:79:40:0D:97:13:A8:5D:2B:AE:33:2D:55:A6:87`

### 2. Google Cloud Console (for APIs)
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Select your project
3. Go to **APIs & Services** → **Credentials**
4. Find your Android API key or create new one
5. Add **Package name**: `com.example.codingai`
6. Add **SHA-1 certificate fingerprint**: `75:CD:7C:1F:0F:DB:88:B5:C5:98:A1:C5:6D:0C:74:70:71:C1:87:17`

## 📱 Keystore Information

### Debug Keystore (Current)
- **Location**: `C:\Users\91950\.android\debug.keystore`
- **Alias**: `AndroidDebugKey`
- **Valid until**: Monday, 2 August, 2055
- **Use**: Development and testing only

### Release Keystore (For Production)
You'll need to create this when publishing to Google Play Store:

```bash
keytool -genkey -v -keystore coding-mentor-ai-release.keystore -alias coding-mentor-ai -keyalg RSA -keysize 2048 -validity 10000
```

## 🚀 Quick Copy-Paste for Firebase

**SHA1 (most commonly needed):**
```
75:CD:7C:1F:0F:DB:88:B5:C5:98:A1:C5:6D:0C:74:70:71:C1:87:17
```

**SHA-256 (for enhanced security):**
```
59:09:EF:89:44:74:A1:2B:57:E9:C8:FA:5E:4A:DC:14:25:33:79:40:0D:97:13:A8:5D:2B:AE:33:2D:55:A6:87
```

## 🔄 How to Regenerate (if needed)

### Using Gradle:
```bash
./gradlew signingReport
```

### Using Keytool:
```bash
keytool -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android
```

## ⚠️ Important Notes

1. **Debug vs Release**: These fingerprints are for DEBUG builds only
2. **Firebase**: Add both SHA1 and SHA-256 to Firebase for best compatibility
3. **Google APIs**: Most Google APIs require at least SHA1 fingerprint
4. **Security**: Never share your release keystore or its passwords
5. **Backup**: Always backup your release keystore - you can't recover it if lost

## 🎯 Next Steps

1. **Add to Firebase**: Copy the SHA1 fingerprint to your Firebase project
2. **Download new google-services.json**: After adding fingerprints, download updated config
3. **Replace in project**: Update your `app/google-services.json` file
4. **Test**: Run your app to verify Firebase Authentication works

## 🔍 Verification

After adding fingerprints to Firebase:
1. Clean and rebuild your project
2. Run the app
3. Try to login/register
4. Firebase Authentication should work without errors

Your fingerprints are now ready for Firebase and Google services integration! 🎉