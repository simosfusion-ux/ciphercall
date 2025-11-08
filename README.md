# CipherCall — Default Dialer (Kotlin, API 26+)

This repository contains a minimal Android dialer app written in Kotlin that can be registered as the default dialer on Android API 26+ (Oreo and above).

What it includes
- A MainActivity with a basic dialpad (simple EditText + call button).
- Request to become system default dialer (supports RoleManager for API 29+ and TelecomManager change-default for API 26-28).
- Basic ConnectionService to create outgoing connections via the Telecom framework.
- InCallService placeholder to show call lifecycle events.
- Required AndroidManifest entries and permissions.

How to test
1. Build and install on a real device (emulators may have limited telephony capabilities).
2. Open the app, tap "Make Default Dialer" (or allow Role request) to make the app the default dialer.
3. Enter a phone number and tap Call. Accept required runtime permissions.
4. The app uses TelecomManager.placeCall to place the outgoing call; the ConnectionService will create and manage the connection.

Notes
- This is a minimal example to demonstrate the plumbing required to be selectable as the default dialer. Production dialers need robust permission handling, UI, call state management, audio routing, and privacy handling, and more.
- MODIFY_PHONE_STATE and privileged telephony permissions are not used here (they're only available to platform apps).