# Cure Link

A Flutter app that connects patients with doctors: find a doctor, book a consultation at one of their clinics, chat with them, and receive a prescription. Firebase provides the backend: Authentication, Firestore and Storage.

## About the project

Cure Link was built as a graduation capstone in the DEPI (Digital Egypt Pioneers Initiative) program by three developers, between late October and early December 2025. The scope was one app for both sides of a consultation: a patient who can search for a doctor, book a slot, talk to them and read the prescription afterwards, and a doctor who gets a dashboard for the day's queue, their clinics, their patients and prescriptions.

It is a learning project, not a shipped product. The [Known limitations](#known-limitations) section says plainly what is finished and what is not, and [Project status](#project-status) says where it stopped.

This repository is my fork. The branch `ahmed-yasser` is my work on top of the team's `main`: 36 commits, 29 October to 8 December 2025, touching 70 files. Everything below describes the code on that branch.

## Team and credits

| Developer | Role | Area |
| --- | --- | --- |
| Ahmed Yasser Elsayed | Flutter developer | Authentication and role routing, doctor module, appointment data layer, project restructure |
| Abdelrahman Omar | Flutter developer | Onboarding, home screen, pharmacy module |
| Abdelrahman Magdy | Team lead | Architecture, chat, AI assistant |

The credit table follows the roles stated in the team's original README. The work split per file is visible in the git history of each branch.

## What I built

### Authentication and role-based routing

- `lib/shared/navigation/auth_redirector.dart` is the app's root widget. It listens to `FirebaseAuth.authStateChanges()`: signed out shows onboarding, signed in reads the user's role and sends them to the doctor dashboard or the patient navigation shell. It handles the loading and error states itself, and the error screen offers a sign-out.
- `lib/shared/services/user_role_service.dart` reads the role from a dedicated `user_roles/{uid}` document, then falls back to the `doctors`, `users`, `pharmacies` and `hospitals` documents so accounts created before the role document existed still resolve. `persistUserRole` writes the role with `SetOptions(merge: true)`.
- Registration lives in `LoginSiginCubits.registerWithFirebase`. It creates the Firebase Auth user, writes the profile to the collection that matches the chosen role (`doctors` with specialization, experience, about and price; `pharmacies`; `hospitals`; otherwise `users`), then persists the role document. If the Firestore write fails it deletes the Auth user instead of leaving a half-created account behind.
- Password reset is three screens under `lib/features/patient/screens/fogetPassword_screens/` (request a code, verify it, set a new password) with a reusable `widgets/verify_code_field.dart`.

The role check is client-side. Without Firestore rules, the `user_roles` document is only as trustworthy as the client that wrote it; see limitations.

### Doctor module

Eight files under `lib/features/doctor/`, plus `doctor_repository.dart` as the data layer.

- `doctor_dashboard_shell.dart` is the signed-in doctor's frame: a `GNav` bottom bar over four tabs, Overview, Chat, Patients and Profile.
- `doctor_overview_screen.dart` shows today's appointment count, today's revenue and the doctor's average rating from `DoctorRepository.fetchDashboardSummary`, plus the day's appointments with their status, and links into clinics, queue and prescriptions.
- `doctor_clinics_screen.dart` lists the doctor's clinics and adds new ones: name, address, working days (Sat to Fri) and start and end times, written to the `clinics` collection.
- `doctor_queue_screen.dart` is the live queue: today's appointments ordered by scheduled time, with Start and Complete buttons that move an appointment from `waiting` to `in-session` to `completed`.
- `doctor_patients_screen.dart` lists the doctor's patients with their latest visit, reason and visit count, read from the `patients` subcollection of the doctor document.
- `doctor_prescriptions_screen.dart` builds a prescription: pick a patient, add a diagnosis, notes and one or more medications, optionally send it to a pharmacy, and upload a licence file with `image_picker`. The licence goes to Firebase Storage under a per-doctor path and a `licenses/{doctorId}` document records the pending status and the file URLs.
- `doctor_chat_screen.dart` lists the doctor's active conversations and opens the shared message thread, so doctor and patient read the same `chats/{chatId}/messages` collection.
- `doctor_profile_screen.dart` shows the signed-in doctor's profile and signs out.

### Appointment data layer

`lib/shared/models/appointment_model.dart` and `lib/shared/services/appointment_service.dart`.

- `createAppointment` writes the same appointment document to three places: the `appointments` collection, the patient's `appointments` subcollection and the doctor's `appointments` subcollection. It then upserts the patient into the doctor's `patients` subcollection with last visit, last reason, preferred clinic and an incremented visit count.
- `updateAppointmentStatus` mirrors a status change to all three copies after reading the appointment to find the patient and doctor IDs.
- `patientAppointments` and `doctorAppointments` return ordered streams, which is what makes the patient list and the doctor queue live.
- `buildScheduledDateTime` turns the date and time labels chosen in the booking UI into a real `DateTime`.

The patient side of booking is `lib/features/patient/screens/appointment_screens/appointment_screens.dart`. It reads the doctor's clinics, lets the patient pick one, shows the consultation price with the admin fee, creates the appointment and opens a chat link so the conversation exists before the visit.

Three writes per appointment without a batch or transaction is a deliberate simplification, not an oversight I would defend; see limitations.

### Codebase restructure

The original layout was flat: `lib/screens`, `lib/services`, `lib/models`, `lib/widgets`, `lib/cubits`. My branch introduced a `features/` split for the modules I was working in (`features/doctor`, `features/patient`) and a `shared/` layer (`shared/models`, `shared/navigation`, `shared/services`) for the pieces both roles use, and moved the patient screens into it. Older modules (pharmacy, hospital, cart, favourites, FAQ, schedule) still live in the flat `lib/screens` tree; the restructure was not finished before the project ended, and I would rather say that than describe a migration that only half happened.

## The rest of the app, at team scope

These modules were built by my teammates. They are described here so the README covers the whole app, not as my work.

- **Onboarding and home.** Onboarding carousel, splash, and the patient home screen with top doctors, health articles, search and the bottom navigation shell.
- **Pharmacy.** Medicine browsing and details, a local cart (`CartService`, an in-memory singleton that resets when the app restarts), and a cart screen that totals the order. Checkout is a confirmation message, not an order.
- **Health articles.** `HealthArticleService` fetches health headlines and the article list and detail screens render them, with a favourites screen behind them.
- **Hospital module.** Hospital listing and details, and the doctors screen that leads into a doctor's profile.
- **Chat.** The shared message layer (`chats/{chatId}/messages`, `active_chats` pointers under each user, `MessageChatService`) and the patient chat screens. My branch reuses it for the doctor side and adjusts the AI service around it.
- **AI assistant.** `ChatAiService` calls Gemini with the conversation text and an optional image and returns the reply, shown in the AI chat screen with a typing indicator.

## Architecture

The app is a Flutter front end over Firebase, with no server of its own. Screen to repository to Firestore or Storage is the common path.

State management is mixed, and worth being straight about. `flutter_bloc` 9.1 with Cubits covers authentication, profile, favourites and top doctors (`lib/cubits/`). The doctor screens are `StatefulWidget`s that hold a `DoctorRepository` and bind `StreamBuilder`s straight to Firestore streams. That keeps the module small and readable, and it means the doctor side does not go through a Cubit; if the module were to grow, moving those streams behind cubits is the first refactor I would do.

Navigation is imperative `Navigator` pushes plus one role-aware root widget; there is no `go_router` and no deep links.

## Folder map

```
lib/
  main.dart                     Firebase init, MultiBlocProvider, AuthRedirector
  cubits/                       login_sigin_cubits, profile_cubits,
                                favorites_cubits, top_doctor_cubit
  features/
    doctor/
      screens/                  dashboard shell, overview, clinics, queue,
                                patients, prescriptions, chat, profile
      services/doctor_repository.dart
    patient/
      models/booking_data.dart
      screens/                  splash, onboarding, login, sign in,
                                forgot password (3), home, top doctors,
                                doctor details, appointment, chat,
                                chat details, AI chat, profile
  models/                       cart item, health article, hospital, medicine
  screens/                      pharmacy, cart, hospitals, health articles,
                                favourites, FAQ, schedule, doctor list
  services/                     appointment (legacy), cart, chat, chat_ai,
                                health articles, top doctors
  shared/
    models/                     appointment, doctor details, message,
                                user chat, user profile
    navigation/auth_redirector.dart
    services/                   appointment, user role, chat link,
                                message chat
  utils/                        colors, text, icons, images, animation,
                                validation
  widgets/                      25 shared widgets (buttons, cards, fields,
                                nav bar, message bubble, verify code field)
assets/                         animations, fonts, icons, images
android/  ios/  web/  test/
firebase.json
```

## Tech stack

| Area | Choice |
| --- | --- |
| Language and UI | Dart 3.8+, Flutter, Material |
| State | flutter_bloc 9.1.1 with Cubits |
| Backend | Firebase Auth 6.1.1, Cloud Firestore 6.0.3, Firebase Storage 13.0.3 |
| HTTP | dio 5.9.0 |
| AI assistant | Gemini API, `gemini-2.5-flash`, called over REST with dio |
| Health articles | NewsAPI top health headlines |
| Media | image_picker 1.2.0, flutter_svg 2.2.1, lottie 3.3.1 |
| Other | google_nav_bar 5.0.7, intl 0.20.2, url_launcher 6.3.2, smooth_page_indicator 1.2.1 |
| Lints | flutter_lints 5.0.0 |

`shared_preferences` 2.5.3 is declared in `pubspec.yaml` but never imported in `lib/`; nothing in the app is stored locally between launches.

## Firestore data model

| Path | Holds |
| --- | --- |
| `user_roles/{uid}` | `uid`, `role`, `updatedAt` |
| `users/{uid}` | `uid`, `name`, `email`, `role`, `imageUrl`, `createdAt` |
| `doctors/{uid}` | the above plus `specialization`, `experience`, `about`, `price`, `totalRating`, `numRatings`, `averageRating` |
| `pharmacies/{uid}`, `hospitals/{uid}` | profile documents for those roles |
| `clinics/{clinicId}` | `doctorId`, `name`, `address`, `workingDays[]`, `startTime`, `endTime`, `createdAt` |
| `appointments/{appointmentId}` | `appointmentId`, `doctorId`, `doctorName`, `doctorImage`, `doctorEmail`, `patientId`, `patientName`, `patientImage`, `patientEmail`, `painDescription`, `price`, `status`, `scheduledAt`, `createdAt`, `updatedAt`, optional `clinicId`, `clinicName`, optional embedded `prescription` |
| `users/{uid}/appointments/{appointmentId}` | copy of the same appointment |
| `doctors/{uid}/appointments/{appointmentId}` | copy of the same appointment |
| `doctors/{uid}/patients/{patientId}` | `patientId`, name, image, email, `lastVisit`, `lastReason`, `preferredClinic`, `totalVisits` |
| `patients/{patientId}/prescriptions/{id}` | `doctorId`, `diagnosis`, `notes`, `medications[]`, `createdAt` |
| `licenses/{doctorId}` | `status`, `files[]`, `updatedAt` |
| `pharmacy_notifications/{id}` | `pharmacyId`, `patientId`, `doctorId`, `message`, `status`, `createdAt` |
| `chats/{chatId}` and `chats/{chatId}/messages/{id}` | conversation and its messages |
| `users/{uid}/active_chats/{peerId}`, `doctors/{uid}/active_chats/{peerId}` | pointers to the conversations a side can see |

Appointment status values used by the UI: `waiting`, `in-session`, `completed`.

## How to run it

Requirements: Flutter on the stable channel with Dart 3.8.1 or newer (the `pubspec.yaml` constraint is `sdk: ^3.8.1`), an Android SDK for the Android target, and a Firebase project.

1. Clone the repository and check out this branch:

   ```
   git clone <your-fork-url>
   cd Cure_Link
   git checkout ahmed-yasser
   ```

2. Install packages:

   ```
   flutter pub get
   ```

3. Connect Firebase. `lib/firebase_options.dart` is gitignored, so it is not in the repository and the app will not compile without it. Either regenerate it against the team's Firebase project or create your own:

   ```
   dart pub global activate flutterfire_cli
   flutterfire configure
   ```

   `android/app/google-services.json` is committed for the team's project. If you point the app at your own Firebase project, `flutterfire configure` rewrites both this file and `firebase_options.dart`, and you need to recreate the collections listed above (or seed a few documents by hand) before anything shows up.

4. Enable in the Firebase console: Email/Password sign-in under Authentication, Firestore in production or test mode, and Storage. A doctor account needs a `doctors/{uid}` document and a `user_roles/{uid}` document with `role: doctor`, otherwise the redirector will send it to the patient side.

5. Run:

   ```
   flutter run
   ```

   For the AI chat and the health articles you also need your own Gemini and NewsAPI keys, passed as described in limitations.

## Build notes

- Android: `compileSdk` 35, `targetSdk` 35, Java 17, and `ndkVersion` pinned to 27.0.12077973 because the Firebase plugins require it. `minSdk` follows the Flutter default.
- The application ID is still the template's `com.example.cure_link` and the Android label is `CURE_LINK`. Rename both before publishing anywhere.
- Release builds are signed with the debug key (`signingConfig = signingConfigs.getByName("debug")`), which is fine for a demo and not for a store.
- iOS: the Runner target exists, but there is no `GoogleService-Info.plist` in the repository, so the iOS build needs a Firebase configuration of its own before it will run.
- A `web/` target is present. Firestore and Auth on web need the web app entries in `firebase_options.dart`, which `flutterfire configure` fills in.
- Lints are the `flutter_lints` defaults; there is no custom ruleset and no CI.

## Known limitations

Honest list. Some of these are scope, some are shortcuts I would fix first.

- **Payments are simulated.** The booking screen shows a consultation price, an admin fee and a total as display rows, and the pharmacy cart shows a total and a confirmation message. No payment provider is integrated and no money moves.
- **Pharmacy ordering is not implemented.** The cart is local, and the doctor's "send to pharmacy" action writes a `pharmacy_notifications` document that nothing consumes yet. There is no order lifecycle.
- **Google and Facebook sign-in are decorative.** `CustomLoginWithe` is a styled container with no tap handler, and the Google and Facebook icons are just assets. Only email and password authentication works.
- **No tests beyond the template.** `test/widget_test.dart` is the Flutter counter test that `flutter create` generates. It would fail if run, because the app has no counter. There are no unit, widget or integration tests for any feature.
- **No Firestore rules file in the repository.** There is no `firestore.rules` and no `firebase.json` rules section, so the security rules live only in the Firebase console, if anywhere. The role routing and every collection are therefore protected by whatever was configured outside version control. Any deployment needs rules written and committed first.
- **No push notifications.** There is no `firebase_messaging` dependency and no notification handling in code. In-app updates come from Firestore streams while the app is open.
- **Two API keys are committed in source.** The Gemini key sits in `lib/services/chat_ai_service.dart` and the NewsAPI key in `lib/services/health_article_services.dart`. Both should be treated as compromised: rotate them in the provider consoles, then read them at build time with `--dart-define` (or a config file that is gitignored) instead of string literals. `android/app/google-services.json` is committed as well and carries the Firebase project configuration; that is normal for a demo and still worth moving to a generated file for anything public.
- **Appointments are denormalised without transactions.** Each appointment is written to three documents in sequence, and status changes are mirrored after a read. A failed second write leaves the copies disagreeing. A `WriteBatch` or a Cloud Function trigger would be the fix.
- **Role resolution is client-side and forgiving.** `fetchUserRole` falls back across four collections and swallows Firestore errors, returning `patient` when it finds nothing. A doctor whose role document is missing silently lands on the patient side.
- **The doctor dashboard hides failures.** `fetchDashboardSummary` returns an empty summary when a query fails or times out, so the UI cannot tell "nothing today" from "the request failed".
- **No localisation.** All UI strings are English literals in the widgets. There is no `intl` message catalogue and no Arabic UI, despite the app being built for an Egyptian audience.
- **Mixed state management and a half-finished restructure**, as described in [Architecture](#architecture).

## Project status

Paused since 8 December 2025. On the `ahmed-yasser` branch the flow that works end to end is: register or sign in as a doctor or a patient, land on the right side of the app, a doctor adds a clinic, a patient books an appointment at that clinic, the appointment appears in the patient's list and in the doctor's live queue, the doctor moves it through the queue and writes a prescription, and the two sides can chat. The AI assistant answers through Gemini when a key is present. Pharmacy checkout, payments and social sign-in are stubs, and the repository has no tests and no committed security rules.

I would not call it production ready, and it was never meant to be. It is a working capstone that shows the auth and role model, a full doctor module and a real Firestore data layer, with the gaps listed above left visible on purpose.

## License

No license file is included. The code is shared as coursework; ask the team before reusing it.
