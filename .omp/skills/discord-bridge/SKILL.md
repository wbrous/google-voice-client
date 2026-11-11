---
name: discord-bridge
description: "Use when working on the google-voice-ws Discord bridge (examples/discord-bridge/) — tapback-to-reaction mapping, phone-typed .reply/.edit/.delete control plane, poll ordering, send-token capture, or selfbot shutdown/upload bugs."
---

# Discord bridge (examples/discord-bridge/)

## Tapback → reaction

Voice renders iMessage tapbacks as plain SMS: `Liked "..."`, `Loved "..."`, `Disliked "..."`, `Reacted 😀 to "..."`. `voice.on("messageCreate")` parses via `parseReactionMessage` and calls `target.react(emoji)` on the originally-forwarded message instead of posting new text. Multi-line quoted content works (regex captures across newlines). `REACTION_LABEL_EMOJI`: Liked→👍, Loved→❤️, Disliked→👎; `Reacted <emoji>` uses the verbatim emoji.

## recentForwarded must cache BOTH directions

`rememberForwarded(text, message)` after every successful send in both directions (Voice→Discord and Discord→Voice) — caching one direction only was a shipped bug (reactions to phone-owner-sent messages silently no-op'd). Helpers: `findForwardedMessage` (exact match, either author), `latestFromUser()` (bridged user's newest — default `.reply` target), `latestFromSelf()` (bridge's own newest — default `.edit`/`.delete` target; Discord only allows editing own messages), `updateRememberedText` (after `.edit` / Discord `messageUpdate`), `removeRemembered` (after `.delete`).

## Phone-typed control plane (parsed in voice.on before reaction/fallback)

```
.reply "quoted target text"
the reply body (rest of message, multi-line ok)

.edit "quoted target text"
the new content

.delete
.delete "quoted target text"
```

Quotes optional — omitted uses the direction-appropriate default above. `.reply`/`.edit` need a command first line + ≥1 non-empty payload line; `.delete` is single-line (no payload). On quoted-target miss, `debug(...)` and fall through to plain forwarding — never throw or silently drop.

## Discord edits → phone

`discord.on("messageUpdate")` forwards content changes as `edit: <old>\n\n<new>`; skip when `oldMessage.content === newMessage.content` (embed unfurl fires `messageUpdate` with unchanged text). Also `updateRememberedText` so later commands match edited text.

## Poll ordering fix (src/client.ts)

`tick()` must collect new events into an array, `sort((a, b) => a.timestampMs - b.timestampMs)`, then emit `messageCreate` — `api2thread/list` batch order is NOT chronological. Test gotcha: a stub `listThreads` returning an empty list on first tick keeps `snapshot.size === 0`, so the second tick re-fires the "initial snapshot" branch and swallows emissions — always seed the first fixture tick with ≥1 already-seen event. Prefer `Promise.withResolvers()` resolved by the event listener over fixed `setTimeout` sleeps in tests.

## Token capture without delivering (examples/discord-bridge/bin/refresh-tokens.ts)

`sendsms` needs WAA/BotGuard + reCAPTCHA tokens minted by page JS during a genuine send; they expire in minutes-hours. Do NOT drive the "Send new message" contact-picker composer (0 `sendsms` hits for raw un-contacted numbers — Voice only mints for saved Google Contacts there) and do NOT `goto` a `?itemId=t.+<digits>` URL (doesn't reliably select the thread). Instead click through existing `.mat-ripple.container` thread rows, matching `page.url()`'s `itemId` digits against the target phone (precondition: the thread must pre-exist — can't originate a new conversation headlessly). Then register `page.route("**/api2thread/sendsms*")` BEFORE filling the composer: parse body index 10 `[attestation, null, null, recaptcha]`, then `route.abort("failed")` — interception is client-side upstream of the network layer so nothing is delivered (verified: thread message count unchanged after capture). Fill `textarea[placeholder="Type a message"]`, press Enter, wait ~3s. Supports one-shot (`bun run capture-tokens`) and continuous (`LOOP=1`, default 60 min) modes with a persistent `.gv-browser-profile` dir.

## Selfbot shutdown crash

`discord.js-selfbot-youtsuho-v13`'s `WebSocketShard#destroy()` null-derefs `this.connection` when the gateway never connected or already dropped (e.g. after a Voice-side 503). In `process.on("SIGINT")`: `voice.stop()`, then `try { void Promise.resolve(discord.destroy()).catch(() => {}); } catch {}` + `process.exit(0)`. `Promise.resolve()` wrapper needed because the fork types `.destroy()` as `void` (direct `.catch` fails TS2339); the sync `try/catch` covers throws before any promise returns.

## Dockerfile layer ordering

`RUN bunx playwright install --with-deps chromium` (~4 min) depends only on `bun install`, not sources — place it BEFORE `COPY .../index.ts` / `COPY .../bin` so source edits don't bust the Chromium layer cache.
