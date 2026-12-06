# Hummus & Friends – Warehouse (shared on all devices)

Installable web app. Data is shared live between all signed-in devices (Firebase), and the app keeps working offline and syncs when the internet is back.

## One-time setup (Firebase, free plan)
1. console.firebase.google.com -> Add project (name: my-stock, Google Analytics off).
2. Build -> Firestore Database -> Create database (region: europe-west3 Frankfurt), start in production mode.
3. Build -> Authentication -> Get started -> Email/Password -> Enable. Then Users -> Add user: add the email + password of each person who may use the app. Under Settings -> User actions, turn OFF "Enable create (sign-up)".
4. Firestore -> Rules: paste the content of `firestore.rules` (put the real emails in the list) -> Publish.
5. Project settings (gear) -> Your apps -> Web (</>) -> register app -> copy the `firebaseConfig` values into `firebase-config.js`.

## Publish with GitHub Pages
Upload all files to the repository root, then Settings -> Pages -> main / (root). Open the address on each phone and use Add to Home Screen.

Existing data: use "Save backup" in an old version, then "Restore from backup" in this one.
