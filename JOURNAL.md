# JOURNAL

## 2026-12-05

- Created Vitrine mock v1 (scope/landing/dashboard/register) in `docs/mocks/2026-12-05-vitrine/`.
- Extended to v2 full demo (before/after, placements, business model, money flow) in `docs/mocks/2026-12-05-vitrine-v2-full-demo/`; original folder overwritten in place before commit, so v1 HTML is not preserved as a separate snapshot (only `docs/mocks/2026-12-05-vitrine/shot.png` remains from v1).
- Created v3 snapshot `docs/mocks/2026-12-05-vitrine-v3-freemium/` adding freemium entry flow (free to join/browse, pay only on approved live placement) to clarify "how they pay".
- Created v4 snapshot `docs/mocks/2026-12-05-vitrine-v4-integrations/` adding "in the wild" product mockups (journal, dev tool, newsletter, mobile app) and platform integrations (JS tag, SDK, newsletter block, API, VAST/SSAI, partner platforms) plus moat note.
- Added `docs/market-analysis.md` (competitor/market verdict) and root `index.html` + `README.md` for static deploy/preview. No remote, no deploy.

## 2026-12-06

- Created v5 demo `docs/mocks/2026-12-06-vitrine-v5-readymag-demo/` — full marketing-style demo page with Readymag as the example advertiser (campaign brief, placements, before/after, advertiser dashboard), reusing v4 tokens.
- Created v6 `docs/mocks/2026-12-06-vitrine-v6-client-app/` — client-site demo per owner request: seven literal app screens (Overview, Campaigns, New campaign, Creatives, Publishers, Reporting, Billing), one exact visual per slide, no explanatory prose. Same Readymag account and fictional campaign data as v5 for consistency.
- Verified v6 with headless-Chrome full-page capture (`shot-full.png`, 1440×5199 after crop); all seven frames render.
- Created v7 `docs/mocks/2026-12-06-vitrine-v7-ads-experience/` — the "digital ads communication experience": five literal screens of the ad journey (Grid & Ink article with sidebar unit, Indie Stack homepage with leaderboard + footer bar, Studio Notes native newsletter unit, Readymag landing where the click lands, trial day 1 in the Readymag account). Reader sees 01–03, clicks, lands on 04, converts on 05. Verified with headless-Chrome capture (`shot-full.png`, 1440×3973).
- Recorded pursue score 7/10 in `docs/market-analysis.md` (niche business, concierge-pilot next proof; stop signal = more mocks without advertiser money).
- Replaced root `index.html` redirect with a mock index linking v2–v7 + market analysis; updated `README.md` to point at the index and v7 as latest. Push authorized by owner this turn.
