# Instructions for Codex
- Product owner: project 67. Main deliverable: static mobile-first party card game in Russian. Do not invent extra features.
- Read README.md and docs/08-UX-UI.md, 09-design-system.md, 10-STATE-AND-ACCEPTANCE.md first. Then original bible/deck/visual system and references. New production docs supersede conflicting older instructions. Preserve data/mid.json and image ID mapping.
- First build only Mid; Lite/Hard display unavailable until content actually exists. All runtime navigation must work without backend. Prefer vanilla JS and minimal dependencies.
- Do not use raster brand boards as UI. Real HTML text, CSS shapes, separate mascot WebP. Preserve category color mapping and distinct participation tag. No writing answers or accounts.
- Use official fonts according to docs; retain licenses. Do not commit unauthorized commercial fonts.
- Implement session state machine as specified; add unit tests for shuffle, history, completion, skip, reset and storage. Validate content and file paths. Test mobile dimensions, reduced motion, accessibility. Do not claim tests were run if they were not.
- Keep docs, master sheets, QA previews out of runtime build. Never auto-deploy to a user's repo unless explicitly asked. Report known issues and missing features.
