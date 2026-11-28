# Billora — Collector app

A Flutter app for field collections. Collectors can access assigned customer records, record payments offline and synchronize pending transactions when connectivity returns.

## Setup

Generate the platform folders if they are missing:

```bash
flutter create . --org com.example.isp --project-name isp_collector --platforms android,ios
```

Then run:

```bash
flutter pub get
flutter analyze
flutter test
flutter run
```

Enter the server address on the login screen. Android requires a minimum SDK of 23 for secure storage. To build an APK, run `flutter build apk --release`.

CI currently uses Flutter 3.44.0. See [collector implementation notes](../../docs/phase4.md) for synchronization and receipt numbering rules.
