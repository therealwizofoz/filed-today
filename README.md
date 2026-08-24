# Filed.Today

A terse three-desk news wire: U.S. national news, the Trump administration, and the war in Iran.
Headline, one line, source link. No build step — it's a single self-contained `index.html`.

Live at: https://therealwizofoz.github.io/filed-today/

## Publishing

The repo is already initialized, committed, and pointed at
`https://github.com/therealwizofoz/filed-today.git`. To push:

```bash
cd ~/Documents/FiledToday
git push -u origin main
```

If that's the first push, create the empty repo at https://github.com/new first —
name it `filed-today`, and do **not** add a README or .gitignore.

Then on GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save.**

After the first setup, publishing any later change is just:

```bash
cd ~/Documents/FiledToday
git add -A
git commit -m "Refile $(date +%Y-%m-%d)"
git push
```

## Editing the wire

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

The desk counts, the volume bars, and the item tally in the masthead all derive from that
array — nothing else needs touching. The sidebar timeline and the masthead date stamp are
plain HTML, edited directly.

## Notes

- Fonts load from Google Fonts; everything else is inline. No dependencies, no tracking.
- Light and dark themes both follow the visitor's system setting.
- Every item links back to the original report. The one-line summaries are compressions and
  lose nuance by design — follow the link before relying on anything here.
- This repo is a snapshot. The self-refreshing copy is the Claude artifact, which refiles
  every morning at 7:00 CT; pushing here is a separate, manual step.
