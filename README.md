# Anjoman DB — Student Management System

Anjoman DB is an offline-first Flutter desktop application for managing student records for a student organisation. It stores records and photos locally, supports Dari/Persian, Russian and Latin names, and can create timestamped backups of the database and photo library.

## Features

- Student records with multilingual name fields and contact/identity search.
- Add, replace and remove student photos.
- Local SQLite persistence through Drift; no cloud account or internet connection is required for normal data entry.
- Configurable organisation name and logo.
- Material 3 interface with Vazirmatn and Noto Sans fonts.
- Optional backup folder selected by the user.
- Automatic daily backup on application startup when a backup folder is configured. Each backup contains a database snapshot, photos and a small manifest.

## Technology

- Flutter and Dart (Dart SDK constraint: `^3.9.0`)
- Drift and SQLite
- `path_provider`, `file_picker`, `shared_preferences`
- `window_manager` for desktop window behavior
- Material 3

## Requirements

- Flutter stable with Dart 3.9 or newer.
- Windows desktop development enabled.
- Visual Studio with the **Desktop development with C++** workload for Windows builds.

Enable the Windows target once:

```bash
flutter config --enable-windows-desktop
```

## Run locally

From the repository root:

```bash
flutter pub get
flutter run -d windows
```

Build a release executable:

```bash
flutter build windows --release
```

Run the automated Flutter tests:

```bash
flutter test
```

## Database code generation

The generated Drift file `lib/database/app_database.g.dart` is checked in. If you change Drift table definitions or database queries, regenerate it with:

```bash
dart run build_runner build --delete-conflicting-outputs
```

## Data and backups

- The SQLite database is stored locally by the app.
- Student photos are stored locally; backup folders contain a database snapshot and copies of the photos.
- Configure a backup folder in the app's settings. The app checks once per day on startup and creates a timestamped backup when the folder exists.
- Keep backup folders on a separate drive or other protected location. A backup on the same physical disk does not protect against disk failure.
- Student records, photos and backup folders may contain sensitive personal data. Do not commit real records, photos or backups to Git.

## Project structure

```text
lib/
├── main.dart
├── app.dart
├── database/       # Drift tables, database and generated code
├── screens/        # Home, settings and student form
├── services/       # Backup, organisation settings and photo handling
├── theme/
└── widgets/
assets/
├── fonts/
└── images/
```

## Platform note

The repository includes Flutter platform folders, but the application startup currently configures desktop window behavior and the documented target is Windows desktop. Other platforms should be treated as unverified until their builds and workflows are tested.

## Privacy

This application handles student information. Use it only with appropriate permission, restrict access to the device and backup location, and never publish real student data or photographs.
