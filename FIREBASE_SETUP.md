# Turn on account sync (one-time, about 5 minutes, free)

With this on, an account created on your laptop works on your phone: log in with the same email and password on any device. Data is stored in Google Firebase (free Spark plan).

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com and sign in with a Google account.
2. **Add project**, name it `pocketwise`, and skip Google Analytics.

## 2. Switch on email login
Build > **Authentication** > Get started > **Sign-in method** > **Email/Password** > Enable > Save.

## 3. Create the database
Build > **Firestore Database** > Create database > pick any region > start in **production mode**.
Then open the **Rules** tab, replace everything with this, and press **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /pocketwise/{uid} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```
This means each person can read and write only their own data.

## 4. Allow your GitHub Pages address
Authentication > **Settings** > **Authorized domains** > Add domain: `YOUR-USERNAME.github.io`

## 5. Paste the config into the app
1. Project settings (gear icon) > **Your apps** > press the `</>` web icon > register an app named `pocketwise`.
2. Copy the `firebaseConfig` values.
3. Open `index.html`, find `const FIREBASE_CONFIG={...}` near the top of the script, and fill in `apiKey`, `authDomain`, `projectId` and `appId`.
4. Commit the change. The web config is not a secret; the rules in step 3 are what protect the data.

## 6. Check it works
Sign up on your laptop, then open the GitHub Pages link on your phone and log in with the same email and password. The login screen should say "Your account syncs across all your devices".

## Notes
- Accounts made earlier on one device only: log in once on that device with the same password and the account is moved to the cloud automatically.
- Forgot password sends a reset link to the email address.
- The demo account stays on each device and is not synced.
- If the config is left empty the app still runs, but accounts stay on one device (backup and restore still work).
