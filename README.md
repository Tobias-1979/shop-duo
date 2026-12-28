# Shop Duo

A small web app for two people who run a shop together. Both see the same income and expenses, on iPhone and Android.
English and Thai, amounts in Thai baht.

- Changes appear on the other phone within seconds. Without internet, entries are stored on the phone and sent later.
- Every entry shows who made it.
- Reads receipts (Thai and English) with the camera. The recognition runs on the device; photos are not uploaded.
- Optional exact scan for long or faint receipts: the marked part of the photo is sent to Google Gemini.
- CSV export and import, same format as the Shop Ledger app.

The app needs an account. Accounts are only given out by the owner; there is no registration.
Entries are stored in Google Firebase and protected by access rules.

## Put it on the home screen

### iPhone (Safari)

1. Open the page in **Safari**.
2. Tap **•••**, then **Share** (or the Share button).
3. Tap **View More** if needed, then **Add to Home Screen**.
4. Leave **Open as Web App** switched on and tap **Add**.
5. Open the app with the new icon and sign in there.

### Android (Chrome)

1. Open the page in **Chrome**.
2. Tap **Install app** and confirm. If the button is not there: tap **⋮**, then **Add to Home screen** (or **Install app**).
3. Open the app and sign in.

## Licences

Uses Tesseract.js, Tesseract language data and the Firebase JavaScript SDK (Apache License 2.0),
see [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt).
