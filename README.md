# py-version-runtime-txt

A stdlib HTTP server that returns the running **`sys.version`**, with a
**`runtime.txt`** pinning `python-3.12.4` (Heroku-style).

## Expected on deploy
**The pin should be applied (Python 3.12.4).** `GET /` returns the actual runtime
Python version, so the response shows whether `runtime.txt` was honored
(expect `python 3.12.4`). `requirements.txt` carries one unused pure dep so
Python is detected; the app is stdlib-only.

> Verifies whether komuta's build honors `runtime.txt` or ignores it.

## Run
```bash
python main.py
```
