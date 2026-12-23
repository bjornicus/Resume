# Building the resume PDFs

| Source | PDF | Target length |
| --- | --- | --- |
| `README.md` (`index.md` is a symlink to it) | `Bjørn_Hansen_Resume.pdf` | 3 pages |
| `gamedev.md` | `Bjørn_Hansen_GameDev_Resume.pdf` | 2 pages |
| `fullstack_game_dev.md` | `Bjørn_Hansen_Fullstack_GameDev_Resume.pdf` | 2 pages |

## Build

Rebuild the PDFs whenever a source file above, `_layouts/resume.html`, or
`media/resume.css` changes, and commit them with the source change. Jekyll
renders the markdown to HTML, then headless Chromium prints it.

From the repo root:

```bash
export PATH="$(ruby -e 'puts Gem.user_dir')/bin:$PATH"
jekyll build    # writes to _site/ (gitignored)

for p in README:Bjørn_Hansen_Resume gamedev:Bjørn_Hansen_GameDev_Resume \
  fullstack_game_dev:Bjørn_Hansen_Fullstack_GameDev_Resume; do
  chromium --headless --no-sandbox --disable-gpu --no-pdf-header-footer \
    --print-to-pdf="$PWD/${p##*:}.pdf" "file://$PWD/_site/${p%%:*}.html"
  pdfinfo "${p##*:}.pdf" | grep Pages
done
```

Chromium may print `dbus` or SSL errors in a sandbox; they are harmless if it ends
with "bytes written to file".

Check that the page counts match the table, and look over the PDFs before
committing. If one runs long, trim the text first; margins, font size, and
spacing are set in `media/resume.css`.

## Markdown conventions

The stylesheet relies on these:

- `# Name`, then the contact details on the next line
- Dates go in backticks and are placed at the right; use one date per paragraph
- Job titles go in `*asterisks*`, directly above their bullet list
- Skills are one bullet per category: `* __Label:__ item, item`

## One-time setup (Debian/Ubuntu)

```bash
sudo apt-get update
sudo apt-get install -y chromium ruby-full build-essential poppler-utils fonts-lato
gem install --user-install jekyll kramdown-parser-gfm
```

`fonts-lato` matters: without Lato the PDFs fall back to another font and the page
counts may change.
