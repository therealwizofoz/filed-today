# Filed.Today

A terse three-desk news wire: U.S. national news, the Trump administration, and the war in Iran.
Headline, one line, source link. No build step — it's a single self-contained `index.html`.

## Publish it on GitHub Pages

```bash
# 1. Create the repo on github.com (name it whatever you like, e.g. filed-today), then:
cd filed-today-site
git init -b main
git add .
git commit -m "Filed.Today — first filing"
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

Then in the repo on GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.**

A minute later it's live at `https://<your-username>.github.io/<your-repo>/`.

## Updating it

All the content lives in the `ITEMS` array inside the `<script>` block at the bottom of
`index.html`. Each entry looks like:

```js
{ desk: "iran",            // "us" | "potus" | "iran"
  stamp: "Aug 24",         // dateline, or "Recent" if the source gives no date
  lede: true,              // optional — renders the item larger
  hed: "Headline goes here",
  dek: "One factual sentence.",
  src: "CNN",
  url: "https://..." }
```

Edit, commit, push — Pages redeploys on its own.

## Notes

- Fonts load from Google Fonts; everything else is inline. No dependencies, no tracking.
- Light and dark themes both follow the visitor's system setting.
- Every item links back to the original report. The one-line summaries are compressions and
  lose nuance by design — follow the link before relying on anything here.
