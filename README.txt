SSTV Encoder/Decoder - Android project (offline WebView app, no INTERNET permission)

Option A - Android Studio: File > Open this folder, wait for sync, Build > Build APK(s).
  APK: app/build/outputs/apk/debug/app-debug.apk
Option B - no install: upload this folder to a new GitHub repo, open Actions > Build APK > Run workflow,
  then download the "sstv-apk" artifact. (GitHub is only used once to build; the app itself never goes online.)
Install the APK on your phone (allow "install unknown apps"). To change the app, edit app/src/main/assets/index.html.
