# Putting your portfolio on GitHub Pages

GitHub's upload page accepts **at most 100 files at a time**, and this site has 256 files. So it is split into folders that each fit. Upload **one group at a time**, and click **Commit changes** after each group. Every folder keeps its own name, so it lands in the right place.

**Before you start:** unzip this file. Open the folder it creates. Everything below is *inside* that folder. In your GitHub repository click **Add file → Upload files**.

## Upload these groups, in this order

| Group | Drag these from the unzipped folder | Files |
|---|---|---|
| 1 | `index.html`, `README.md`, `SITE-GUIDE.md`, `UPLOAD-GUIDE.md`, `FILE-LIST.txt`, and the folders `styles`, `scripts`, `books`, `documents` | 23 |
| 2 | folders `images-site`, `images-snapshots`, `images-sketches` | 24 |
| 3 | folder `images-indigo-paints` | 70 |
| 4 | folder `images-revolt` | 47 |
| 5 | folder `images-khanna-jewellers` | 57 |
| 6 | folder `images-moods` | 35 |

Do **not** drag the unzipped folder itself. Drag the items *inside* it, so that `index.html` sits at the very top of your repository.

## How to tell what has uploaded
1. After each commit, open that folder in GitHub. The file count should match the table above (for example `images-revolt` shows 47 files).
2. `FILE-LIST.txt` lists every file, folder by folder, so you can tick them off.
3. Spot-check in your browser (replace the first part with your own link):
   - `your-link/images-site/hero-photo.jpg`
   - `your-link/images-snapshots/snapshot-01.jpg`
   - `your-link/images-indigo-paints/cover.jpg`
   If an image opens, that folder uploaded.

## If the upload page says "too many files"
Upload fewer items in that group (for example, only `images-site` first, then the other two).

## Make the site live
Repository **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**. It goes live a minute or two after the last commit. Hard-refresh the page (Ctrl+Shift+R, or Cmd+Shift+R on a Mac) to see the latest.
