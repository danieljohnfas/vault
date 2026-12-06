# 🏥 HentaiVault Weekly Health Report — 2026-12-06

_Generated automatically every Sunday. Review actions logged below._

---

## 📋 GitHub Actions — Last 7 Days

| Workflow | ✅ Pass | ❌ Fail | Last Run | Status |
|---|---|---|---|---|
| 🟢 📊 Weekly Health & Security Review | 0 | 0 | 2026-12-06 | in_progress |
| 🟢 🩺 Daily Deadlink Checker | 5 | 0 | 2026-12-06 | in_progress |
| 🔴 🗓️ Daily Site Addition | 5 | 1 | 2026-12-06 | success |
| 🟢 🛡️ Minor-safety sweep | 8 | 0 | 2026-12-06 | success |
| 🟢 🤖 SEO Auto-Monitor & Auto-Fix | 9 | 0 | 2026-12-06 | success |
| 🟢 🕵️ Scout V3 | 9 | 0 | 2026-12-06 | success |
| 🟢 📣 Release listings & IndexNow | 5 | 0 | 2026-12-05 | success |
| 🟢 🛠️ Ops (one-off production tasks) | 2 | 0 | 2026-12-02 | success |
| 🟢 🚀 Deploy Worker | 3 | 0 | 2026-12-01 | success |
| 🟢 📚 SEO Historical Analysis | 1 | 0 | 2026-11-30 | success |

## 🗄️ Cloudflare D1 Database

| Metric | Value |
|---|---|
| Total sites | **4747** |
| New this week | **107** |

**Category Breakdown:**

| Category | Count |
|---|---|
| Adult Tubes & Studios | 3601 |
| Creator Platforms | 299 |
| Hentai Streaming | 147 |
| Manga & Doujinshi | 144 |
| Games & Visual Novels | 138 |
| Anime Streaming | 114 |
| Communities & Forums | 104 |
| Immersive & Interactive | 93 |
| Downloads & Torrents | 66 |
| Image Boards (Boorus) | 38 |
| Adult Studios | 1 |
| Communities | 1 |
| Manga/Doujin | 1 |

## 📋 Site Discovery Queue

_sites-queue.json not found — daily-add pipeline may be broken._

## ⚡ Cloudflare Worker Health

| Metric | Value |
|---|---|
| Total requests (7d) | **33,519** |
| Total errors (7d) | **80** |
| Error rate | 🟡 **0.24%** |

## 🔒 Security & Config Audit

**Hardcoded Secrets Scan (src/index.js):**

🟢 No hardcoded ad key fallbacks detected
🔴 /api/config origin guard MISSING — ad keys exposed publicly
🟢 No 308 redirects found
🟢 No deprecated escape() usage detected
🔴 Blog post missing from sitemap: /blog/nhentai-alternatives-2026
🔴 Blog post missing from sitemap: /blog/best-streaming-2026
🔴 Blog post missing from sitemap: /blog/best-doujin-sites-2026
🔴 Blog post missing from sitemap: /blog/free-manga-guide
🔴 Blog post missing from sitemap: /blog/hanime-alternatives-2026
🟢 Honeypot tarpit has rate limiting

**Total issues found: 6**

## 📝 Recent Commits (Last 7 Days)

```
96f0433 2026-12-06 🤖 seo-bot: auto-fixes & status report [2026-12-06 07:16 UTC] [skip ci]
5d9d220 2026-12-05 🤖 seo-bot: auto-fixes & status report [2026-12-05 20:20 UTC] [skip ci]
d91aff3 2026-12-05 🤖 seo-bot: auto-fixes & status report [2026-12-05 07:28 UTC] [skip ci]
3d3fe58 2026-12-04 🤖 seo-bot: auto-fixes & status report [2026-12-04 20:41 UTC] [skip ci]
415cd4e 2026-12-04 🤖 seo-bot: auto-fixes & status report [2026-12-04 07:47 UTC] [skip ci]
e86798a 2026-12-03 🤖 seo-bot: auto-fixes & status report [2026-12-03 06:58 UTC] [skip ci]
435d311 2026-12-02 🤖 seo-bot: auto-fixes & status report [2026-12-02 02:03 UTC] [skip ci]
97144e3 2026-12-01 perf(d1): share the link snapshot through KV and cache listing counts
a380e44 2026-12-01 ops: add read-only d1-health diagnostic task
2b9732d 2026-12-01 fix(sitemap): serve last good sitemap instead of 503 when D1 fails
5f1a4a2 2026-12-01 🤖 seo-bot: auto-fixes & status report [2026-12-01 01:48 UTC] [skip ci]
9fde4b5 2026-11-30 chore(seo): historical analysis report [2026-11-30]
92f1c07 2026-11-30 🤖 seo-bot: auto-fixes & status report [2026-11-30 07:57 UTC] [skip ci]
a67880d 2026-11-29 🤖 seo-bot: auto-fixes & status report [2026-11-29 20:24 UTC] [skip ci]
03009b3 2026-11-29 📊 analytics: full multi-source report [2026-11-29 17:34 UTC]
```

## 🔍 SEO Quick Checks

🟢 robots.txt exists
🟢 No HTTP href links found in HTML source files

