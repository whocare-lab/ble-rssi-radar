# 📡 BLE RSSI 雷達 — 用藍牙訊號強度把手機找回來

> 單一 HTML 檔、零依賴、零後端。開網頁 → 選裝置 → 跟著數字走路，越接近數字越大、聲音越急。

把藍牙訊號強度（RSSI，單位 dBm）畫成一個圖形化量表，並自動把 **−100 dBm 對應 0%**、**−30 dBm 對應 100%**，變成直覺的「靠近程度」。

適用場景：手機掉在辦公室 / 車上 / 沙發縫、Find My 被公司 MDM 關掉、找不到藍牙耳機、找不到 AirTag 或智慧手錶。

---

## 🚀 立即使用

### 👉 https://whocare-lab.github.io/ble-rssi-radar/

| 方式 | 步驟 |
|---|---|
| **GitHub Pages（推薦）** | 直接開上面的網址（HTTPS，符合 Web Bluetooth 要求） |
| **本機檔案** | ⚠️ 直接雙擊 `index.html`（`file://`）**無法**使用藍牙，只能跑模擬模式 |
| **本機 HTTPS/localhost** | `python3 -m http.server 8000` 後開 `http://localhost:8000` |

> Web Bluetooth 是「安全來源」限定 API：必須 `https://` 或 `localhost`。

---

## 🍎 iPhone / iPad 使用者請先讀這段

**結論先講：iPhone 拿不到真正的 RSSI 數值。** 原因是一條完整的因果鏈：

1. iOS 上所有瀏覽器都被迫使用 WebKit 引擎，而 Safari/WebKit 從未實作 Web Bluetooth。
2. 唯一的解法是裝 **Bluefy – Web BLE Browser**，但 Bluefy 官方文件只宣稱支援
   「Central 角色連線到遠端 GATT Server」，**沒有** 提供 `watchAdvertisements()` 或 RSSI。
3. 而 Web Bluetooth 規範裡，RSSI **只能** 從 `advertisementreceived` 事件取得，
   該事件必須靠 `watchAdvertisements()` 啟動。連 Chrome 都還把它放在實驗旗標後面。

所以本專案為 iOS 另外做了 **引擎 B：GATT 連線品質雷達**。

### 引擎 B 原理

反覆對目標裝置嘗試 `gatt.connect()`，量測兩個可觀測量：

| 觀測量 | 與距離的關係 |
|---|---|
| 連線成功率 | 越接近範圍邊緣，失敗率急遽上升 |
| 連線建立延遲 | 鏈路品質差時，重傳增加，連線變慢 |

合成公式：

```js
succEma  = 0.6·succEma + 0.4·(本次成功 ? 1 : 0)
latScore = 成功 ? clamp(100 − (延遲 − 150) / 40, 5, 100) : 0   // 150ms→100 分
分數      = succEma × latScore                                   // 0 ~ 100
```

再送進同一組量表、音效與走勢圖。

### 引擎 B 的誠實限制

- **不是 dBm**，是相對指標。介面會明確標示「非 dBm」。
- 解析度比 RSSI 粗：擅長分辨「範圍內 / 範圍邊緣 / 收不到」，不擅長分辨「3 公尺 vs 5 公尺」。
- 更新率低（每次探測約 0.5～2 秒），走位要更慢。
- **只對可被連線的 BLE 配件有效**：耳機、Tag、手環、感測器。
  目標若是另一支手機，它通常不接受陌生 GATT 連線，這招會失效。

### iPhone 操作步驟

| # | 動作 |
|---|---|
| 1 | App Store 搜尋 **Bluefy – Web BLE Browser**（PNN Soft，免費）→ 安裝 |
| 2 | 首次開啟允許藍牙權限。誤按拒絕的話：設定 → 隱私權與安全性 → 藍牙 → 開啟 Bluefy |
| 3 | 在 Bluefy 網址欄輸入本站網址（必須 https），建議加書籤 |
| 4 | 先看頁面上的「**能力自檢**」表。`watchAdvertisements` 顯示 ✗ 就別按 RSSI 追蹤 |
| 5 | 按紫色的「**iOS 連線品質雷達**」→ 選單挑目標 → 打開音效 |
| 6 | 慢慢走，每步停 2～3 秒。分數上升就是方向對了 |

> iOS 不支援 Vibration API，所以震動按鈕在 iPhone 上不會有反應，請靠音效。

### 如果你要在 iPhone 上看到真正的 dBm

Web 這條路走不通，但原生 App 可以。以下都免費、都直接列出周邊裝置的 RSSI：

- **nRF Connect for Mobile**（Nordic Semiconductor 官方，功能最完整）
- **LightBlue**
- **BLE Scanner**

缺點是沒有量表、沒有蓋格音效，要自己盯數字。
**最理想的做法仍然是借一台 Android 開這個網頁跑引擎 A。**

---

## ✨ 功能

- **圖形化量表**：半圓儀表 + 指針 + 冷→熱漸層（藍 → 綠 → 黃 → 紅）
- **自動百分比換算**：`pct = (RSSI − (−100)) / ((−30) − (−100)) × 100`，並夾限在 0～100%
- **峰值記憶**：白色刻度標記本次最強訊號的位置，方便回頭找剛剛的熱點
- **60 秒走勢圖**：線往右上爬＝你走對方向
- **趨勢判讀**：自動顯示「⬆️ 越來越近」/「⬇️ 走反了」
- **蓋格計數器音效**：越近，滴答越急、音調越高（不用一直盯螢幕）
- **震動回饋**：手機支援時，越近震越密
- **三種偵測引擎**
  - `引擎 A-1 · RSSI 追蹤`：`requestDevice()` + `watchAdvertisements()`（Android / 桌機）
  - `引擎 A-2 · 全域掃描`：`requestLEScan()`，列出周邊所有廣播，點一下鎖定目標
  - `引擎 B · GATT 連線品質`：iOS / Bluefy 專用，用連線成功率與延遲取代 RSSI
- **能力自檢表**：一眼看出這台裝置支援哪些 API，不用猜為什麼沒反應
- **模擬模式**：沒有藍牙也能完整體驗（內建路徑損耗模型 + 雜訊）
- **粗略距離估算**：可調 1 公尺基準值與環境衰減指數 n
- **螢幕保持喚醒**：Wake Lock API，找東西時螢幕不會暗掉

---

## 🧮 核心原理

### 1. dBm → 百分比（線性映射）

```js
const RSSI_MIN = -100, RSSI_MAX = -30;
const toPct = r => Math.max(0, Math.min(100,
  (r - RSSI_MIN) / (RSSI_MAX - RSSI_MIN) * 100
));
```

| RSSI | 百分比 | 體感 |
|---|---|---|
| −100 dBm | 0% | 幾乎收不到 |
| −85 dBm | 21% | 很遠 |
| −70 dBm | 43% | 同一個房間 |
| −60 dBm | 57% | 幾公尺內 |
| −45 dBm | 79% | 一兩步 |
| −30 dBm | 100% | 就在手邊 |

### 2. 指數移動平均（EMA）平滑

RSSI 原始值抖動可達 ±10 dBm，直接畫圖會亂跳：

```js
ema = α · ema + (1 − α) · rssi     // 預設 α = 0.70
```

α 越大越穩定但反應越慢，可在「進階參數」即時調整。

### 3. 距離估算（僅供參考）

```
d = 10 ^ ((TxPower@1m − RSSI) / (10 × n))
```

- `TxPower@1m` 預設 −59 dBm
- `n` 為環境衰減指數：空曠 ≈ 2.0、辦公室隔間 ≈ 2.5～3.5

金屬櫃、人體、混凝土牆都會嚴重影響結果。**請把它當成「越熱越近」的指引，不要當尺。**

---

## 🎯 實戰找法（重要）

1. 用**另一台**裝置（電腦、平板、同事的 Android）開這個網頁。
2. 確認目標裝置藍牙仍開著且在廣播（手機、耳機、AirTag、手錶都可）。
3. 按「選擇裝置並開始追蹤」→ 挑到目標 → 打開音效。
4. **慢慢走，每走一步停 2～3 秒**讓數字穩定，再判斷方向。
5. 往數字上升的方向走；超過 80% 後改成小範圍掃（貼地面、抽屜、包內夾層）。
6. **屏蔽法**：用身體背對疑似方向。訊號明顯掉下去的那一側，就是它所在的方向。

---

## 🧩 瀏覽器支援

| 平台 | 支援 | 備註 |
|---|---|---|
| Android Chrome / Edge | ✅ | 需允許「位置」權限，藍牙掃描才會回傳結果 |
| Windows / macOS / Linux Chrome / Edge | ✅ | 桌機也可當偵測器 |
| iOS / iPadOS Safari | ❌ | Apple 未實作 Web Bluetooth |
| iOS / iPadOS Chrome | ❌ | 同上（底層仍是 WebKit） |
| iOS + **Bluefy** | ⚠️ 部分 | 只有 GATT，沒有 RSSI → 請用引擎 B（連線品質雷達） |
| Firefox | ❌ | 未實作 |

### 需要開啟的實驗旗標（Chromium 系）

若拿不到 RSSI，請在網址列輸入並啟用後重啟瀏覽器：

```
chrome://flags/#enable-experimental-web-platform-features
chrome://flags/#enable-web-bluetooth-new-permissions-backend
```

第一個讓 `watchAdvertisements()` / `requestLEScan()` 可用；第二個是「掃描全部裝置」模式所需。

---

## 🛠️ 自行部署到 GitHub Pages

```bash
# 1. 建立 repo 並推上去
git init
git add index.html README.md LICENSE
git commit -m "feat: BLE RSSI radar"
git branch -M main
git remote add origin https://github.com/<帳號>/<repo>.git
git push -u origin main

# 2. 開啟 Pages（任一種）
gh api -X POST repos/<帳號>/<repo>/pages -f 'source[branch]=main' -f 'source[path]=/'
# 或在 GitHub 網頁：Settings → Pages → Branch: main / root → Save
```

約 1 分鐘後即可用 `https://<帳號>.github.io/<repo>/` 開啟（HTTPS，符合 Web Bluetooth 要求）。

---

## 🔒 隱私

- 沒有後端、沒有分析、沒有網路請求，所有運算都在瀏覽器內。
- 不會儲存任何裝置識別碼；`device.id` 只存在記憶體，重新載入即消失。
- 瀏覽器提供的 `device.id` 是每個網站獨立且隨機化的代號，不等於實體 MAC 位址。

---

## ⚠️ 使用倫理

這個工具是用來**找回自己的東西**。請勿用於追蹤他人、蒐集他人位置或任何未經同意的定位行為，並遵守所在地法規（例如個資法）。

---

## 📚 參考

- [Web Bluetooth API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Web_Bluetooth_API)
- [BluetoothDevice.watchAdvertisements() — MDN](https://developer.mozilla.org/en-US/docs/Web/API/BluetoothDevice/watchAdvertisements)
- [Bluetooth.requestLEScan() — Chrome for Developers](https://developer.chrome.com/docs/capabilities/bluetooth)
- [Screen Wake Lock API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/Screen_Wake_Lock_API)
- [Bluefy – Web BLE Browser（App Store）](https://apps.apple.com/us/app/bluefy-web-ble-browser/id1492822055)
- [Bluefy 支援範圍說明 — PNN Soft](https://pnnsoft.com/portfolio/detail/bluefy-web-bluetooth-api-solution-for-ios-devices)
- [Web Bluetooth 實作狀態表 — WebBluetoothCG](https://github.com/WebBluetoothCG/web-bluetooth/blob/main/implementation-status.md)
- [Web Bluetooth 支援度 — Can I use](https://caniuse.com/web-bluetooth)

## 授權

MIT License
