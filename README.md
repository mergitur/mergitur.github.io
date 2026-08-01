# mergitur.github.io

Personal academic page for Julio Hernández-Castro, ETSISI, Universidad
Politécnica de Madrid. Live at <https://mergitur.github.io>.

Hand-written HTML and one stylesheet. No build step, no framework, no
JavaScript, no analytics, no cookies, and no third-party requests of any kind —
the typefaces are served from this repository rather than from a font CDN, so
loading the page tells nobody anything. Total weight is about 196 KB, most of
it the portrait.

## Layout

```
index.html                     the entire site; all sections on one page
style.css                      every visual decision; tokens at the top
.nojekyll                      serve files verbatim, no Jekyll processing
assets/
  portrait.png                 the noise portrait (see below)
  favicon.png                  32×32 tab icon
  cv.pdf                       linked from the Contact section
  pgp.txt                      public key for security reports
  fonts/
    newsreader.woff2           variable, weights 400–700
    newsreader-italic.woff2    static, weight 400
    plexmono.woff2             weight 400
    plexmono-medium.woff2      weight 500
    OFL-Newsreader.txt         licence
    OFL-IBMPlexMono.txt        licence
notes/
  YYYY-MM-DD-slug.html         one file per note
```

Paths are relative and case-sensitive on the server even where they are not on
a local machine. If `assets/fonts/` is flattened or renamed, the type silently
falls back to Georgia and the page still works — a useful property, but easy to
miss, so check the headings after any restructuring.

## The portrait

`assets/portrait.png` is not a photograph. It is 65,536 bytes read from
`/dev/random` on a Linux host, drawn one byte per pixel as an 8-bit grayscale
image at 256 × 256, and displayed with `image-rendering: pixelated` so the
browser shows the bytes rather than an interpolation of them.

```
SHA-256 of the decoded pixel data:
fdf88914a427a820bceec3621dc0a9a7d9cd7285aae5b46269c391acf941d7b1
```

Verify with:

```sh
python3 -c "
from PIL import Image; import hashlib
print(hashlib.sha256(Image.open('assets/portrait.png').tobytes()).hexdigest())"
```

This hashes the pixel data, not the PNG container; the file's own hash will
differ depending on the encoder.

The caption reports χ² = 258.3 on 255 degrees of freedom for this particular
draw. That is a statement about these 65,536 bytes and nothing more — it is not
an assessment of the generator, and should not be read as one.

To use a photograph instead, replace `assets/portrait.png` with a square image
and delete the `<figcaption>` block from `index.html`.

## Typefaces

| Face | Role | Designer | Licence |
|---|---|---|---|
| Newsreader | headings and body | Production Type | SIL OFL 1.1 |
| IBM Plex Mono | labels, years, metadata | IBM | SIL OFL 1.1 |

Both are subset to Latin, Latin-1 Supplement, and Latin Extended-A/B, which
covers Spanish and the diacritics in most European co-author names. The roman
is a variable font with the optical-size axis pinned and the weight axis kept
open from 400 to 700, so one 53 KB file supplies every weight the page uses.
Licence texts are in `assets/fonts/`.

## Editing

Two routes, both in the browser, neither requiring git.

**Single file.** Open `index.html` in the repo, click the pencil icon, edit,
scroll down, **Commit changes**. Live within a minute.

**Several files.** From the repo's main page press the `.` key. A full VS Code
editor opens at github.dev with the whole tree. Edit freely, then commit
everything at once from the Source Control panel in the left bar.

Everything that still needs filling in is marked in the source. Search
`index.html` for `USERNAME`, `REPO`, `REPLACE`, and `0000`.

### Adding a publication

Inside `<ul class="pubs">`, copy an entire `<li>` … `</li>` block, paste it
above the others (newest first), and edit the fields:

```html
<li>
  <span class="year">2026</span>
  <span>
    <span class="title">Paper title</span>
    <span class="authors">J. Hernández-Castro, A. Author</span>
    <span class="venue"><em>USENIX Security</em>, 2026</span>
    <span class="links">
      <a href="https://…">PDF</a><a href="https://doi.org/…">DOI</a>
    </span>
  </span>
</li>
```

Delete any `<a>` you do not need. The year column uses tabular figures, so
years stay aligned regardless of digits.

### Adding a tool, course, or student

Inside the relevant `<ul class="entries">`:

```html
<li>
  <div class="head">
    <span class="name"><a href="https://github.com/…">tool-name</a></span>
    <span class="tag">Python · MIT</span>
  </div>
  <p class="desc">What it does, in one sentence.</p>
</li>
```

Drop the `<span class="tag">` line to remove the grey badge.

### Adding a note

Copy `notes/2026-08-01-example.html` to `notes/YYYY-MM-DD-slug.html`, write it,
then add one `<li>` to the Notes section of `index.html` pointing at the new
file. There is no index generation — the list is maintained by hand, which is
the right trade at this volume.

### Restyling

Change the values under `:root` in `style.css`. `--accent` drives links and the
margin rules, `--measure` sets line length, `--serif` and `--mono` select the
two families. Dark mode reuses the same token names under
`prefers-color-scheme: dark`, so a palette change propagates to both themes.

## Uploading files through the web interface

GitHub's uploader only accepts dragged *folders* reliably in Chrome-based
browsers; Firefox tends to accept the drop and silently discard the
directories, which produces missing assets and no error message. To avoid this,
create the folder first and upload individual files into it:

1. **Add file** → **Create new file**, filename `assets/placeholder.txt`. Typing
   the `/` creates the directory. Commit.
2. Click into `assets` so the breadcrumb reads `mergitur.github.io / assets /`.
3. **Add file** → **Upload files**, drag in the individual files, commit.
4. Delete `placeholder.txt` once the real files are in — GitHub removes a
   directory that becomes empty, so do this last.

## Deployment

GitHub Pages, Settings → Pages → *Deploy from a branch*, branch `main`, folder
`/ (root)`. Every commit to `main` publishes within about a minute. There is no
staging environment; to preview locally instead:

```sh
python3 -m http.server 8000
```

and open <http://localhost:8000>. Use a server rather than opening the file
directly — `file://` behaves differently around font loading and relative
paths, so it is not a faithful test.

## Checks worth running after a change

- Visit `assets/portrait.png` directly; a 404 there means the asset tree did
  not upload.
- Confirm the headings render in Newsreader, not Georgia. If they do not, the
  fonts are missing or misplaced.
- Click every navigation item; a link to a section you deleted fails silently.
- Hard-reload with Ctrl+Shift+R, since the browser caches aggressively.

## Licence

Site content © Julio Hernández-Castro. Bundled typefaces are under the SIL Open
Font License 1.1; see the licence files in `assets/fonts/`.
