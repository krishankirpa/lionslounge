# Lions Lounge – iPhone + Android app

Same hotel manager app, wrapped as a real app with Capacitor.
Everything the app needs is inside the `www` folder.

## Fastest way (no store, works on iPhone 15 Pro and Android): install as an app
1. Upload the contents of `www/` to any https website (your own site or GitHub Pages).
2. iPhone: open the address in Safari -> Share -> Add to Home Screen.
   Android: open in Chrome -> menu -> Install app.
It then opens full screen, with its own icon, and works offline.

## Android APK (no Android Studio needed)
1. Create a free GitHub repository and upload everything in this folder
   (including the hidden `.github` folder).
2. Open the repo -> Actions -> "Build Android APK" -> Run workflow.
3. When it finishes, download `lions-lounge-apk` from the run page,
   unzip it and send `app-debug.apk` to the phone. Allow "install unknown apps".
   (For Google Play you need a signed release build, see below.)

## iPhone app (needs a Mac with Xcode)
1. Install Node 20+ and the newest Xcode (Xcode 26 for iOS 26).
2. In this folder run:
   npm install
   npx cap add ios
   npx capacitor-assets generate --ios
   npx cap sync ios
   npx cap open ios
3. In Xcode: select the App target -> Signing & Capabilities -> choose your Team.
   Bundle Identifier: com.lionslounge.hotel (change if taken).
4. Plug in the iPhone, pick it as the destination, press Run.
   A free Apple ID installs for 7 days; an Apple Developer account (paid, yearly)
   is needed for TestFlight and the App Store (Product -> Archive -> Distribute).

## Android Studio route (for Google Play)
   npm install && npx cap add android && npx capacitor-assets generate --android
   npx cap sync android && npx cap open android
   Build -> Generate Signed Bundle / APK. Google Play needs a developer account (one-time fee).

## Notes
- Data is saved on each phone only. Use the Export / CSV button as a backup.
- Connect Gmail only works inside claude.ai. In the app, "Email owner" opens the Mail app.
- In the app, bill images are shared with the phone share sheet (WhatsApp appears in it).
- Replace assets/icon-only.png with a high resolution logo before submitting to a store.
