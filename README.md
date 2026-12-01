# HOMECRAFT CAD

A standalone Flutter Android app foundation for 3D house design and CAD modeling.

## Current foundation

- Flutter Material 3 dark editor shell.
- Embedded Three.js WebGL workspace.
- Orbit camera, grid, lighting and shadows.
- Add cube and wall primitives.
- Select objects and transform with move / rotate / scale gizmos.
- Delete selected object, frame all, basic undo/redo history.
- Export current model as binary GLB.
- Firebase initialization hook and per-user Firestore project save service.
- Local editor remains available before Firebase configuration.

## Requirements

- Flutter stable (Dart 3.4+)
- Android Studio / Android SDK
- A Firebase project for cloud features
- Internet connection for the Three.js ES modules loaded from jsDelivr

## Run

```bash
flutter pub get
flutter run
```

The first launch needs internet access to load the Three.js modules. For production/offline support, vendor the pinned Three.js module files into `assets/web_engine/vendor/` and update the import map in `index.html`.

## Firebase

Follow [FIREBASE_SETUP.md](FIREBASE_SETUP.md). Firebase is optional during early UI and modeling work.

## Android package ID

Use `com.homecraft.cad` when registering the Android app in Firebase. Ensure the Android Gradle namespace and application ID match.

## Roadmap

1. Accurate dimension editing and unit settings (mm/cm/m/in).
2. Boolean cut / subtract and push-pull extrusion.
3. Door, window, room and roof generators.
4. Appliance and furniture catalog with GLB assets.
5. Local project files, cloud sync and project thumbnails.
6. GLB/GLTF import, measurement tools, snapping and multi-select.
7. Automated tests and release signing workflow.

## Notes

This is an initial engineering scaffold, not yet a complete SketchUp replacement. Boolean CAD operations, robust mesh editing, import, and the full appliance library are planned follow-up modules.
