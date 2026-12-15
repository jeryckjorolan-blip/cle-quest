# CLE Quest - shareable study site

A static website made from the CLE study materials: an interactive quiz game plus a printable study pack. No server, database, or build step needed - it is plain HTML/CSS/JS.

```
CLE-Quest-Site/
  index.html                 the game (CLE Quest)
  printable-study-pack.html  printable study guide
```

## Sharing options (easiest first)

### 1. Send the file directly
Just send `index.html` to your classmates (Messenger, Google Drive, email).
It opens in any browser and works offline. This is the fastest option.

### 2. Netlify Drop - get a real link in ~1 minute
1. Go to https://app.netlify.com/drop
2. Drag the whole `CLE-Quest-Site` folder onto the page.
3. You get a public URL like `https://something-random.netlify.app`.
   (Create a free account if you want to keep it and rename it.)

### 3. GitHub Pages
1. Create a free GitHub account, then a repository (e.g. `cle-quest`).
2. Upload the files from this folder (or push with git).
3. Repo Settings -> Pages -> Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site appears at `https://<username>.github.io/cle-quest/`.

### 4. Google Drive
Upload the folder and share the link. Note that Drive will not render the page as a website -
classmates would need to download `index.html` and open it. Use netlify/GitHub Pages if you want
a clickable link that just works.

## Notes
- Everything runs in the browser; there is no backend and no data leaves the device.
- Progress (XP, achievements) is saved in each visitor's browser via localStorage.
- Before publishing, consider that this is your personal study material. It contains no
  passwords or personal details, but you can remove the "11 STEM C" hint in index.html
  if you prefer to share it anonymously.
