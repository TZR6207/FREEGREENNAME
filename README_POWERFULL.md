# CHINNU_CRATLAND POWERFULL — kya fast hua

## 1) IDs add (Bulk upload) — ab 0.1s me 1000+ IDs

| Pehle | Ab |
|---|---|
| UI har 250 IDs ka chunk **ek ke baad ek** (sequential) bhejta tha | UI **1000 IDs ka chunk**, **3 parallel workers** |
| Har chunk ke response me poora accounts list wapas aata tha (2631 IDs = ~430 KB per chunk) | Response me sirf counts (`added / skipped / banned / total`) |
| `accounts.json` har chunk pe `indent=2` me poora rewrite | **compact** JSON + atomic `os.replace` (2x chhota, fast, crash-safe) |
| Do parallel upload chunks ek dusre ka data uda sakte the | Server par `_upload_lock` — merge serialize, **data loss nahi** |
| Upload ke baad JWT auto-check **5 threads**, 25s timeout, har chunk pe naya thread | **Single queue + manager, 64 threads**, 12s timeout — 150 IDs ~5-10s me check |

Test result (local): 1500 entries (300 duplicate + 1200 naye) = **0.085s**, 2 concurrent chunks (1200 naye) = **0.2s**, total exact, koi data loss nahi. 150 fake IDs JWT check + delete ~5-10s me (pehle 5 threads par minute+).

## 2) Game / run — full parallel

| Setting | Pehle | Ab (default) | Env override |
|---|---|---|---|
| Login parallel (`login_sem`) | 100 | **0 = unlimited** (saare ek saath) | `CRAFTLAND_PARALLEL_LOGINS=50` (throttle) |
| Workshop like parallel | 64 | **256** | `CRAFTLAND_LIKE_WORKERS=128` |
| Repeat joins / slots (UI default) | 320 (range max 600) | **1000** (range max 5000, presets 320/600/1000/2500/5000) | UI se |
| Manual JWT scan max threads | 50 | **200** (UI options 10..200, default 50) | `CRAFTLAND_SCAN_MAX_THREADS=300` |
| HTTP accept queue | default | **256** | — |

`start()` me `max_matches >= len(selected IDs)` already enforce hota hai — har selected ID ko slot milta hai. Run ke beech naye IDs add karo to unke bot tasks turant spawn hote hain (pehle jaisa).

## 3) Env vars (sab optional)

```bash
export CRAFTLAND_PARALLEL_LOGINS=0        # 0 = unlimited login parallel
export CRAFTLAND_LIKE_WORKERS=256         # like parallel
export CRAFTLAND_JWT_THREADS=64           # upload ke baad JWT auto-check threads
export CRAFTLAND_JWT_TIMEOUT=12           # JWT API timeout seconds
export CRAFTLAND_JWT_AUTOCHECK=0          # 1 = on (default), 0 = upload pe auto-check band (IDs turant rehte hain)
export CRAFTLAND_SCAN_MAX_THREADS=200     # manual JWT check max threads
bash start.sh
```

> `CRAFTLAND_JWT_AUTOCHECK=0` matlab invalid IDs auto-delete nahi honge — baad me UI se "JWT check" button dabao.

## 4) Update kaise karo (VM / Instabox)

Zip kholo, purane folder me ye files replace karo (data safe hai):

```
ui_server.py
app.py
engine.py
index.html
README_POWERFULL.md
```

`accounts.json`, `banned_uids.json`, `proxies.txt` ko **chhedna nahi** — zip me jo accounts.json hai wo snapshot hai, VM ka current data overwrite mat karna. Phir:

```bash
bash start.sh
```

## 5) Files changed

- `ui_server.py` — upload merge fast+atomic compact, upload response slim, JWT queue manager (64 threads), scan threads up to 200, cap default 5000, HTTP queue 256
- `app.py` — login unlimited default, like executor 256 (`CRAFTLAND_LIKE_WORKERS`)
- `engine.py` — login unlimited default (same as app.py)
- `index.html` — upload 1000/chunk × 3 parallel + elapsed time toast, JWT threads options 10–200 (default 50), Repeat joins default 1000 / range 5000
