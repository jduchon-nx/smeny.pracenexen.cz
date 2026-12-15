# smeny.pracenexen.cz – Shift calendar

Static GitHub Pages site that shows one shift calendar PDF.

## Updating the calendar

Upload the new PDF to the repository root as **`kalendar.pdf`** (GitHub web: *Add file → Upload files*), overwriting the old one, and commit to `main`.
The page picks it up within a minute or two. The "Updated" date on the page comes from the time of the deploy.

The original file name doesn't matter — only `kalendar.pdf` is shown. Visitors download it as `smenovy-kalendar.pdf`.

## Setup (one time)

1. Create a new repository (e.g. `smeny.pracenexen.cz`) and push these files.
2. **Settings → Pages**: Source = *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Edit `CNAME` if you want a different hostname, then add a DNS record:
   `smeny.pracenexen.cz  CNAME  jduchon-nx.github.io.`
4. After DNS resolves, tick **Enforce HTTPS** in Settings → Pages.

> Note: GitHub Pages sites are public. Do not upload a calendar containing employee names or other personal data unless that is acceptable to publish.
