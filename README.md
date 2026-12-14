# HelioWeb
HelioWeb is a lightweight, deployable web application that lets users view and manage image files from a browser.

---

![HelioWeb](https://raw.githubusercontent.com/mdbench/HelioWeb/master/demo.png)

---

## Why is it called HelioWeb?
Heliography, or "sun writing," was the first technique used to develop photos. HelioWeb was developed to provide a photo gallery experience using web technologies.

## Why do we need it?
Browsers have become state of the art applications. Many apps available on app stores can be made with wider compatibility for fractions of the code-base and energy. HelioWeb is only 600 lines of code at its base. Cybersecurity is getting harder and harder to achieve and an offline web app makes hacking virtually impossible, a breath of fresh air in a time of insecurity.

## Functions
- **Folder Import & Re-sync:** Scan local directories and subdirectories for images (`.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`), generate thumbnails and color palettes, and re-import folders to add new files or prune removed ones.
- **Search, Filtering & Themes:** Search stored images by filename, filter by tag or dominant color (red, green, blue), switch between multiple color themes, and dock the synchronized thumbnail sidebar to the left or right.
- **Image Context Actions:** Right-click any gallery card to rename an image, open it in a new tab, assign comma-separated tags, or delete it from the database.
- **Fullscreen Viewer, Inspector & Paint Editor:** View images with file metadata and click-to-copy analyzed color swatches, toggle immersive mode (`Space`), and edit images using brush, eraser, flood-fill, undo, and versioned saves.
- **Database Backup & Management:** Export `HelioWebDB` to JSON, import a database backup, relink source folder file handles, or wipe stored records.

## Due-Outs
- Fix export HelioWebDB

## Want to contribute?
Send me a pull request.