# Orbit Gunship for Android

GitHub turns this folder into an Android app (an APK) for you. Nothing to install.

## Upload (works from a phone or a computer)

1. Make a new repository on github.com.
2. Choose Add file > Upload files, and upload these six files (no folders needed):
   index.html, package.json, capacitor.config.json, icon-only.png, icon-foreground.png, icon-background.png
3. Choose Add file > Create new file. In the name box type exactly:  .github/workflows/build-apk.yml
   (typing the slashes makes the folders). Paste in the whole text of build-apk.workflow.txt, then Commit.
   If you are on a computer, you can instead drag the whole unzipped folder in, including the .github folder.

## Build

4. Open the Actions tab, choose "Build Android APK" and press Run workflow. It takes about 5 to 10 minutes.
5. When the run is green, open it and download `orbit-gunship-apk` from Artifacts (a zip holding app-debug.apk).
6. Copy app-debug.apk to the phone and open it. Allow installs from this source when Android asks.

## Good to know

- This is game version 48. It has five maps (Forest, Desert, Snow, Ruins, Night Ocean) plus Zombie mode, and your own gun sounds are inside index.html.
- It is a debug build: fine for your own phone, not for the Play Store (that needs a release key).
- Fonts load from Google Fonts, so open the game online once. Offline it uses plain system fonts.
- Saves and best scores stay inside the app on the phone. They do not sync to an account.
- Tilt (Gyro) steering needs the phone's motion sensor. If Android does not pass it to the app, the game says so and stays on Touch.
- To change the game later, upload a new index.html with the same name. A new build starts by itself.
