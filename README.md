# Jodus調節效果互動實驗室

以「外送平台：同樣晚到 10 分鐘，熟客和新客一樣生氣嗎？」為情境的調節效果（moderation）互動教學網頁。60 筆訂單記錄外送延遲、會員身分、每月訂購次數與滿意度。學生先拖曳把手猜兩群人的斜率，再一步步看兩條迴歸線何時不再平行、交互作用項怎麼把兩條線合成一個模型、連續調節變數的簡單斜率與 Johnson–Neyman 分界點、3D 預測面如何「扭曲」，最後學會用階層迴歸與 APA 格式把調節效果寫進論文。

🔗 **線上使用：** https://jodusocnncwiy.github.io/moderation-lab/

## 適用對象

- 研究所多變量分析：調節效果、交互作用單元（大學部可使用前 4 章）
- 先備知識：複迴歸，可先使用 [Jodus複迴歸互動實驗室](https://jodusocnncwiy.github.io/multiple-regression-lab/)
- 每一步的「看說明」與「研究所延伸」預設收起，需要時再展開

## 單元內容（10 章 30 步）

| 章 | 主題 | 步驟與焦點問題 |
|---|---|---|
| 1 | 先猜一猜（2 步） | 拖曳把手猜「晚到 10 分鐘，會員和非會員各掉多少分」→ 揭曉兩條實際迴歸線 |
| 2 | 兩條線（3 步） | 不分組的一條線把差異平均掉 → 分組各畫一條線、斜率差 → 平行就是沒有調節（自動換成平行資料對照） |
| 3 | 交互作用項（4 步） | X × W 是怎麼來的 → 代入 W = 0、1 得到兩條線，b₃ = 斜率差 → 加入 X × W 的 Δ*R*² → 階層迴歸第 2 步，*F* 改變量 = *t*² |
| 4 | 連續調節（4 步） | 滑桿移動每月訂購次數 W，簡單斜率 b₁ + b₃W 跟著滑動 → −1SD／平均／+1SD 三條線 → 簡單斜率的 *SE*、*t*、*p* → 條件效果圖與 Johnson–Neyman 分界點 |
| 5 | 立體看調節（3 步，3D） | 只有主效果時預測面是平的 → 加入 X × W，平面扭曲（進入時自動播放）→ 沿 W 軸看，切片疊成簡單斜率的扇形 |
| 6 | 名目或連續（2 步） | 名目與連續調節變數的處理方式對照 → 用中位數切組會損失什麼（同一筆資料對照，加上重複抽樣 400 次的檢定力比較） |
| 7 | 中心化（3 步） | 未中心化的 b₁ 是「每月訂 0 次」的斜率 → 中心化後是「平均訂購次數」的斜率 → b₃、*t*、*R*² 不變，VIF 下降 |
| 8 | 條件與迷思（4 步） | 檢定力模擬（主效果 vs. 交互作用，n = 30～240）→ 調節 vs. 中介 → 「一組顯著、一組不顯著」不等於有調節（陷阱資料）→ 曲線關係造成假的交互作用（曲線示範資料） |
| 9 | 論文怎麼寫（4 步） | 找錯練習 → APA 兩階段階層迴歸表 → 簡單斜率表與交互作用圖 → 結果段落（隨資料即時改寫）、英文寫法、控制變數的三步驟排法 |
| 10 | 自我檢測 | 6 題選擇題，作答後立即顯示解析 |

## 操作方式

**翻頁**

- **→、空白鍵、Page Down**：下一步；**←、Page Up**：上一步；簡報筆可直接使用
- 點頁首的章節名稱跳到該章第 1 步；點步驟列的進度點跳到該步
- 需要動畫或特定視角的步驟（揭曉、平面扭曲、沿 W 軸看、檢定力模擬、中位數切組）進入時自動執行，手動按鈕仍保留

**散布圖（第 2～4 章）**

- **點空白處**：新增訂單（第 2、3 章可在右欄底部選「會員／非會員」；第 4 章的訂購次數取目前滑桿值）
- **拖曳**：移動資料點；**點兩下**：刪除資料點；第 2、3 章在觸控裝置可以改用「刪除模式」
- **資料表**（第 2 章第 2 步、第 4 章第 1 步的「看說明」）：可以直接修改數字

**其他**

- **第 1 章第 1 步**：上下拖曳兩條虛線右端的圓把手，畫出你猜的線
- **第 4 章**：滑桿選擇每月訂購次數 W；第 4 步的條件效果圖用桃紅色直線標出目前的 W
- **第 5 章**：拖曳空白處旋轉；視角按鈕有斜上方、正面（沿 W 軸看）、側面、俯視；第 2 步可按「重播：扭起來」
- **第 6 章第 2 步**：按鈕切換「中位數切組」與「保留連續」
- **第 8 章**：切換交互作用的真實大小（b₃ = 0.09 或 0.03）並重新模擬；第 3 步切換「陷阱資料」
- **第 9 章**：點表格或段落中的任何數字，可以看到它是在哪一章哪一步算出來的，並一鍵前往
- **預設資料按鈕**放在用得到的步驟的「動手試試」框內；右欄底部的「↺ 回到原始資料」可隨時復原。離開章節時，「平行」「沒有交互作用」等對照用資料會自動換回原始資料
- **全螢幕**：按 F 鍵或右上角的按鈕。網頁以 16:9 投影畫面設計，會依視窗大小自動縮放；在手機或直式螢幕上會改成上下排列

## 技術說明

- 單一 HTML 檔（`index.html`），使用原生 JavaScript 與 SVG，不需要安裝或建置；3D 圖以 SVG 自行投影繪製，不使用外部 3D 函式庫
- 外部資源：Google Fonts（Noto Sans TC）、KaTeX（公式排版，透過 CDN 載入）
- 所有統計量都在瀏覽器端即時計算，包括迴歸係數、標準誤、*t*、*p*、信賴區間、Δ*R*² 與 *F* 改變量、簡單斜率與其標準誤、Johnson–Neyman 分界點、兩條簡單斜率的差、中位數切組模型、中心化前後的 VIF；檢定力以固定亂數種子的蒙地卡羅模擬計算
- 離線使用：下載 `index.html` 後用瀏覽器開啟即可；沒有網路時，字型與公式排版會改用系統預設

## 資料說明

外送平台 60 筆訂單的外送延遲、會員身分、每月訂購次數與滿意度為**教學用虛構資料，僅供課堂示範**；「熟客對延遲比較寬容」為教學設定。第 8 章的「陷阱資料」與「曲線資料」也是為說明迷思而設計的虛構資料。資料以固定亂數種子產生，每次開啟都相同。

## 參考文獻

Aiken, L. S., & West, S. G. (1991). *Multiple regression: Testing and interpreting interactions*. Sage.

American Psychological Association. (2020). *Publication manual of the American Psychological Association* (7th ed.). https://doi.org/10.1037/0000165-000

Baranger, D. A. A., Finsaas, M. C., Goldstein, B. L., Vize, C. E., Lynam, D. R., & Olino, T. M. (2023). Tutorial: Power analyses for interaction effects in cross-sectional regressions. *Advances in Methods and Practices in Psychological Science, 6*(3), 1–13. https://doi.org/10.1177/25152459231187531

Bauer, D. J., & Curran, P. J. (2005). Probing interactions in fixed and multilevel regression: Inferential and graphical techniques. *Multivariate Behavioral Research, 40*(3), 373–400. https://doi.org/10.1207/s15327906mbr4003_5

Castillo, A., Miller, J. D., Vize, C., Baranger, D. A. A., & Lynam, D. R. (2026). When do interaction/moderation effects stabilize in linear regression? *Advances in Methods and Practices in Psychological Science, 9*(1), 1–14. https://doi.org/10.1177/25152459251407860

Finsaas, M. C., & Goldstein, B. L. (2021). Do simple slopes follow-up tests lead us astray? Advancements in the visualization and reporting of interactions. *Psychological Methods, 26*(1), 38–60. https://doi.org/10.1037/met0000266

Hayes, A. F. (2022). *Introduction to mediation, moderation, and conditional process analysis: A regression-based approach* (3rd ed.). Guilford Press.

MacCallum, R. C., Zhang, S., Preacher, K. J., & Rucker, D. D. (2002). On the practice of dichotomization of quantitative variables. *Psychological Methods, 7*(1), 19–40. https://doi.org/10.1037/1082-989X.7.1.19

Simonsohn, U. (2024). Interacting with curves: How to validly test and probe interactions in the real (nonlinear) world. *Advances in Methods and Practices in Psychological Science, 7*(1), 1–22. https://doi.org/10.1177/25152459231207787

## 版本紀錄

- **v04**：依設計規範 v04 改為章節＋步驟（10 章 30 步），每一步只回答一個問題，長說明收進「看說明」，圖表下方淨空（錄影不被字幕遮住），→／空白鍵／Page Down 翻頁。新增：第 1 章拖曳把手預測斜率；第 4 章第 4 步條件效果圖（Johnson–Neyman 由研究所延伸升為正式步驟）；第 5 章立體圖獨立成章，平面由平到扭曲的動畫與沿 W 軸看的切片；第 6 章名目或連續獨立成章，中位數切組可操作並附檢定力模擬；第 8 章「比較兩個 *p* 值」的陷阱資料與估計值信賴區間圖、曲線關係造成假交互作用的示範資料。修正拖曳後馬上點一下被誤刪。
- **v03**：首次上線（8 頁）

## 製作

Jodus｜Jodus 互動實驗室系列
