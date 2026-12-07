# Setting up shared folders for Android / PC

Showfolio does not sync through its own server. Instead, it syncs through a folder — the one thing Google Drive, Dropbox, and Syncthing all do. Point Showfolio at a folder, and that folder is kept the same on every device that syncs it. Your library lives in that folder, and each device reads from it.

This page is for Android and PC. iCloud is not covered here — it lives on the iOS and Mac page, so all the Apple guidance stays together.

## Before you start

- **Make a dedicated folder.** Call it `Showfolio`, and put nothing else in it. Showfolio needs to be able to see everything in the folder it is pointed at, including subfolders, so do not point it at Documents, your whole Drive, or your Dropbox root.
- **Pick one service and stick with it.** Do not sync the same library through two services at once — that is how you get duplicates and conflict copies.
- **Set it up on one device first.** Get the folder working there, then add the second device.
- **Back up first.** Before you turn sync on, export a whole-library backup from Settings > Library & sync > Export whole library, and keep that file somewhere safe.

## How it works in Showfolio

1. In Showfolio, go to **Settings > Library & sync**.
2. Tap **Choose sync folder** (or Change sync folder) and pick the `Showfolio` folder in your cloud service.
3. Showfolio writes your library — a library file with all your binders and settings, plus the images — into that folder.
4. Your cloud service syncs the folder to your other devices.
5. On the other device, open Showfolio, go to **Settings > Library & sync**, and point it at the **same** folder.
6. Tap **Sync now** on each device. Your binders should appear on both.

The sync status in Library & sync tells you whether the folder is connected and when it last synced. If a device has been offline, open Showfolio online and tap Sync now to catch up.

## Conflicts

If you edit the same binder on two devices while they are offline from each other, Showfolio will not silently overwrite one with the other. The newest version goes live, and the other is kept as a **conflict copy**. Check the conflict copy, pick which version to keep, and delete the other. To avoid conflicts, do your main editing on one device, and let the other one catch up before you edit the same binder there.

## Google Drive

### On PC
1. Install **Drive for desktop** from Google and sign in.
2. In Drive for desktop, make a folder called `Showfolio` in My Drive.
3. Let Drive finish syncing, then in Showfolio go to **Settings > Library & sync** and point it at that `Showfolio` folder.
4. Tap **Sync now**.

### On Android
1. Install the **Google Drive** app and sign in with the same account.
2. Make sure the same `Showfolio` folder exists in My Drive.
3. In Showfolio, go to **Settings > Library & sync** and point it at that folder. On Android, Showfolio reaches the folder through the system file picker — pick the `Showfolio` folder in Drive.
4. Tap **Sync now**.

Check the folder in the Drive app if binders are not appearing — if the files are not there, Drive has not synced them yet.

## Dropbox

### On PC
1. Install **Dropbox** for desktop and sign in.
2. In your Dropbox folder, make a folder called `Showfolio`.
3. Let Dropbox finish syncing, then in Showfolio go to **Settings > Library & sync** and point it at that `Showfolio` folder.
4. Tap **Sync now**.

### On Android
1. Install the **Dropbox** app and sign in with the same account.
2. Make sure the same `Showfolio` folder exists.
3. In Showfolio, go to **Settings > Library & sync** and point it at that folder through the system file picker.
4. Tap **Sync now**.

## Syncthing

Syncthing syncs folders directly between your devices, with no cloud account in the middle.

1. Install **Syncthing** on each device — on PC from syncthing.net, on Android from the Syncthing app.
2. On the first device, make a folder called `Showfolio` and add it to Syncthing.
3. On the second device, accept the shared folder when Syncthing offers it, and point it at a local `Showfolio` folder there.
4. Wait until Syncthing says the folder is up to date on both devices.
5. In Showfolio on each device, go to **Settings > Library & sync** and point it at the local `Showfolio` folder.
6. Tap **Sync now** on each device.

Syncthing only syncs while both devices are on and reachable — if one is off or offline, the other waits until it comes back. That is normal.

## Changing or stopping sync

- **Change folder:** Settings > Library & sync > Change sync folder, and pick the new folder.
- **Disconnect:** Settings > Library & sync > Disconnect. Your binders stay on the device — disconnecting does not delete them — but they will no longer sync. Export a backup before you disconnect, just in case.
- **Browser prompts:** your browser may ask again for permission to use the folder, especially after an update or a long gap. That is the browser checking you still want Showfolio to use that folder — allow it, and it carries on.
