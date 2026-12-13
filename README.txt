SERVICE REPORTS APP - version 1  (December 2026)

WHAT IT IS
A phone web app that builds Cathelco-style ICCP/MGPS service reports (Word .docx) on the phone.
Works offline once installed. Claude (via your own API key) is optional, used for:
  - reading the handwritten sign-off sheet
  - drafting the report text and photo captions

FILES (upload the whole folder together)
  index.html            the app (everything built in, ~1.4 MB)
  sw.js                 offline support
  manifest.webmanifest  lets Chrome install it like an app
  icon-192.png / icon-512.png

INSTALL ON THE PHONE
  1. Host this folder on any HTTPS address. Easiest: go to app.netlify.com/drop on a PC
     and drag this folder onto the page. You get a link like https://something.netlify.app
  2. Open that link in Chrome on the phone > menu (3 dots) > "Add to home screen" / "Install app".
  3. Open it once with signal; after that it works offline.

FIRST-TIME SETUP (Settings, top right)
  - Template: choose any finished Cathelco report .docx. The app copies only its header
    and footer (logo, address, accreditation logos) into new reports.
  - Claude API key (optional): from console.anthropic.com. Stored on the phone only.

ON A JOB
  Details   > vessel, dates, refs, which systems and test sections apply. Vessel photo is reused next time.
  Sign-off  > photograph the sheet > "Read with Claude" > check > "Apply to report".
  System    > ICCP/MGPS details. Copied from the last visit to that vessel; fields marked CHECK need confirming.
  Photos    > take photos straight into each report section; they are stored upright. Add title + caption.
  Tests     > checklist, mains, back EMF, ref cells, earths, auto/manual, load share, cell plot, undocking.
  Text      > "Draft text with Claude", or write it yourself. Standard recommendations are one tap.
  Report    > checks list (e.g. earth readings, days vs dates, duplicate serials) > Generate > Share.

BACKUP
  Reports are stored in the phone's browser. Settings > Export backup now and then.
