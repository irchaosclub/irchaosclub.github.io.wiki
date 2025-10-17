# IRCC Wiki — Publishing Posts (Internal & External)

This repo is a Hugo site deployed via GitHub Pages. Posts live under `content/posts/` and are discovered by the home page, tag facet, and search UI. This page explains:

* which front-matter fields are required/optional,
* how to publish an **internal** post (full article in our site),
* how to publish an **external** post (linking out),
* how images & code blocks work,
* and the PR → publish flow on GitHub Pages.

---

## Where posts live

* **Internal post (preferred):**
  Create a *page bundle*: `content/posts/<slug>/index.md`
  Put any images or attachments alongside `index.md` in the same folder.
* **External link post:**
  Same location, but the file usually contains only front matter.

> The **slug** (folder name) becomes the URL path. Keep it lowercase with hyphens.

---

## Front matter schema

These fields are read by the list view (`index.html`), filters, and the post template:

### Required (for all posts)

* `title` — The display title shown everywhere.
* `date` — Publish date (ISO8601, UTC recommended). Powers sorting and “time range” filters.
* `authors` *(array)* or `author` *(string)* — Shown as pills, used by the “Contributors” facet.
* `description` *(string)* — Short summary used in the right-side **Details** panel on the home page.
  If omitted, we fall back to Hugo’s `.Description` or `.Summary`, which may be truncated or “half-baked.”
* `readingTime` *(integer)* — The amount of time, in minutes, you think it will take to read your article.
### Required (only for external link posts)

* `external` — Absolute URL to the article you’re linking to.
  When present, the UI labels the row as **external** and the list links out.

### Recommended

* `tags` *(array of short, lowercase strings)* — Used by filters & chips; max three show in the table.

### Optional (supported by the post page ribbons/UI)

* `query` *(string)* — Shown under the **Query** ribbon at the top of a post.
* `timerange` *(string)* — Shown under the **Time** ribbon (e.g., `2025-10-10..2025-10-12`).
* `draft` *(bool)* — Hugo will hide drafts unless you run with `-D`.

---

## Templates: copy-paste front matter

### Internal post

```yaml
---
title: "Memory hints that hide in plain sight"
date: 2025-10-12T09:05:43Z
authors: ["humpty_tony"]
tags: ["dfir", "memory"]
description: "Subtle memory artifacts that kick off useful DFIR pivots."

# draft: true
---
```

Then write markdown content under the front matter. Images: see below.

### External post

```yaml
---
title: "External test"
date: 2025-10-12T09:05:43Z
authors: ["humpty_tony", "BunchOfWetFrongs"]
tags: ["dfir", "memory", "bleh", "bleh2", "bleh3"]
description: "Link-only post that points to an external article."
external: "https://example.com/blog/shadow-copies-collisions"
---
```

No body content required. The list will show an **external** pill and open in a new tab.

---

## Images (internal posts)

Use page bundles so paths are simple:

```
content/
  posts/
    memory-hints/
      index.md
      triage.png
      tiny-gif.gif
```

In `index.md`, reference images with relative paths:

```md
![triage view](./triage.png)
```

Hugo will copy them as part of the page. All images auto-scale to the container on mobile.

> Tip: Prefer PNG/JPG/WebP; keep widths ~1400–1800px; use descriptive alt text.

---

## Code blocks

Use fenced code blocks. Syntax highlight works via Hugo’s highlighter/theme.

<pre>
```bash
vol.py -f mem.vmem windows.psxview | grep False
```

```kusto
Security
| where EventID in (4688, 10)
```
</pre>

Long lines will scroll horizontally inside the code block on mobile (no layout break).

---

## Writing guidelines (what the UI expects)

* **Titles**: concise; title case or sentence case—be consistent.
* **Authors**: prefer the `authors: ["name1","name2"]` array. The list view pills rely on it.
* **Tags**: short, lowercase nouns (`memory`, `telemetry`, `windows`). Avoid duplicates/synonyms.
* **Description**: one or two sentences. This is what readers see in the right-hand **Details** panel on the landing page.
* **Query/Time ribbons**: optional, but handy for reproducibility.
* **Reading Time**: The amount of time you think the reader will take to go through your article.

---

## Preview locally

1. Install Hugo (extended).
2. Run:

```bash
hugo server -D
```

* Visit [http://localhost:1313/](http://localhost:1313)
* Switch themes using the top-right menu to sanity-check contrast.
* Test mobile with your browser devtools (Pixel/iPhone presets).

---

## GitHub PR → Publish flow

The site is built by GitHub Pages from the default branch.

1. **Create a branch**
   `git checkout -b post/<short-slug>` (e.g., `post/memory-hints`)

2. **Add your post**

   * Internal: `content/posts/<slug>/index.md` (+ images in same folder)
   * External: `content/posts/<slug>/index.md` with only the front matter above

3. **Preview locally** (see above), lint your front matter, and check:

   * Title, date, authors, tags render correctly on the **home** table
   * Description appears in the **Details** panel
   * External posts show the **external** pill and open in a new tab
   * Outline (H2/H3) is reasonable on mobile (no super-long headings)

4. **Commit & push**

   ```bash
   git add content/posts/<slug>
   git commit -m "post: <short title>"
   git push -u origin post/<short-slug>
   ```

5. **Open a Pull Request**

   * PR title: `post: <Title>`
   * In the PR description, paste the front matter and a screenshot if useful.

6. **Review & merge**

   * CI/Pages build will run after merge.
   * GitHub Pages publishes automatically; allow a minute or two and hard-refresh the site.

> If the post should **not** go live immediately, set `draft: true` and note it in the PR. Remove the flag (follow-up PR) when ready.

---

## Troubleshooting

* **Description not showing in Details:** Ensure the field is `description:` (exact key). We prefer this over `.Summary`.
* **Authors column overlaps title on the home page:** Keep `authors` as an array; very long author lists will wrap within the column.
* **Mobile horizontal scroll on post page:** Keep H2/H3 headings reasonably short; images auto-scale; tables/long code scroll inside their boxes.

---

## Quick checklist (before PR)

* [ ] `title`, `date`, `authors` present
* [ ] `external` set (only for link posts)
* [ ] `tags` added (2–5), lowercase
* [ ] `description` written (1–2 sentences)
* [ ] `readingTime` added
* [ ] Optional `query` / `timerange` filled if relevant
* [ ] Local preview looks good on desktop & mobile
* [ ] Images referenced via relative paths in a page bundle

That’s it—happy posting!