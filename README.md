# Invertis University — B.Sc. (Honours) Reference Site

A small multi-page static site covering B.Sc. (Honours) Physics, Chemistry
and Mathematics at Invertis University, Bareilly — syllabus, fees,
eligibility, career paths and programme outcomes, each on its own page.

## Files

```
index.html        Home page — links to all three subjects
physics.html       B.Sc. (Hons.) Physics
chemistry.html     B.Sc. (Hons.) Chemistry
mathematics.html   B.Sc. (Hons.) Mathematics
assets/style.css   Shared styling (each subject gets its own accent colour)
assets/main.js     Small script for mobile nav + footer year
```

## Publish it on GitHub Pages

1. Create a new repository on GitHub (e.g. `invertis-bsc-honours`).
2. Upload all the files above, **keeping the folder structure** (the
   `assets` folder must sit next to the HTML files).
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Pick the `main` branch and `/ (root)` folder, then **Save**.
6. After a minute, the site is live at:
   `https://<your-github-username>.github.io/<repo-name>/`

No build step and no dependencies — just static HTML/CSS/JS.

## About the content

Programme details (fees, eligibility, syllabus links, career paths,
programme outcomes) are summarised from the official Invertis University
website, mainly:

- https://www.invertisuniversity.ac.in/ug-programmes/bsc-in-physics-honors
- https://www.invertisuniversity.ac.in/ug-programmes/bsc-in-chemistry-honors
- https://www.invertisuniversity.ac.in/ug-programmes/bsc-in-mathematics-honors

The "Download PDF" syllabus buttons on each subject page link **directly to
the official PDF files hosted on invertisuniversity.ac.in** — they aren't
copied into this site, so they'll always reflect whatever the university
currently has published there. Fees, seats and syllabi can change over
time, so the site includes a disclaimer pointing back to the official pages
and recommending visitors double-check before making admission decisions.

This is an unofficial, informational site — it is not affiliated with or
endorsed by Invertis University.

## Editing content

Each subject's content lives entirely inside its own HTML file (no
templating), so you can open `physics.html`, `chemistry.html` or
`mathematics.html` directly and edit the text, fee tables, or PDF links.
Shared look-and-feel (colors, fonts, spacing) lives in `assets/style.css` —
look for the `:root` and `body[data-subject="..."]` blocks near the top to
adjust the accent color for each subject.
