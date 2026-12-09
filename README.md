# AI hot trends

A slide deck for a short tech talk about AI, built as a single web page.

Four topics:

1. **Today's reverse engineering** (3 min)
2. **Hacking with AI** (2 min)
3. **Burning tokens around the clock** (5 min+)
4. **Licensing** (2 min)

## Presenting

- **→ / Space / Page Down:** next slide
- **← / Shift+Space / Page Up:** previous slide
- **↑ / ↓:** scroll a slide that is taller than the screen
- **Home / End:** first / last slide
- Click a topic on the cover to jump straight to it.

Press **F11** for full screen. With your system's *reduce motion* setting on, all transitions become plain fades.

## Run it locally

Open `site/index.html` in a browser. No build step.

Bootstrap, Google Fonts and the YouTube thumbnails load from the internet, so you need a connection.

## Publish on GitHub Pages

The workflow in `.github/workflows/pages.yml` publishes the `site/` folder on every push to `main`.

1. Push this repository to GitHub.
2. In the repository, go to **Settings → Pages → Build and deployment** and set **Source** to **GitHub Actions**.
3. Push to `main` (or run the workflow from the **Actions** tab). The page appears at `https://<user>.github.io/<repository>/`.

## Layout

```
site/
  index.html   the whole deck: markup, styles and scripts
  img/         game art and logos used by the slides
images/        other pictures, not published
topics.md      the talk's notes
```
