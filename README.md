# Taking Care of Jelly

A one-page care guide for Jelly's dogsitters. Single static HTML file, no build step.

## Editing

Open `index.html` in any editor and change the text directly. To preview,
just double-click the file — it opens in your browser.

After editing, commit the change:

```sh
git add . && git commit -m "Update care guide"
```

## Publishing to GitHub Pages

Free, and the URL stays stable. You need a GitHub account. This repo is
already initialized with commits — it just needs a remote and a push.

1. Create a new **public** repository on GitHub named `taking-care-of-jelly`.
   (Pages is free on private repos only with a paid plan, so public is simplest
   — and this page is meant to be public for sitters anyway.)

2. From this directory:

   ```sh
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
