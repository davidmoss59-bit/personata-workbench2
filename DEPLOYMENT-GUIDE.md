# Personata Studio — Firebase Deployment Guide

## What You're Deploying

| Component | Purpose |
|-----------|---------|
| **Firebase Hosting** | Serves the app at `personata-dc0c2.web.app` |
| **Firebase Auth** | Email/password login — you create accounts manually |
| **Firestore Database** | Cloud storage for all projects — shared across all directors |
| **Offline Support** | Firestore persistence + localStorage fallback |

## Files in This Package

```
firebase-deploy/
├── .firebaserc          ← Links to your project (personata-dc0c2)
├── firebase.json        ← Hosting configuration
├── firestore.rules      ← Database security rules
└── public/
    └── index.html       ← Your full app (modified for Firebase)
```

---

## STEP 1 — Get Your Firebase Web Config

Before deploying, you need to grab your Firebase config values and paste them into the code.

1. Go to **Firebase Console** → [https://console.firebase.google.com](https://console.firebase.google.com)
2. Select your **Personata** project
3. Click the **gear icon** (⚙️) → **Project settings**
4. Scroll down to **"Your apps"** → click on **Personata Apps** (the web app)
5. You'll see a code block like this:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",          // ← THIS IS YOUR FIREBASE WEB API KEY
  authDomain: "personata-dc0c2.firebaseapp.com",
  projectId: "personata-dc0c2",
  storageBucket: "personata-dc0c2.firebasestorage.app",
  messagingSenderId: "168901064411",
  appId: "1:168901064411:web:54d6db242e1effbd667efe"
};
```

6. Open `public/index.html` in a text editor
7. Search for `var firebaseConfig =` (around line 5600)
8. Replace the values with YOUR actual values from the Firebase Console

**IMPORTANT:** The `apiKey` in Firebase config is NOT the same as your Google AI (Gemini) API key. The Firebase Web API key is safe to include in frontend code — it only identifies your project and is protected by security rules.

---

## STEP 2 — Enable Firebase Services

### Enable Authentication

1. In Firebase Console → **Authentication** (left sidebar)
2. Click **Get started**
3. Under **Sign-in method** tab → click **Email/Password**
4. Toggle **Enable** → click **Save**

### Enable Firestore Database

1. In Firebase Console → **Firestore Database** (left sidebar)
2. Click **Create database**
3. Choose **Start in production mode** (we'll deploy rules next)
4. Select a location (choose **nam5 (us-central)** for best US performance)
5. Click **Enable**

---

## STEP 3 — Create User Accounts

Since you chose admin-managed accounts:

1. In Firebase Console → **Authentication** → **Users** tab
2. Click **Add user**
3. Enter the person's email and a temporary password
4. Click **Add user**
5. Tell the person their email + temporary password
6. Repeat for each creative director

**Example accounts to create:**
- `david@personatastudios.com` (you)
- `steve@personatastudios.com` (Steve Gold)
- Additional directors as needed

Note: Users can change their password later via Firebase's password reset flow, or you can add a "Change Password" button in a future update.

---

## STEP 4 — Install Firebase CLI & Deploy

### Install the Firebase CLI

Open a terminal (Command Prompt on Windows, Terminal on Mac):

```bash
npm install -g firebase-tools
```

If you don't have Node.js/npm installed, download it from [https://nodejs.org](https://nodejs.org) (LTS version).

### Login to Firebase

```bash
firebase login
```

This opens a browser window — sign in with the Google account that owns the Firebase project.

### Navigate to the Deploy Folder

```bash
cd path/to/firebase-deploy
```

Replace `path/to/firebase-deploy` with wherever you saved the files I'm giving you.

### Deploy Firestore Rules

```bash
firebase deploy --only firestore:rules
```

This uploads the security rules that ensure only signed-in users can access data.

### Deploy the Website

```bash
firebase deploy --only hosting
```

You should see output like:
```
✔  Deploy complete!

Hosting URL: https://personata-dc0c2.web.app
```

**That's your live URL.** Share it with your team.

---

## STEP 5 — First Login & API Key Setup

1. Go to `https://personata-dc0c2.web.app`
2. Sign in with the account you created in Step 3
3. Accept the Originality Commitment splash screen
4. Choose **Song Builder** → go to **Admin** tab
5. Enter the admin password (`personata`)
6. Go to **Settings** → enter your AI API keys:
   - Claude (Anthropic) key
   - OpenAI (GPT-4) key
   - Google (Gemini) key
   - xAI (Grok) key if you have one
7. Click **Save API Settings**

**Each user saves their own API keys** — they're stored in their personal Firestore document, not shared. If you want everyone to use the same keys, have each person enter the same keys in their admin settings.

---

## STEP 6 — Migrate Existing Projects (Optional)

If you have existing projects saved in your local browser:

1. Open your **old** local `index.html` file in a browser
2. Go to **Admin** → unlock with password
3. Go to **Data** tab → click **Export All (JSON)**
4. Save the JSON file
5. Open the **new** Firebase version at `https://personata-dc0c2.web.app`
6. Go to **Admin** → **Data** tab → click **Import**
7. Select the JSON file you exported

Projects will be imported into Firestore and visible to all team members.

---

## How It Works Now

### What Changed

| Before (Local File) | After (Firebase) |
|---------------------|------------------|
| Open `index.html` from desktop | Go to `personata-dc0c2.web.app` |
| Data in browser's localStorage only | Data in Firestore cloud + localStorage backup |
| API keys hardcoded in source code | API keys stored per-user in Firestore |
| No login required | Email/password login required |
| Projects visible only on one computer | Projects shared across all directors |
| No collaboration | Everyone sees all projects |

### What Stayed the Same

Everything else. The entire Song Builder, Piracy Checker, Quality Checker, and Beep Processor work exactly the same way. All the AI integrations, the 10-step workflow, Opus multi-song support, export/import — all unchanged.

### Offline Support

The app works offline thanks to Firestore's built-in persistence. If your internet drops:
- You can still view and edit projects (cached locally)
- Changes sync automatically when connectivity returns
- A "Back online!" toast appears when sync resumes

---

## Custom Domain (Optional, Future)

Want to use `studio.personatastudios.com` instead of `personata-dc0c2.web.app`?

1. Firebase Console → **Hosting** → **Add custom domain**
2. Enter `studio.personatastudios.com`
3. Follow the DNS verification steps (add TXT and A records)
4. Wait for SSL certificate provisioning (~24 hours)

---

## Future Upgrade: Cloud Functions (Blaze Plan)

When you're ready to upgrade to the Blaze (pay-as-you-go) plan, I can add:

- **Server-side API proxy** — API keys stored as environment variables on Firebase servers, never touching the browser
- **Role-based access** — admin vs. director permissions
- **Email notifications** — when projects change status
- **Usage tracking** — log API calls per user

The Blaze plan is free up to generous quotas (50K Firestore reads/day, 125K Cloud Function invocations/month). You only pay if you exceed those limits.

---

## Troubleshooting

**"Permission denied" when loading projects**
→ Make sure you deployed Firestore rules: `firebase deploy --only firestore:rules`

**"No projects found" after migration**
→ Projects need to be imported via the JSON export/import. The Firebase version starts with a fresh Firestore database.

**API keys not working**
→ Each user must enter their own API keys in Admin → Settings. Keys are per-user, not shared.

**Can't sign in**
→ Verify the account was created in Firebase Console → Authentication → Users

**Deploy fails with "not authorized"**
→ Run `firebase login` again and make sure you're using the correct Google account
