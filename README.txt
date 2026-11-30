PONOS – installable app (version 2026.11.30)
===========================================

What's in this folder
  index.html            the app (fonts built in, works offline)
  manifest.webmanifest  app name, colours and icons for installing
  sw.js                 offline support (keeps a copy of the app on the device)
  icons/                app icons

1. Put it online (once)
   GitHub Pages:
     - Upload everything in this folder (not the folder itself) to the root of
       your GitHub repository, replacing the old files.
     - Settings > Pages > Deploy from branch > main / root.
     - Your address is https://<your-name>.github.io/<repo>/
   Or Netlify Drop: drag this folder onto https://app.netlify.com/drop

2. Install it
   Android (Chrome): open the address, tap the 3-dot menu > Install app
                     (or "Add to Home screen").
   iPhone/iPad (Safari): open the address, tap Share > Add to Home Screen.
   Computer (Chrome/Edge): open the address, click the install icon in the
                     address bar, or use the Ponos ⋮ menu > Install app.

3. Your data
   Your log, lifts, favourites and profile are stored on each device.
   The app keeps using the same storage as the old WOD Lab version, so if you
   install this over your existing GitHub copy at the same address, your saved
   workouts stay where they are.

4. Updating later
   Replace index.html and sw.js on GitHub with the new ones. Open the app once
   while online and the new version loads. The version number shows at the
   bottom of the ⋮ menu.

5. Packaging for the stores
   Google Play: enter your GitHub Pages address at https://www.pwabuilder.com
                and download the Android package.
   App Store:   wrap this folder with Capacitor (needs a Mac with Xcode, or a
                cloud build service).
