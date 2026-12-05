# Photo Picker

A self-contained photo favorites picker with grid view, lightbox, custom lists, and localStorage persistence.

Open `index.html` in a browser and drag a folder of photos (or choose files). Click ♥ to mark favorites, or ☰ to add a photo to one or more lists. Use the view tabs to show All, Favorites, or a single list. Picks and lists are saved by filename.

**Hosted version:** https://trybick.github.io/minis/photo-picker/

**Save to folder** copies the photos in the current view into a folder you choose. Choosing a folder works in Chrome, Edge, and other Chromium browsers, and the page must be served over `http://localhost` or HTTPS (opening the file directly as `file://` usually is not enough). In Safari, Firefox, or if the folder picker is unavailable, you can download the files one by one instead.

To preview locally:

```bash
python3 -m http.server -d .. 8080
```

Then open http://localhost:8080/photo-picker/index.html
