# 執行任務 Tasks — 萬世巨星 互動網頁

> 依建議順序拆解，每個任務標示預估時數與完成判準。全部完成後即可交付單一 `index.html`。

---

## 里程碑 M1 — 骨架與設計系統（預估 2h）

### T1.1 建立 `index.html` 基礎骨架
- [ ] HTML5 doctype、`lang="zh-Hant"`、viewport meta（`width=device-width, initial-scale=1, viewport-fit=cover`）。
- [ ] 引入 Google Fonts：`Noto Sans TC`（主）+ `Noto Serif TC`（引用字）。
- [ ] 建立 `<style>`、`<script>` 區塊預留；`<script>` 最底部常數區：`CONTACT_URL`、`AUDIO_DEFAULT`、`ENABLE_SKIP`、`ENABLE_PERSONALIZATION`、`ENABLE_VIDEO_TESTIMONY`。
- **判準**：手機瀏覽器開啟顯示空白頁，無 console 錯誤。

### T1.2 建立 CSS 設計系統（夜空主題）
- [ ] 定義 CSS 變數：深夜藍 `#0B1A3A`、星光金 `#F5C451`、霓虹紫 `#6B4BFF`、柔白 `#F2EEDD`、血紅 `#D24B4B`。
- [ ] 字級、間距、圓角、陰影、光暈（`--glow-gold`、`--glow-purple`）變數。
- [ ] 通用 class：`.btn`（含 glow 狀態）、`.card`、`.stage`、`.text-quote`（襯線引用）。
- [ ] Mobile-first media query 斷點（480 / 768 / 820 max）。
- **判準**：DevTools 切換三種裝置寬度無破版；亮暗對比達 WCAG AA。

### T1.3 建立全螢幕舞台（Stage）容器
- [ ] `.stage` 佔滿 `100dvh`，安全區域 `env(safe-area-inset-*)`。
- [ ] 淡入/淡出切換動畫（CSS keyframe）；關卡間 250ms 過場。
- [ ] 支援 `prefers-reduced-motion`：降級為瞬切 + 淡入。
- **判準**：能以 JS 切換兩個假舞台有過場動畫；偏好減少動畫時自動降級。

### T1.4 星空粒子背景層
- [ ] 背景 canvas 或 CSS：隨機分布 60+ 顆微星（閃爍動畫）。
- [ ] 第 9 關後切換至亮色模式（整體提亮 25%）。
- **判準**：手機上 60fps 流暢；降級模式下為靜態星空。

---

## 里程碑 M2 — 主畫面 Hub 星空迷路（預估 2.5h）

### T2.1 繪製 14 顆星的星軌路徑
- [ ] inline SVG 繪製蜿蜒曲線 + 14 個星形節點（從左下到右上）。
- [ ] 每顆星有三種狀態：locked（灰暗）/ available（脈動）/ cleared（穩定金光）。
- [ ] 第 9 顆（中央）與第 14 顆（終點）尺寸較大；萬世巨星為八芒星。
- **判準**：手機上比例正確、路徑視覺清晰易懂。

### T2.2 星星點擊與狀態機
- [ ] 每顆星帶 `data-level` 屬性（1–14）。
- [ ] 點擊可挑戰的星 → 進入對應關卡；點擊鎖定星 → 震動提示。
- [ ] 已通關星連線以金色漸層發光。
- **判準**：點擊任一可用星能進入對應 stage。

### T2.3 進度條與標題
- [ ] 上方顯示「萬世巨星 — 尋找人生的終極解答」。
- [ ] 下方顯示 `已點亮 X / 14` 進度文字。
- [ ] 右下角靜音切換；左下角「重玩」按鈕（需 confirm）。
- **判準**：狀態改變時進度同步更新。

### T2.4 `localStorage` 進度儲存
- [ ] 狀態物件 `{ completed: [1,2,...], audio: false, playerName: "", playerStruggle: "", playerTried: [], personalBurden: "" }`。
- [ ] 載入時還原；每關通過後寫入。
- [ ] 重玩按鈕清空；跳關功能（`?skip=1` or 檔頭 `ENABLE_SKIP`）顯示「直接點擊任一星」。
- [ ] 重玩需提供「保留 / 清除個人化資料」二選一。
- **判準**：重新整理後進度與個人化資料保留；跳關模式可自由切換關卡。

### T2.5 自我診斷卡（Slide 1.5）與個人化引擎
- [ ] 第 1 關通關後、進入 Hub 前，插入 `self-diagnose` 全螢幕卡片：
  - 問題 1：暱稱輸入（限 8 字，預設「朋友」）→ `playerName`。
  - 問題 2：困擾單選（5 選）→ `playerStruggle`。
  - 問題 3：曾試方法多選（最多 3）→ `playerTried[]`。
- [ ] 每題皆顯示「跳過 →」按鈕；跳過時填入預設值。
- [ ] 共用函式 `applyPersonalization(text)`：把 `{playerName}`、`{burden}` 等模板替換為 `localStorage` 存的值。
- [ ] 文案套用點：L3 開頭、L5 追加情境句、L6 三道門標籤、L13 第 2 條鎖鏈、結局禱告卡開頭、見證卡署名。
- [ ] 受 `ENABLE_PERSONALIZATION = false` 控制可整段關閉。
- **判準**：填寫後對應關卡文案改變；跳過或關閉後使用通用文案、流程不中斷。

---

## 里程碑 M3 — 關卡框架（預估 2h）

### T3.1 關卡資料結構
- [ ] JS 陣列定義 14 關：`{ id, title, subtitle, body, interaction, pieceType, pieceCoords }`。
- [ ] 文案完全對應簡報 14 張投影片（見 plan.md）。
- **判準**：`LEVELS.length === 14`。

### T3.2 關卡渲染引擎
- [ ] `renderLevel(id)` 根據 `interaction` 類型動態掛載 UI。
- [ ] 通用「完成」按鈕僅在互動完成後啟用；附「返回 Hub」輔助按鈕。
- [ ] 支援 `prefers-reduced-motion` 的簡化版本。
- **判準**：可手動切換到任一關卡並回到 Hub，無記憶體洩漏。

### T3.3 關卡過場與星光吸附動畫
- [ ] 通關後：該星從卡片中央飛回 Hub 對應位置（`transform` + `requestAnimationFrame`）。
- [ ] 金色粒子拖尾（CSS + 少量 JS）。
- [ ] 第 9 關特別處理：觸發全站亮度轉場。
- **判準**：動畫流暢、手機無卡頓；降級模式下為淡入。

---

## 里程碑 M4 — 14 關互動元件實作（預估 6–8h）

> 每關 25–40 分鐘。將互動類型封裝成可重用元件。

### T4.1 互動元件庫
- [ ] `star-tap`（點擊閃爍星揭露）
- [ ] `self-diagnose`（自我診斷卡，3 題）
- [ ] `maze-trace`（手指描繪迷宮路徑，掃過 4 節點）— **fallback: `sequence-tap`**
- [ ] `toggle-truth`（對錯選擇揭露真相）
- [ ] `puppet-strings`（剪繩，越剪越多）
- [ ] `fill-void`（堆疊物件、空洞永不滿）
- [ ] `three-doors`（推開三扇門皆磚牆；門標籤可由 `playerTried` 動態替換）
- [ ] `scale-balance`（天平永不平衡）
- [ ] `receipt-scratch`（手指塗抹擦除錯誤抬頭，露出「上帝」）— **fallback: `receipt-reveal`**
- [ ] `star-descend`（巨星降臨轉場）
- [ ] `swap-labels`（拖曳有罪/無罪互換）
- [ ] `name-flip`（3×3 記憶翻牌，配對皆失敗，唯耶穌發光）— **fallback: `name-pick`**
- [ ] `gps-activate`（雙按鈕長按啟動導航）
- [ ] `chain-break`（連點敲碎三鎖鏈；含 `personal-input` 子模組接收 `personalBurden`）
- [ ] `connect-stars`（手指依序連結 14 顆星，金光延伸）— **fallback: `walk-path`**

### T4.2 逐關實作對應
- [ ] L1 夜幕啟程：`star-tap`
- [ ] **Slide 1.5 自我診斷：`self-diagnose`（可跳過）**
- [ ] L2 四步驟迷宮：`maze-trace`
- [ ] L3 罪的天性：`toggle-truth`（套用 `{playerName}` 開頭）
- [ ] L4 無力循環：`puppet-strings`
- [ ] L5 空虛之峰：`fill-void`（依 `playerStruggle` 追加情境句）
- [ ] L6 三道錯門：`three-doors`（門標籤動態替換 `playerTried`）
- [ ] L7 天平不平：`scale-balance`
- [ ] L8 找對債主：`receipt-scratch`
- [ ] L9 **巨星降臨**（關鍵轉場）：`star-descend`
- [ ] L10 代換救贖：`swap-labels`
- [ ] L11 別無他名：`name-flip`
- [ ] L12 啟動導航：`gps-activate`
- [ ] L13 奪回主權：`chain-break` + `personal-input`（第 2 條鎖鏈）
- [ ] L14 平安之路：`connect-stars`

**每關判準**：手機上可完整互動、完成後自動回 Hub 並更新進度；第 9 關正確觸發全站亮度變更；新增手勢元件在 `prefers-reduced-motion` 或失敗 3 次後自動降級為對應 fallback。

---

## 里程碑 M5 — 結局與分享（預估 2h）

### T5.1 結局頁
- [ ] 14 關全通後觸發：朝陽升起 + 萬世巨星 + 整條星軌全亮動畫。
- [ ] 祝福文字與三顆按鈕（儲存見證卡 / 再玩 / 聯絡同工）。
- **判準**：僅 14 關全通時出現，且視覺壯觀。

### T5.2 決志禱告卡
- [ ] 5 句禱告文逐句淡入，每句附「我同意 ✓」。
- [ ] 最後「奉耶穌的名禱告，阿們」大按鈕 → 觸發最終動畫。
- **判準**：每句需明確同意才前進；播放順序正確。

### T5.3 靜態見證卡下載（PNG）
- [ ] 以 `<canvas>` 合成：星軌、萬世巨星、祝福文字、日期、`playerName` 署名。
- [ ] 提供「儲存到相簿」下載 PNG（至少 1080×1920）。
- [ ] iOS Safari 無法直下時，改為「長按圖片儲存」提示。
- **判準**：手機 Safari / Chrome 皆能取得圖片。

### T5.4 動態見證短影片（WebM, 6 秒）
- [ ] 1080×1920 直式 canvas，60fps 動畫腳本：
  - 0.0–1.0s 微光 + 標題淡入
  - 1.0–3.0s 14 顆星依序點亮、金線串連
  - 3.0–4.5s 萬世巨星降下、十字光芒
  - 4.5–5.5s 朝陽升起、旅人剪影前進
  - 5.5–6.0s `playerName` + 日期 + `CONTACT_URL` 浮現
- [ ] 以 `MediaRecorder` 錄製 canvas 串流 → 輸出 WebM Blob → `URL.createObjectURL` 提供下載。
- [ ] 偵測 `MediaRecorder` 支援度；不支援則隱藏按鈕並顯示提示。
- [ ] 受 `ENABLE_VIDEO_TESTIMONY = false` 控制可整段關閉。
- [ ] iOS Safari 提示：影片以 `<video controls>` 預覽，提示「長按影片 → 儲存到相簿」。
- **判準**：Chrome / Edge / Firefox / Safari 14.5+ 可下載 6 秒 WebM；不支援的瀏覽器按鈕自動隱藏，PNG 路徑仍可用。

### T5.5 同工聯絡入口
- [ ] 檔頭常數 `CONTACT_URL`（LINE / mailto / 表單皆可）。
- [ ] 未設定時按鈕隱藏（不顯示壞連結）。
- **判準**：修改常數後按鈕正確顯示連結。

---

## 里程碑 M6 — 音效與細節（預估 1h）

### T6.1 音效
- [ ] Inline base64 短音效：
  - 星星閃爍 / 通關星光吸附
  - 第 9 關巨星降臨（較長，重點音效）
  - 鎖鏈斷裂、十字架代換、GPS 啟動
  - 按鈕回饋音
- [ ] 右下角靜音切換（狀態存 `localStorage`）。
- **判準**：預設靜音；開啟後對應互動有聲音；關閉後完全安靜。

### T6.2 無障礙
- [ ] 所有互動元件有 `aria-label` 與 `role`。
- [ ] 鍵盤 Tab 順序合理；Enter / Space 觸發互動。
- [ ] `prefers-reduced-motion` 自動降級。
- [ ] 文字對比 ≥ WCAG AA。
- **判準**：Lighthouse Accessibility ≥ 90。

### T6.3 載入優化
- [ ] 所有圖形採 inline SVG；音效 base64 延遲初始化（首次互動才建立 AudioContext）。
- [ ] Hub 以外的關卡 lazy render（進入才建立 DOM）。
- **判準**：Lighthouse Performance ≥ 85（手機模擬）；首屏 < 2s。

---

## 里程碑 M7 — 測試與交付（預估 1h）

### T7.1 裝置測試
- [ ] iPhone Safari（直 / 橫）
- [ ] Android Chrome
- [ ] iPad
- [ ] Desktop Chrome / Edge
- **判準**：四種環境完整走完無破圖；14 顆星依序可解。

### T7.2 內容審閱
- [ ] 與簡報 14 張投影片逐張對照文案、經文、人物引用（賈伯斯、約翰福音 14:6）。
- [ ] 請 1–2 位非信徒朋友試玩、紀錄卡關處。
- [ ] 請 1 位牧者或熟讀簡報的同工審閱神學表述是否準確。
- **判準**：文案準確、神學表述無誤；非信徒可獨立操作完成。

### T7.3 交付
- [ ] `index.html` 放入本資料夾（`d:/Project/幸福小組/萬世巨星/`）。
- [ ] 撰寫簡短 `README.md`：開啟方式、同工可調整常數、跳關用法、回報問題方式。
- **判準**：雙擊 `index.html` 即可於瀏覽器播放，離線可用。

---

## 總預估工時
**約 20–24 小時**（單人全職約 2.5–3 個工作天）。新增項目工時：
- 自我診斷 + 個人化引擎：約 1.5h
- 4 個新觸控元件（maze-trace、receipt-scratch、name-flip、connect-stars）+ fallback：約 2h
- 動態見證短影片（MediaRecorder + canvas 動畫腳本）：約 1.5h

## 風險與備案
| 風險 | 備案 |
|---|---|
| 第 9 關視覺（巨星降臨）動畫在低階手機卡頓 | 降級為漸變遮罩 + 靜態大星 |
| 單檔 HTML 過大（> 1.5MB） | 音效改用 Web Audio 合成（免 base64）、圖片純 SVG |
| 第 4 關「剪繩越剪越多」邏輯造成挫折 | 明確倒數 3 次上限，後自動播完感受文案 |
| iOS Safari canvas 下載見證卡限制 | 改為「長按圖片另存」，提示語放顯眼位置 |
| 玩家不理解 14 關路徑 | Hub 加入首次進入引導（箭頭指向第 1 顆星） |
| 神學表述不精準（特別是 L3 罪性、L10 代換） | 交付前請同工審閱；文案以簡報原文為準 |
| **新觸控元件（描繪 / 塗抹 / 連線）誤觸難** | 提供 fallback 至原機制；觸控容差放寬；失敗 3 次自動降級 |
| **MediaRecorder 在 iOS Safari < 14.5 不支援** | 偵測支援度，不支援者隱藏動態見證按鈕，僅保留 PNG |
| **動態見證影片生成時手機卡頓** | 在 `worker`-free 環境下以 `requestAnimationFrame` 分批繪製；若耗時 > 10s 提示「您的裝置較慢，建議使用 PNG 見證卡」 |
| **個人化輸入造成神學偏差**（玩家輸入不雅字） | 結局見證卡與第 13 關鎖鏈對輸入做基本字數限制與屏蔽詞過濾 |
| **玩家拒絕填個人化資料** | 全程「跳過」按鈕；跳過用通用文案，流程不中斷 |

## 參考範例
- 鄰近資料夾 `真相大白/index.html`（53KB 單檔）為結構與互動參考實作 — 可複用其 stage 切換、`localStorage`、canvas 截圖、音效常數等樣板。
- 13 關版本的任務拆解模式、視覺系統、無障礙檢查清單一併參考 `真相大白/task.md`。
