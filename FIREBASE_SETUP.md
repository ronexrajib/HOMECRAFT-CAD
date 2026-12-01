# Firebase setup

The editor runs in local mode before Firebase is configured. To enable cloud accounts and project saving:

1. Create a Firebase project at https://console.firebase.google.com/.
2. Add an Android app using the package ID `com.homecraft.cad`.
3. Download `google-services.json` and place it at `android/app/google-services.json` (do not commit this file to a public repository unless you have reviewed your Firebase security configuration).
4. Enable **Authentication** and choose the sign-in providers you want.
5. Create a **Cloud Firestore** database and enable **Storage** if you plan to upload model files.
6. Add the Google Services Gradle plugin using the current FlutterFire Android setup instructions: https://firebase.google.com/docs/flutter/setup
7. Configure Firestore rules so each signed-in user can access only their own `users/{uid}/projects` documents.
8. Run `flutter pub get`, then `flutter run`.

This starter uses the native default Firebase initialization. You can later run `flutterfire configure` and switch to generated `firebase_options.dart` for multi-platform configuration.

## Suggested initial Firestore rules

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/projects/{projectId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

Do not use permissive test rules in production. Add validation for document size, field types, and allowed fields before publishing.
