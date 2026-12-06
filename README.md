# Taking Care of Jelly

A one-page care guide for Jelly's dogsitters. Single static HTML file, no build step.

## Editing

Open `index.html` in any editor. Everything you need to change is wrapped in
`<span class="fill">…</span>`, which renders with a dashed amber underline so
placeholders are obvious at a glance.

Once you've replaced a placeholder with real information, delete the wrapper
but keep the text:

```html
<!-- before -->
<dd><span class="fill">mini goldendoodle</span></dd>

<!-- after -->
<dd>Standard poodle</dd>
```

When every placeholder is filled, nothing on the page will be underlined.

To preview, just double-click `index.html` — it opens in your browser.

## Publishing to GitHub Pages

Free, and the URL stays stable. You need a GitHub account.

1. Create a new **public** repository on GitHub named `taking-care-of-jelly`.
   (Pages is free on private repos only with a paid plan, so public is simplest.
   Don't put anything in here you wouldn't want a stranger to read — see below.)

2. From this directory:

   ```sh
   git init
   git add .
   git commit -m "Jelly's care guide"
   git branch -M main
   git remote add origin https://github.com/<your-username>/taking-care-of-jelly.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages → Source → Deploy from a branch**, pick
   `main` / `root`, save.

4. A minute later it's live at
   `https://<your-username>.github.io/taking-care-of-jelly/`

To update it afterward, edit `index.html` and run:

```sh
git add . && git commit -m "Update" && git push
```

## A note on what goes on this page

A GitHub Pages site is public to anyone with the link, and search engines can
index it. Before publishing, consider leaving out:

- the wifi password
- where the spare key is
- your home address

Those are better sent to the sitter directly. The page already works without
them — delete those list items rather than filling them in.

If you'd rather keep everything on the page, use **Netlify Drop**
(https://app.netlify.com/drop) instead: drag this folder onto the page and you
get an unlisted random URL with no account needed. Still technically public,
but not indexed or guessable. Netlify's free tier also lets you password-protect
a site if you sign up.
