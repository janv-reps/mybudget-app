MY BUDGET - ANDROID APK

OPTION A: build in the cloud (no Android Studio needed)
1. Create a free GitHub account and a new empty repository.
2. Upload everything in this folder (including the .github folder).
3. Open the Actions tab > "Build APK" > Run workflow.
4. When it finishes (about 5 minutes), open the run and download
   the "MyBudget-apk" artifact. Unzip it to get app-debug.apk.
5. Copy the APK to your phone, tap it, and allow
   "Install unknown apps" when asked.

OPTION B: build on your computer
Needs Node 20+, Java 21, and Android Studio (for the Android SDK).
  npm install
  npx cap add android
  npx cap sync android
  cd android && ./gradlew assembleDebug
APK: android/app/build/outputs/apk/debug/app-debug.apk

TO CHANGE THE APP: edit www/index.html, then rebuild.
NOTE: data is stored inside the app on the phone. Uninstalling it erases your data.
