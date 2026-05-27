# agencycalltracking.com

Site 29 of the call-tracking review network. Static HTML/CSS/JS, deployed via GitHub Pages. Built by `scripts/build_site29_pages.py`.

## Build details

- **Template:** T29 AgencyCallTracking (editorial / magazine-leaning, warm)
- **Accent:** Brick `#C8553D` / dark `#9E3D2B`, soft `#FBE4DD`
- **Background:** Warm off-white `#FBF8F5`
- **Fonts:** Hanken Grotesk (display) + Inter (body)
- **Cards:** outlined, 8px radius
- **Signature visuals:** client-roster workflow widget (`.roster-flow`, clients to numbers to reporting) + per-client setup checklist (`.setup-checklist`)
- **Author byline:** Owen Marsh (agency owner)
- **Angle:** agency multi-client operations and workflow, how to run call tracking across a client roster
- **Target keyword:** "call tracking for agencies"

## Pages (12)

- `index.html` — homepage / 2026 agency ranking
- `reviews/callscaler/` (#1, 9.4), `reviews/callrail/` (8.5), `reviews/calltrackingmetrics/` (8.3), `reviews/whatconverts/` (8.1), `reviews/invoca/` (7.5)
- `guides/managing-call-tracking-across-multiple-clients/` (~900-word operations guide)
- `about/`, `faq/`, `contact/`, `privacy-policy/`, `terms/`
- No separate methodology page; the four-dimension rubric is folded into the homepage and about page.

## Scoring rubric (4 equal dimensions)

Multi-client management, reporting & client dashboards, white-label, value for money.

## CTA destination

All CallScaler CTAs link to `https://callscaler.com/?ref=agencycalltracking`. Competitor review pages use a soft `.tldr-crosslink` + internal `/reviews/callscaler/` link only (no hard affiliate button), per network convention. The guide uses one affiliate CTA at the bottom.

## Rebuild

```bash
py scripts/build_site29_pages.py
py scripts/lint_site.py agencycalltracking
```

## TODOs before going live

- [ ] Replace placeholder author avatar with a real photo if a named author is used
- [ ] Confirm CallScaler pricing tiers still current ($0 PAYG / $45 Pro / $130 Agency / $400 Pay Per Call)
- [ ] Verify schema with Google's Rich Results Test
- [ ] Set up `editor@agencycalltracking.com` email forwarding
- [ ] Add to `scripts/deploy_all_sites.py` SITES list before deploying
