# FAQ / troubleshooting

Short answers to the problems people hit most often. Check the page for the topic first — Installing Showfolio, Export / Import, Setting up shared folders, and iOS and Mac — then come back here.

## Install problems

### There is no install option
Showfolio installs from the browser, and the option only appears in the right browser:
- **Android:** open Showfolio in Chrome or Brave, tap the menu, then **Install app** or **Add to Home screen**.
- **iPhone:** open Showfolio in **Safari only**, tap **Share**, then **Add to Home Screen**. Other browsers on iPhone cannot install it, and there is no install prompt.
- **Desktop:** open Showfolio in Chrome or Brave and click the install icon in the address bar.

If you opened the link inside another app (for example from a message or social app), open it in the browser itself and try again. The first open has to be online — the app downloads then, and works offline after that.

### It will not add to the home screen
Update the browser, then try again from the steps above. On iPhone, make sure you are in Safari, not Chrome or an in-app browser.

## Sync problems

### Binders are not showing up on another device
- Check both devices are pointed at the **same** shared folder, in **Settings > Library & sync**.
- Tap **Sync now** on each device and wait a moment.
- Make sure the folder itself is actually syncing — open it in Google Drive, Dropbox, or Syncthing and check the files are there and up to date.
- If you edited the same binder on two devices while offline, you may have a conflict copy. Showfolio never silently overwrites — check for the conflict copy and pick which one to keep. See Setting up shared folders for Android / PC.
- On iPhone or iPad there is no automatic folder sync. Move binders by manual export and import instead. See iOS and Mac.

## Import problems

### A .showfolio file will not open or import
- Check the file really ends in `.showfolio` and has not been renamed to `.zip` — do not unzip it, import the file as it is.
- Check the file downloaded completely. Ask the sender to export and send it again if it looks cut off.
- Try importing from Edit > Import, and check the preview before confirming. If the preview shows the wrong binder or no cards, the file is the wrong one.
- If a binder with the same name already exists, the import comes in as a renamed copy — look for the new name on the shelf.

## Card pictures

### Cards show up blank, or say "No scan yet"
- Use **Rescan images** in the Editor toolbar on that binder. That re-checks each card and saves a local copy of its scan.
- If many cards are blank at once, the card catalogue (TCGdex) may be having an outage. Check https://tcgdex.dev/status and try Rescan again later.
- Cards imported from a `.showfolio` file do not bring their scans with them. The new device downloads them itself — give it a moment online, then Rescan if any stay blank.

### A card shows the wrong set or details
Make sure the card was added from search, not as custom art. If a real card is showing as custom art with no details, use **Rescan images** — that also saves the card's details alongside its scan.

## Where to check first

1. The wiki page for that topic — most answers are there.
2. **Settings > Library & sync** for sync and folder problems.
3. **Rescan images** for blank or wrong card pictures.
4. Export a whole-library backup before trying anything drastic, so you can always go back.