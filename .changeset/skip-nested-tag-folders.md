---
"@quartz-community/folder-page": patch
---

Notes stored under a subfolder of `tags/` (`tags/plugin/b.md`) no longer get folder pages like `tags/plugin/index`, which sat next to tag-page's `tags/plugin`. `tags/` belongs to tag-page; virtual tag pages were already skipped. A note at `tags/<tag>/index.md` is now rendered by tag-page, with the tag's listing, instead of as a folder page.
