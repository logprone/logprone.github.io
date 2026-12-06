# logprone.github.io

A plain HTML blog served by GitHub Pages. No build step.

## Writing a new post

1. Copy `_drafts/post-template.html` to `posts/your-post-slug.html`.
2. Change the `<title>`, the description, the `<h1>`, the date and the paragraphs.
3. Add a row for it near the top of `posts/index.html` and of the home page (`index.html`), right under the first section. Copy an existing `<section class="grid row">` block and change the title, tags, link and opening lines. In `posts/index.html` links start with `../posts/`; on the home page they start with `posts/`.
4. Commit and push to `main`. The site updates in a minute or two.

`_drafts/` is not published, so drafts can live there.

## Layout

- `index.html`: home page
- `posts/`: writing
- `summaries/`: book notes
- `apps/`, `things/`: the "Apps I use" and "Things I use" lists
- `css/styles.css`: all the styling, with light and dark modes
- The 2023 URLs (`posts/postMain.html` and friends) redirect to the new pages.
