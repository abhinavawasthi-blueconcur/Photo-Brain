# Photo Brain

Photo Brain is a browser-only photo-sorting demo. Choose local images, preview how they could be grouped, search the collection, and review likely duplicates. It does not upload, move, rename, delete, or create copies of your photos.

## Features

- Select individual images or choose a folder of images.
- Add one public Google Drive image link.
- Preview photos in suggested folders and a Duplicates review folder.
- See photo counts, file sizes, likely duplicate counts, and estimated space savings.
- Edit folder names, emojis, and descriptions; add or remove folders.
- Browse a folder, search it by filename, and sort by name or file size.
- Search filenames and folder names across the whole collection from **Search photos**. Results appear in a popup, 48 at a time.
- Open a photo in the full-size viewer, move it to another folder, mark it as a favorite, and use the Favorites filter.
- Switch between light and dark themes.
- Watch or replay the sorting animation, progress, and estimated time.

## Requirements

- A current web browser such as Chrome, Edge, Firefox, or Safari.
- Python 3.7 or newer to run the local web server. Python's built-in server is enough; no packages, API keys, or backend are required.
- Git is optional; you only need it if you choose the clone command instead of downloading the project.

> Open the dashboard through the local web server below rather than opening `index.html` directly.

## Install and run

### Windows

1. Install Python from [python.org](https://www.python.org/downloads/) if it is not already installed.
2. Download and extract the project from the [GitHub repository](https://github.com/abhishekdixit4112/Photo-Sorter), or clone it:

   ```powershell
   git clone https://github.com/abhishekdixit4112/Photo-Sorter.git
   cd Photo-Sorter
   ```

3. In PowerShell, from the project folder, start the local server:

   ```powershell
   py -m http.server 8765 --bind 127.0.0.1 --directory dashboard
   ```

   If `py` is not recognized, try `python` instead:

   ```powershell
   python -m http.server 8765 --bind 127.0.0.1 --directory dashboard
   ```

4. Open [http://127.0.0.1:8765](http://127.0.0.1:8765) in your browser.
5. Keep the PowerShell window open while using the demo. Press **Ctrl+C** there to stop the server.

### macOS or Linux

From the project folder, run:

```bash
python3 -m http.server 8765 --bind 127.0.0.1 --directory dashboard
```

Then open [http://127.0.0.1:8765](http://127.0.0.1:8765). Keep the terminal open while using the demo; press **Ctrl+C** to stop the server.

## Use the demo

1. Click **Choose photos** to pick image files, or **Choose folder** to pick a folder. You can also paste a public Google Drive image-file link and select **Use link**.
2. Select **Keep in browser** when asked where to put the sorted copies. This demo does not write sorted copies to disk.
3. Click **Start sorting** to see the animated preview.
4. Click a folder card to browse its photos. Open any photo to view it, move it to another folder, or mark it as a favorite.
5. Click **Search photos** in the top bar to search across all loaded photos. The button is disabled until photos are selected. Type a filename or folder name; matching images appear in the popup. Use **Previous** and **Next** to browse pages.
6. Use **New sort** to choose another collection. After a sort, **Sort photos** replays the animation.

## How the demo groups photos

This is a visual demo, not an AI photo classifier. It uses filenames to suggest a few built-in groups (such as screenshots, selfies, travel, and food); other images go into the catch-all folder. You can change a photo's displayed folder from its full-size view.

Likely duplicates are also identified from filename patterns such as `copy`, `-copy`, or `(2)`. The demo does not compare image contents or file hashes. **Space saved** is only an estimate based on the sizes of files marked as duplicates; it does not delete anything.

## Privacy and data

- Local photos are read by your browser and are not uploaded to a Photo Brain server.
- Original files are never moved, renamed, or deleted. The demo does not create sorted folders or copies on disk.
- The selected collection and favorites are held in the current browser session; choose the photos again after refreshing the page.
- The theme and edited folder settings are saved in browser storage.
- A Google Drive image must be shared as **Anyone with the link**. Private images and Drive folder links are not supported. Google Drive images are fetched from Google when used.
- The local server is bound to `127.0.0.1`, so it is intended to be available only on your computer.

## Limitations

- This repository's browser dashboard is frontend-only. It does not perform real file sorting or create output folders.
- Search looks at filenames and displayed folder names, not the contents of the images.
- Duplicate detection is based on filenames and can miss duplicates or flag unrelated files.
- The demo handles images, not videos.
- Google Takeout downloads must be extracted before choosing the photos. For Apple Photos, export the originals first; do not select the Photos Library package itself.
- The Python workflow scripts in `scripts/`, along with `setup.sh` and `start.sh`, are separate from this browser-only demo and are not needed to run it.

## Project files

```text
dashboard/
  index.html       Dashboard page
  app.js           Browser interactions and demo behavior
  app.css          Dashboard styles
  components.css   Shared component styles
  tokens.css       Theme colors and design tokens
scripts/           Separate Python workflow scripts
categories.json    Category configuration for the Python workflow
```
