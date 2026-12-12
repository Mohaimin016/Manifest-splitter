# Manifest & AWB converter

Splits an inbound manifest PDF into one PDF per serial number, keeping child AWB numbers with their parent.
Everything runs in the browser. The PDF is never uploaded anywhere.

## AWB Merger
The second tab merges PDFs that share a 12 or 9 digit AWB number in the file name (AWB first, then CI, then others).

## Use
Open `index.html` in Chrome or Edge, sign in, then choose the manifest.

## Publish with GitHub Pages
1. Upload all the files to the top level of the repository.
2. Go to Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`.

## Install as a desktop app
Open the GitHub Pages link in Chrome or Edge on the PC, then click "Install app" below the login box
or the install icon in the address bar. It does not install from a double-clicked file.

## Login
The accounts are fixed. Only salted hashes are in `index.html`, so no ID or password is readable.
Hashes in a public repository can still be attacked by guessing. Use passwords that are used nowhere else.
It is a screen lock only, not real access control.

## Never commit manifests
They contain customer details. `.gitignore` blocks PDF, ZIP and spreadsheet files for command-line and desktop Git,
but not for uploads through the GitHub website.

## Libraries included
PDF.js (Apache-2.0), pdf-lib (MIT), JSZip (MIT).
