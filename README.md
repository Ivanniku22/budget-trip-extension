# Budget Trip Finder

A Chrome extension that helps young solo travelers plan cheaper trips. Open a hotel or transport results page, click **Read**, and an AI assistant helps you compare options, spot cheaper alternatives (capsule hotels, hostels, local trains and buses instead of premium hotels and bullet trains), save a shortlist, and export your plan.

> **Status:** working prototype. Runs locally via "Load unpacked". Not published on the Chrome Web Store.

<!-- Add screenshots or a demo GIF here -->
<!-- ![Demo](docs/demo.gif) -->

## Why this exists

Planning a budget trip means hours of research across many tabs. Solo travelers aged roughly 18 to 30 often want the cheap-but-not-miserable option: a capsule bed instead of a hotel room, a local train instead of the Shinkansen. This tool reads the page you are already looking at and does the comparing for you.

## Features

- **Read any results page.** Scrolls the page to load lazy content, then captures the visible text.
- **Chat about the page.** Ask things like "cheapest 3 options and the catch" or "when is the best time to book here?"
- **Option cards.** The AI extracts stays and transport into cards (name, type, price, note), each with a **Save** button. Chat answers can also produce cards.
- **Quick-question chips.** One-tap prompts for common questions.
- **Saved shortlist.** Keep options across sessions, set the number of nights, and see an estimated total (cheapest saved stay x nights + saved transit), grouped by currency.
- **Export.** Download the shortlist as **CSV** (Excel and Google Sheets) or the whole plan with chat notes as **.txt**.
- **Persistent popup.** Chrome closes popups when you click away, so the extension saves its state and restores it on reopen until you clear it.
- **Travel-only guardrails.** A small classifier call plus a strict system prompt refuse off-topic questions.
- **Demo tabs.** Stay, Transit and Plan tabs show a budget-vs-comfort comparison using **mock Tokyo data**, to demonstrate the logic.

## How it works

```
Booking page ──(click "Read")──> scripting.executeScript
                                  scrolls the page, returns visible text
                                            │
                                            ▼
                     pageText (trimmed to fit free-tier token limits)
                                            │
        ┌───────────────────────────────────┴──────────────────────────┐
        ▼                                                              ▼
  "Extract options"                                              Chat question
  JSON-only prompt                                               1) gate: is it travel-related?
        │                                                        2) JSON reply: text + options
        ▼                                                              │
   JSON.parse ──> option cards <───────────────────────────────────────┘
                       │
                  ☆ Save ──> chrome.storage ──> Saved tab ──> CSV / .txt export
```

The extension never scrapes specific HTML elements. The AI reads the page text and returns structured JSON, so it keeps working when a site changes its layout.

## Install (developer mode)

1. Download or clone this repository.
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Click **Load unpacked** and select the project folder.
4. Pin the extension from the puzzle-piece menu.

## Set up your free API key

The AI features use [Groq](https://console.groq.com) and a **free API key** that you create yourself (no credit card needed at the time of writing).

1. Create an account at console.groq.com and generate a key under **API Keys**.
2. Open the extension, go to the **⚙** tab, paste the key, and click **Save key**.

The key is stored only in your browser (`chrome.storage.local`). It is not in the code and is never sent anywhere except Groq.

## Usage

1. Open a hotel or transport results page and apply the site's own filters first (price, dates, type).
2. Open the extension, go to the **AI** tab, and click **Read this page**. Keep the popup open while it scrolls.
3. Tap **Extract options as cards**, or ask a question or tap a chip.
4. Click **☆ Save** on options you like.
5. Open the **Saved** tab, set the nights, and export as CSV or .txt.

## Limitations

- **AI can misread prices.** Always confirm price, dates and cancellation terms on the booking site before paying.
- **It reads one snapshot.** If you filter, scroll or change pages, click **Read this page** again. "Load more" buttons and later result pages are not clicked for you.
- **Page text is trimmed** (9,000 characters) to stay inside free-tier per-minute token limits, so long pages may be cut off.
- **Free tier limits apply.** Groq's requests-per-minute and tokens-per-minute caps can return a "rate limit" error. Wait a minute and retry.
- **Models get retired.** If you see "model does not exist", change the `MODEL` constant at the top of `popup.js` to a current Groq model.
- **Currencies are not converted.** Totals are grouped by currency.
- **The Stay, Transit and Plan tabs use mock data** and are demos only.

## Privacy

- When you click **Read** and then ask or extract, the **visible text of the current page** and your question are sent to Groq to generate an answer.
- Nothing is sent to any server run by this project. There is no backend.
- Your API key, chat, page text, cards and saved list are stored locally in your browser. **Settings > Clear saved data** wipes the session; **Clear list** wipes your shortlist.
- Do not use it on pages showing personal or sensitive information, since their text would be sent to the AI provider.

## Permissions

| Permission | Why |
|---|---|
| `activeTab` | Access the tab you are on, only when you open the extension |
| `scripting` | Run the script that scrolls and reads the page text |
| `storage` | Save your key, chat, cards and shortlist locally |
| `https://api.groq.com/*` | Call the AI API |

## Project structure

```
budget-trip-extension/
├── manifest.json   # Manifest V3 config and permissions
├── popup.html      # UI: tabs, AI chat, cards, saved list
├── popup.css       # Styles
├── popup.js        # All logic: page reading, AI calls, cards, storage, export
├── icons/          # 16, 48 and 128 px icons
└── README.md
```

## Tech

- Chrome Extension, Manifest V3
- Vanilla JavaScript, HTML, CSS (no build step)
- `chrome.scripting`, `chrome.storage`
- Groq API (OpenAI-compatible chat completions), model set by the `MODEL` constant
- Prompt design: JSON-only extraction, a code-level topic gate, and prompt-injection-aware system prompts

## What I learned building this

- Extension structure: manifest, popup, permissions, content injection with `executeScript`
- Turning free text into structured data with strict JSON prompts and defensive parsing
- Handling real-world API issues: rate limits, retired models, reasoning-token budgets
- Escaping untrusted text (page content and AI output) before rendering it in the popup
- Making a short-lived popup feel persistent by saving and restoring state

## Roadmap

- [ ] Real hotel and transit data sources in place of the demo tabs
- [ ] Model picker that lists available models from the provider
- [ ] Read multiple result pages in one go
- [ ] Chrome Web Store release (privacy policy and store listing needed)

## Disclaimer

This project is not affiliated with Booking.com, MakeMyTrip, Trivago or any booking site. It reads only the page you are viewing, when you click, and is not a price guarantee.

## Author

Built by Ivan Nihil Kumar D.

## License

MIT. Add a `LICENSE` file if you want to publish it under this license.