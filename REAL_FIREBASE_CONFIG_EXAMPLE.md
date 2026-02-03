# 🔥 Real Firebase Config Example

## ❌ What You Currently Have (Placeholder):
```json
{
  "project_info": {
    "project_number": "123456789012",
    "project_id": "your-project-id",
    "storage_bucket": "your-project-id.appspot.com"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "1:123456789012:android:abcdef123456789",
        "android_client_info": {
          "package_name": "com.example.codingai"
        }
      }
    }
  ]
}
```

## ✅ What You Need (Real Firebase Config):
```json
{
  "project_info": {
    "project_number": "987654321098",
    "project_id": "coding-mentor-ai-12345",
    "storage_bucket": "coding-mentor-ai-12345.appspot.com"
  },
  "client": [
    {
      "client_info": {
        "mobilesdk_app_id": "1:987654321098:android:xyz789abc123def",
        "android_client_info": {
          "package_name": "com.example.codingai"
        }
      },
      "api_key": [
        {
          "current_key": "AIzaSyBdVl0pKtEjKFo-rqJrFm1lt5OOIuOEjkU"
        }
      ]
    }
  ]
}
```

## 🎯 Key Differences:
- **project_id**: Real project name (not "your-project-id")
- **project_number**: Real number (not "123456789012")
- **mobilesdk_app_id**: Real app ID (not "abcdef123456789")
- **current_key**: Real API key (not placeholder)

## 🚀 Quick Setup Steps:

### 1. Create Firebase Project
1. Go to https://console.firebase.google.com/
2. Click "Create a project"
3. Name it "Coding Mentor AI" or similar
4. Enable Google Analytics (optional)

### 2. Add Android App
1. Click "Add app" → Android
2. Package name: `com.example.codingai`
3. App nickname: "Coding Mentor AI"
4. SHA1 fingerprint: `75:CD:7C:1F:0F:DB:88:B5:C5:98:A1:C5:6D:0C:74:70:71:C1:87:17`

### 3. Download Config
1. Download `google-services.json`
2. Replace the file in your project
3. The new file will have REAL values, not placeholders

### 4. Enable Authentication
1. Go to Authentication → Sign-in method
2. Enable "Email/Password"
3. Save

## 🔍 How to Verify Success:

After replacing the file:
1. Clean & rebuild project
2. Run app
3. Click "🔍 Debug Firebase"
4. You should see:
   - ✅ Project ID: coding-mentor-ai-12345 (or your real project name)
   - ✅ App ID: Real app ID (not placeholder)
   - ✅ Firebase Auth: Available

## 🎉 Then Test Login:
1. Click "Test Auth" in debug dialog
2. Should show "✅ Firebase Auth working!"
3. Try creating account with real email/password
4. Login should work perfectly!

Your issue will be 100% fixed once you replace the placeholder config with the real Firebase project file! 🚀