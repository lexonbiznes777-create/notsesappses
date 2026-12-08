# Private Notes – Local Android Notes App

A simple, completely offline & private notes app for Android.

**Features**
- Create, edit and delete notes
- Everything stays on your device (no internet, no accounts)
- Export any note as a plain `.txt` file
- Import any existing `.txt` file

---

## How to get the APK (using GitHub – no Android Studio needed)

### 1. Create a free GitHub account
Go to https://github.com and sign up if you don’t have an account.

### 2. Create a new repository
1. Click the **+** → **New repository**
2. Name it something like `private-notes`
3. Leave it **Public** (easier) or Private
4. **Do not** check “Add a README”
5. Click **Create repository**

### 3. Upload this project
On the new repository page you will see instructions.

**Easiest way (using the website):**

1. Click **uploading an existing file**
2. Drag **all the files and folders** from this project into the browser window
   (or select them)
3. At the bottom write a commit message like `Initial commit`
4. Click **Commit changes**

**Important:** Make sure the folder structure is correct.  
The `.github` folder must be at the root of the repository.

### 4. Wait for the build
1. Go to the **Actions** tab of your repository
2. You will see a workflow called **Build APK** running
3. Wait 2–4 minutes until it turns green ✓

### 5. Download the APK
1. Click on the successful workflow run
2. Scroll down to **Artifacts**
3. Download **PrivateNotes-APK**
4. Unzip it → you will get the `.apk` file

### 6. Install on your phone
1. Transfer the `.apk` to your Android phone
2. Open it and allow “Install from unknown sources” if asked
3. Install and enjoy

---

## Manual trigger
You can also go to **Actions → Build APK → Run workflow** and start a new build anytime.

---

That’s it! You now have a fully private notes app.