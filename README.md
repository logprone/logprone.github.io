# logprone.github.io

A plain HTML blog served by GitHub Pages. No build step.

## Writing a new post

1. Copy `_drafts/post-template.html` to `posts/your-post-slug.html`.
2. Change the `<title>`, the description, the `<h1>`, the date and the paragraphs.
3. Add a line for it at the top of the list in `posts/index.html` and on the home page (`index.html`):

   ```html
   <li><time datetime="2026-12-06">Dec 6, 2026</time><a href="posts/your-post-slug.html">Post title</a></li>
   ```

   In `posts/index.html` the link is `your-post-slug.html` (no `posts/`), and a new year gets its own `<h2>`.
4. Commit and push to `main`. The site updates in a minute or two.

`_drafts/` is not published, so drafts can live there.

## Layout

- `index.html`: home page
- `posts/`: writing
- `summaries/`: book notes
- `apps/`, `things/`: the "Apps I use" and "Things I use" lists
- `css/styles.css`: all the styling, with light and dark modes
- The 2023 URLs (`posts/postMain.html` and friends) redirect to the new pages.
