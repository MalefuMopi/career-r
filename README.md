# Movie Review Platform - Fixed
This repository was fixed to correct a few issues so it builds with Vite + React and Firebase Functions.

### Fixes applied
- Renamed `App.jxs` -> `App.jsx`
- Fixed JSX rendering syntax in `main.jsx`
- Corrected import path in `Browse.jsx`
- Ensured `client/package.json` has build/start scripts

### How to run locally
1. Install dependencies:
   - `cd client && npm install`
   - `cd ../functions && npm install`
2. Start dev server:
   - `cd client && npm run dev`
3. To run functions locally, install Firebase CLI and run emulators:
   - `firebase emulators:start --only functions,hosting,firestore`

### How to deploy to Firebase Hosting + Functions
1. Create Firebase project and enable Firestore & Authentication.
2. In repo root run:
   - `firebase init` (choose Hosting + Functions)
   - `firebase deploy --only hosting,functions,firestore:rules`
