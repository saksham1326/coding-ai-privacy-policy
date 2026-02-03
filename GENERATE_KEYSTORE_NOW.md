# 🔑 Generate Your Keystore NOW

## ⚠️ Your build failed because you don't have a keystore yet!

Follow these 3 simple steps:

---

## STEP 1: Generate Keystore (5 minutes)

Copy and paste this command in your terminal:

```bash
keytool -genkey -v -keystore coding-ai-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias coding-ai-key
```

### You'll be asked these questions:

1. **Enter keystore password:** 
   - Type a strong password (e.g., `MyApp2024!Secure`)
   - Press Enter
   - **⚠️ WRITE THIS DOWN IMMEDIATELY!**

2. **Re-enter new password:**
   - Type the same password again
   - Press Enter

3. **What is your first and last name?**
   - Type your name (e.g., `John Doe`)
   - Press Enter

4. **What is the name of your organizational unit?**
   - Type: `Development`
   - Press Enter

5. **What is the name of your organization?**
   - Type your company name or your name
   - Press Enter

6. **What is the name of your City or Locality?**
   - Type your city (e.g., `New York`)
   - Press Enter

7. **What is the name of your State or Province?**
   - Type your state (e.g., `NY`)
   - Press Enter

8. **What is the two-letter country code for this unit?**
   - Type your country code (e.g., `US`, `IN`, `UK`)
   - Press Enter

9. **Is CN=..., OU=..., correct?**
   - Type: `yes`
   - Press Enter

10. **Enter key password for <coding-ai-key>**
    - Just press Enter (uses same password as keystore)
    - OR type a different password if you want

### ✅ Success!
You should see: `[Storing coding-ai-release.jks]`

---

## STEP 2: Create keystore.properties (1 minute)

Create a new file named `keystore.properties` in your project root folder.

**Copy this content:**

```properties
storePassword=YOUR_KEYSTORE_PASSWORD_HERE
keyPassword=YOUR_KEY_PASSWORD_HERE
keyAlias=coding-ai-key
storeFile=coding-ai-release.jks
```

**Replace:**
- `YOUR_KEYSTORE_PASSWORD_HERE` → Your keystore password from Step 1
- `YOUR_KEY_PASSWORD_HERE` → Your key password (same as keystore if you pressed Enter)

**Example:**
```properties
storePassword=MyApp2024!Secure
keyPassword=MyApp2024!Secure
keyAlias=coding-ai-key
storeFile=coding-ai-release.jks
```

**Save the file!**

---

## STEP 3: Build Release (2 minutes)

Now run these commands:

```bash
./gradlew clean
./gradlew bundleRelease
```

### ✅ Success!
You should see: `BUILD SUCCESSFUL`

Your AAB file will be at: `app/build/outputs/bundle/release/app-release.aab`

---

## 🚨 CRITICAL: Save Your Passwords!

**⚠️ YOU CANNOT RECOVER YOUR KEYSTORE PASSWORD!**

Save these in a password manager RIGHT NOW:
- Keystore password
- Key password
- Location of `coding-ai-release.jks` file

**If you lose these, you cannot update your app on Play Store!**

---

## ✅ Verification Checklist

After completing the steps:

- [ ] `coding-ai-release.jks` file exists in project root
- [ ] `keystore.properties` file exists in project root
- [ ] Passwords saved in password manager
- [ ] `./gradlew bundleRelease` runs successfully
- [ ] AAB file created in `app/build/outputs/bundle/release/`

---

## 🆘 Troubleshooting

### "keytool is not recognized"
- Make sure Java JDK is installed
- Add Java bin folder to PATH
- Or use full path: `"C:\Program Files\Java\jdk-XX\bin\keytool.exe" -genkey ...`

### "keystore.properties not found"
- Make sure file is in project root (same level as `app` folder)
- Check filename is exactly `keystore.properties` (no .txt extension)

### Build still fails
- Check passwords in `keystore.properties` are correct
- Make sure no extra spaces in the file
- Verify `coding-ai-release.jks` exists

---

## 📞 Next Steps

After successful build:

1. **Test the release APK:**
   ```bash
   ./gradlew assembleRelease
   adb install app/build/outputs/apk/release/app-release.apk
   ```

2. **Continue with Play Store publishing:**
   - Open `START_HERE.md`
   - Follow the publishing steps

---

**You're almost there! Just generate the keystore and you're ready to publish! 🚀**
