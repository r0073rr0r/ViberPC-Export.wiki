# ViberPC-Export — Documentation

Read and export **your own** Viber Desktop (ViberPC) message history on **your own**
Windows computer — into a clean, readable archive. For modern Viber **no key is
needed**: the tool uses the already-unlocked engine of the running Viber.

> ⚠️ **Boundaries.** Strictly for **your own** data on **your own** machine (backup,
> migration, personal archive). Not for other people's devices or accounts. Everything
> runs locally; nothing is uploaded anywhere.

---

## 🧭 Where to start

| If you… | Go to |
|---|---|
| Just installed Python and don't know what's next | **[Installation](Installation)** |
| Want the fastest way to export everything | **[Quick Start](Quick-Start)** |
| Want to know what each exported file is | **[Understanding the Output](Understanding-the-Output)** |
| Want details on a specific command | **[Command Reference](Command-Reference)** |
| Have an **old** Viber and need the key | **[Extract the Key & Decrypt Offline](Extract-the-Key-and-Decrypt-Offline)** |
| Care about photos / voice messages | **[Media & Voice Messages](Media-and-Voice-Messages)** |
| Hit an error | **[Troubleshooting](Troubleshooting)** · **[FAQ](FAQ)** |

---

## 🧠 How it works (in one paragraph)

Viber keeps its messages in an encrypted SQLCipher database (`viber.db`). On newer Viber
versions the key is **internally transformed**, so you cannot open `viber.db` even if you
capture the key. Instead, while Viber runs, **its own engine already holds the database
unlocked** — this tool attaches to that live connection and asks it to write the decrypted
tables into a clean, unencrypted file. The readable log, the media folder, and the HTML
chat view are all built from that clean file. For modern Viber you only need Viber to be
**running and logged in**.

---

## ⚡ The 30-second version

```powershell
pip install -r requirements.txt
python viber.py doctor      # is everything ready?
python viber.py all         # export + media + log + html
```
Then open **`export\viber_chats.html`** in your browser. Done.

See **[Quick Start](Quick-Start)** for the friendly, step-by-step version.
