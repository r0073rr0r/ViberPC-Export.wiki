# FAQ

**Do I need my phone?**
No. Everything works from Viber Desktop on your PC.

**Do I need the encryption key?**
For modern Viber, **no** — the tool uses the running Viber's already-unlocked engine. The
key is only relevant for the advanced offline path on older versions. See
**[Extract the Key & Decrypt Offline](Extract-the-Key-and-Decrypt-Offline)**.

**Does any of my data get uploaded anywhere?**
No. Everything runs locally. `.env` and the entire `export\` folder are gitignored, so
they can't be pushed to GitHub by accident.

**Does Viber have to stay open the whole time?**
Only for the "live" steps (`export`, `carve`, `hookkey`, `schema`). Once you have
`viber_export.db`, the `media`, `log`, and `html` steps work with Viber closed.

**Can I run it again later to get new messages?**
Yes. The export is a snapshot; just run `python viber.py all` again to refresh it.

**Why are some photos missing or only thumbnails?**
Viber stores only on-disk *paths*, not the image bytes. If a received file was never
downloaded (or was deleted), only a thumbnail — or nothing — exists locally. See
**[Media & Voice Messages](Media-and-Voice-Messages)**.

**Can I read the export in something other than the HTML view?**
Yes: `viber_messages.txt` (plain text), `viber_log.jsonl` (JSON per line), or
`viber_export.db` directly with any SQLite browser.

**Is this legal?**
It only accesses a local database that belongs to you, on your own machine. You are
responsible for using it in line with local laws and Viber's terms. Do not use it on data
that isn't yours.

**Which Viber / OS does it support?**
Viber **Desktop on Windows**, with **Python 3.10+**. A major Viber update can change
internal symbols; see **[Troubleshooting → After a Viber update](Troubleshooting#after-a-viber-update)**.

**It exported, but the log looks empty or one-sided.**
Check `VIBER_SELF_NUMBER` in `.env` (it decides who is IN vs OUT), and run
`python viber.py schema` to confirm the columns match what the tool expects.
