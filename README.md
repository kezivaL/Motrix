# Motrix

A Flutter app that diagnoses electric motor faults. You tick the symptoms you notice, set how sure you are about each one, and the app ranks the likely faults with a confidence score.

## What it does

- Symptom checklist, 30 symptoms in four groups: engine, electrical, brakes and transmission
- Certainty Factor engine: each symptom carries a user confidence and an expert weight, the two are multiplied and combined rule by rule as `cf1 + cf2 × (1 − cf1)`, and every matching fault comes back ranked by score
- Each result shows the fault, its description, the recommended fix and a percentage
- Fault library with repair advice, and a diagnosis history you can reopen
- A4 PDF report of a diagnosis, printed or shared through the system share sheet
- Admin dashboard to add, edit and delete symptoms, faults and rules

## Data

Master data lives in Supabase (`gejala`, `kerusakan`, `rules`, `riwayat_diagnosa`) and is cached on the device with `shared_preferences`, so the app still diagnoses offline and writes back when the connection returns. The seed data set is 15 faults and 15 rules.

## Stack

Flutter 3 / Dart 3, `supabase_flutter`, `shared_preferences`, `pdf` + `printing`, `flutter_launcher_icons`. The usual Flutter targets are present: Android, iOS, web, Linux, macOS and Windows.

## Run it

1. `flutter pub get`
2. `flutter run` (or `flutter run -d chrome` for the web build)

The Supabase project URL and anon key are set in `lib/main.dart`. If you point it at your own project, create the four tables above with the same column names the models expect, in `lib/models/`.

## Notes

- The admin login in `lib/pages/auth/login_page.dart` is a hard-coded placeholder, not real authentication.
- The Supabase anon key is committed in `lib/main.dart`. That key is meant to be public, so make sure Row Level Security is switched on for the four tables, otherwise anyone can read and write them.
