# 常駐部署：cloudflared 具名隧道 + systemd（固定網址）

本文件記錄 KIF2C 平台**固定公開網址**的完整部署方式，讓換機器或重灌系統時可照步驟復原。
做法參照姊妹專案 `protein_peptide_docking_task`（ppdock），共用同一個 Cloudflare 帳號與
`biobug.ai` zone。

- **固定公開網址**：<https://kif2c.biobug.ai>
- **資料流**：GitHub Pages 前端（`https://jong-liu.github.io/kif2c-binding-platform/`）
  → Cloudflare 邊緣 → cloudflared 具名隧道 → 本機後端 `http://localhost:8000`
  → push `jobs/*.json` 觸發 Actions → RTX 3060 self-hosted runner 跑 Chai-1
  → 結果回寫 `results/` → 前端讀取顯示。
- **為什麼用具名隧道**：網址固定（不像 quick tunnel 每次重啟換隨機網址，前端得靠
  `scripts/sync_tunnel_url.sh` 自動改網址＋重部署 Pages，有 1–2 分鐘空窗）；
  不需公開 IP、不需開防火牆入站埠；本機服務主動對外建立隧道連線。

> ⚠️ **這些設定檔在 repo 外**（`~/.cloudflared/`、`~/.config/systemd/user/`），
> 且其中 `*.json`（隧道憑證）與 `cert.pem`（帳號憑證）是**機密，絕不可進 repo**。
> 本文件只記「如何重建」與「非機密範本」。

---

## 0. 前置需求

| 項目 | 說明 |
|------|------|
| Cloudflare 帳號 | 免費方案即可；本機已登入（ppdock 時建的 `~/.cloudflared/cert.pem`） |
| 網域（zone） | `biobug.ai`（在 Cloudflare Registrar 購入並託管 DNS） |
| `cloudflared` | 本機 `/usr/local/bin/cloudflared`（目前 `2026.9.3`） |
| 後端可跑 | `backend/.venv` ＋ `backend/api_server.py` 能在 `127.0.0.1:8000` 起來 |
| systemd user + linger | 服務開機自動起、登出不被殺 |

安裝 cloudflared（Linux amd64，若尚未裝）：

```bash
curl -L -o /tmp/cloudflared \
  https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64
sudo install -m 0755 /tmp/cloudflared /usr/local/bin/cloudflared
cloudflared --version
```

---

## 1. 建立具名隧道（一次性）

因為本機 `~/.cloudflared/cert.pem` 已存在（ppdock 登入 biobug.ai 時建的），
**可跳過 `cloudflared tunnel login`**，直接建隧道：

```bash
# (1) 建立具名隧道 kif2c，產生 ~/.cloudflared/<TUNNEL_ID>.json（隧道憑證，機密）
cloudflared tunnel create kif2c

# (2) 把子網域 CNAME 指向此隧道
#     ⚠️ 本機有多條隧道，預設 ~/.cloudflared/config.yml 綁的是 ppdock。
#        route dns / info 等子指令會優先採用該檔的 tunnel 欄，蓋掉名稱參數，
#        因此務必帶 --config 指向 kif2c 專屬設定（見第 2 節），否則會誤指到 ppdock。
cloudflared --config ~/.cloudflared/kif2c.yml tunnel route dns --overwrite-dns kif2c kif2c.biobug.ai

# 確認（要帶 --config 才會解析到 kif2c，而非 ppdock）
cloudflared --config ~/.cloudflared/kif2c.yml tunnel info kif2c
```

> 目前的隧道 id 為 `89473136-920b-4961-b74e-7f9c13ebe892`。
> 重建時會產生**新的 id**，記得同步更新下方 `kif2c.yml` 的 `tunnel` 與 `credentials-file`。

---

## 2. `~/.cloudflared/kif2c.yml`（非機密範本）

> ⚠️ 不要用預設 `config.yml`——那是 ppdock 的。kif2c 用**獨立檔** `kif2c.yml`，
> 執行時以 `--config` 指定，兩條隧道才能在同一台機器共存互不干擾。

```yaml
tunnel: <TUNNEL_ID>
credentials-file: /home/<user>/.cloudflared/<TUNNEL_ID>.json

# QUIC/UDP 7844 在本主機被擋；強制 http2（走 TCP），否則隧道註冊不上
# （Cloudflare Error 1033）。這是本機必需，不是通用設定。
protocol: http2
no-autoupdate: true

ingress:
  - hostname: kif2c.biobug.ai
    service: http://localhost:8000
  - service: http_status:404
```

本機實際值：`tunnel: 89473136-920b-4961-b74e-7f9c13ebe892`，
`credentials-file: /home/jong/.cloudflared/89473136-920b-4961-b74e-7f9c13ebe892.json`。

---

## 3. systemd user 服務（kif2c-tunnel）

repo 內範本：`deploy/systemd/kif2c-tunnel.service`（部署到 `~/.config/systemd/user/`）。

```ini
[Unit]
Description=KIF2C cloudflared named tunnel -> kif2c.biobug.ai (localhost:8000)
Documentation=https://github.com/jong-liu/kif2c-binding-platform
After=network-online.target kif2c-api.service
Wants=network-online.target kif2c-api.service

[Service]
Type=simple
ExecStart=/usr/local/bin/cloudflared --config /home/jong/.cloudflared/kif2c.yml tunnel run kif2c
Restart=always
RestartSec=5
SyslogIdentifier=kif2c-tunnel

[Install]
WantedBy=default.target
```

> 後端 `kif2c-api.service`（:8000）不變；機密（`JWT_SECRET`/`GH_TOKEN`）在 `backend/.env`
> （已 gitignore）。CORS 放行 `https://jong-liu.github.io`（前端 origin），與隧道網址無關，不用改。

---

## 4. 啟用 / 更新

```bash
# 首次：讓 user 服務在登出／重開機後仍續跑
sudo loginctl enable-linger "$USER"

cp deploy/systemd/kif2c-tunnel.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now kif2c-tunnel.service
systemctl --user is-active kif2c-tunnel.service   # 應為 active
```

---

## 5. 驗證

```bash
# 本機後端健康
curl -s http://localhost:8000/api/health

# 公開網址健康（走 Cloudflare + 具名隧道）
curl -s https://kif2c.biobug.ai/api/health

# CORS preflight（模擬 GitHub Pages 前端）
curl -s -o /dev/null -w "%{http_code}\n" -X OPTIONS \
  -H "Origin: https://jong-liu.github.io" \
  -H "Access-Control-Request-Method: POST" \
  https://kif2c.biobug.ai/api/login
```

全綠後，Pages 前端（`frontend/app.js` 的 `DEFAULT_API_BASE = https://kif2c.biobug.ai`）
登入 → 送單應能端對端跑完。

---

## 6. 日常操作

```bash
systemctl --user status kif2c-tunnel.service
journalctl --user -u kif2c-tunnel.service -f

# 改 kif2c.yml 後重啟隧道
systemctl --user restart kif2c-tunnel.service
```

---

## 7. 踩坑筆記

| 症狀 | 原因 | 解法 |
|------|------|------|
| `tunnel info/route dns kif2c` 竟回傳 **ppdock** 的資訊 | 預設 `~/.cloudflared/config.yml` 綁 ppdock，子指令優先採用其 `tunnel` 欄 | 一律帶 `--config ~/.cloudflared/kif2c.yml` |
| 隧道起不來、Cloudflare **Error 1033** | 本主機 QUIC/UDP 7844 被擋 | `kif2c.yml` 加 `protocol: http2`（走 TCP） |
| 新 zone 首次 TLS 握手失敗（alert 552） | Universal SSL 邊緣憑證還在簽發 | 等它簽好；biobug.ai 已簽過，kif2c 子網域可立即可用 |

---

## 8. ⚠️ 共用機器注意（不要誤動別的專案）

本機另有獨立專案的對外服務，**勿停、勿改、勿刪**：

- **ppdock**：`ppdock-tunnel.service` → `ppdock.biobug.ai`（:5000，用預設 `config.yml`）
- **PL-Dock**：`ngrok.service` → :8443

操作務必帶 `kif2c-` 前綴的服務名與 `--config ~/.cloudflared/kif2c.yml`，避免誤動 ppdock。

---

## 9. 機密清單（永不進 repo）

- `~/.cloudflared/cert.pem`（Cloudflare 帳號憑證，ppdock 與 kif2c 共用）
- `~/.cloudflared/<TUNNEL_ID>.json`（kif2c 隧道憑證）
- `backend/.env`（`JWT_SECRET`、`GH_TOKEN`）

`~/.cloudflared/kif2c.yml` 本身不含機密（僅指向上述檔案路徑），可照第 2 節範本重建。
