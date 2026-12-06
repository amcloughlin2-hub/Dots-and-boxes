# Dots & Boxes

A pass-and-play Dots & Boxes game for phones, with stats for each player across games.
It's a plain static website, so it needs no server, no account and no build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole game |
| `sw.js` | Lets the game work offline once it has loaded |
| `manifest.webmanifest`, `icon-*.png` | Name and icon for **Add to Home Screen** |

## Host it free on GitHub Pages

GitHub Pages is free for **public** repositories.

1. On github.com, create a new **public** repository, for example `dots-and-boxes`.
2. Put the six files above in the top level of that repository. You can use **Add file → Upload files** on github.com, which also works from Safari on an iPhone.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, then branch `main`, folder `/ (root)`, and **Save**.
4. After a minute or two the game is live at `https://<your-username>.github.io/dots-and-boxes/`.

To change the game later, edit `index.html` on github.com. The site updates on its own.

Other free hosts work too, for example Netlify Drop (app.netlify.com/drop): drag the folder in.

## On the iPhone

1. Open the link in Safari.
2. Tap **Share → Add to Home Screen**. The game then opens full-screen like an app and works offline.
   Safari can clear a website's saved data after about 7 days without a visit. Launching the game from the Home Screen icon avoids that.
3. Stats are kept on that phone only. Under **Stats → Back up stats** you can copy a backup or save it as a file. Use **Restore stats** to load a backup on another device, or after reinstalling.

The Home Screen app and Safari keep separate stats. Pick one and stick with it, or move stats between them with backup and restore.
