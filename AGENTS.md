# zyvibe.me

Read RULE.md first. Work from current main and preserve unrelated edits. Do not change checkout, webhook handlers, live KV, email infrastructure or DNS without specific authorization.

Before release, validate index.html, JSON-LD and sitemap.xml directly. Check canonical URLs on https://zyvibe.me/, sitemap coverage, structured data, mobile navigation, analytics and active links. Test payment logic offline only. Keep secrets in provider bindings.

Push approved changes to main. Match the Cloudflare production commit to GitHub, purge changed URLs and verify live responses before reporting completion. Never claim an untested result.
