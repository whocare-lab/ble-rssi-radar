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

## ✨ 功能

- **圖形化量表**：半圓儀表 + 指針 + 冷→熱漸層（藍 → 綠 → 黃 → 紅）
- **自動百分比換算**：`pct = (RSSI − (−100)) / ((−30) − (−100)) × 100`，並夾限在 0～100%
- **峰值記憶**：白色刻度標記本次最強訊號的位置，方便回頭找剛剛的熱點
- **60 秒走勢圖**：線往右上爬＝你走對方向
- **趨勢判讀**：自動顯示「⬆️ 越來越近」/「⬇️ 走反了」
- **蓋格計數器音效**：越近，滴答越急、音調越高（不用一直盯螢幕）
- **震動回饋**：手機支援時，越近震越密
- **兩種藍牙模式**
  - `追蹤單一裝置`：`requestDevice()` + `watchAdvertisements()`
  - `掃描全部裝置`：`requestLEScan()`，列出周邊所有廣播，點一下鎖定目標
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
| iOS + **Bluefy – Web BLE Browser** | ✅ | App Store 安裝後貼上網址即可 |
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

## 授權

MIT License
