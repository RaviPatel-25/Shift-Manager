# Elite Shift Rotation - APK project

Wraps `www/index.html` (your Firebase web app, unchanged) in an Android app with Capacitor.
GitHub builds the APK for you, so Android Studio is not needed.

## Folder structure

```
www/index.html                  your web app (unchanged)
assets/                         icon and splash images (5 PNG files, keep the names)
capacitor.config.json           app name and app ID
package.json                    Capacitor packages
.gitignore
.github/workflows/build-apk.yml builds the APK on GitHub
```

## Option A - from a PC (git)

1. Unzip this file into a folder.
2. Create an empty repository on github.com.
3. In the folder run:
   ```
   git init
   git add .
   git commit -m "first commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPO.git
   git push -u origin main
   ```

## Option B - phone only (no git)

1. On github.com create a repository (tick "Add a README").
2. Add file > Create new file. Name it `.github/workflows/build-apk.yml`
   (typing `/` makes the folders). Paste the contents of `build-apk.yml`. Commit.
3. Add file > Upload files. Upload this zip as it is. Commit.
   The workflow unpacks the zip into the repo and builds the APK.

## Get the APK

- Open the repo > Releases. The newest release has `Elite-Shift-Rotation.apk`.
  That page link is what you share.
- Or open the Actions tab > latest run > Artifacts.

Build time is about 5 to 8 minutes.

## Install

Open the APK on the phone and allow "Install unknown apps" when asked.
Each build is signed with a new debug key, so uninstall the old app before installing a new build.

## Notes

- The app needs internet: it loads Firebase from Google's servers.
- Change the app name or ID in `capacitor.config.json`.
- Replace the 5 PNG files in `assets/` to change the icon and splash (same names and sizes).
