# iOS and Mac

Showfolio runs on iPhone, iPad, and Mac, but Apple devices have limits that Android and PC do not. This page explains what does not work the same way, why, and how to work around it. The main workaround is manual export and import, and iCloud is the syncing method for Apple devices.

## What does not work the same way

### Installing
- There is **no install prompt** on iPhone or iPad. Install only from **Safari > Share > Add to Home Screen**. Other browsers on iPhone cannot install it, because every browser on iPhone is forced to use Safari's engine underneath.
- On a Mac, install from Chrome or Brave with the install icon in the address bar, the same as on a PC. See Installing Showfolio.

### No live folder sync on iPhone or iPad
- A PWA on iPhone or iPad **cannot watch a folder** the way it can on Android or desktop. There is no File System Access folder picker, so Showfolio cannot point at a folder and keep it in sync automatically.
- That means no automatic Google Drive, Dropbox, or Syncthing folder sync on iOS. Those services work on iOS only through manual export and import, or through iCloud as described below.

### Storage on iPhone and iPad
- Your binders live in the browser's own hidden storage on the device. You cannot browse to it in the Files app.
- Safari can clear that storage if the app is unused for a long time. That is rare, but it is why backups matter more on iPhone: export a whole-library backup regularly, and keep it in Files or iCloud Drive. See Export / Import.

### Macs are the exception
A Mac is a desktop, not an iPhone. The Mac install works like a PC install, and the Mac **can** watch a folder — including an iCloud Drive folder — and sync automatically. If you have an iPhone and a Mac, make the Mac the hub.

## The main workaround: manual export and import

On iPhone and iPad, you move binders by exporting a `.showfolio` file and importing it on the other device.

**From an iPhone or iPad to a Mac:**
1. On the iPhone, open the binder and export it — see Export / Import. Save the `.showfolio` file in the Files app, in your iCloud Drive `Showfolio` folder.
2. On the Mac, open Showfolio, go to **Edit > Import**, and pick that file from the same iCloud Drive folder.
3. Check the preview, confirm, and the binder is on the Mac.

**From a Mac to an iPhone or iPad:**
1. On the Mac, export the binder and save the `.showfolio` file in the iCloud Drive `Showfolio` folder.
2. On the iPhone, open Showfolio, go to **Edit > Import**, and pick that file from Files.
3. Check the preview and confirm.

The binder, its cards, comments, cover, and custom art travel in the file. Card scans do not — the new device downloads fresh copies, and they may take a second to fill in. Use **Rescan images** if any stay blank.

## Using iCloud as the syncing method

iCloud Drive is a folder Apple keeps the same across your devices. Showfolio cannot hook into iCloud and watch it on iOS, but it can use that folder as the place where exported and imported files live — and a Mac **can** watch it and sync automatically.

### Step-by-step: iCloud Drive with a Mac as the hub

1. **Make the folder.** On your Mac, in Finder, go to **iCloud Drive** and make a folder called `Showfolio`. Wait for it to appear on your iPhone in the Files app under iCloud Drive.
2. **Point the Mac at it.** On the Mac, open Showfolio, go to **Settings > Library & sync**, and point the library at the iCloud Drive `Showfolio` folder. Tap **Sync now**.
3. **iPhone and iPad: export and import manually.** When you want a binder on your iPhone, export it from the Mac into the iCloud Drive `Showfolio` folder, then import it on the iPhone from Files. When you make a binder on the iPhone, export it into the same folder, then import it on the Mac.
4. **Do your main editing on the Mac.** The Mac syncs automatically; the iPhone does not. Editing the same binder on both devices before syncing is how conflict copies happen.
5. **Back up the whole library.** Regularly — for example weekly, or before a big change — export a whole-library backup from the Mac into the iCloud Drive `Showfolio` folder, so there is always a recent copy in iCloud.

### iCloud without a Mac
If you have an iPhone or iPad but no Mac, iCloud Drive still works as the shared place for your `.showfolio` files — export a binder, save it in the iCloud Drive `Showfolio` folder in Files, and import it on your other Apple device from the same folder. It is manual in both directions, but it works, and the files are backed up in iCloud.

## A setup that works well

For someone with an iPhone, an iPad, and a Mac:

- **Mac:** install Showfolio from Chrome or Brave, point Library & sync at the iCloud Drive `Showfolio` folder, and do most of your editing here.
- **iPhone and iPad:** install from Safari, use them mostly for viewing and small adds, and move binders with manual export and import through the same iCloud Drive folder.
- **Backups:** whole-library export from the Mac into iCloud Drive, regularly.

## iOS and Mac — quick answers

- **Can I sideload Showfolio on iPhone?** No. iOS does not allow sideloading, and Showfolio is not on the App Store. Safari > Add to Home Screen is the only way.
- **Will Showfolio work offline on iPhone?** Yes, after the first online open. Binders already saved open and can be edited offline.
- **Can I use Google Drive or Dropbox instead of iCloud on iPhone?** For moving files, yes — export a `.showfolio` file and save it in Drive or Dropbox, then import it on the other device. For automatic folder sync, no — that does not work on iOS.
- **I made a binder on my iPhone — how do I get it on my Mac?** Export it, save it in Files in the iCloud Drive `Showfolio` folder, transfer it to the Mac, and import it there. Exactly that — export, save, import.
