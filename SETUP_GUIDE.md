# 🤖 Coding Mentor AI - Setup Guide

A complete Android app that analyzes code using Google's Gemini AI and provides syntax checking, logic analysis, and improvement suggestions.

## 🚀 Features

- ✅ Firebase Authentication (Email/Password)
- ✅ Clean Material Design UI
- ✅ Gemini AI integration for code analysis
- ✅ Real-time code feedback
- ✅ Syntax and logic error detection
- ✅ Code improvement suggestions
- ✅ Secure API key management

## 📋 Setup Instructions

### 1. Firebase Setup

1. **Create Firebase Project**:
   - Go to [Firebase Console](https://console.firebase.google.com/)
   - Click "Create a project"
   - Enter project name: "Coding Mentor AI"
   - Enable Google Analytics (optional)

2. **Add Android App**:
   - Click "Add app" → Android
   - Package name: `com.example.codingai`
   - App nickname: "Coding Mentor AI"
   - Download `google-services.json`

3. **Enable Authentication**:
   - Go to Authentication → Sign-in method
   - Enable "Email/Password"
   - Save changes

4. **Replace Configuration**:
   - Replace the placeholder `app/google-services.json` with your downloaded file

### 2. Gemini API Setup

1. **Get API Key**:
   - Go to [Google AI Studio](https://makersuite.google.com/app/apikey)
   - Sign in with Google account
   - Click "Create API Key"
   - Copy the generated key

2. **Update API Key**:
   - Open `app/build.gradle.kts`
   - Replace `YOUR_GEMINI_API_KEY_HERE` with your actual API key:
   ```kotlin
   buildConfigField("String", "GEMINI_API_KEY", "\"AIzaSyC-your-actual-api-key-here\"")
   ```

3. **Enable API**:
   - Go to [Google Cloud Console](https://console.cloud.google.com/apis/library/generativelanguage.googleapis.com)
   - Enable "Generative Language API"

### 3. Build and Run

1. **Sync Project**: Click "Sync Now" in Android Studio
2. **Clean Build**: Build → Clean Project, then Build → Rebuild Project
3. **Run App**: Click Run button or press Shift+F10

## 🎯 How to Use

1. **First Launch**: Create account or login with existing credentials
2. **Enter Code**: Paste or type your code in the input field
3. **Analyze**: Tap "Check Code" button
4. **Review**: Read AI analysis with syntax checks, logic review, and suggestions
5. **Improve**: Apply suggested improvements to your code

## 📱 App Structure

```
app/
├── src/main/java/com/example/codingai/
│   ├── MainActivity.java          # Main code analysis screen
│   ├── LoginActivity.java         # Firebase authentication
│   ├── api/
│   │   ├── GeminiClient.java      # Gemini API client
│   │   └── GeminiApiService.java  # Retrofit interface
│   └── models/
│       ├── GeminiRequest.java     # API request model
│       └── GeminiResponse.java    # API response model
├── src/main/res/
│   ├── layout/
│   │   ├── activity_main.xml      # Main screen layout
│   │   └── activity_login.xml     # Login screen layout
│   └── values/
│       └── strings.xml            # App strings
└── google-services.json           # Firebase configuration
```

## 🔧 API Request Example

**Gemini API Endpoint:**
```
POST https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=YOUR_API_KEY
```

**Request Body:**
```json
{
  "contents": [
    {
      "parts": [
        {
          "text": "As a coding mentor AI, please analyze the following code and provide:\n\n1. **Syntax Check**: Are there any syntax errors?\n2. **Logic Analysis**: Are there any logical issues or bugs?\n3. **Best Practices**: Suggestions for improvement following best practices\n4. **Performance**: Any performance optimization suggestions\n5. **Readability**: How to make the code more readable\n\n**Code to analyze:**\n```\nfunction calculateSum(a, b) {\n  return a + b\n}\n```"
        }
      ]
    }
  ]
}
```

## 🎨 UI Features

- **Material Design 3** components
- **Rounded corners** and **card layouts**
- **Smooth animations** and **loading states**
- **Responsive design** for different screen sizes
- **Dark/Light theme** support (system default)
- **Scrollable content** for long code and responses

## 🔒 Security Features

- **Secure API key storage** using BuildConfig
- **Firebase Authentication** with email validation
- **HTTPS-only** network communication
- **Input validation** and **error handling**

## 🐛 Troubleshooting

### Common Issues:

1. **"API key not valid"**:
   - Verify API key is correct in `build.gradle.kts`
   - Ensure Generative Language API is enabled
   - Check billing setup in Google Cloud Console

2. **Firebase Authentication fails**:
   - Verify `google-services.json` is correct
   - Check package name matches Firebase configuration
   - Ensure Email/Password auth is enabled

3. **Network errors**:
   - Check internet connection
   - Verify INTERNET permission in AndroidManifest.xml
   - Test API key with a simple HTTP client

4. **Build errors**:
   - Clean and rebuild project
   - Check all dependencies are properly added
   - Verify Java/Kotlin compatibility

## 📚 Dependencies Used

- **Firebase Auth**: User authentication
- **Retrofit**: HTTP client for API calls
- **Gson**: JSON parsing
- **Material Components**: UI components
- **OkHttp**: HTTP logging and interceptors

## 🎉 Success!

Your Coding Mentor AI app is now ready! Users can:
- ✅ Create accounts and login securely
- ✅ Analyze any programming code
- ✅ Get detailed feedback on syntax and logic
- ✅ Receive improvement suggestions
- ✅ Learn better coding practices

Happy coding! 🚀