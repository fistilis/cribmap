# cribmap: rules for Claude

Public, Apache-2.0. Never add content from published adventures (names, plot, maps). Campaign content lives in private repos.

- Pull before changing anything. Small commits, `git commit -s`, no force-push.
- The add-on is static files in `owlbear/`, loading the Owlbear SDK from esm.sh. There's no build step.
- `owlbear/manifest.json` must stay minimal: `description` ≤ 128 characters, root-absolute paths (`/cribmap/owlbear/...`). Owlbear rejects or silently ignores anything else. Bump `version` on every change; users bypass the cache with `manifest.json?v=NNN`.
- Reloads must protect GM edits. Every loader-written item carries `srcHash`. Items edited or deleted in Owlbear are skipped unless the GM ticks "Overwrite". Never weaken this.
- Before pushing: `node tools/validate.mjs examples/*.json`, plus `node --check` on the JS (swap the esm.sh import for a stub).
