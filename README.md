# Marwin Solomon: personal site

Source for [marwinsol05.github.io](https://marwinsol05.github.io/): a minimal black-and-white site for a Data Scientist and Quantitative Researcher. It is plain HTML and CSS with no build step, no JavaScript and no framework.

## Structure

```
.
├── index.html            About: headline, experience, education
├── portfolio.html        Selected work: eight projects with links
├── skills.html           Skills: six grouped lines
├── css/
│   └── style.css         The only stylesheet, shared by all three pages
├── images/
│   ├── profile.jpg       Portrait shown above the navigation (400 px, displayed at 168 px)
│   ├── background.jpg    Network image fixed behind every page
│   └── <project>.jpg     One thumbnail per project, used on portfolio.html
├── .github/workflows/
│   └── static.yml        Deploys the repository to GitHub Pages on every push to main
└── .gitignore
```

## How the pieces fit together

**Pages.** The three pages are separate HTML files that share one layout: a left column with the portrait, name, location and navigation, and a main column with the page content and footer. Because the layout is identical, moving between pages feels like switching tabs.

**Navigation.** The three links under the portrait (About, Portfolio, Skills) are ordinary links to `index.html`, `portfolio.html` and `skills.html`. The current page is marked with `aria-current="page"`, which the stylesheet renders as a white dot (or an underline on mobile). The portrait links to the home page. The "Next" block at the bottom of About links on to Portfolio and Skills. A "Skip to content" link appears for keyboard users.

**Styling.** `css/style.css` holds everything visual. A fixed `body::before` layer draws `images/background.jpg` behind the page, under a left-to-right black gradient that keeps text readable. The layout is a two-column grid that collapses to one column below 900 px, where the portrait shrinks and the navigation becomes a horizontal row. The two typefaces (Newsreader for headings, Hanken Grotesk for body text) load from Google Fonts, with system fallbacks if they are blocked.

**Images.** `profile.jpg` and `background.jpg` appear on every page. Each project thumbnail in `images/` is used once, on `portfolio.html`, where it is greyscale and turns to colour on hover.

**Footer.** The same footer sits at the bottom of every page: name, city and country, then email, LinkedIn and GitHub, each on its own line.

**External links.** Each project title, thumbnail and link button on `portfolio.html` points to the matching repository, report or notebook on GitHub, nbviewer or Kaggle.

**Deployment.** `static.yml` publishes the whole repository to GitHub Pages whenever you push to `main`. Under Settings > Pages, the source should be set to GitHub Actions.

## Common edits

| To change | Edit |
| --- | --- |
| Headline, experience or education | `index.html` |
| Add or edit a project | `portfolio.html`: copy one `<article class="proj">` block and add its thumbnail to `images/` |
| Skills | `skills.html` |
| Footer or navigation | The same block in all three HTML files, which must stay identical |
| Colours, fonts, spacing | `css/style.css` (colours are white at different opacities on black) |
| Portrait | Replace `images/profile.jpg` with a square image of at least 340 px |
| Background | Replace `images/background.jpg` |

## Run locally

Open `index.html` in a browser, or serve the folder with `python3 -m http.server` and visit `http://localhost:8000`.

## Credits

Typefaces: Newsreader and Hanken Grotesk via Google Fonts. The earlier version of this site used the HTML5 UP "Massively" template; none of its code or assets remain.
