# Genshin Event — Event Registration & Attendance System

Version 2.0.0 • Python + Kivy + SQLite + Supabase

## Upload to the repository root

- `main.py`
- `Main(2).py`
- `supabase_schema.sql`
- `SETUP.txt`
- `buildozer.spec`
- `assets/` (all image assets)
- `.github/workflows/build-apk.yml`

## Build the Android APK

Push to `main`, or open **Actions → Build Android APK → Run workflow**.
After the workflow succeeds, download the `genshin-event-debug-apk` artifact.

Read `SETUP.txt` before configuring Supabase. Never commit service-role keys
or OAuth client secrets.
