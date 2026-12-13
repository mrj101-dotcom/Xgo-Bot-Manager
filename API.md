# Xgo Bot Manager — API Notes

**Version 1.3.2 — Dec 2026**

This file tells you the correct APIs to use if you want to take the Bot Manager live. The app itself (the HTML file) does **not** connect to any of these APIs — the practice chat runs on your own device only. No keys, tokens, or accounts are included in this pack. The placeholders below are empty on purpose.

## What you need to go live

For each platform you want a live bot on, you need:

1. Your own account on that platform.
2. Your own API key or bot token from that platform (see below).
3. Your own server or hosting to run the bot — a single HTML file cannot stay connected to live chat on its own.

Keep your keys secret. Never paste a real key or token into a public page, a shared file, or this HTML file if you publish it. Use your provider's dashboard or an environment variable.

## YouTube — YouTube Data API v3

- **API:** YouTube Data API v3 (Google).
- **What it is for:** reading live chat messages on your stream and posting replies, and reading channel and stream details.
- **Auth:** OAuth 2.0 for your own channel (a plain API key alone cannot post chat messages as you). Enable the YouTube Data API v3 in Google Cloud Console, create OAuth 2.0 credentials, and authorise your own channel.
- **Useful endpoints (as of Dec 2026):**
  - `GET https://www.googleapis.com/youtube/v3/liveBroadcasts` — find your live broadcast.
  - `GET https://www.googleapis.com/youtube/v3/liveChat/messages` — read live chat messages.
  - `POST https://www.googleapis.com/youtube/v3/liveChat/messages` — post a reply to live chat.
- **Placeholder:** `youtube_api_key` in `config.example.json` — empty. Fill it with your own key only.

## Twitch — IRC and Helix

Twitch is listed here because many streamers run the same bot on Twitch as well, and the Xgo stream-chatbot family covers it. The Bot Manager's three bots are YouTube, Kick, and Discord; Twitch is an extra option if you stream there too.

- **Chat (reading and sending messages):** Twitch IRC — connect to `irc.chat.twitch.tv` on port 6667 (or 6697 with TLS), log in with your bot account's OAuth token, and join your channel. This is how most Twitch chat bots read and send chat messages.
- **API (channel, stream, and user details):** Twitch Helix API — `https://api.twitch.tv/helix/`. Auth is OAuth 2.0 with your own client ID and token.
- **Useful Helix endpoints (as of Dec 2026):**
  - `GET https://api.twitch.tv/helix/streams` — check if a channel is live.
  - `GET https://api.twitch.tv/helix/users` — look up a user.
  - `GET https://api.twitch.tv/helix/chat/settings` — read a channel's chat settings.
- **Placeholders:** `twitch_client_id` and `twitch_oauth_token` in `config.example.json` — empty. Fill them with your own values only.

## Kick — no public chat-bot API (as of Dec 2026)

- **Status:** Kick does not publish a general public API for third-party chat bots in the way YouTube, Twitch, and Discord do. There is no official public Kick chat API documented for bot builders as of Dec 2026.
- **What this means:** to run a Kick bot you need to use whatever official route Kick offers at the time (check Kick's own developer pages and terms), or run the bot through a service that Kick supports. Do not use unofficial or scraped routes — they can break without warning and can breach Kick's terms.
- **Placeholder:** `kick_oauth_token` in `config.example.json` — empty. Only fill it if Kick gives you an official token for your own account.

## Discord — Discord Gateway

- **API:** Discord Gateway (WebSocket) plus the Discord REST API.
- **What it is for:** reading messages in your server and replying to commands.
- **Auth:** a bot token from the Discord Developer Portal. Create an application, add a bot, and invite it to your server with only the permissions it needs. Enable the Message Content intent in the portal if your bot needs to read message text.
- **Useful endpoints (as of Dec 2026):**
  - Gateway: `wss://gateway.discord.gg/` — live events, including new messages.
  - `POST https://discord.com/api/v10/channels/{channel.id}/messages` — send a message to a channel.
  - `GET https://discord.com/api/v10/users/@me` — check your bot's own user.
- **Placeholder:** `discord_bot_token` in `config.example.json` — empty. Fill it with your own token only, and never share it — a leaked bot token lets anyone control your bot.

## Google Gemini API (optional, your own key)


This product is **Gemini-ready**: it documents the correct Google Gemini API so a developer can wire it in with their own key. The demo itself runs offline with canned replies and does not call Gemini — no key is included, and none is needed to try it.

## The correct API (as of Dec 2026)

- **Provider:** Google Gemini API (Google AI Studio / Google Cloud)
- **Base URL:** `https://generativelanguage.googleapis.com/v1beta`
- **Example model:** `gemini-3.8-flash`
- **Pro option:** `gemini-3-pro` (Gemini 3 Pro — $1.25/$5.00 per 1M tokens, 2M-token context for paid customers)
- **Generate endpoint:** `POST /v1beta/models/gemini-3.8-flash:generateContent`
- **Auth:** API key in the `x-goog-api-key` header (or `?key=` query parameter)
- **Get a key:** the buyer creates their own free key at Google AI Studio (aistudio.google.com). No key is included in this product.

## Example request

```bash
curl -X POST "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.8-flash:generateContent" \
  -H "Content-Type: application/json" \
  -H "x-goog-api-key: $GEMINI_API_KEY" \
  -d '{"contents": [{"parts": [{"text": "Say hello to the chat!"}]}]}'
```

## Config

In `config.example.json` (copy it to `config.json` first):

```json
"gemini": {
  "api_key": "",
  "model": "gemini-3.8-flash",

  "pro_model": "gemini-3-pro",
  "endpoint": "https://generativelanguage.googleapis.com/v1beta"
}
```

Prefer the environment variable when you can:

```bash
export GEMINI_API_KEY='YOUR_KEY_HERE'
```

Never put a real key in code, in a shared file, or in chat. The placeholder above is empty on purpose.

## What Gemini can do (for this product)

- **Multimodal:** text and image input, so a bot could react to a screenshot or an image a chatter shares (where the platform allows it).
- **Long context:** it can hold a long conversation history, so replies can stay on-topic across a whole stream.
- **Fast:** `gemini-3.8-flash` is built for low-latency replies, which suits live chat.
- With your own key wired in, a developer could connect the practice chat to Gemini so it drafts replies from the reply list — the manager itself stays a local, offline dashboard.

### Gemini 3 models (Dec 2026)

- **Gemini 3.8 Flash (default)** — `gemini-3.8-flash`: 1,048,576-token context, 64,000-token output, multimodal text/image/audio/video input. Pricing: $0.75/$3.75 per 1M tokens (input/output) intro, rising to $1.50/$7.50 after 31 Dec 2026.
- **Gemini 3 Pro (pro option)** — `gemini-3-pro`: $1.25/$5.00 per 1M tokens, 2M-token context for paid customers.
- **Gemini 3 Flash Preview** — $0.50/$3.00 per 1M tokens, 1M-token context.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

## Honest limits

- This product does **not** beat Gemini on raw capability, model size, or scale. Gemini is a large model run by Google; this is a small, simple starter template.
- Gemini is not built in: the demo replies are canned and offline. A developer still has to wire the API call into the reply path, keep their key secret, and follow Google's usage rules and rate limits.
- Gemini use is billed by Google under the buyer's own account (free-tier limits apply) — that cost is not included in this product's one-off price.
- What this product honestly offers instead: a simple offline demo, a one-off price with no subscription, and a kit made to help people.
## Honest limits

- **This app does not connect to any of these APIs.** The practice chat is on-device only. Connecting a live bot is the buyer's own work, on their own server or hosting, with their own accounts and keys.
- **APIs change.** Names, endpoints, auth rules, and rate limits change. Always check the platform's own current docs before you build: YouTube Data API v3 docs, Twitch developer docs (IRC and Helix), Kick's developer pages, and the Discord developer docs.
- **Follow each platform's rules.** Every platform has terms of service, rate limits, and bot rules. A bot that spams, breaks the rules, or exceeds rate limits can be limited or banned. That is the buyer's responsibility.
- **No keys are included.** Every key, token, client ID, and secret in `config.example.json` is an empty placeholder. Never share a real one.
