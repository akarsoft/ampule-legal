# Ampule website

https://getampule.app, served by a Cloudflare Worker with static assets (`wrangler.jsonc`), deployed from main by Workers Builds (AMP-231). Static HTML, no scripts, no cookies, no analytics. Paths are relative, so GitHub Pages still serves the same pages at https://akarsoft.github.io/ampule-legal/ until the app and App Store Connect point to the new domain.

- `/` home, `/press/` press kit (`assets/ampule-press-kit.zip`), `/data/` how your data moves (matches the App Store privacy label), `/support/`, `/privacy/`.
- The privacy policy's source text lives in the app repository (docs/privacy-policy.md); keep both in step.
- Screenshots come from the app's snapshot baselines (Tests/Snapshots), the preview from design/store/previews.
