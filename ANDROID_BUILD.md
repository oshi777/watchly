# Building Watchly Android APK

## Prerequisites

1. **Install Android Studio**: Download from https://developer.android.com/studio
2. **Install Java JDK 17**: Required for Android development
3. **Configure Android SDK**: Android Studio will guide you through this

## Build Instructions

### Method 1: Using Android Studio (Recommended)

1. **Build the web app**:
   ```bash
   cd nextjs
   npm run export
   ```

2. **Sync Capacitor**:
   ```bash
   cd ..
   npx cap sync android
   ```

3. **Open in Android Studio**:
   ```bash
   npx cap open android
   ```

4. **Build APK in Android Studio**:
   - Wait for Gradle sync to complete
   - Go to `Build` → `Build Bundle(s) / APK(s)` → `Build APK(s)`
   - APK will be generated in: `android/app/build/outputs/apk/debug/app-debug.apk`

### Method 2: Command Line Build

1. **Build the web app**:
   ```bash
   cd nextjs
   npm run export
   cd ..
   ```

2. **Sync and build**:
   ```bash
   npx cap sync android
   cd android
   ./gradlew assembleDebug
   ```
   
   On Windows:
   ```bash
   cd android
   gradlew.bat assembleDebug
   ```

3. **Find your APK**:
   - Debug APK: `android/app/build/outputs/apk/debug/app-debug.apk`
   - Release APK (signed): `android/app/build/outputs/apk/release/app-release.apk`

### Building Release APK (For Production)

1. **Generate signing key**:
   ```bash
   keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
   ```

2. **Configure signing** in `android/app/build.gradle`:
   ```gradle
   android {
       signingConfigs {
           release {
               storeFile file('path/to/my-release-key.keystore')
               storePassword 'your-store-password'
               keyAlias 'my-key-alias'
               keyPassword 'your-key-password'
           }
       }
       buildTypes {
           release {
               signingConfig signingConfigs.release
           }
       }
   }
   ```

3. **Build release APK**:
   ```bash
   cd android
   ./gradlew assembleRelease
   ```

## Customization

### App Icon

Replace these files with your custom icon:
- `android/app/src/main/res/mipmap-*/ic_launcher.png`

Or generate icons using: https://icon.kitchen

### App Name

Edit `android/app/src/main/res/values/strings.xml`:
```xml
<resources>
    <string name="app_name">Watchly</string>
</resources>
```

### Package Name

To change `com.watchly.app` to something else:
1. Update `capacitor.config.json`
2. Update `android/app/build.gradle` (applicationId)
3. Run `npx cap sync android`

## Troubleshooting

### Gradle Build Failed
- Make sure Android SDK is installed
- Check Java version: `java -version` (should be JDK 17)
- Try: `cd android && ./gradlew clean`

### Web Assets Not Updating
```bash
cd nextjs
npm run export
cd ..
npx cap sync android
```

### Environment Variables
Create `android/local.properties` if needed:
```
sdk.dir=C:\\Users\\YourName\\AppData\\Local\\Android\\Sdk
```

## Testing on Device

### Via USB Debugging
1. Enable Developer Options on your Android device
2. Enable USB Debugging
3. Connect device via USB
4. Run: `npx cap run android`

### Install APK Directly
1. Transfer `app-debug.apk` to your device
2. Enable "Install from Unknown Sources" in Settings
3. Open the APK file and install

## Notes

- Debug APKs are for testing only
- Release APKs must be signed for Google Play Store
- The app uses your existing Supabase and TMDB API keys from `.env.local`
- All features work offline except cloud sync and TMDB search
