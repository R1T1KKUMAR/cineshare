# CineShare

Ad-free movie link sharing with **role-based access**:

- **Admin** (you, by email): sign in with Google → share, edit, and delete movie links.
- **User** (anyone who signs in with Google): watch/copy links only — no write access.
- **Not signed in**: can browse titles but cannot watch.

## No code edits needed

Manage your library entirely through the UI once signed in as admin:
- **Share a movie** → add a title, genre, year, poster, note, and one or more download links with qualities (720p, 1080p, 2160p)
- **Edit** on a card → fix any field, add/remove quality links
- **Delete** on a card → remove a movie
- **Download** on a card → choose a quality (720p/1080p/2160p) and download directly
- **Copy** → copy a link to clipboard

Each movie can have up to 3 quality links. Data lives in **Firestore**, so it persists across devices.

## One-time setup (you do this once)

### 1. Firebase project
Create a free project at https://console.firebase.google.com (Spark plan). Add a **Web app** and copy its config object.

### 2. Paste config into `index.html`
Open `index.html` and fill the `firebaseConfig` block near the top of the `<script>`:

```js
const firebaseConfig = {
  apiKey: "…",
  authDomain: "…",
  projectId: "…",
  storageBucket: "…",
  messagingSenderId: "…",
  appId: "…"
};
```

### 3. Set the admin email(s)
In the same script block, edit `ADMIN_EMAILS`:

```js
const ADMIN_EMAILS = ['you@gmail.com']; // only these get add/edit/delete
```
Everyone else who signs in with Google is a **read-only user**.

### 4. Firestore rules
In the Firebase console → Firestore Database → Rules, set:

```js
service cloud.firestore {
  match /databases/{database}/documents {
    match /movies/{doc} {
      allow read: if true;
      allow create, update, delete: if request.auth != null;
    }
  }
}
```
(Admins are enforced in-app by email; you can tighten rules further by storing a `role` field on users.)

### 5. Enable Google sign-in
Firebase console → Authentication → Sign-in method → **Google** → Enable.

## Deploy

Static HTML — drop `index.html` on any static host (GitHub Pages, Netlify, Vercel, etc.). Firebase config is public by design (it's client-side), so it's safe to commit.

Live: https://R1T1KKUMAR.github.io/cineshare/
