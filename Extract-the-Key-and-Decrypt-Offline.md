# Extract the Key & Decrypt Offline

This is the **advanced** path. Use it only if the normal
**[Quick Start](Quick-Start)** doesn't work for you — typically because you're on an
**older Viber version**, or you have a **saved copy of `viber.db`** and no running Viber
to attach to.

> ⚠️ **On modern Viber this will not work — and that's expected.** Newer Viber versions
> transform the key internally, so a captured key can't open `viber.db` with plain
> SQLCipher. The offline `open` will try every known variant and then fail. If that
> happens, go back to `python viber.py all`.

There are two commands involved:

1. **`hookkey`** — grabs the key/salt from the running Viber and saves it to `.env`.
2. **`open`** — uses that key to decrypt a *copy* of the database, offline.

---

## Step 1 — Install the offline engine (one-time)

The offline decrypt needs a SQLCipher build that isn't installed by default:
```powershell
pip install sqlcipher3-wheels
```
(Or, if you installed the tool as a package: `pip install .[offline]`.)

## Step 2 — Capture the key (`hookkey`)

With Viber **running and signed in**:
```powershell
python viber.py hookkey --write-env
```
The tool listens to Viber's own database engine and grabs the `PRAGMA key` / `cipher_salt`
it uses. When it catches them it prints:
```
=== SUMMARY ===
  VIBER_HEXKEY = 5f3a....
  VIBER_SALT   = a17c....
```
- `--write-env` saves those values into `.env` so the next step can read them. Drop the
  flag if you only want to see them on screen (you can paste them into `.env` by hand).
- ⏳ **Nothing captured?** The key is set when the database is **unlocked**, which usually
  happens at startup. Leave `hookkey` running and **close and reopen Viber** — it should
  catch the key during the reconnect. It listens for up to 120 seconds (`--timeout` to
  extend).

## Step 3 — Decrypt a copy (`open`)

Viber does **not** need to be running for this. It always works on a *copy*
(`export\viber_enc.db`), never your live database:
```powershell
python viber.py open --method all
```
`--method all` tries every known key/salt/KDF combination in turn. On success:
```
[+] SUCCESS [raw compat4] tables in master=NN
[OK] clean file -> export\viber_plain.db
```
If every variant fails, you're on a modern Viber → use `python viber.py all` instead
(see the warning at the top).

### What the methods mean

| `--method` | Strategy |
|---|---|
| `raw` | `PRAGMA key = x'KEY'` with the captured key directly (SQLCipher compat 4 and 3) |
| `salt` | key combined with an explicit `cipher_salt` |
| `kdf` | derive the key via PBKDF2 over the key bytes + salt (various iterations/HMACs) |
| `all` | try `raw`, then `salt`, then `kdf` — **recommended** |

## Step 4 — Build the readable output from the decrypted copy

Point the normal commands at the decrypted file with `--db`:
```powershell
python viber.py log   --db export\viber_plain.db
python viber.py media --db export\viber_plain.db
python viber.py html  --db export\viber_plain.db
```
Then open `export\viber_chats.html` or `export\viber_messages.txt` just like the easy path.

---

## Where do the key and salt live?

In `.env`, next to `viber.py`:
```
VIBER_HEXKEY=5f3a...
VIBER_SALT=a17c...
```
`--write-env` fills these in for you; you can also paste them manually. `.env` is
gitignored and never committed. See also
**[Command Reference → Configuration](Command-Reference#configuration-env)**.

## Troubleshooting this flow

- **`Missing 'sqlcipher3-wheels'`** → run `pip install sqlcipher3-wheels`.
- **`No VIBER_HEXKEY in .env`** → run Step 2 with `--write-env` first.
- **`open` fails on every variant** → modern Viber; the key is transformed. Use the
  live `export`/`all` path.
- More: **[Troubleshooting](Troubleshooting)**.
