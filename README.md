# AL Nisar: Spiritual Learning App

[![CI](https://github.com/engr-furqan-dev/AL-Nisar/actions/workflows/ci.yml/badge.svg)](https://github.com/engr-furqan-dev/AL-Nisar/actions/workflows/ci.yml)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Platforms](https://img.shields.io/badge/platforms-Android%20%7C%20iOS%20%7C%20Web%20%7C%20macOS-lightgrey)

A cross-platform Flutter app for a spiritual learning community. Members get a digital library, structured lessons (*asbaq*), daily teachings (*irshadat*), lineage records (*shajra*), news, events and a photo gallery. Content is managed in-app through a role-based admin panel.

## Features

**For members**
- 📚 **Digital library**: browse books and read them in a built-in PDF reader, with bookmarks, saved reading progress and offline caching
- 📖 **Lessons (Sabaq / Asbaq)**: structured lessons with access requests that an admin approves
- 💬 **Daily Irshadat**: a daily teaching picker, bookmarking, and sharing as images
- 🌳 **Shajra**: lineage records with detail pages and Urdu PDF views
- 📰 **News & events**, 🖼️ **gallery** (folders, zoomable images) and in-app notifications
- 🔐 **Authentication**: email/password and Google Sign-In through Firebase Auth

**For administrators**
- Role-based access (`admin`, `super_admin`) enforced in the app and in Firestore security rules
- Upload and manage books, lessons, irshadat, shajra details, gallery images, news, events and social links
- Review lesson access requests and send notifications
- A super-admin panel for user and role management

## Tech stack

| Area | Technology |
|---|---|
| Framework | Flutter (Dart 3) |
| State management | Provider |
| Navigation | go_router |
| Backend | Firebase Auth, Cloud Firestore, Firebase Storage |
| Documents | Syncfusion PDF viewer, pdfx, flutter_cache_manager |
| UI | google_fonts, shimmer, cached_network_image, photo_view, flutter_html |

## Project structure

```
lib/
├── admin/        # Admin auth and configuration
├── auth/         # Auth service, provider, roles, user profile
├── config/       # App-level defaults (social links, news/events)
├── data/         # Bundled data and registries
├── models/       # Typed domain models (books, lessons, events, …)
├── navigation/   # Router helpers
├── providers/    # ChangeNotifier providers
├── router/       # go_router configuration and route guards
├── screens/      # Member and admin screens
├── services/     # Firestore/Storage data access, one service per domain
├── theme/        # Design tokens and theming
├── utils/        # Shared helpers
└── widgets/      # Reusable UI components
```

Each domain area (books, lessons, gallery, …) has its own **model**, **service** and **screen**, and admin write paths live in separate `admin_*_service.dart` classes. This keeps read-only member code apart from privileged operations.

## Getting started

**Prerequisites:** Flutter SDK (Dart ≥ 3.11) and a Firebase project.

```bash
git clone https://github.com/engr-furqan-dev/AL-Nisar.git
cd AL-Nisar
flutter pub get

# Connect your own Firebase project (generates lib/firebase_options.dart)
dart pub global activate flutterfire_cli
flutterfire configure

flutter run
```

Firestore security rules are in [`firestore.rules`](firestore.rules), and rule templates are documented in [`firebase_rules_templates.md`](firebase_rules_templates.md).

## Testing

```bash
flutter test
```

Unit tests cover models, configuration parsing, the daily irshad picker, lesson ordering, bundled shajra data and error-message mapping.

## Author

**Engr. Syed Furqan Haider**, Flutter developer. [GitHub](https://github.com/engr-furqan-dev)
