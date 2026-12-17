<div align="center">

# RouteMe

**Private University Transport Tracking Platform**

*Developed by Abdul Mutahar Khoso*

[![Platform](https://img.shields.io/badge/platform-Android%20%7C%20Web-3DDC84?logo=flutter&logoColor=white)](#technology-stack)
[![Framework](https://img.shields.io/badge/framework-Flutter-02569B?logo=flutter&logoColor=white)](#technology-stack)
[![Backend](https://img.shields.io/badge/backend-Firebase-FFCA28?logo=firebase&logoColor=black)](#technology-stack)
[![Repository](https://img.shields.io/badge/repository-public-blue)](https://github.com/abdulmutahar/RouteMe)

</div>

---

## Overview

**RouteMe** is a university shuttle and bus tracking application built with **Flutter** and **Material 3**. It is designed to help students view university transport routes, ordered stops, vehicle locations, and approximate arrival times. Students riding on a vehicle can voluntarily share GPS updates, subject to explicit consent.

RouteMe is designed around private university communities. Each university is configured with up to **three community slots**. Access requires an invitation code, a community password, and administrator approval.

> **Repository note:** This repository is the public project and APK distribution page. Do not commit API keys, credentials, signing keys, private backend configuration, or other secrets. Confirm which source files are intended for public release before adding application source code.

## Contents

- [Purpose](#purpose)
- [How RouteMe works](#how-routeme-works)
- [Roles and permissions](#roles-and-permissions)
- [Private community joining](#private-community-joining)
- [Live GPS tracking](#live-gps-tracking)
- [Maps, routes, and ETA](#maps-routes-and-eta)
- [Technology stack](#technology-stack)
- [Screenshots](#screenshots)
- [Download and installation](#download-and-installation)
- [Repository structure](#repository-structure)
- [Privacy and security](#privacy-and-security)
- [Known limitations and notes](#known-limitations-and-notes)
- [Contributing](#contributing)
- [Developer and project information](#developer-and-project-information)

## Purpose

University students can be uncertain about when a campus shuttle will arrive, whether it is delayed, or whether it has already passed their stop. RouteMe aims to make university transport information easier to access through:

- Administrator-managed routes, stops, and schedules.
- Consent-based GPS sharing by students riding onboard, with administrator priority.
- Map-based vehicle visualization and approximate ETAs.
- Pickup-stop selection and proximity alerts.
- Crowd-level updates and delay or GPS reports.

## How RouteMe works

### 1. Roles and permissions

#### Platform Super Admin

- Creates and manages universities.
- Configures up to three private community slots per university.
- Manages invitation codes and community passwords.
- Assigns Community Admins.
- Suspends or restores accounts and communities.
- Reviews platform statistics and audit logs.

#### Community Admin

- Manages an assigned university community.
- Approves or rejects student membership requests.
- Creates and edits routes, ordered stops, schedules, and transport points.
- Uses an interactive map editor for route planning.
- Monitors live tracking sessions.
- Publishes announcements.
- Reviews student delay and GPS reports.

#### Student

- Registers and requests to join a private community.
- Views routes, ordered stops, and live transport locations.
- Selects a pickup stop for “Bus Approaching” alerts.
- Voluntarily shares GPS while onboard, with explicit consent and a one-tap stop option.
- Updates crowd levels: **Seats Available**, **Standing Room**, or **Full**.
- Reports delays or inaccurate GPS information.

See [Roles and permissions](docs/roles-and-permissions.md) for more detail.

### 2. Private community joining

Joining a community requires:

1. A valid invitation code.
2. The community password.
3. Community Admin approval.

The project description specifies that community passwords are stored as salted hashes rather than plaintext. Do not publish actual invitation codes, passwords, hashes, or private configuration values in this repository.

### 3. Live GPS tracking

RouteMe uses a consent-first approach: GPS sharing is not intended to start automatically. A contributor explicitly starts sharing and can stop it.

The described tracking freshness states are:

| Status | Meaning |
|---|---|
| `LIVE` | Update received within the last 30 seconds |
| `STALE` | Last update was 30–90 seconds ago |
| `OFFLINE` | Older than 90 seconds, or sharing has stopped |

**Volunteer handover:** If an active contributor disconnects or stops sharing, another eligible rider near the route can take over sharing.

**Administrator priority:** When a Community Admin starts sharing GPS for a vehicle, the administrator takes priority over student volunteers.

See [Live tracking](docs/live-tracking.md).

### 4. Maps, routes, and ETA

The described map experience includes:

- Street, Satellite, and Terrain map layers.
- OpenStreetMap and MapTiler map services.
- Place search, full-screen map mode, and street or landmark labels.
- An administrator route editor with stop placement and road snapping.
- Alternative route suggestions.
- Separate route and transport-point entities.
- Approximate ETA calculation based on remaining route distance and estimated average speed.
- Sequential stop progress and a detour path when a vehicle goes off-route.

ETAs are estimates, not guarantees. See [Maps and routing](docs/maps-and-routing.md).

## Technology stack

| Area | Technologies |
|---|---|
| Application framework | Flutter, Dart |
| UI | Material 3 |
| Map display | `flutter_map`, OpenStreetMap, MapTiler |
| Routing and road snapping | OSRM |
| Place search | Nominatim |
| Device location | `geolocator` |
| Backend services | Firebase Authentication, Cloud Firestore, Realtime Database |
| Notifications and app protection | Firebase Cloud Messaging, Firebase App Check |

Private Firebase configuration and credentials are intentionally excluded from this repository. See [Technology and backend notes](docs/technology-and-backend.md).

## Screenshots

Add real, current application screenshots to the `screenshots/` folder. Suggested captures:

| Screen | Screenshot |
|---|---|
| Login and community joining | `screenshots/login.png` |
| Student live map and ETA | `screenshots/student-live-map.png` |
| Community Admin route editor | `screenshots/admin-route-editor.png` |
| Platform Super Admin dashboard | `screenshots/super-admin-dashboard.png` |

Do not publish screenshots containing private user details, invitation codes, passwords, live personal locations, or other sensitive information.

## Download and installation

**[Download the latest RouteMe release](https://github.com/abdulmutahar/RouteMe/releases/latest)**

1. Open the latest GitHub Release.
2. Download the APK attached to that release.
3. Open the downloaded APK on a compatible Android device.
4. Review Android's installation prompts and the permissions requested by the application.

Only install APKs from a source you trust. Android may require you to allow installation from the app used to download the APK.

### Compatibility

- Minimum Android version: **[Add verified minimum version]**
- Tested devices: **[Add verified devices]**
- Web deployment URL: **[Add only if a public web deployment exists]**

Do not assume compatibility until it has been tested and confirmed.

## Repository structure

```text
RouteMe/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
├── app/
│   └── README.md
├── docs/
│   ├── README.md
│   ├── roles-and-permissions.md
│   ├── live-tracking.md
│   ├── maps-and-routing.md
│   ├── technology-and-backend.md
│   └── privacy-and-security.md
├── releases/
│   └── README.md
├── screenshots/
│   └── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── .gitignore
└── README.md
```

This starter repository is organized for documentation and APK distribution. Add application source code only if you intend to publish it and have removed private configuration and secrets.

## Privacy and security

RouteMe handles community membership and location-related information. Before public deployment, review the application's privacy practices, access controls, data retention, and consent flows.

- Never commit API keys, Firebase service-account files, passwords, invitation codes, signing keys, or private environment files.
- Do not upload real user location histories or private logs.
- Keep location sharing consent-based and clearly explain when it is active.
- Document what data is collected, why it is collected, and how users can stop sharing.
- See [Privacy and security notes](docs/privacy-and-security.md).

## Known limitations and notes

- ETA values are approximate and depend on location freshness, route data, and speed estimates.
- Live tracking depends on an active contributor or administrator sharing location.
- Actual Android compatibility and device support must be filled in after testing.
- This repository does not currently include the Flutter source code unless the maintainer adds it separately.

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md). Bug reports and feature suggestions can be submitted through [GitHub Issues](https://github.com/abdulmutahar/RouteMe/issues).

## Developer and project information

| Field | Details |
|---|---|
| Project | RouteMe |
| Developer | Abdul Mutahar Khoso |
| University / organization | IBA Sukkur BBSIMS Campus Dadu |
| Repository | [abdulmutahar/RouteMe](https://github.com/abdulmutahar/RouteMe) |
| Contact | **[Add a complete public contact address]** |
| License | **Not selected — see note below** |

### License

No license has been selected yet. Until a license is added, do not assume that the repository contents may be reused, modified, or redistributed. Choose a license only after confirming that you have the rights to license the project and its assets.

---

<div align="center">

**RouteMe — University transport information, organized around private campus communities.**

[Releases](https://github.com/abdulmutahar/RouteMe/releases) · [Issues](https://github.com/abdulmutahar/RouteMe/issues)

</div>
