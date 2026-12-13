# 發佈頁（GitHub Pages 用）

> 狀態：**等完整版 UI 檢查後**才上 GitHub Pages；上架前替換佔位圖。
> 這是純靜態網站，不需要建置。直接開 `index.html` 就能看。

## 檔案

| 檔案 | 用途 |
|---|---|
| `index.html` | 發佈頁（對外介紹） |
| `privacy.html` | 隱私政策（Play Console 要填的那個 URL）；**內容是 `doc/00-規格/品牌/隱私政策.html` 的副本**——改政策時改那一份、再複製過來，別在這裡改（2026-12-13 同步成九節定稿版，舊的 12-07 十節版作廢） |
| `site.css` | 樣式 |
| `tokens.css` | 設計變數（與 App 主題同源：深底 #141119、金色 #E3C078） |
| `.nojekyll` | GitHub Pages 用，避免 Jekyll 處理 |

**改政策的同步指令**（唯一真相是品牌版，改完複製過來，不要兩邊各改一次）：

```powershell
Copy-Item doc/00-規格/品牌/隱私政策.html doc/00-規格/發佈頁/privacy.html -Force
```

## 要補的圖（全部目前是佔位框）

| 位置 | 檔名 | 規格 | 備註 |
|---|---|---|---|
| 頁首橫額 | `assets/feature-graphic.png` | **1024 × 500** | Play 的 feature graphic，可直接共用 |
| 首頁主視覺 | `assets/hero-phone.png` | 1080 × 1920 | 手機截圖，直式 |
| 六張畫面 | `assets/shot-01.png` … `shot-06.png` | 1080 × 1920 | 對應：首頁／角色卡／Excel 匯入／世界觀／骰子／懸浮球 |

替換方式：把 `<div class="ph">…</div>` 換成 `<img src="assets/…" alt="…">`，
並在 `site.css` 保留相同 `aspect-ratio` 以免版面跳動。

## GitHub Pages 上線步驟（你來做，約 5 分鐘）

1. 建 repo（例如 `braingfriend-site`），把本資料夾內容放到根目錄。
2. Settings → Pages → Source: `Deploy from a branch`，Branch 選 `main` / `root`。
3. 等 1–2 分鐘，網址會是 `https://<帳號>.github.io/braingfriend-site/`。
4. 把 `privacy.html` 的完整網址填進 Play Console 的「隱私政策」欄位。

## 上架前檢查

- [ ] 橫額與六張截圖已換成正式圖
- [ ] 「Google Play（上架後開放）」按鈕已改成真實商店網址
- [ ] 隱私政策的開發者／信箱／生效日與 Console 一致
- [ ] 手機寬（390px）看過一次
