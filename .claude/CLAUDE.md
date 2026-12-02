# The Koceyan — Alex Koceyan's portfolio site (alexkoceyan.com)

## Who you're working with
Alex is an illustrator, designer and muralist, and a beginner with code and git. Give short, numbered,
direct steps, say exactly where to click, and do the technical work yourself rather than explaining it.
Before anything that could take the site down or lose work, check first. Remind Alex when it helps
that the live site and its full history are safe on GitHub, and that deleting a local folder never
affects the site.

## How the site is published
- Repo: https://github.com/Alex-Melkon/the-koceyan (public), branch `main`.
- Hosted on GitHub Pages. `CNAME` holds `alexkoceyan.com`; never delete or edit it.
- Pushing to `main` updates the live site about a minute later. There is no build step.
- Alex pushes as GitHub user **alexkgit22**, which has write access, even though the repo lives
  under the Alex-Melkon account. Use the commit email
  `357206870+alexkgit22@users.noreply.github.com` (GitHub's private address). Because the repo is
  public, don't put Alex's personal email or other private details in commits or files.
- Workflow: run `git pull`, edit, commit with a plain-English message describing the visible change
  (e.g. "Move the Museum Mode toggle to the right of the Contact button"), push, then tell Alex to
  refresh the site after a minute.
- Preview locally with the VS Code **Live Server** extension (the "Go Live" button at the bottom
  right) before pushing anything that changes visible content.

## What's in the folder
- `index.html`: the whole site (~345 KB, with inline CSS and JS). Most edits go here.
- `game/museum.js`: "Museum Mode", a retro 3D walk-through of the work, switched on with a toggle
  next to the Contact button. `game/hayko-logo.webp` belongs to it.
- `book-data.json` (~5 MB): comic and book pages stored as base64 WebP, keyed by book id
  (e.g. `fly-and-frog`). The site doesn't preload these on phones.
- `media/`: self-hosted images named `<32-hex-id>-<width>.webp`, saved at up to three widths
  (800 / 1400 / 2000). `index.html` contains a `MEDIA_W` table listing which widths exist for each
  file, and the site loads the size each picture is shown at. To add an image, save the same widths
  and update `MEDIA_W`.
- `tools/fetch-media.py`: a one-time script that copied the images off the old Wix site. It's
  already been run and exits if Wix links are gone; don't rerun it. `tools/originals/` holds source
  images for hand-edited pictures (e.g. the Murals home tile).
- `peacock-circle.png` / `apple-touch-icon.png`: browser tab and phone home-screen icons.
