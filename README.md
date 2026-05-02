# Glean: AI Browser Companion for Summarize and Reply

A Manifest V3 browser extension that turns any web page into a working surface for AI. Glean reads the page you are on, the text you select, and the input you are typing, then puts a summary, an explanation, or a draft reply one click away. All AI calls run client-side from the extension; no Glean backend sits in the path.

## What Glean does

- **Summarize the current tab.** Click the extension icon and get three bullets plus a one-sentence TL;DR for whatever page is open. Works on long articles, research PDFs, docs, and product pages.
- **Explain any selection.** Right-click highlighted text and pick "Explain with Glean" to open a side panel with a plain-English breakdown.
- **Draft a reply in any input.** On Gmail, LinkedIn, X, Slack web, or any text input, pick a tone (formal, casual, brief) and Glean writes a paste-ready response.
- **Conversation history.** The last 50 interactions are stored locally in the browser. Clearable from settings.
- **Pick your provider.** Groq runs free out of the box (Llama 3.3 70B). Bring your own Anthropic key to route calls through Claude instead.
- **Privacy first.** No telemetry, no analytics, no Glean-owned servers. Calls go from your browser to the LLM provider you chose.

## Phases

1. **Phase 1.** Manifest V3 scaffold and Summarize tab. Vite + crxjs setup, popup UI, content script that grabs page text, background service worker calling Groq, summary rendered in the popup.
2. **Phase 2.** Explain selection. Context menu entry, content script that captures the selection, side-panel UI for the explanation.
3. **Phase 3.** Draft reply. Detect text inputs across major web apps, floating "Glean reply" button, tone picker, paste-ready output.
4. **Phase 4.** Settings, history, provider toggle. Options page, BYO Claude key flow, history view, clear-all action.
5. **Phase 5.** Listing prep and submit. Screenshots, listing copy, privacy policy on atifali.pages.dev, submit to Firefox AMO and Edge Add-ons.

## Distribution

Firefox AMO and Edge Add-ons are both free public listings. Chrome Web Store is optional and carries a one-time developer fee. Glean ships first to AMO and Edge, then adds Chrome after early install momentum.

## Screenshots

![Popup summarize](screenshots/01-popup-summarize.png)
![Explain selection side panel](screenshots/02-explain-selection.png)
![Draft reply in Gmail](screenshots/03-draft-reply-gmail.png)
![Settings and history](screenshots/04-settings-history.png)
