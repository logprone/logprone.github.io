# logprone.github.io

A plain HTML blog served by GitHub Pages. No build step.

## Writing a new post

1. Copy `_drafts/post-template.html` to `posts/your-post-slug.html`.
2. Change the `<title>`, the description, the `<h1>`, the date and the paragraphs.
3. In `posts/index.html`, add a row for it right under the first section: copy the existing `<section class="grid row">` block and change the title, tags, link and opening lines (links there start with `../posts/`).
4. On the home page (`index.html`), replace the single post row with the new post, since the home page shows only the latest one (links there start with `posts/`).
5. Commit and push to `main`. The site updates in a minute or two.

`_drafts/` is not published, so drafts can live there.

## Layout

- `index.html`: home page
- `about/`, `made/`: About me and Things I made (placeholders for now)
- `posts/`: posts
- `travel/`: Travelogues (placeholder for now)
- `summaries/`: book notes
- `apps/`, `things/`: the "Apps I use" and "Things I use" lists
- `css/styles.css`: all the styling, with light and dark modes
- The 2023 URLs (`posts/postMain.html` and friends) redirect to the new pages.
