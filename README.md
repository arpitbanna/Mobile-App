# Mobile-App

A cross-platform **React Native / Expo** real-time one-on-one chat application powered by **Expo Router** and **Firebase** (Authentication, Cloud Firestore, and Cloud Storage), with local persistence, media sharing, and smart incoming-message notifications.

---

## Features

- **Authentication & Persistent Sessions**
  - Email/password sign-up and login with inline validation and friendly Firebase Auth error handling (`app/(auth)/login.js`, `app/(auth)/signup.js`).
  - Automatic session persistence on native via `AsyncStorage` (`initializeAuth` + `getReactNativePersistence` in `lib/firebase.js`) and auth-guarded routing in `app/_layout.js`.
- **Users Directory & Search**
  - Real-time Firestore listener on `users` excluding the signed-in user, with instant filtering by display name or email (`app/(tabs)/users.js`).
- **Real-Time 1:1 Messaging**
  - Deterministic peer-scoped conversations (`[uidA, uidB].sort().join('_')`) ordered by `createdAt` (`app/chat/[chatId].js`).
  - Optimistic UI with message lifecycle status (`Sending...`, `Sent`, and `Failed · Tap to retry`) using client-generated IDs (`clientId`) to prevent duplicates when Firestore syncs.
- **Camera & Photo Library Sharing**
  - Permission-aware camera capture and gallery picking (`expo-image-picker`), with "Open Settings" fallback when permissions are permanently denied.
  - Photo preview modal with optional caption before uploading to Firebase Storage (`chats/{chatId}/{clientId}.jpg`).
- **Offline & Restart Convenience**
  - Per-chat unsent message drafts saved and restored via `AsyncStorage` (`lib/storage.js`).
  - **Resume Last Chat** card on the Home tab (`app/(tabs)/index.js`) to jump straight back into your most recent conversation.
- **Smart Local Notifications & Deep Linking**
  - Listens to user chats in `NotificationBridge` (`app/_layout.js`) and triggers local notifications via `expo-notifications` (`lib/notifications.js`) with an Android `messages` channel.
  - Suppresses notifications while the app is foregrounded (`AppState === 'active'`) on that specific `activeChatId` (`lib/appStateContext.js`), and deep-links straight into `/chat/[chatId]` when a notification is tapped.
- **Scoped Security Rules**
  - `firestore.rules` and `storage.rules` restrict chat documents, message subcollections, and uploaded media strictly to the two UIDs in `chatId.split('_')`.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Framework | [Expo](https://expo.dev/) SDK 58 (`expo ~58.1.0`) & React Native `0.88.1` (`react 19.3.0`) |
| Navigation | [Expo Router](https://docs.expo.dev/router/introduction/) (`expo-router ~58.0.33`) |
| Backend & Auth | Firebase (`firebase ^13.4.0`: Auth, Cloud Firestore, Cloud Storage) |
| Local Persistence | `@react-native-async-storage/async-storage` (`2.2.0`) |
| Media & Notifications | `expo-image-picker` (`~58.0.10`), `expo-notifications` (`~58.1.10`) |
| Cloud Builds | [EAS Build](https://docs.expo.dev/eas/) (`eas.json`) |

---

## Project Structure

```text
.
├── app/
│   ├── _layout.js            # Root Stack, auth redirect guard, and NotificationBridge
│   ├── (auth)/
│   │   ├── _layout.js        # Auth stack navigator
│   │   ├── login.js          # Email/password login screen
│   │   └── signup.js         # Account creation + users/{uid} profile creation
│   ├── (tabs)/
│   │   ├── _layout.js        # Bottom tabs (Home, Users)
│   │   ├── index.js          # Home tab (profile summary, Resume Last Chat, Log Out)
│   │   └── users.js          # Real-time user directory with name/email search
│   └── chat/
│       └── [chatId].js       # Real-time 1:1 chat, drafts, retries, and media modal
├── lib/
│   ├── appStateContext.js    # Foreground/background AppState & activeChatId context
│   ├── firebase.js           # Firebase App, Auth, Firestore, and Storage setup
│   ├── notifications.js      # Notification handler, Android channel, and scheduling
│   └── storage.js            # AsyncStorage helpers for drafts and last opened chat
├── assets/                   # App icons, splash icon, adaptive icons, and favicon
├── app.json                  # Expo app configuration, Android package, and plugins
├── eas.json                  # EAS Build profiles (development, preview, production APK)
├── firebase.json             # Firebase Auth, Firestore rules, and Storage rules config
├── firestore.rules           # Cloud Firestore security rules
├── storage.rules             # Firebase Storage security rules
├── .env.example              # Required EXPO_PUBLIC_FIREBASE_* environment variables
└── package.json
```

---

## Data Model & Security Rules

### Firestore Collections
- `users/{userId}`
  - `{ name: string, email: string }`
  - Readable by any authenticated user; writable only when `request.auth.uid == userId`.
- `chats/{chatId}` (`chatId` = sorted `<uid1>_<uid2>`)
  - `{ members: string[], lastMessage: string, lastSenderId: string, updatedAt: Timestamp }`
  - Readable/writable only if `request.auth.uid in chatId.split('_')` (and present in `members` on writes).
- `chats/{chatId}/messages/{messageId}`
  - `{ text: string, senderId: string, clientId: string, createdAt: Timestamp, imageUrl?: string }`
  - Readable by chat members; creatable/updatable only when `senderId == request.auth.uid`.

### Firebase Storage
- `chats/{chatId}/{clientId}.jpg`
  - Read/write allowed only when `request.auth != null && request.auth.uid in chatId.split('_')`.

---

## Getting Started

### 1. Prerequisites
- **Node.js** `>= 20`
- A **Firebase project** with:
  - **Authentication** (Email/Password provider enabled)
  - **Cloud Firestore** (`(default)` database)
  - **Firebase Storage** (bucket initialized)

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and populate your Firebase Web App credentials:

```bash
cp .env.example .env
```

```env
EXPO_PUBLIC_FIREBASE_API_KEY=
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=
EXPO_PUBLIC_FIREBASE_PROJECT_ID=
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=
EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=
EXPO_PUBLIC_FIREBASE_APP_ID=
```

### 4. Deploy Firebase Configuration & Rules

```bash
npx -y firebase-tools@latest login
npx -y firebase-tools@latest use <your-firebase-project-id>
npx -y firebase-tools@latest deploy --only auth,firestore:rules,storage
```

> **Note:** If Firebase Storage has not been initialized on your project yet, open the Firebase Console **Storage** tab and click **Get Started** before deploying `storage` rules.

### 5. Run the App

```bash
npx expo start
```

Press `i` for iOS Simulator, `a` for Android Emulator, or scan the QR code with a development build / Expo Go (note: full push/notification and native module support is best tested in a development or production build).

---

## Building a Production Android APK

This project is preconfigured in `app.json` (`android.package`: `com.arpitbanna.mobileapp`) and `eas.json` (`build.production.android.buildType`: `"apk"`) to generate a release-signed **Android `.apk`** via EAS Build.

### 1. Log in & Link Project to EAS

```bash
npx eas-cli@latest login
npx eas-cli@latest init
```

### 2. Add Production Environment Variables to EAS

Because `.env` is excluded by `.gitignore`, set your `EXPO_PUBLIC_FIREBASE_*` variables in the EAS `production` environment so they are bundled into the APK:

```bash
npx eas-cli@latest env:set --environment production --name EXPO_PUBLIC_FIREBASE_API_KEY --value "<value>"
npx eas-cli@latest env:set --environment production --name EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN --value "<value>"
npx eas-cli@latest env:set --environment production --name EXPO_PUBLIC_FIREBASE_PROJECT_ID --value "<value>"
npx eas-cli@latest env:set --environment production --name EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET --value "<value>"
npx eas-cli@latest env:set --environment production --name EXPO_PUBLIC_FIREBASE_MESSAGING_SENDER_ID --value "<value>"
npx eas-cli@latest env:set --environment production --name EXPO_PUBLIC_FIREBASE_APP_ID --value "<value>"
```

### 3. Build the Production APK

```bash
npx eas-cli@latest build --platform android --profile production
```

Once the cloud build finishes, EAS provides a direct download link and QR code for the signed production `.apk`.

---

## Verification Commands

```bash
npx --yes expo-doctor
npx expo config --type public
npx expo export --platform android
```

---

## License

MIT — see [LICENSE](./LICENSE).
