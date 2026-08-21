# How to get the APK from GitHub (no Android Studio)

## One-time setup

### 1) Create a GitHub account
Go to https://github.com and sign up if you do not have an account.

### 2) Create a new repository
1. Click **New repository**
2. Name example: `pump-selector`
3. Private or Public — both work
4. Do **not** add README if you will upload our files as the first commit (or add README — either is fine)
5. Click **Create repository**

### 3) Upload the project
**Easiest (from the website):**
1. Open the new repo
2. Click **uploading an existing file**
3. Drag the **contents** of `pump-selector-app` (the folder that contains `android`, `www`, `.github`)
4. Commit

**Or with Git on a PC:**
```bash
cd pump-selector-app
git init
git add .
git commit -m "Initial Pump Selector app"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/pump-selector.git
git push -u origin main
```
Replace `YOUR_USERNAME` and repo name with yours.

### 4) Run the build
1. Open the repo on GitHub
2. Click the **Actions** tab
3. If asked, enable workflows
4. Select **Build APK** on the left
5. Click **Run workflow** → **Run workflow**
6. Wait 3–8 minutes until the job is green

### 5) Download the APK
1. Open the completed workflow run
2. Scroll to **Artifacts**
3. Download **Pump-Selector-APK**
4. Unzip if needed — inside you get `app-debug.apk`
5. Copy to your phone and install (allow install from unknown sources if asked)

## Next times
Any push to `main` rebuilds the APK automatically.  
Or use **Actions → Build APK → Run workflow** anytime.

## Phone install tips
- Android may say "blocked for security" — open **Settings → allow this source**
- App name on the phone: **Pump Selector**
- Works offline after install
