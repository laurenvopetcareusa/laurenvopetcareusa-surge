# Laurenvo Pet Care USA — Surge site

Static HTML blog on Surge (free plan). Added Dec 12, 2026 as part of the
Adsterra expansion: full HTML control, ads allowed, weekly posting
(Saturdays).

- Live URL: https://laurenvopetcareusa.surge.sh/
- Source repo: https://github.com/laurenvopetcareusa/laurenvopetcareusa-surge
- Local files: ~/workspace/goals/laurenvo-pet-care-usa-blog/surge-site/
  (this folder is the git repo; post-template.html is gitignored, local only;
  publishable files live in site/)
- Auth: Surge is CLI-only (no web dashboard). Heshan created the account
  (laurenvomarketingllc@gmail.com) and minted a scoped token for
  laurenvopetcareusa.surge.sh; the token lives ONLY as the SURGE_TOKEN
  GitHub Actions secret in the repo above. Dash never sees it.
- Deploy: GitHub Actions (.github/workflows/deploy.yml) runs
  `npx surge@latest ./site laurenvopetcareusa.surge.sh` on every push to main.

## Weekly publish process (Saturdays, in the daily blog run)
1. Write the post from post-template.html into site/ (answer-first style,
   Key Takeaways, question headings, tables, vet red flags, FAQs, Sources
   as real hyperlinks).
2. 1–3 live-verified laurenvo.com links. Portrait featured image: save the
   image file in site/ and reference it by relative path.
3. Add the post card to site/index.html and the URL to site/sitemap.xml
   (clean URLs, no .html — Surge serves clean URLs automatically).
4. git add -A && git commit && git push — GitHub Actions deploys to Surge.
   Check the workflow run succeeded (gh run list / gh run watch).
5. Verify the post loads live, pin it on Pinterest (board by topic, 8–10
   hashtags), log a Work Log row with Site = Surge.
6. Request indexing in Google Search Console once the property is verified
   (HTML file method). Until then, verify live only.

## Ads
Adsterra code goes in the <head> (popunder/social bar) or body (banner/
native) of site/index.html and every post page once Heshan provides the
codes. Track status in the "Adstera Records" Google Sheet.
