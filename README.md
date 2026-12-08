# 真‧旅款王：酒店大混亂

HKDSE 旅遊與款待科合作遊戲（Overcooked 風格）。

## 目前內容
- **第一關 · 酒店**（前堂＋房務）：接待、配房型、膳食計劃（EP／CP／MAP／AP）、房態（VC／VD／OC）、執房次序
- 1 人（NPC 隊友，Tab 切換前堂／房務）或 2 人同機合作，3 分鐘一局，完結後有覆盤
- 拿錯東西丟進垃圾桶
- 三級提示：新手（直接寫房型、膳食內容，閃出要去的位置）／標準／專家（沒有動作提示）

- **連機模式**：輸入 4 位房間碼，2–4 人各用自己的裝置（Firebase Realtime Database）
- 人數越多越難：3–4 人時客人更多、耐性更短、星級門檻更高

- **第二關 · 餐廳**（F&B）：帶位、遞餐牌、落單（忌口要落特別要求單）、上菜、結帳、收枱、擺枱
- 開始畫面可自由選擇關卡；等候室有 QR code 讓手機掃描加入；遊戲中即時顯示每人分數

## 操作
- 玩家 1：WASD 移動、空白鍵／E 動作、Tab 切換角色（1 人模式）
- 玩家 2：方向鍵移動、Enter 動作

## 之後計劃
- 課堂投影模式（手機做手掣）
- 更多部門：旅行社、投訴處理

完整計劃見 [PLAN.md](PLAN.md)。

## 連機設定（只需做一次）
1. Firebase Console → Realtime Database → 規則，把 `database.rules.json` 的內容貼上並發佈。
2. Authentication → 登入方式 → 啟用「匿名」。

## 本地測試連機
網址加上 `?net=local`（例如 `index.html?net=local`），同一部電腦開兩個分頁，即可不經 Firebase 模擬兩部裝置連機。

`qrcode.js`：QR code 產生器（Kazuhiko Arase，MIT 授權），用於等候室的加入 QR code。
