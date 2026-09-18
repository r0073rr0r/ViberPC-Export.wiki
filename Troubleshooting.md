# Troubleshooting

Start with `python viber.py doctor` — it tells you what's missing.

## Setup / terminal

| Symptom | Fix |
|---|---|
| `'python' is not recognized` | Python isn't on PATH. Reinstall from [python.org](https://www.python.org/downloads/) and tick **“Add python.exe to PATH”**, then reopen the terminal. |
| `'pip' is not recognized` | Use `python -m pip …` instead of `pip …`. |
| I don't know how to open a terminal in the folder | In File Explorer, click the address bar, type `powershell`, press Enter. |

## Running the export

| Symptom | Fix |
|---|---|
| `doctor` says **Viber running: NO** | Start Viber Desktop and sign in, then retry. |
| `export`/`all` seems to hang at "waiting for a SELECT" | It's waiting for Viber to read the DB — **click any chat in Viber** to trigger it. |
| It said there was **no activity** | Same cause: open a chat while the script waits, then run again. Or raise `--timeout`. |
| `viber.db (NOT found)` | Auto-detect failed. Set `VIBER_DB=` in `.env` to the full path of your `viber.db`. |
| Wrong IN/OUT direction, or odd log | Check `VIBER_SELF_NUMBER` in `.env`; run `python viber.py schema` to confirm columns. |
| Viber freezes during export | The standard `export` only runs quick calls and shouldn't block; avoid experimental in-process iteration. If it happens, restart Viber and retry. |

## After a Viber update

The live export relies on Qt6 symbols and the `viber.db` connection name; a big update can
change those. Try, in order:
1. `python viber.py export` (usually still works),
2. `python viber.py carve` (doesn't depend on Qt symbols),
3. `python viber.py schema` (see whether columns changed),
4. `hookkey` + `open` (if that version uses a directly-usable key).

## Offline decrypt (`hookkey` / `open`)

| Symptom | Fix |
|---|---|
| `Missing 'sqlcipher3-wheels'` | `pip install sqlcipher3-wheels` (only needed for `open`). |
| `hookkey` captures nothing | The key is set when the DB unlocks — close and reopen Viber while `hookkey` listens. |
| `No VIBER_HEXKEY in .env` | Run `python viber.py hookkey --write-env` first. |
| `open` fails on **every** variant | You're on modern Viber (key transformed internally). Use `python viber.py all`. |

## Media

| Symptom | Fix |
|---|---|
| Many items show as **missing** | Those files were never downloaded to disk / were deleted. Only what's on disk can be copied. |
| I only get a thumbnail, not the full photo | The original was never downloaded; Viber only kept a thumbnail. |
| A voice `.m4a` won't play | Confirm the copy has the `.m4a` extension (it should); try VLC. See **[Media & Voice Messages](Media-and-Voice-Messages)**. |

Still stuck? Check the **[FAQ](FAQ)** or open an issue on the repository.
