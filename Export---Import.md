# Export / Import

A `.showfolio` file is one binder, packed up so you can share it, move it to another device, or keep it as a backup. It is a zip file containing one JSON file with the binder and its cards, plus the image files that binder needs.

## Exporting a binder

There are two ways to export:

- **From the View shelf:** tap a binder spine to highlight it, then use **Share / export binder** in the panel below the shelf. Tick **view-only** first if you want the person receiving it to be able to look, but not edit.
- **From Edit:** open the binder, go into its **Settings**, and choose **Export**.

Your device will offer its normal share sheet (send it in a message, save it to Files / Drive, and so on) or a download, depending on the device.

### What travels in the file

- Binder name, page layout (4, 9, 12 or 16 pockets), cover colour and cover style, and cover art
- Every card, its pocket, whether it is owned or still needed, its finish (normal, reverse holo, or holo), and any comment you wrote on it
- Custom art pieces, with their pictures included

### What does not travel in the file

Card scans are **not** included. The file marks real cards by their catalogue ID (for example `cel25-5`), and the receiving device downloads fresh copies of the scans itself. Pictures may take a second to fill in after import. If any stay blank, use **Rescan images** in the Editor toolbar on that binder.

Custom art is different: it is identified by its own `custom:` ID and its picture **is** included in the file, so it arrives intact.

## Importing a binder

1. Go to **Edit**, then tap **Import** on the shelf.
2. Pick the `.showfolio` file.
3. Check the preview — binder name, how many cards it has, and where it came from — then confirm.
4. You will get a result line for the binder once it is in.

If a binder with the same name already exists, the import comes in as a renamed copy. If you are importing an updated version of a binder you already have, you will be asked whether to keep both or replace the old one — nothing is silently overwritten.

Older `.showfolio` files import fine. Cards from before finishes were tracked come in as normal finish.

## Whole-library backup

Exporting one binder is for sharing or moving that binder. For a backup of everything, use **Settings > Library & sync > Export whole library**. Save that file somewhere safe, and do it again before any big change — for example weekly, or before rearranging a lot of binders.

## When to use export / import instead of a shared folder

- **Sharing one binder with a friend:** export just that binder and send them the file. A shared folder syncs your whole library, which is not what you want here.
- **iPhone or iPad:** there is no live folder sync on iOS, so manual export and import is the way to move binders. See the iOS and Mac page.
- **Moving to a new device:** export your binders (or a whole-library backup) on the old device, then import on the new one.
- **Backup:** a `.showfolio` file is your safety net if a device is lost or browser storage is cleared.