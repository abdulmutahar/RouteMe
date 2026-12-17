# Technology and backend

This document records the technology stack described for RouteMe. It does not include private backend configuration.

## Application

- Flutter
- Dart
- Material 3

## Maps and location

- `flutter_map`
- OpenStreetMap
- MapTiler
- OSRM for road snapping / routing
- Nominatim for place search
- `geolocator` for device location

## Firebase services

The project description names:
- Firebase Authentication
- Cloud Firestore
- Firebase Realtime Database
- Firebase Cloud Messaging
- Firebase App Check

## Configuration and secrets

Private backend details, API keys, credentials, service-account files, signing keys, and environment-specific configuration must not be committed to this public repository.

Use appropriately restricted environment configuration and secret storage for deployment. If a secret was ever committed or exposed, revoke or rotate it; deleting it from the latest commit alone may not remove it from Git history.
