---
title: 'Resume List'
summary: 'Unlisted index of resume/CV files.'
type: page

# Keep this page out of the nav, sitemap, RSS and any list pages.
# It still renders at /resumelist/ — anyone with the URL can open it.
build:
  list: never
  render: always
  publishResources: true

# Theme param: emits <meta name="robots" content="noindex">
private: true

hide_date: true
reading_time: false
share: false
pager: false
---

Every file currently in `static/uploads/`. Newest first. Drop a new PDF into that
folder and it appears here on the next build — nothing to edit on this page.

{{< resumelist ext="pdf" >}}

**This page is unlisted, not protected.** It is excluded from the nav, sitemap, RSS
and search engines (`noindex`), but the URL and every file it links to are publicly
reachable by anyone who knows or guesses them. GitHub Pages serves static files with
no access control — if a file must stay private, don't put it in `static/`.
