# Class Routine App

Routine-only Android app (no login). The app lives in `www/index.html`.

## Get the APK
1. Create a new GitHub repository and upload everything in this folder
   (including the hidden `.github` folder).
2. Open the **Actions** tab -> **Build APK** -> wait for the green tick (about 5 minutes).
3. Open the finished run -> **Artifacts** -> download **class-routine-apk** (a zip).
4. Unzip, copy `app-debug.apk` to your phone and install it
   (allow "Install unknown apps" when asked).

## Changing the routine
Edit the `seed()` function in `www/index.html` (subjects, rooms, period times),
commit, and GitHub builds a new APK automatically.
