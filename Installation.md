# Installation

This page assumes you are **not** a developer. It walks through everything from a fresh
Windows PC to a working tool.

## 1. Check that you have Python 3.10+

This project needs **Python 3.10 or newer** on **Windows**.

Open a terminal (see the box below) and type:
```powershell
python --version
```
- If you see `Python 3.10.x` or higher → you're good, skip to step 3.
- If you see `python is not recognized` → Python isn't installed or isn't on your PATH.
  Install it from [python.org/downloads](https://www.python.org/downloads/) and, in the
  installer, **tick the box “Add python.exe to PATH”** before clicking Install. Then close
  and reopen the terminal.

> 💡 **How do I open a terminal *in the project folder*?**
> Open the folder where you unzipped this project in **File Explorer**. Click once in the
> **address bar** at the top, type `powershell`, and press **Enter**. A terminal opens,
> already pointing at this folder. Every command in this wiki is typed in that window.

## 2. Make sure Viber Desktop is running

For the normal (recommended) workflow, **Viber Desktop must be installed, running, and
signed in** on the same PC. That is what keeps the database unlocked. (You do *not* need
your phone.)

## 3. Install the dependencies (one-time)

In the terminal, in the project folder:
```powershell
pip install -r requirements.txt
```
If `pip` is *"not recognized"*, use:
```powershell
python -m pip install -r requirements.txt
```
This installs `frida` and `frida-tools` (required). The `sqlcipher3-wheels` package is
**only** needed for the advanced offline `open` method — you don't need it for the normal
workflow.

### Optional: install as a command

If you'd rather type `viber-export` than `python viber.py`:
```powershell
pip install .              # then:  viber-export all
pip install .[offline]     # also installs sqlcipher3-wheels for the 'open' method
```

## 4. Verify everything is ready

```powershell
python viber.py doctor
```
You want to see:
```
Viber running  : yes (pid=...)
viber.db       : C:\Users\<you>\AppData\Roaming\ViberPC\<number>\viber.db  (exists)
self number    : <your number>
dep frida      : ok
```
If **Viber running** says `NO`, start Viber Desktop and sign in, then run `doctor` again.

## 5. You're set

Continue to **[Quick Start](Quick-Start)**.

---

### Do I need to configure anything? (`.env`)

Usually **no** — the database path and your account number are auto-detected. Only create
a `.env` (copy from `.env.example`) if auto-detection fails or you want to point at a
specific database. See **[Command Reference → Configuration](Command-Reference#configuration-env)**.
