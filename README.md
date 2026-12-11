# Cube Sorting with ACT — Group 6

A responsive project website for ROB-GY 6003 at NYU Tandon. It presents the ACT training approach, measured sorting results, presentation plots, experimental setup, and video demonstrations.

## Files

- `index.html`, `styles.css`, and `script.js` — website source
- `assets/` — presentation plots, setup image, and web-ready MP4 demonstrations

The demonstration clips are hosted in `assets/videos/`. Training 1 retains audio; the other three MP4s have no audio track and their players start muted.

## Preview locally

```powershell
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish with GitHub Pages

1. Upload `index.html`, `styles.css`, and `script.js` to the repository root.
2. Upload the complete `assets` folder, preserving the filenames and folder structure.
3. Commit the files to the `main` branch.
4. Open **Settings > Pages**.
5. Under **Build and deployment**, select **Deploy from a branch**.
6. Choose `main` and `/ (root)`, then save.
