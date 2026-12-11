PULZE WEBSITE: free on GitHub Pages
====================================

Files
  index.html           Home page: what Pulze does, free vs Premium, what you need
  pulze-legal.html     Privacy Policy + Terms (copied as-is from store-assets, built by `npm run legal`)
  delete-account.html  Account deletion page (Google Play requires this link)
  style.css, icon.png, fonts/   Look of the site
  .nojekyll            Tells GitHub to serve the files exactly as they are (keep it)

PUT IT ONLINE (once, ~5 minutes)
  1. github.com -> New repository -> name: pulze -> Public -> Create repository
  2. Click "uploading an existing file"
  3. Drag in EVERYTHING inside this folder (not the folder itself), including the fonts folder
     (.nojekyll is hidden on Windows: View -> Show -> Hidden items, then drag it too)
  4. Commit changes
  5. Settings -> Pages -> Source: Deploy from a branch -> main -> / (root) -> Save
  6. Wait 1-2 minutes, then open https://danlot2000.github.io/pulze/

LINKS FOR PLAY CONSOLE
  Privacy policy:        https://danlot2000.github.io/pulze/pulze-legal.html
  Delete account URL:    https://danlot2000.github.io/pulze/delete-account.html
  Website:               https://danlot2000.github.io/pulze/

WHEN THE LEGAL TEXT CHANGES
  1. In C:\Users\danlo\APPS\garmin-app run:  npm run legal
  2. On GitHub open the pulze repo -> Add file -> Upload files
  3. Drag in store-assets\pulze-legal.html -> Commit. Live in about a minute.

WHEN THE APP IS LIVE ON PLAY
  Open index.html on GitHub -> pencil icon -> find "Coming soon to Google Play"
  and swap it for the line written in the comment just above it -> Commit.

SMALL FIXES
  Open any file on GitHub -> pencil icon -> edit -> Commit changes.
