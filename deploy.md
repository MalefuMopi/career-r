# Deploy Guide (copy & paste)

1. Install Firebase CLI and login:
```
npm install -g firebase-tools
firebase login
```

2. Set project:
```
firebase use movie-review-platform-72486
```

3. (Optional) Seed Firestore with Disney movies after deploying functions:
```
# After deploying functions, run:
firebase functions:call api.seed-movies --project movie-review-platform-72486
```

4. Deploy hosting and functions:
```
cd YOUR_REPO_ROOT
firebase deploy --only hosting,functions,firestore:rules --project movie-review-platform-72486
```

Notes:
- Ensure Authentication (Email/Password) and Firestore are enabled in Firebase Console.
- If you want to run locally, use Firebase Emulators.
