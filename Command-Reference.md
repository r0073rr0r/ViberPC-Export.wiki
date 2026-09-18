# Command Reference

Every command the tool supports. Run them as `python viber.py <command>` (or
`viber-export <command>` if you installed the package).

**Quick map:**

| Command | Purpose | Needs Viber running? | Needs the key? |
|---|---|:---:|:---:|
| [`all`](#all) | export + media + log + html | ✅ | ❌ |
| [`export`](#export) | decrypt from the live connection | ✅ | ❌ |
| [`media`](#media) | copy photos/videos/voice/stickers | ❌ | ❌ |
| [`log`](#log) | build the text + JSON log | ❌ | ❌ |
| [`html`](#html) | build the browsable HTML view | ❌ | ❌ |
| [`doctor`](#doctor) | environment check | — | — |
| [`schema`](#schema) | print the DB schema from memory | ✅ | ❌ |
| [`carve`](#carve) | fallback: read messages from RAM | ✅ | ❌ |
| [`hookkey`](#hookkey) | capture the SQLCipher key/salt | ✅ | — |
| [`open`](#open) | offline decrypt of a copy | ❌ | ✅ |

---

## `all`

The one you'll normally use. Runs **export → media → log → html** in sequence.

```powershell
python viber.py all
python viber.py all --timeout 120     # wait longer for Viber to touch the DB
```

- `--timeout <seconds>` — how long to wait for Viber to read the database (default **90**).
- Requires Viber running. If it seems to hang, **click a chat in Viber** to trigger it.

---

## `export`

Exports the decrypted tables from Viber's **live** connection into
`export\viber_export.db`. No key needed. This is the core step.

```powershell
python viber.py export
python viber.py export --no-log       # don't build the log afterwards
python viber.py export --timeout 120
```

- `--timeout <seconds>` — wait time for the DB read (default **90**).
- `--no-log` — skip automatically building the log after exporting.

> It watches for a `SELECT` on `viber.db`. If nothing happens, open/click a chat in Viber.

---

## `media`

Copies the actual images, videos, files, **voice notes**, and stickers referenced by the
export into `export\media\<contact>\`, and writes `export\media_index.csv`.

```powershell
python viber.py media
python viber.py media --no-thumbs                 # skip thumbnails when original is gone
python viber.py media --db export\viber_plain.db  # use a specific database
```

- `--db <path>` — which decrypted database to read (default `export\viber_export.db`).
- `--no-thumbs` — when the original file is missing, don't fall back to the thumbnail.

Does **not** need Viber running. See **[Media & Voice Messages](Media-and-Voice-Messages)**.

---

## `log`

Builds the readable log from an export: `export\viber_messages.txt` (plain text) and
`export\viber_log.jsonl` (JSON, one message per line).

```powershell
python viber.py log
python viber.py log --db export\viber_plain.db
```

- `--db <path>` — which database to read (default `export\viber_export.db`).

Does **not** need Viber running.

---

## `html`

Builds `export\viber_chats.html` — the browsable chat view with embedded images/videos, a
**voice-message player**, and stickers. Run `media` first so the files exist.

```powershell
python viber.py html
python viber.py html --db export\viber_plain.db
```

- `--db <path>` — which database to read (default `export\viber_export.db`).

Does **not** need Viber running.

---

## `doctor`

Environment check: is Viber running, is `viber.db` found, is your account number known,
are the dependencies installed?

```powershell
python viber.py doctor
```

Use this first whenever something isn't working.

---

## `schema`

Prints the database schema (`CREATE TABLE …`) read from Viber's memory. Handy after a
Viber update to confirm whether column names changed.

```powershell
python viber.py schema
```

Requires Viber running.

---

## `carve`

Fallback method: carves message fragments out of Viber's **RAM** without the key. Useful
if the normal `export` (which relies on Qt6 symbols) doesn't work on your Viber version.
Recovers partial data / names, not a full clean database.

```powershell
python viber.py carve
python viber.py carve --timeout 180
```

- `--timeout <seconds>` — how long to scan (default **120**).

Requires Viber running.

---

## `hookkey`

Captures the SQLCipher **key/salt** that Viber sets, for use with the offline `open`
method. See the full walkthrough: **[Extract the Key & Decrypt Offline](Extract-the-Key-and-Decrypt-Offline)**.

```powershell
python viber.py hookkey                # just print the key/salt
python viber.py hookkey --write-env    # also save them into .env
python viber.py hookkey --timeout 180
```

- `--write-env` — write `VIBER_HEXKEY`/`VIBER_SALT` into your `.env`.
- `--timeout <seconds>` — listen time (default **120**).

Requires Viber running. If nothing is captured, close and reopen Viber while it listens.

---

## `open`

Offline: opens a **copy** of `viber.db` with SQLCipher using the captured key, and writes
a decrypted `export\viber_plain.db`. Works on **older** Viber versions; on modern Viber
the key is transformed internally and this fails by design.

```powershell
python viber.py open --method all      # try every key/salt variant (default)
python viber.py open --method raw
python viber.py open --no-log
```

- `--method raw|salt|kdf|all` — which decryption strategy to try (default **all**).
- `--no-log` — don't build the log after a successful decrypt.

Does **not** need Viber running, but needs `sqlcipher3-wheels` installed and the key in
`.env`. Full guide: **[Extract the Key & Decrypt Offline](Extract-the-Key-and-Decrypt-Offline)**.

---

## Configuration (`.env`)

Usually you need **nothing** here — paths are auto-detected. Create `.env` (copy from
`.env.example`) only if you need to override something:

```
VIBER_DB=              # empty = auto-detect  %APPDATA%\ViberPC\<number>\viber.db
VIBER_SELF_NUMBER=     # empty = derived from the path (used for IN vs OUT direction)
VIBER_HEXKEY=          # only for the offline 'open' method
VIBER_SALT=            # only for the offline 'open' method
```

`.env` supports `~` and environment variables (e.g. `%APPDATA%\...`). It is gitignored and
never committed.
