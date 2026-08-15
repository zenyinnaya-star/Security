# Security Recommendation: Store Sensitive Data via Keystore-Backed Secure Storage

Selected from the [Android App Security Checklist](https://github.com/muellerberndt/android_app_security_checklist):
"The Keystore is used to store sensitive data, such as user credentials or cryptographic keys."

## Recommendation
Zentor should stop writing sensitive data — user credentials, session tokens, and any stored location history — into the app's plain SQLite database. Right now `expo-sqlite` has no encryption layer, so anything written there sits in plaintext on disk. Sensitive fields should instead go through `expo-secure-store`, which stores values in the Android Keystore (and iOS Keychain), and `expo-sqlite` should be limited to data that isn't sensitive on its own, like cached event listings.

## Why This One
A lot of the checklist items don't really apply to Zentor — there's no biometric login, no password policy to enforce, nothing like that. But this one lines up almost exactly with what the app actually does: it uses `expo-sqlite` for local storage and `expo-location` to grab the user's coordinates. That's precisely the kind of data this checklist item is warning about.

## Who This Helps
Mainly the end-user — their location history and account info stay protected even if their phone is lost, rooted, or backed up somewhere insecure. It also protects the dev team: if this ever went to the Play Store, unencrypted storage of location data is the kind of thing that can get flagged during app review or come back as a liability issue later.

## Where It Applies
Two spots in the codebase specifically: wherever the app persists login/auth state after a user signs in, and wherever `expo-location` results get written to the local database (e.g. any "nearby events" or location-history feature). Anywhere the app calls `expo-sqlite` to save either of those should be reviewed and swapped to go through `expo-secure-store` instead.

## When
Before any release build — ideally before location data is written to disk at all. Once unencrypted data has already been collected, retrofitting encryption after the fact is more work and there's still a window where earlier data was exposed.

## Why the Project Needs It
Zentor currently stores location and user data locally through SQLite with no encryption in place. Anyone with file access to the device, or access to an unencrypted device backup, could open that database and read a user's movement history and account details directly.

## How It'd Be Applied
Move sensitive fields from `expo-sqlite` to `expo-secure-store`, which wraps Android Keystore / iOS Keychain and works with a simple `setItemAsync` / `getItemAsync` API. Alternatively, encrypt just the sensitive columns before they're written to SQLite using a key pulled from the Keystore, leaving the rest of the schema untouched.

## Feasibility
High. `expo-secure-store` is already part of the Expo ecosystem — no native linking or extra setup required — and the API is small enough to swap in without restructuring the existing SQLite schema. It's a targeted change to a couple of write paths, not a rewrite.
