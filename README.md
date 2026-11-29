# REHOO LIVE — Android starter

This is the first Flutter UI milestone for REHOO LIVE. It includes:
- Phone sign-in screen (OTP is a placeholder; no SMS is sent)
- Home, Live, Wallet and Profile navigation
- The confirmed PKR coin package prices
- Black and premium-blue theme

## Run
1. Install Flutter SDK and Android Studio.
2. In this folder run `flutter pub get`.
3. Run `flutter run` with an Android device or emulator connected.

## Important
This is **not** the finished production app. It has no backend, real accounts, live video, chat, payment gateway, payouts, moderation or admin panel. Wallet values and hosts are sample UI only. Do not accept real payments or collect sensitive user data with this starter.

## Next production milestones
1. Backend/API, database, authentication and OTP provider.
2. Admin web panel with role-based access and audit logs.
3. Live video/chat provider integration.
4. Payment and payout provider integrations, legal and store-policy review.
5. Device testing, security review and store release.


## Android test APK build

This project now includes a GitHub Actions workflow at
`.github/workflows/build-apk.yml`.

To build a test APK:
1. Upload this project folder to a new GitHub repository.
2. Open the repository's **Actions** tab.
3. Select **Build REHOO LIVE Android APK**.
4. Press **Run workflow** and wait for the run to finish.
5. Open the completed run and download the artifact named
   `rehoo-live-android-test-apk`.
6. Extract the artifact on your Android phone and install `app-debug.apk`.
   Android may ask you to allow installation from that source.

This produces a DEBUG test APK, not a Play Store release build.
The current app is still a UI prototype: OTP, real live video, chat,
payments, withdrawals, backend and admin panel are not connected yet.
