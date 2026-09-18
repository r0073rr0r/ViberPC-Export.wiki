# Media & Voice Messages

How the tool handles photos, videos, documents, voice notes, and stickers.

## Where media comes from

Viber does **not** store image/video bytes inside `viber.db`. The database only keeps the
**on-disk path** to each file (a `PayloadPath` for the original, a `ThumbnailPath` for the
preview). The `media` command reads those paths and copies whatever still exists on your
disk into a self-contained tree:

```
export\media\<contact>\<date>_<eventid>_<name>
export\media\stickers\<id>.png
```

It also writes `export\media_index.csv`, which links every copied file back to its
message — this is what lets `viber_chats.html` embed the right file in the right bubble.

## Originals vs thumbnails

For each media message one of these happens:

| Situation | What you get |
|---|---|
| The original file still exists on disk | the **original** is copied |
| Original gone, but a thumbnail exists | the **thumbnail** is copied (name prefixed `thumb_`) |
| Neither exists locally | recorded as **missing** in `media_index.csv`, nothing copied |

"Never downloaded" received items (e.g. an old photo you never opened) typically only have
a thumbnail locally — so a thumbnail is what gets saved. Pass `--no-thumbs` to skip
thumbnail fallbacks entirely.

## 🎙️ Voice messages (PTT)

Viber voice notes — "push-to-talk" (PTT) recordings — are stored as **`.m4a` audio files**
inside a `PTT` download folder, and referenced from the database like any other file. The
tool recognizes them specially:

- In the log they appear as **`[Voice message]`** (with a duration like `[Voice message
  0:14]` when Viber recorded one), instead of a generic file line.
- In `media_index.csv` their **kind** column is `voice`.
- They are copied into the contact's media folder with a **readable name**, e.g.:
  ```
  export\media\Zana Djurovic (+38267270772)\2026-09-18_9267_voice_Zana Djurovic (+38267270772).m4a
  ```
  The `.m4a` extension is always preserved, so the file **opens with a double-click** in
  Windows Media Player, VLC, or a browser — no Viber required.
- In **`viber_chats.html`** each voice message shows an inline **audio player** (▶️) you
  can play right in the browser.

> ℹ️ A normal audio file someone shares as an attachment (e.g. a `.mp3` song) stays a
> regular **file**, not a "voice message" — only true PTT recordings are labeled voice.

### Playing them without Viber

Two ways:
1. Open the `.m4a` in `export\media\<contact>\` directly (double-click).
2. Open `export\viber_chats.html`, select the contact, and press ▶️ on the message.

## Stickers

Stickers are resolved from Viber's on-disk sticker cache
(`%APPDATA%\ViberPC\data\stickers`) and copied once each into `export\media\stickers\` as
PNGs. If a sticker isn't in the local cache, it's recorded as missing.

## Supported media types in the HTML view

| Type | Rendered as |
|---|---|
| Images (`.jpg .jpeg .png .gif .webp .bmp`) | inline image (click to open full size) |
| Video (`.mp4 .webm .mov .m4v .3gp`) | inline `<video>` player |
| Audio / voice (`.m4a .mp3 .aac .ogg .opus .wav .amr`) | inline `<audio>` player |
| Anything else | a 📎 download link |
