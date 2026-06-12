# The Pile — your reading & listening queue

A light, paper-toned web app for tracking articles, books (Kindle + physical) and podcasts (YouTube). Pre-loaded with your 48 Kindle books and 17 recent videos from your YouTube subscriptions, plus 3 Anthropic essays (scanned 11 June 2026).

## Get it on your iPhone (one-time, ~5 min)

1. Go to **github.com** → sign in → **New repository** → name it `the-pile`, set Public → Create.
2. **Add file → Upload files** → drag in the 4 files from this folder (`index.html`, `sw.js`, `manifest.json`, `icon.png`) → Commit.
3. **Settings → Pages** → Source: *Deploy from a branch* → Branch: `main`, folder `/ (root)` → Save.
4. After ~1 minute your app is live at `https://YOURUSERNAME.github.io/the-pile/`.
5. On your iPhone, open that URL in **Safari** → tap **Share → Add to Home Screen**. It now opens full-screen like a native app and **works offline** after the first visit.

No account needed besides GitHub; hosting is free. (Alternative: any static host works.)

## How it works

- **To Read / Read** — your queue and your finished pile. Tap **✓ Done** to mark read (item fades, gets a ✓, moves to *Read*).
- **Priority** — items are auto-scored by editable rules (⚖️ button). Defaults boost Anthropic, OpenAI, Claude, Codex, AI, Lenny, The Skip. Items also gain a little urgency the longer they sit. Tap **⇅** on a card to manually force High → Low → Auto; manual always wins.
- **📥 Offline only** — your limited-data mode. Shows only items flagged as saved offline (Kindle downloads, YouTube downloads). All Kindle books are pre-flagged. Flag/unflag any item via **···** edit.
- **Open buttons** — books deep-link straight into the **Kindle app** (`kindle://`), podcasts open in the **YouTube app**, articles in Safari.
- **+** — quick-add. Paste a YouTube link (any format) or a Kindle ASIN and it's normalized automatically.
- **⇅ Import/export** — ask Claude to rescan your Kindle library & YouTube subscriptions anytime; paste the snippet it gives you and tap Import (duplicates are skipped). Export = full backup to clipboard.

## Notes

- Data lives in your phone's browser storage (per-device). Export occasionally as backup.
- The app shell is cached by a service worker, so it loads with zero data once installed.

## Import snippet format (for future rescans)

```json
[
  {"type":"podcast","title":"…","source":"Channel","url":"https://www.youtube.com/watch?v=ID","dur":"42:10","tags":["AI"],"offline":false},
  {"type":"book","title":"…","source":"Author","asin":"B0XXXXXXXX","offline":true},
  {"type":"article","title":"…","source":"Site","url":"https://…"}
]
```
