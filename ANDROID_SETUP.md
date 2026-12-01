# Android platform generation

The source scaffold intentionally keeps the Android Gradle wrapper and generated platform files out of this first ZIP. With Flutter installed, open a terminal in this folder and run:

```bash
flutter create --platforms=android --org com.homecraft .
```

Then verify the Android application ID is `com.homecraft.cad` in `android/app/build.gradle` (or `build.gradle.kts`, depending on the Flutter version). Add internet permission inside the `<manifest>` element in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

After platform generation, follow `FIREBASE_SETUP.md` and run:

```bash
flutter pub get
flutter run
```
