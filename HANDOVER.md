# Handover note

This note is for whoever continues work on Eskil Haakonsson’s architecture portfolio site. The public site is [eskilhaakonsson.com](https://eskilhaakonsson.com). The source lives in this folder and is published from the GitHub repository [EskilHaakon/ehaak.com](https://github.com/EskilHaakon/ehaak.com).

## How the site was made

The site is a static website. There is no build step, no framework, and no package install. Pages are plain HTML, the look is in `style.css`, and the behaviour is in JavaScript. Project lists, project texts, and project images are loaded in the browser from data files.

The layout is a quiet portfolio: the name, an About panel, and a project list on the homepage; each project has its own page with text and images. Light and dark themes are stored in the browser. The typeface used on the site is URW Garamond.

Work on the site has been done by editing these files directly, often with an AI coding assistant in Cursor. Changes are checked in a local browser, then committed and pushed to GitHub. GitHub Pages serves the `main` branch. The file `CNAME` points the custom domain `eskilhaakonsson.com` at that site.

## How to work on it

1. Open this folder.
2. Edit the files described below. Content changes usually belong in `projects.csv`, `project-texts.json`, or `alla bilder på hemsidan/images.csv`, not in the page HTML.
3. Preview through a local server. Opening `index.html` directly as a file will not load the project list, texts, or images, because the browser blocks those requests. From this folder:

   ```bash
   python3 -m http.server 8000
   ```

   Then open `http://localhost:8000/`.
4. When the change is ready, commit the site files and push `main` to GitHub. The live site updates from that push.

A project name has to match exactly in every place it appears: `projects.csv`, the key in `project-texts.json`, the `project` column in `images.csv`, `data-project` on the project page, and `PROJECT_PAGE_PATHS` in both `script.js` and `project-page.js`. `Self–observatory` uses an en dash. `Bachelor's Thesis Exhibitions` uses an apostrophe.

## Structure

```text
index.html                 Homepage
404.html                   Missing-page screen
style.css                  Layout, type, colour, light and dark themes
script.js                  Homepage behaviour
project-page.js            Project-page behaviour
theme.js                   Light and dark theme, loaded on every page
projects.csv               Project list: category, name, year
project-texts.json         Title, type, location, keywords, body, collaboration
icon.png                   Browser tab icon
websitepic.png             Portrait in the About panel
CNAME                      Custom domain
fonts/                     Site fonts. The site uses URW Garamond and URW Garamond Italic
alla bilder på hemsidan/   Project images, the 404 image, and images.csv
mapp för arkitektur portfolio pdf/
                           Portfolio PDF
twelve-views-of-akkajaure/ One folder per project, each with an index.html
fieldharmonics/
bachelors-thesis-exhibitions/
campus-visions/
essays-on-architecture/
self-observatory/
gibraltar-townhouses/
tree-sculptures/
plate-light/
lambda-chair/
venezia-ordinata/
torslanda-bath/
spill-chair/
slottskogen-crossbeams/
```

Each project folder contains only `index.html`. That page is the same layout for every project. The page knows which project it is from `data-project` on the `<body>`. `project-page.js` then fills in the text from `project-texts.json` and the images from `images.csv`.

## Files

### Pages and behaviour

| File | Role |
| --- | --- |
| `index.html` | Homepage. Name, portfolio link, About, and the project list. The tab title is `homepage`. |
| `404.html` | Shown for an unknown address. Tab title is `Page not found`. |
| `*/index.html` | One project page. The tab title is the project name. |
| `style.css` | All visual styling, including the active filter’s italic width (`transform: scaleX(...)` on `.project-filter.is-active`). |
| `script.js` | Homepage: project list, filters, About, and the portfolio download switch. |
| `project-page.js` | Project pages: the same project list and filters, plus project text and images. |
| `theme.js` | Remembers light or dark mode. |

The filter labels `Architecture`, `Publication`, `Objects`, and `All` are written at the top of both `script.js` and `project-page.js`. Change both files if the labels change. The word `Year` beside the filters is set in those same two files.

`PORTFOLIO_PDF_ENABLED` at the top of `script.js` turns the Architecture Portfolio.pdf download on or off. It is currently `false`. The label stays visible, and clicking it does nothing until the value is set to `true`.

`SHOW_IMAGE_CAPTIONS` in `project-page.js` is `false`. Image descriptions in `images.csv` are used as alt text. Set the constant to `true` to show captions.

### Content

`projects.csv` uses a semicolon. Each row is `category;name;year`. Category must be `architecture`, `publication`, or `objects`. The list is sorted by year, newest first.

`project-texts.json` holds the writing for each project. A blank line in `body` starts a new paragraph. Optional fields are `location` and `collaboration`.

`alla bilder på hemsidan/images.csv` lists the images. The live file is comma-separated, with columns `file`, `orientation`, `project`, and `description`. `orientation` is `landscape` or `portrait`. The filename must match the file in that folder, including `.webp`. If a listed file is missing, the project page hides that image.

To add an image: put the `.webp` file in `alla bilder på hemsidan`, add a row to `images.csv`, and reload the project page.

The portfolio PDF belongs in `mapp för arkitektur portfolio pdf` and must be named `Eskil-Haakonsson-Portfolio.pdf`.

### Files that are not part of the live site

These sit in the folder for editing or source work. The website does not read them:

- `projects.xlsx` and `alla bilder på hemsidan/images.xlsx` are spreadsheet copies of the CSV files.
- `tutorial.csv` and `alla bilder på hemsidan/Copy of images.csv` are working copies.
- Photoshop files (`.psd`) in the images folder are source artwork.
- The two `README.txt` files explain the image folder and the PDF folder.
- `.tmp-essays.png` and `.tmp-field.png` are temporary screenshots.
- `.DS_Store` files are macOS folder metadata.

## Adding a project

1. Add a row to `projects.csv`.
2. Add an entry to `project-texts.json` with the same name.
3. Copy an existing project folder, rename it, and set `data-project` and the `<title>` to the project name. Point the stylesheet and scripts at `../`.
4. Add the name and path to `PROJECT_PAGE_PATHS` in both `script.js` and `project-page.js`.
5. Add the images and their rows in `images.csv`.

## Publishing

The repository is on `main` and tracks `origin/main` at `https://github.com/EskilHaakon/ehaak.com.git`. Pushing `main` publishes the site. Leave local working files out of the commit: spreadsheets, Photoshop files, `.DS_Store`, and temporary images.
