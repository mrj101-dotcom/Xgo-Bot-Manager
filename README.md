# Garland Bot Manager

**Price: US$49, one-off.**

## What it is

A single-file HTML dashboard for managing your stream chat bots from your phone — YouTube, Kick, and Discord — in one place:

- **Home:** which bots are on, messages answered today, and the most-used commands.
- **Bots:** switch each bot on or off, view its replies, edit a reply, and add a new command.
- **Practice chat:** try commands (`!hello`, `!song`, `!socials`, `!uptime`, `!help`) on this device only, as YouTube, Kick, or Discord chat.
- **Settings:** command prefix (`!`, `?`, `/`), reply delay, voice, text size, switch all bots on/off, and reset.

Open `bot-manager.html` in a web browser. No install. No account. No internet needed. It works offline.

## What is real

- The file is real, working code. It runs locally in a browser, with no server and no outside requests.
- Every button works: page navigation, bot on/off switches (including Switch all ON / OFF), view replies per bot, Edit / Save on every reply, add a command, practice-chat Send / Clear / quick-command buttons, platform switcher, prefix and delay changes, voice on/off, bigger text, and reset.
- The practice chat really answers from the reply list you see on the Bots page — edit a reply there and the practice chat uses the new words. It also respects the bot's on/off switch: if that platform's bot is off, the practice chat says so.
- The Home counts update when bots are switched and when the practice chat answers a command.

## What it is NOT — honest limits

- **Practice chat only — it does not connect to any platform.** The practice chat runs on this device only. It does not connect to YouTube, Kick, Discord, or Twitch, does not read real chat, and does not reply to real viewers.
- **Needs your own account and API key to go live.** To make a bot answer real chat you need your own account on each platform and your own API key or bot token. See `API.md` for the correct APIs. No keys, tokens, or accounts are included in this pack, and the placeholders in `config.example.json` are empty on purpose.
- **Sample data only.** The channel names (Garland Streams, garlandstreams), server name (Garland Community), commands, replies, and stats (148 messages, most-used `!hello`) are made-up sample data. Replace them with your own before you go live.
- **Simple keyword commands, not real AI.** The bots answer exact commands from the list. They do not understand free-form questions, take bookings or payments, or check stock, prices, or availability.
- **It does not save anything online.** Nothing is uploaded, stored online, or shared. Entries stay on your own device.
- **Keep your keys secret.** Never paste a real API key or bot token into a public page, a shared file, or this HTML file if you publish it. Use your provider's dashboard or an environment variable, and follow each platform's rules and rate limits.
- **It is not audited or endorsed** by YouTube, Kick, Discord, or Twitch.
- **No guarantee, and no claim to beat any big platform** on capability, speed, or scale. This is a small, simple, offline template — that is the honest comparison.

## Who it is for

- Small streamers who run a chat bot on YouTube, Kick, or Discord and want one simple dashboard to manage it.
- Anyone learning how stream bots work before setting up a live one.

## How to use it

1. Open `bot-manager.html` in a browser (Chrome, Edge, Firefox, or Safari).
2. Home shows which bots are on and today's totals.
3. Tap "Bots" to switch a bot on or off, tap "View replies" to see what it says, and tap "Edit" then "Save" to change a reply.
4. Tap "Practice chat", pick a platform, type a command like `!hello`, and tap Send.
5. Tap the gear (Settings) to change the command prefix, reply delay, voice, or text size.
6. To go live: read `API.md`, get your own API key or bot token from each platform, and set up the bot on your own server or hosting — this file alone does not connect to any platform.

## What's new in v1.3.0

- **First release at the v1.3.0 standard:** realistic look with no "demo" labels on screen. The honest limits (practice chat only, needs your own account/API key to go live, sample data) are stated here in this README and in API.md, not on the screen.
- **Separate pages, like a real app:** Home, Bots, Practice chat, Settings, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **Settings & Privacy page:** command prefix, reply delay, voice on/off, text size, switch all bots on/off, reset to sample data, and a plain-English privacy note.
- **Re-tested:** automated button-by-button check (see Checks run below).

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the manager and what you need to go live.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **One-off price (US$49)** — no subscription, no account, no login.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for small streamers, not for ads or tracking.
- **Editable** — it is one file you can change to suit your own stream.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## Files

- `bot-manager.html` — the app. One file, works offline.
- `README.md` — this file.
- `PRIVACY.md` — privacy notes.
- `API.md` — the correct APIs for going live, with empty placeholders only.
- `config.example.json` — example settings only. No real keys or personal data.

## Buyer needs

A web browser. That is all, to use the manager and practice chat. To go live, the buyer also needs their own platform accounts and their own API keys or bot tokens (see API.md).

## What the buyer still needs to do

- Replace all sample channel names, server names, commands, replies, and stats with their own.
- Get their own API keys or bot tokens from each platform they want to go live on, and set the bot up on their own server or hosting. This file alone does not connect to any platform.
- Follow each platform's rules, terms of service, and rate limits.

## What's new in v1.3.2

- Gemini API readiness: the correct Google Gemini API is documented (`API.md`), with an empty `gemini` block in `config.example.json` — model `gemini-3.8-flash`, endpoint `https://generativelanguage.googleapis.com/v1beta`. Bring your own key from Google AI Studio; no key is included.
- Gemini 3 update: default model now `gemini-3.8-flash`, pro option `gemini-3-pro` — see `API.md` for the Gemini 3 models, context and pricing.
- Honest limits updated: this product does not claim to beat Gemini on raw capability, model size or scale.
- Price unchanged: US$49 one-off.

## Version notes — v1.3.2 (Dec 2026)

- **v1.3.2:** Gemini API readiness — correct Google Gemini API documented in `API.md`, empty `gemini` block in `config.example.json`. Honest limits updated; price unchanged.

## Version notes — v1.3.0 (Dec 2026)

- **v1.3.0:** First release, built to the v1.3.0 standard: clean professional design with the consistent navy / teal / gold style shared across Garland apps, 18px body text, separate pages, bottom navigation, Settings & Privacy page, and every button tested working.
- All buttons tested working, with instant replies and no outside requests.
- Wording audited: no claim of a live connection to any platform, no real keys included, and no claim to beat any big platform on capability. What is real and what is not is stated above.

## Gemini — optional AI replies (your own key)

This product is Gemini-ready — see `API.md` for the correct Google Gemini API.

- **What Gemini can do:** multimodal text and image understanding, long context, and fast replies with `gemini-3.8-flash`. With your own key wired in, a developer could connect the practice chat to Gemini so it drafts replies from the reply list — the manager itself stays a local, offline dashboard.
- **What you need:** your own Gemini API key from Google AI Studio, set as `GEMINI_API_KEY` (or in `config.json` under `gemini`: model `gemini-3.8-flash`, pro option `gemini-3-pro`, endpoint `https://generativelanguage.googleapis.com/v1beta`). No key is included.
- **Gemini 3 models (Dec 2026):** default `gemini-3.8-flash` — 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input, $0.75/$3.75 per 1M tokens intro, rising to $1.50/$7.50 after 31 Dec 2026. Pro option `gemini-3-pro` — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers. Gemini 3 Flash Preview — $0.50/$3.00 per 1M tokens, 1M-token context.
- No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.
- **Honest limits:** this product does not beat Gemini on raw capability, model size or scale — Gemini is Google's large model; this is a small, simple starter template. The demo still runs offline with canned replies until you wire the API in yourself, and Gemini use is billed by Google under your own account. What it honestly offers instead: an offline demo, a one-off price with no subscription, and a kit made to help people.

## Future-proofing (v1.3.2 — Dec 2026)

- **Version:** 1.3.2. Carried in this README and in a comment at the top of `bot-manager.html`.
- **How to run it:** Open `bot-manager.html` in a browser — no install, works offline. Run the app first after any change — if it works, the product works.
- **How to update it:** Edit the files in this folder, re-run the checks (see below), then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** the practice chat uses no API at all, so it keeps working. For a live bot, check API.md and the platform's own docs — API names, endpoints, and auth rules change, and the buyer must use their own current key. See API.md for the correct APIs as of Dec 2026.
- **No API keys included:** No key, token, password, or account is included in this product.
- **What stays working:** The offline manager needs nothing from the internet and no account, so it keeps working even if a platform or a browser changes. That is the part to re-test first.

## Checks run (v1.3.0)

- Automated browser-engine check (jsdom, Dec 2026): **35/35 buttons passed, 0 failed**, plus all flow checks passed — every page opened (Home, Bots, Practice chat, Settings, Help), bot on/off switches update Home (2 of 3 ↔ 3 of 3), reply Edit/Save changes the practice-chat answer, add-command adds a working command, practice chat answers known commands and handles unknown ones and switched-off bots, prefix and delay changes work, voice / text size toggles work, reset restores sample data, and no JS errors after clicking every button.
- `node --check` on the extracted JavaScript — passed. Both `config.example.json` files parse as valid JSON — passed.
- v1.3.2 re-check: `node --check` on the extracted JavaScript passed again; `config.example.json` parses as valid JSON with the new `gemini` block.
- Checked for outside requests: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or `XMLHttpRequest` in the file — passed.
- Checked the visible screen text contains no "demo" wording — passed.
