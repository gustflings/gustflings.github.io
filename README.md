# gustflings.github.io

Personal homepage of Huang Can, live at **https://gustflings.github.io**.

The site is plain HTML and CSS with no build step and no template.

## Files

| File | What it holds |
| --- | --- |
| `index.html` | All page content: About, Education, Projects, Experience, Skills & Awards, Contact |
| `style.css` | Layout, colors, and the mobile layout (`@media (max-width: 600px)`) |

## Run locally

Open `index.html` directly in a browser, or start a local server from the repository folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

## Edit

- Each section in `index.html` is a `<section>` with an `id` (`about`, `education`, `projects`, …). The navigation links point to these ids.
- To add a project, copy an `<article class="card">` block inside the Projects section.
- Colors are defined once at the top of `style.css` under `:root`.

## Deploy

GitHub Pages serves the site from the `main` branch, root folder (Settings → Pages → Deploy from a branch).
Every push to `main` redeploys it; check the **Actions** tab for a green check.

## Contributing

Issues and pull requests are welcome. Please keep changes to how the site works and looks; the personal content (introduction, education, projects) is the owner's.
