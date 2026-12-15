# Field Worker App (Phases 1–5 Complete)

Complete Flutter + Supabase field worker management application covering all 5 phases: authentication & multi-tenant organizations, job dispatch & team management, live GPS check-ins & OpenStreetMap tracking, voice notes & problem reports, and offline-first caching/sync.

## Features Implemented
- **Phase 1 — Auth & Multi-Tenant Database**:
  - Supabase SQL migrations in `supabase/migrations/`:
    - `20240101_initial_schema.sql`: `organizations`, `user_profiles`, `workers`, `jobs`, `check_ins`, `voice_messages`, `problem_reports` with RLS enabled.
    - `20240102_rls_policies.sql`: Role/org-scoped RLS policies and atomic `register_organization` `SECURITY DEFINER` RPC (no `service_role` key ever exposed to client code).
    - `20240103_storage_and_realtime.sql`: Organization invite codes + `join_organization` RPC, live worker GPS columns, `voice-messages` Storage bucket & policies, and Supabase Realtime publication.
  - Flutter auth flows: `LoginPage`, `RegisterOrgPage` (Manager), `JoinWorkerPage` (Worker via invite code), plus one-tap **Demo Manager** / **Demo Worker** mode so every feature works immediately out of the box.
- **Phase 2 — Manager & Worker Dashboards**:
  - Manager 4-tab console (`Jobs`, `Live Map`, `Team`, `Issues`) with KPI summary cards, search/status filters, job creation/editing with interactive tap-to-pick map coordinates, and worker invite code management.
  - Worker 3-tab workspace (`My Jobs`, `Route Map`, `Profile`) with assigned job queue and quick check-ins.
- **Phase 3 — GPS Check-Ins & Live Map**:
  - Real `geolocator` GPS capture with Haversine distance/geofence calculation and graceful fallback.
  - Arrival Check-In (`pending` → `in_progress`) and Departure Check-Out (`in_progress` → `completed`) with chronological timeline.
  - Interactive `flutter_map` (OpenStreetMap) displaying live worker pins and color-coded job site markers with tap-to-inspect bottom sheets.
- **Phase 4 — Voice Notes & Problem Reports**:
  - Cross-platform microphone recording (`record`) + playback (`audioplayers`) + Supabase Storage (`voice-messages` bucket) upload.
  - Job-scoped problem reporting and organization-wide issue resolution console.
- **Phase 5 — Offline-First Caching & Sync**:
  - `OfflineQueueService` (`SharedPreferences`) caches jobs locally and queues mutations while offline, with a live sync banner and one-tap sync flush.

## Connecting to Live Supabase (Optional — Demo Mode Works Immediately)
1. Create a Supabase project at <https://app.supabase.com>.
2. From `field_worker_app/`, link and push all 3 migrations:
   ```powershell
   npx supabase login
   npx supabase link --project-ref <YOUR-PROJECT-REF>
   npx supabase db push
   ```
3. Update `lib/src/utils/constants.dart` with your Project URL & Anon/Publishable key (or pass `--dart-define=SUPABASE_URL=... --dart-define=SUPABASE_ANON_KEY=...`).

## Running & Verifying
```powershell
flutter analyze
flutter test
flutter build web
flutter run -d chrome
```
