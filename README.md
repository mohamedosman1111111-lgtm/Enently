# Evently — Event Management App

A Flutter event-management app backed by Firebase, with a real-time event feed,
category filtering, favourites, owner-only editing, and full English/Arabic
support with RTL.

![Evently](link-to-your-gif-or-screenshot)

## Features
- Email/password and Google Sign-In authentication
- Real-time event feed backed by Cloud Firestore Streams
- Category filtering
- Favourites with atomic Firestore writes
- Create / edit / delete restricted to the event owner (Firestore security rules)
- Full EN/AR localization with RTL layout switching
- Persistent dark / light theming
- First-run onboarding flow
- Native splash screen

## Tech
`Flutter` · `Dart` · `Firebase Auth` · `Cloud Firestore` · `Provider` · `easy_localization`

## Architecture
