PHOTO SORTER — Android / browser (PWA)
======================================

UPLOAD THE WHOLE FOLDER, NOT JUST THE HTML
  index.html                the app
  manifest.json             tells Chrome it is an app  (a .webmanifest copy is
                            there too, for hosts that prefer that extension)
  sw.js                     offline worker
  icons/                    48 to 512 px, plus maskable

  All four must sit in the SAME folder. If only index.html is uploaded, Chrome
  offers "Add shortcut" and nothing more.

INSTALLING ON ANDROID
  1. Open the folder's own URL, e.g.
       https://<you>.github.io/<repo>/photosorter/
     Not a file:// address, and not http:// — Chrome only installs https.
  2. Tap the page once, then leave it open for half a minute.
     Chrome deliberately waits for that before offering to install.
  3. Chrome menu > Add to Home screen > Install.
     Or use the ⤓ button that appears in the app's own toolbar.

IF CHROME STILL ONLY OFFERS "ADD SHORTCUT"
  Open Settings inside the app. The "Install on this device" card checks every
  rule Chrome applies and marks in red whichever one is failing, with the fix.
  Press Re-check after changing anything.

  The three that catch people out:
    - the page is a local file, or plain http           -> must be https
    - only index.html was uploaded                      -> upload all four
    - the page has been open for less than 30 seconds   -> wait, then re-check

OFFLINE
  After the first visit the service worker takes charge on the NEXT load, so
  open it twice while you still have signal. From then on it works with none.

WHERE THE PHOTOS LIVE
  In this browser's own storage on the phone. They are not in the cloud and
  they are not in the backup file. To move a sitting to the ship's computer,
  use Settings > Export index + photos, or export the sorted folders as a ZIP.
