# Quick Start

The fastest way to export everything. If you haven't installed the tool yet, do
**[Installation](Installation)** first.

> ✅ **Requirements:** Viber Desktop **running and signed in**, dependencies installed
> (`pip install -r requirements.txt`).

## The one command you need

In a terminal in the project folder:
```powershell
python viber.py all
```

This runs four steps in order: **export → media → log → html**.

### What happens on screen

```
[i] Viber pid=2272
[i] hooks: 2 - if nothing happens in a few sec, click a chat in Viber
[i] waiting for a SELECT on viber.db (up to 90s)...
```

> ⏳ **If it seems to hang here**, switch to Viber and **click on any chat**. That makes
> Viber read the database, which is the signal the tool is waiting for. The export then
> continues automatically.

When it finishes you'll see the media/log/html summary and the export is complete.

## Where are my results?

Everything lands in the **`export\`** folder next to `viber.py`:

- **`viber_chats.html`** ← start here. Double-click it to open a browsable chat view in
  your browser: contacts on the left, message bubbles on the right, with images, videos,
  **voice messages (playable)**, and stickers.
- **`viber_messages.txt`** ← the whole history as plain text.
- **`viber_log.jsonl`** ← the same history as JSON (one message per line), great for
  feeding to an AI.
- **`media\<contact>\`** ← the actual photos, videos, files, and voice notes.

Full breakdown: **[Understanding the Output](Understanding-the-Output)**.

## Getting newer messages later

The export is a **snapshot in time**. To pick up messages that arrived since, just run
`python viber.py all` again — it overwrites the previous export.

## Prefer to run the steps one by one?

```powershell
python viber.py export     # decrypt the DB from the live Viber connection
python viber.py media      # copy photos/videos/voice/stickers into export\media\
python viber.py log        # build viber_messages.txt + viber_log.jsonl
python viber.py html       # build viber_chats.html
```
Only `export` needs Viber running; the other three work on the already-exported file.

Something not working? → **[Troubleshooting](Troubleshooting)**.
