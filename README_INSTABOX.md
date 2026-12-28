# Instabox.sh par chalane ka tarika (ProxyError FIX ke saath)

## 1) Upload
Ye zip Instabox machine (`jolly-fern-1913`) me upload karke unzip karo.
Purana code/folder delete karke isko replace karo (proxies.txt bhi nayi hi hai).

## 2) Install
```bash
cd <folder>
pip install -r requirements.txt
```

## 3) Pehle ye diagnostic chalao (1 command)
```bash
python3 proxy_check.py
```
Jo output aaye wo copy karke bhejo. Isse pata chalta hai:
- proxies.txt mili ya nahi (count)
- Instabox se `:3129` proxy port tak TCP pahunch rahi hai ya nahi
- seedha internet (bina proxy) kaam kar raha hai ya nahi
- modules (requests/Crypto/socks) installed hain ya nahi

## 4) Start
```bash
bash start.sh
```
UI: `http://127.0.0.1:8765` (login: admin / craftland123)

---

## ProxyError fix — kya naya hai

**Problem:** Instabox ke VM se proxy `ip:3129` tak connection nahi ban raha tha
(`ProxyError / Max retries exceeded`) — phone pe wahi proxies 100% chal rahi thin.

**Fix (is zip me already laga hua):**
1. **Direct fallback** — proxy se login fail hote hi bot ek baar **bina proxy**
   (seedha VM IP se) login try karta hai. Log me dikhega:
   `proxy fail -> direct retry: ...` phir `account=... nick=...` = SUCCESS.
2. **Auto proxy-off** — lagataar **5 proxy failures** ke baad poora proxy pool
   band ho jata hai: `proxy pool OFF kiya (5 failures) -> ab direct mode`.
   Uske baad koi proxy try nahi hota, sab seedha direct chalte hain.
   Likes bhi direct jaate hain (dead proxy ka timeout waste nahi hota).
3. **Manual switch (optional):**
   ```bash
   export MIDX_NO_PROXY=1     # proxy bilkul mat use karo
   # ya
   export MIDX_PROXY=direct   # wahi kaam
   bash start.sh
   ```

## Zaroori warning
Direct mode = saare accounts **ek hi IP** (Instabox VM) se jayenge.
Apne hisaab se IDs kam rakho (README ke mutabik ~25/IP) warna ban ka risk hai.
Agar `proxy_check.py` me `proxy ip:3129 -> FAIL` dikhe to Instabox proxy ports
block kar raha hai — tab ya to direct mode me chalao, ya proxy ka port 80/443
wala variant lo.
