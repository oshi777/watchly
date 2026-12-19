# Build Watchly Android APK

## Steps:

1. **Install Android Studio**: https://developer.android.com/studio

2. **Build the web app**:
   ```bash
   cd nextjs
   npm run export
   ```

3. **Open in Android Studio**:
   ```bash
   cd ..
   npx cap open android
   ```

4. **Build APK**:
   - In Android Studio: `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
   - Find APK at: `android/app/build/outputs/apk/debug/app-debug.apk`

5. **Install on device**:
   - Transfer APK to your Android phone
   - Enable "Install from Unknown Sources" in phone settings
   - Open and install the APK

Done! 🎉
