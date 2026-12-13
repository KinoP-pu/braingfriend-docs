# Line 機械人設定：Messaging API ＋ 自架 relay（匯出歷史）

> 最後更新：2026-11-30｜對應版本：`1.0.0+1`（versionCode 1）
> 對象：**要自己開 Line 機械人的使用者**。本篇**純文字、沒有截圖**（Line Developers 的版面常改版）。
> 相關：[09 聊天紀錄匯出](09-聊天紀錄匯出.md)、[10 設定與平台連線](10-設定與平台連線.md)。

## 一、先搞懂 Line 的兩個「半邊」

| 你要的功能 | 走什麼 | 需要什麼 |
|---|---|---|
| **推播**（骰子結果、機械人發言送到 Line） | Line 官方 **Messaging API** | Channel Access Token ＋ 推送目標 ID |
| **匯出歷史**（把群組對話抓成本機檔案） | **Line 沒有歷史 API**，必須自架 `tools/line_relay`（repo 內附） | Channel Secret ＋ relay ＋ webhook 指到 relay |

App 的 Line 對話框（標題「Line 頻道」）最上面那行小字就是這件事：「Line 僅支援推播；要匯出歷史需設定下方的 relay。」

所以**只做推播**的人只要第二～六節；**要匯出歷史**的人還要做完第七～九節。

## 二、建立官方帳號（Messaging API channel）

1. 用你的 Line 帳號登入 **LINE Developers Console**（`developers.line.biz`）。
2. 第一次要先 **Create a provider**（provider＝開發者或公司名稱，之後會出現在授權畫面；一個 provider 底下可以有很多 channel）。
3. Provider 底下 → **Create a channel** → 選 **Messaging API**（不是 LINE Login、不是 LIFF）。
4. 填 channel 名稱（**這就是使用者看到的官方帳號名稱**）、說明、類別、大頭貼（可後補）、Email。
5. 同意條款 → 建立完成。**一個 channel ＝ 一個官方帳號 ＝ 一組 token。**

## 三、抄下三個值

在該 channel 的兩個分頁裡：

| 值 | 在哪 | 長相 | 用在哪 |
|---|---|---|---|
| **Channel ID** | Basic settings | 約 9 位英數字（例 `2006123456`） | 記帳用；App 不需要 |
| **Channel secret** | Basic settings | 32 字元 | relay 驗 webhook 簽章（必填給 relay） |
| **Channel access token（long-lived）** | Messaging API 分頁最下方，按 **Issue** | 很長一串（JWT 樣） | App 的「Channel Access Token」 |

⚠️ **Channel access token 只顯示一次**：抄下來存好；按 Reissue 會讓舊的立刻失效。外洩等於別人可以冒你的官方帳號發訊息給所有好友——外洩就 Reissue，並更新 App。

## 四、把「回應模式」調對（最容易漏的一步）

到 **LINE Official Account Manager**（`oa.line.me`）→ 設定 → **回應設定**：

- **啟用 Messaging API**：要開（否則 webhook 根本不送）。
- **自動回應訊息**：要**關**（不然使用者打任何字都會收到罐頭回覆，跟骰子無關，還可能蓋掉你的訊息）。
- **Webhook**：有架 relay 才需要開（第八節）。
- **允許加入群組／多人聊天室**：要開，否則機械人被邀進群也會被自動踢出。

這些開關在 OA Manager 與 Developers Console 兩邊會互相對應，在同一個地方改就好。

## 五、把機械人加進群、拿到推送目標 ID

1. Messaging API 分頁上有該 channel 的 **QR code** 與 **Bot basic ID**（`@xxx`）。用要跑團的那個 Line 帳號掃碼／搜尋加好友。
2. 要讓骰子結果進群 → 把機械人**邀進那個群組**（機械人不能自己進群，一定要有人邀）。
3. **推送目標 ID** 的格式：

   | 類型 | 開頭 | 說明 |
   |---|---|---|
   | 群組 | `C…` | 群組（App 匯出時也填這個） |
   | 多人聊天室 | `R…` | 臨時多人群 |
   | 一對一 | `U…` | 某個使用者的 userId（含你自己） |

4. App 本身**不會顯示**這些 id。最快拿到的方法就是**先架 relay**（第七節），之後用 `/line/channels` 直接列出你收到的所有頻道 id（第九節）。沒有 relay 又想只做推播，只能先用群組 id——群組 id 一樣得靠 relay 或 webhook 工具才看得到，這是 Line 平台的限制，不是 App 的。

## 六、填進 App（推播）

1. 設定 →「**Line**」卡片 →「**編輯**」→ 對話框「Line 頻道」。
2. 填「Channel Access Token」（必填）、「Channel Secret」（可留空，只有 relay 驗簽要用）、「推送目標 ID」（要推播就得填）。
3. 按對話框左下「**測試連線**」——它打 `GET https://api.line.me/v2/bot/info`：
   - 成功 → 藍字「已連線：<官方帳號顯示名稱>」；
   - 失敗 → 紅字「連線失敗：<原因>」（見第十一節）。
   - 這顆**只驗 token**，不驗 secret、也不驗推送目標 ID。
4. 按「**儲存**」。卡片副標會變成「Token <遮罩>」（沒設定時是「尚未設定 Line channel token。」）。
5. 送訊息的功能在**骰子板頁尾的「發言機械人」**，不在這裡。

## 七、要匯出歷史 → 自架 relay（`tools/line_relay`）

`tools/line_relay/` 是一支**純 Dart、不需要 Flutter** 的小服務：接 Line webhook → 驗簽 → 存 ndjson（附件可另存）→ 提供查詢 API 給 App。詳細說明在同一個資料夾的 `README.md`。

最小啟動（Linux／macOS）：

```
export LINE_CHANNEL_SECRET='你的 channel secret'
export RELAY_TOKEN="$(openssl rand -base64 32)"
export PORT=8080
export RELAY_DATA_FILE=/var/lib/line_relay/line_relay.ndjson
dart run tools/line_relay/line_relay.dart
```

Windows PowerShell 對照：

```
$env:LINE_CHANNEL_SECRET = '你的 channel secret'
$env:RELAY_TOKEN = '先用 openssl rand -base64 32 產生'
$env:PORT = '8080'
dart run tools/line_relay/line_relay.dart
```

| 環境變數 | 必填 | 預設 | 說明 |
|---|---|---|---|
| `LINE_CHANNEL_SECRET` | ✅ | — | 空著 → 啟動直接失敗 |
| `RELAY_TOKEN` | ✅ | — | App 帶的 Bearer token，建議 32 bytes 隨機；空著 → 啟動失敗 |
| `PORT` | | `8080` | 監聽埠 |
| `RELAY_DATA_FILE` | | 專案內預設路徑 | 事件存檔；**別留在 repo 裡** |
| `RELAY_RETENTION_DAYS` | | `90` | 保留天數（試跑可設 `0` 關掉清理） |
| `RELAY_MAX_ROWS` | | `2000000` | 最多筆數 |
| `RELAY_CONTENT_DIR`／`RELAY_FETCH_CONTENT` | | — | 要不要把圖片/檔案抓下來本機 |
| `RELAY_RATE_LIMIT` | | 內建 | 查詢 API 的限流 |

已經容器化的話，同資料夾有 `Dockerfile`、`docker-compose.yml`、`Caddyfile.example`（幫你自動簽 HTTPS）。

## 八、把 webhook 指到 relay（一定要 HTTPS）

1. relay 必須有**公開的 HTTPS 位址**：Line 只接受 `https`、憑證要有效、埠 443。本機測試可用 ngrok／cloudflared 之類暫時穿透；長期請用 Caddy／Nginx 反向代理（`Caddyfile.example` 就是這個用途）。
2. Developers Console → 該 channel → **Messaging API** → **Webhook URL** 填 `https://<你的網域>/line/webhook`，按 **Verify**（relay 驗簽成功會回 200）。
3. 同一頁把 **Use webhook** 打開。
4. 之後群組／好友傳來的訊息才會進 relay；**機械人加入群組之前**的訊息永遠拿不到。

## 九、把 relay 接進 App

1. 設定 →「Line」→「編輯」→ 對話框下半部「**Line relay（聊天歷史）**」。
2. 「**Relay 位址**」填 `https://<你的網域>`（不要加 `/line/messages`），「**Relay token**」填第七節那串 `RELAY_TOKEN`。
3. **兩欄要同時填或同時留空**：只填一個會擋下儲存並顯示「請同時填寫 relay 位址與 token，或兩者都留空。」
4. 儲存後卡片會多一行「Relay <網址>」。
5. 匯出時「頻道 / 群組 id」填 `C…`／`R…`／`U…`。列出 relay 認得的頻道：

   ```
   curl -H "Authorization: Bearer <RELAY_TOKEN>" https://<你的網域>/line/channels
   ```

   回傳像 `{"channels":[{"channelId":"C123…","channelType":"group","lastMessageAt":…,"messageCount":1}]}`。

## 十、relay 的 API 一覽（自己除錯時看）

| 方法 | 路徑 | 認證 | 用途 |
|---|---|---|---|
| `POST` | `/line/webhook` | Line 簽章 `X-Line-Signature` | 接 Line 事件；**一律回 200**（只有簽章錯回 401，避免 Line 重送風暴） |
| `GET` | `/line/channels` | `Authorization: Bearer` | 已收到的頻道清單 |
| `GET` | `/line/messages` | `Authorization: Bearer` | 讀某頻道訊息；`limit` 預設 200、上限 1000 |
| `GET` | `/line/content` | `Authorization: Bearer` | 取圖片／檔案內容（需開 `RELAY_FETCH_CONTENT`） |
| `GET` | `/healthz` | 無 | 自檢，回事件數與時間；不計入限流 |

## 十一、錯誤對照

| 現象 | 可能原因 | 先試這個 |
|---|---|---|
| 「連線失敗：HTTP 401」 | token 錯、被 Reissue 過、或多貼了空白／換行 | 重新 Issue、重新貼，清空重填一次 |
| 「連線失敗：…」逾時／網路錯誤 | 連不到 `api.line.me`（代理、防火牆、離線） | 換網路；用瀏覽器開 `https://api.line.me/v2/bot/info` 看回應 |
| 「請同時填寫 relay 位址與 token，或兩者都留空。」 | relay 只填一半 | 兩欄一起填，或一起清空 |
| 「請輸入以 http 開頭的位址。」 | relay 位址漏了 `https://` | 補上協議 |
| 「請輸入 Token。」 | Channel Access Token 空白 | 貼上 token（relay 不能代替它） |
| 匯出說「這個平台還沒接上（缺憑證或外掛）」 | token 或 relay 缺一 | 兩邊都補齊 |
| 匯出 0 則訊息 | webhook 沒開／沒驗過、機械人沒進群、或只有加入前的訊息 | 依第八節逐項核對，先 `curl https://<網域>/healthz` |
| Webhook 的 Verify 失敗 | relay 沒起來、憑證無效、路徑少了 `/line/webhook` | 先 `curl https://<網域>/healthz`，再看 relay 主控台錯誤 |

## 十二、安全與誠實聲明

- **Channel access token 與 channel secret 都等於那個官方帳號的控制權**。App 會把 token 存進系統安全儲存（不進資料庫），但 relay 的 `.env`／資料檔要自己保管好，別 commit。
- relay 存的是**真實聊天內容**（ndjson＋附件）：注意備份、權限與保留天數（`RELAY_RETENTION_DAYS` 預設 90 天、`RELAY_MAX_ROWS` 預設 200 萬筆）。
- **誠實聲明**：本 repo 的 Line 匯出路徑（`LineRelayBackedExportSource`）與 relay 都**只有單元測試，沒有對真實 Line 官方帳號跑過一輪**。第一次接請先在本機把 relay 跑起來、照 `README.md` 的 curl 範例送一個假事件，確認有進 ndjson、`/line/channels` 看得到，再去 Developers Console 設 webhook。
- relay 只收「Line 願意送給你的事件」，不是整個群的完整歷史；**機械人加入之前的訊息永遠拿不到**。

---

相關章節：[09 聊天紀錄匯出](09-聊天紀錄匯出.md)、[10 設定與平台連線](10-設定與平台連線.md)、[Discord 圖文教學](Discord-圖文教學.md)、[OneBot（QQ）機械人設定](OneBot-QQ-機械人設定.md)。
