# Understanding the Output

Everything the tool produces goes into the **`export\`** folder (which is gitignored, so
it never leaves your computer). Here's what each item is.

| File / folder | What it is |
|---|---|
| **`viber_chats.html`** | A self-contained, browsable chat view — sidebar of contacts, message bubbles, embedded images/videos, an **audio player for voice messages**, and stickers. Open it in any browser. Best starting point. |
| **`viber_messages.txt`** | The full conversation history as readable plain text, in chronological order (text, media tags, voice, links, replies, reactions, edits). |
| **`viber_log.jsonl`** | The same history as structured JSON — **one message per line** (JSON Lines). Ideal for scripting or feeding to an AI. |
| **`media\<contact>\…`** | The real photos, videos, documents, and **voice notes (`.m4a`)**, copied per contact so they open without Viber. |
| **`media_index.csv`** | A table mapping each copied media file back to its message (EventID, time, direction, peer, kind, status, original path, saved path). |
| **`viber_export.db`** | The whole decrypted database as a normal, unencrypted **SQLite** file (Contact, Messages, Events, ChatInfo, ChatRelation). Open it with any SQLite tool. |
| `viber_enc.db` | *(only from the offline `open` method)* an encrypted copy of `viber.db` the tool works on. |
| `viber_plain.db` | *(only from the offline `open` method)* the decrypted result of `open`. |

## How messages are labeled

The log turns each raw row into a readable line. Message kinds you'll see:

| Kind | Looks like | Notes |
|---|---|---|
| text | the message text | |
| image | `[Image: photo.jpg]` | copied into `media\`; if never downloaded, a thumbnail is saved |
| video | `[Video 0:22: clip.mp4]` | duration shown when known |
| file | `[File: report.pdf]` | any shared document |
| **voice** | `[Voice message]` | Viber voice notes (`.m4a`); playable in the HTML view — see **[Media & Voice Messages](Media-and-Voice-Messages)** |
| link | `[Link] https://… — Title` | URL previews |
| sticker | `[Sticker #12345]` | resolved to a PNG in `media\stickers\` when cached |
| reaction | `[reacted ❤️]` | 1-on-1 reactions |
| system | `📌 pinned a message`, `[system message]` | pins and other system events |

## A note on images and media

Viber does **not** store image bytes inside `viber.db` — it only keeps the **on-disk
paths**. So `media` copies whatever still exists on your disk. For received items you
never opened (so Viber never downloaded the full file), only a small **thumbnail** exists
locally, and that's what gets saved (prefixed `thumb_`). This is expected, not a bug.

Details: **[Media & Voice Messages](Media-and-Voice-Messages)**.
