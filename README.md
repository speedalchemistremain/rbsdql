> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# QuantLab Quantitative Learning Site

Live site: https://quantlabshark.github.io/

The site uses public static pages. No registration or login is required to read courses or solutions. All article content, tables of contents, full-text search, illustrations, and code attachments are provided by GitHub Pages. The site does not connect to a backend database.

## Content

`tools/content/articles/` holds 744 articles: 66 systematic course lessons, 394 foundational theory units, 136 topic-specific lessons, 100 interview and written-test units, and 48 reference and practice materials. Article bodies and attachment configurations are edited in the individual JSON files; the table of contents and groupings are stored in `tools/content/`. No user profiles, private notes, or account records are stored.

`source-quant/` contains entry pages and downloadable attachments. `themes/quant-lab/` contains layouts and browser interactions. `lib/static-content.cjs` and `scripts/static-content.js` generate standalone pages from articles. Old `/read/?slug=...` links open the corresponding static page at `/read/文章名/`.

The site retains catalog search, course pagination, theme color schemes, chapter navigation, collapsible solutions, shark tips, image zoom, code copying, and attachment downloads. Login, the personal center, backend editing, database comments, private notes, growth records, and visit counts have been removed.

## Build and publish

```powershell
npm ci
npm run build -- --force
npm run check
npm run preview
```

The preview URL is http://127.0.0.1:4175/. The build generates `docs/`. After you commit and push to the organization repository, GitHub Pages publishes from `main:/docs`. The build does not require a database account, keys, or online services. The full-text search index is generated together with the article content.

## Local market data

`tools/tushare_fetch.py` reads the token from the local environment variable `TUSHARE_TOKEN` or from `.env`, and writes data to the ignored directory `.quantlab-work/market-data/`. The public site contains only token-free sample and teaching data.

---

**📡 free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
