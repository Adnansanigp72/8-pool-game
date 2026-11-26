# 8 Pool — Android APK Build Guide (with Native Gmail Login)

### Step 1: Set your Web Client ID
1. Open **Firebase Console** → **Authentication** → **Sign-in method** → **Google** → **Web SDK configuration**.
2. Copy the **Web client ID** (looks like `123217120348-xxxx.apps.googleusercontent.com`).
3. Open `capacitor.config.json` and replace `123217120348-REPLACE_WITH_WEB_CLIENT_ID.apps.googleusercontent.com` with your copied **Web client ID**.

### Step 2: Upload to GitHub & Build APK
1. Upload all files from this ZIP (including `.github/`) to your GitHub repository.
2. Open the **Actions** tab — **Build 8 Pool Android APK** will build `app-debug.apk`.
3. In the build log under **Build Debug APK & Print Debug SHA-1**, copy the **SHA1** key.

### Step 3: Add Android App + SHA-1 in Firebase Console
1. Open **Firebase Console** → **Project Settings** → **Add app** → **Android**.
2. Package name: `com.techhub24x.eightpool`
3. Paste the **SHA-1** key from Step 2 and save.
4. Download `8-Pool-Android-APK` from GitHub Actions Artifacts and install `app-debug.apk` on your phone!
