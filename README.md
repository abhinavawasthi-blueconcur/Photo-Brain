# Photo Brain

A frontend-only photo sorting demo that organizes selected images into folders with an animated interface.

## Features

- Choose one or multiple photos
- Choose an entire image folder
- Paste a public Google Drive image link
- Sort photos into category folders
- Detect likely duplicates from filenames
- Estimate duplicate storage savings
- Move photos between folders
- Search photos by filename inside a folder
- Search all photos across folders in a paginated popup
- Mark favorite photos and filter to favorites
- Sort folder previews by name or file size
- Preview filenames when browsing photo thumbnails
- Switch between light and dark themes
- Run the demo without a backend
- Keep original photos untouched

## Run the Demo

Because the demo uses browser File APIs, serve the project with a local web server.

### Windows, macOS, or Linux with Node.js

```bash
npx serve dashboard
```

Open:

```text
http://localhost:3000
```

### Python

```bash
python -m http.server 8765 --directory dashboard
```

Open:

```text
http://127.0.0.1:8765
```

## Project Files

```text
dashboard/
  index.html
  app.css
  app.js
  components.css
  tokens.css
```

## How It Works

1. Choose photos, an image folder, or a public Google Drive image link.
2. Press **Sort photos**.
3. Photos move into matching category folders.
4. Duplicate filenames move to the **Duplicates** folder.
5. The estimated duplicate size appears under **Space saved**.

Filename patterns used for duplicate detection include:

```text
copy
photo-copy
photo(2)
photo (2)
```

## Controls

| Control | Purpose |
|---|---|
| Choose folder | Select a folder containing images |
| Choose photos | Select one or multiple image files |
| Google Drive link | Load one public Google Drive image |
| Sort photos | Start or replay the sorting animation |
| Edit folders | Rename, add, or remove photo folders |
| Duplicates | Browse detected duplicate images |
| Search photos | Filter the current folder by filename |
| Search all photos | Search filenames or folder names across the whole collection |
| Favorite | Save a photo to the Favorites filter |
| Folder sort | Order photos by name or largest file size |
| Move to | Move an open photo to another folder |
| Sun or moon | Switch theme |

## Privacy

This demo runs in the browser:

- Photos are not uploaded
- Original photos are not moved
- Original photos are not deleted
- Public Google Drive images load directly in the browser

## Limitations

- This is a frontend demo only.
- It does not save sorted copies to disk.
- Duplicate detection is filename-based.
- It does not perform real image-content comparisons.
- Private Google Drive links and Drive folders require Google Drive API integration.

## Technologies

- HTML
- CSS
- JavaScript
- Browser File APIs
- Google Drive public image links

