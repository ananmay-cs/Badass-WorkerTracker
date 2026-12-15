<div align="center">

# 📍 Field Worker App

### Manage your team, track jobs and stay connected on the field.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-181818?style=for-the-badge&logo=supabase&logoColor=3ECF8E)
![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white)

![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)
![Progress](https://img.shields.io/badge/Phases-5%2F5_Complete-blue?style=flat-square)
![Offline](https://img.shields.io/badge/Offline-Supported-orange?style=flat-square)

[Features](#-features) •
[Tech Stack](#-tech-stack) •
[Getting Started](#-getting-started) •
[Database](#-database-setup) •
[Roadmap](#-roadmap)

</div>

---

## 👋 About

Managing a field team usually means juggling phone calls, WhatsApp
messages, spreadsheets and location updates.

This project brings all of that into one application.

Managers can assign jobs, track workers and resolve issues.
Workers can check in at job sites, record voice notes and report
problems directly from their phones.

And when the internet drops, they can keep working.

Built with **Flutter and Supabase**, with separate dashboards
for managers and field workers.

> [!TIP]
> Want to try it out? Select **Demo Manager** or **Demo Worker**
> on the login screen. No Supabase account required.

---

## ✨ Features

### 👨‍💼 Manager Dashboard

- 📋 Create, edit and assign jobs
- 🗺️ Track worker locations on an interactive map
- 📊 View job statistics and team activity
- 🔍 Search and filter jobs by status
- 👥 Manage workers and organization invite codes
- 🚩 Review and resolve reported issues
- 📌 Select job locations directly from the map

### 👷 Worker Dashboard

- 📝 View assigned jobs
- 📍 GPS-based check-in and check-out
- 🗺️ View job locations on a route map
- 🎙️ Record and play voice notes
- ⚠️ Report problems directly from a job
- 📶 Access cached jobs without an internet connection
- 🔄 Sync pending changes when back online

---

## ⚡ How It Works

```mermaid
flowchart TD
    A[Manager creates a job] --> B[Assigns a worker]
    B --> C[Worker receives the job]
    C --> D[GPS Check-In]
    D --> E[Job In Progress]
    E --> F{Any issues?}
    F -->|Yes| G[Submit Problem Report]
    G --> H[Manager Reviews Issue]
    H --> E
    F -->|No| I[GPS Check-Out]
    I --> J[Job Completed]

    style A fill:#2563eb,color:#fff
    style D fill:#0891b2,color:#fff
    style E fill:#d97706,color:#fff
    style G fill:#dc2626,color:#fff
    style J fill:#16a34a,color:#fff
```

### Job Status

| Status | Description |
|:---|:---|
| 🟡 **Pending** | Job assigned and awaiting check-in |
| 🔵 **In Progress** | Worker has arrived at the job site |
| 🟢 **Completed** | Worker has checked out |
| 🔴 **Issue Reported** | A separate problem report has been submitted |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|:---|:---|
| 💙 Flutter | Cross-platform application development |
| 🎯 Dart | Application logic |
| ⚡ Supabase | Authentication and backend |
| 🐘 PostgreSQL | Relational database |
| 🗺️ OpenStreetMap | Interactive maps |
| 📍 Geolocator | GPS tracking |
| 🎙️ Record | Voice recording |
| 🔊 Audioplayers | Audio playback |
| 💾 SharedPreferences | Local caching and offline queue |
| 🔴 Supabase Realtime | Live location and database updates |

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    A[Flutter Application]

    A --> B[Manager Dashboard]
    A --> C[Worker Dashboard]

    B --> D[Supabase]
    C --> D

    D --> E[Authentication]
    D --> F[PostgreSQL]
    D --> G[Storage]
    D --> H[Realtime]

    A --> I[Local Cache]
    I --> J[Offline Sync Queue]
    J --> D

    A --> K[GPS & OpenStreetMap]

    style A fill:#02569B,color:#fff
    style D fill:#3ECF8E,color:#111
    style I fill:#d97706,color:#fff
    style K fill:#7EBC6F,color:#111
```

---

## 🚀 Getting Started

### Prerequisites

- [Flutter SDK](https://flutter.dev/)
- [Git](https://git-scm.com/)
- Android Studio or VS Code
- Chrome or an Android emulator

### Installation

**1. Open the project directory**

```bash
cd field_worker_app
```

**2. Install dependencies**

```bash
flutter pub get
```

**3. Run the application**

```bash
flutter run
```

Or run it directly in your browser.

```bash
flutter run -d chrome
```

### 🎮 Demo Mode

| Account | Access |
|:---|:---|
| 👨‍💼 Demo Manager | Job management, team dashboard, live map and reports |
| 👷 Demo Worker | Assigned jobs, GPS check-ins and voice notes |

Both accounts are available directly from the login screen.

---

## 🗄️ Database Setup

<details>
<summary><b>Click to expand Supabase configuration</b></summary>

### 1. Create a Supabase project

Head over to [Supabase](https://supabase.com/dashboard)
and create a new project.

### 2. Authenticate and link your project

```bash
npx supabase login
```

```bash
npx supabase link --project-ref YOUR_PROJECT_REF
```

### 3. Apply database migrations

```bash
npx supabase db push
```

### 4. Configure API credentials

Update the configuration inside

```text
lib/src/utils/constants.dart
```

Alternatively, pass your credentials at runtime.

```bash
flutter run -d chrome --dart-define=SUPABASE_URL=YOUR_PROJECT_URL --dart-define=SUPABASE_ANON_KEY=YOUR_PUBLISHABLE_KEY
```

> [!WARNING]
> Never expose your Supabase service role key or secret key
> inside the client application.

</details>

---

## 🗃️ Database Schema

| Table | Description |
|:---|:---|
| `organizations` | Organization details and invite codes |
| `user_profiles` | User accounts and assigned roles |
| `workers` | Worker information and GPS coordinates |
| `jobs` | Job assignments and status |
| `check_ins` | Arrival and departure records |
| `voice_messages` | Recorded voice message references |
| `problem_reports` | Reported issues and resolutions |

### Migrations

```text
supabase/
└── migrations/
    ├── 20240101_initial_schema.sql
    ├── 20240102_rls_policies.sql
    └── 20240103_storage_and_realtime.sql
```

---

## 🔐 Security

- Row Level Security (RLS)
- Organization-level data isolation
- Role-based access control
- Invite-code-based worker registration
- Supabase authentication
- Organization-scoped storage policies
- Server-side organization registration

Each organization has access to its own workers,
jobs and reports through database access policies.

---

## 📡 Offline Support

Field work doesn't always happen somewhere with good reception.

The application uses `OfflineQueueService` to cache jobs and
store pending changes locally.

```text
        Internet Lost
              │
              ▼
      Save Changes Locally
              │
              ▼
       Queue Operations
              │
              ▼
      Internet Restored
              │
              ▼
        Sync Changes
              │
              ▼
      Supabase Database
```

A sync banner keeps workers informed about pending updates.

---

## 🧪 Testing & Builds

| Command | Purpose |
|:---|:---|
| `flutter analyze` | Static code analysis |
| `flutter test` | Run automated tests |
| `flutter build web` | Generate web build |
| `flutter build apk` | Generate Android APK |
| `flutter run -d chrome` | Run in Chrome |

---

## 🛣️ Roadmap

### Completed

- [x] Authentication and multi-tenant architecture
- [x] Manager and worker dashboards
- [x] Job creation and assignment
- [x] GPS-based attendance
- [x] Live worker tracking
- [x] Interactive OpenStreetMap integration
- [x] Voice recording and playback
- [x] Problem reporting and resolution
- [x] Offline caching and synchronization
- [x] Demo mode

### Future Ideas

- [ ] Push notifications
- [ ] AI-assisted job scheduling
- [ ] Route optimization
- [ ] Attendance and productivity reports
- [ ] Photo-based proof of work
- [ ] Multilingual support
- [ ] Exportable PDF and Excel reports
- [ ] Dark mode

---

## 📈 Development Progress

| Phase | Module | Status |
|:---:|:---|:---:|
| 01 | Authentication & Database | ✅ |
| 02 | Manager & Worker Dashboards | ✅ |
| 03 | GPS Tracking & Live Maps | ✅ |
| 04 | Voice Notes & Problem Reports | ✅ |
| 05 | Offline Caching & Sync | ✅ |

**Overall Progress**

![100%](https://progress-bar.xyz/100/?width=500&color=3ECF8E&title=Development&suffix=%25)

---

<div align="center">

### Built by [Ananmay](https://github.com/ananmay-cs)

Made with Flutter, Supabase and a lot of debugging.

⭐ If you find this project useful, consider giving it a star.

</div>
