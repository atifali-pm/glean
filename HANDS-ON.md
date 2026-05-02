# Glean HANDS-ON

Kickoff guide for the next Claude Code session. Read this first, top to bottom, before touching any code.

## Screenshots

When you hit a UI milestone (popup summarizing a real Wikipedia page, side-panel explanation of a selection, draft-reply box overlaying a Gmail compose window, settings page with the Claude key flow, etc.), capture a screenshot and save it to `/screenshots/` at the repo root. Use descriptive filenames like `01-popup-summary.png`, `02-explain-selection.png`, `03-draft-reply.png`, `04-settings.png`.

**Embed every screenshot in README.md** via relative markdown image refs. A public repo with screenshots embedded in the README is a complete portfolio artifact. **A live deploy URL is not applicable here; the deliverable is a published browser extension on Firefox AMO + Edge Add-ons.**

`/screenshots/` is the canonical location for source images. The portfolio-maintainer at `~/projects/portfolio/.claude/agents/portfolio-maintainer.md` looks here when deciding whether to promote to atifali.pages.dev. No screenshots = the project does not qualify.

## Preflight

Before Phase 1 starts, confirm:

- [ ] Node 22 available (`node --version` returns v22.x; mise should resolve this; remember `/usr/bin/node` is v12 and shadows mise on non-interactive shells, prepend mise bin if needed)
- [ ] `pnpm` working
- [ ] Chrome installed (for development testing of the unpacked extension)
- [ ] Firefox installed (for AMO submission testing)
- [ ] Edge installed (for Edge Add-ons submission testing)
- [ ] Groq API key in hand (free tier, default model: Llama 3.3 70B Versatile)
- [ ] Optional: Anthropic API key for Claude path (BYO)
- [ ] Privacy policy stub ready to host on atifali.pages.dev (required for Firefox AMO + Edge listing)

## Stack (locked in by the idea memory)

- Manifest V3 + TypeScript
- Vite + `@crxjs/vite-plugin` for the extension build pipeline
- Tailwind for the popup and side-panel UI
- Groq SDK in the background service worker (default, free)
- Anthropic SDK as alternate path (BYO Claude key)
- `chrome.storage.local` for settings + history
- No backend in v1. Phase 4 optional sync via Auth.js + Vercel + Neon is deferred.

## Phase 1 kickoff prompt (paste this into the next Claude session)

```
Build Phase 1 of Glean: AI Browser Companion for Summarize and Reply.

Goal: Manifest V3 scaffold + Summarize tab feature. By end of phase, clicking the extension icon on any web page shows a popup with three bullets and a one-sentence TL;DR generated from the page content.

Stack: Manifest V3 + TypeScript + Vite + @crxjs/vite-plugin + Tailwind. Groq SDK in the background service worker. chrome.storage.local for settings.

Tasks:

1. Initialize the Vite project with `@crxjs/vite-plugin`. Pin Node 22.

2. Write the Manifest V3 config with permissions: `activeTab`, `scripting`, `storage`, host permissions for `<all_urls>`.

3. Build the popup (popup/index.html, popup/main.tsx) with a "Summarize" button and an output area.

4. Write the content script (content/main.ts) that extracts the main readable text from the active page (use Readability.js or a lightweight body-text extractor).

5. Write the background service worker (background/main.ts) that receives the page text, calls Groq with a structured "give me 3 bullets and a 1-sentence TL;DR" prompt, and returns the result.

6. Wire the popup → service worker message passing (chrome.runtime.sendMessage / onMessage).

7. Render the result in the popup with Tailwind styling.

8. Build with `pnpm build`, load the unpacked extension from /dist into Chrome (chrome://extensions → Developer mode → Load unpacked), and verify the summary works on a real Wikipedia article and a long blog post.

9. Capture screenshots: 01-popup-summary.png (popup with a real summary visible), 02-extension-loaded.png (chrome://extensions showing Glean enabled). Save to /screenshots/. Embed in README.md.

10. Commit each logical step. NO Co-Authored-By lines. Imperative messages ("scaffold Vite + crxjs", "add manifest", "wire summarize flow").

Hard rules:
- README must NOT contain setup, license, ERD, or tech stack sections. Features + phases + screenshots only.
- No clone framing. Glean is an AI Browser Companion, not a ChatGPT extension clone.
- No co-author in commits, ever.

Stop after Phase 1 ships. Phase 2 (Explain selection) is a separate session.
```

## Full phase plan

- [ ] **Phase 1: Manifest V3 scaffold + Summarize tab**
- [ ] **Phase 2: Explain selection (right-click context menu + side panel)**
- [ ] **Phase 3: Draft reply (text input detection + tone picker + paste-ready output)**
- [ ] **Phase 4: Settings + history + provider toggle (Groq default, BYO Claude key)**
- [ ] **Phase 5: Listing prep + submit to Firefox AMO + Edge Add-ons**

## Demo data theme

The extension itself is the demo. Phase 1 verification uses a real Wikipedia article. Phase 3 verification uses a real Gmail compose window or a LinkedIn post composer.

## Distribution paths

- **Firefox AMO:** free, no fee. Primary launch target.
- **Edge Add-ons:** free, no fee. Secondary launch target.
- **Chrome Web Store:** $5 one-time developer fee. Optional, skip for v1.
- **Self-host as `.crx` / `.zip`:** free, used for the demo video.

## Known gotchas

- **Manifest V3 background scripts** are service workers, not persistent pages. They get killed and revived. State must live in `chrome.storage` or be re-derivable on wake.
- **Groq free tier** caps at 30 req/min per model. Cache popular page summaries by URL hash.
- **Readability.js** is the safest body-text extractor for arbitrary pages. Mozilla's lib is the canonical one.
- **Cross-origin `fetch`** from a service worker requires the host to be in `host_permissions`. Groq's API endpoint must be allowed.
- **AMO review** can take 1-7 days for new extensions. Edge Add-ons usually approve within 1 day.
- **/usr/bin/node is v12** on this machine and shadows mise on non-interactive shells. If `node --version` returns v12, prepend mise bin to PATH.

## Hard rules (locked in)

- No co-author lines in any commit. CRITICAL.
- README contains features, phases, and screenshots only. No setup, license, ERD, or tech stack section.
- No clone framing. Describe Glean as "AI Browser Companion for Summarize and Reply", not as a ChatGPT extension clone or any other clone.
- Screenshots live in `/screenshots/` at the repo root and are embedded in README via relative paths.
- v1 is fully client-side. No backend. Privacy-first positioning is part of the value prop.
