---
theme: default
colorSchema: dark
background: none
title: AI 共智時代，我看到的五個改變
info: |
  ## AI 共智時代，我看到的五個改變
  這是一份近期導入 AI 工作流程後的觀察筆記。
class: text-center
transition: fade
---

# AI 共智時代

### 我看到的五個改變

<div class="section-tag mt-6">OBSERVATIONS</div>

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Next <carbon:arrow-right />
</div>

---

# 今天我想聊的事

<div class="mt-6 grid gap-3 font-mono text-lg">
  <div><span class="section-tag mr-3">00</span> 與 AI 合作：先建立共同認知</div>
  <div><span class="section-tag mr-3">01</span> AI 開始接手哪些工作？</div>
  <div><span class="section-tag mr-3">02</span> 瓶頸從「寫程式」變成「設計流程」</div>
  <div><span class="section-tag mr-3">03</span> 工作的重心正在改變</div>
  <div><span class="section-tag mr-3">04</span> 不是所有問題，都只有一個 AI 答案</div>
  <div><span class="section-tag mr-3">05</span> AI 越強，軟體工程反而越重要</div>
  <div><span class="section-tag mr-3">Q&A</span> 你看到哪些改變？</div>
</div>

---

# 書籍推薦

這次觀察的起點，是我開始把 AI 當成一起工作的夥伴，而不只是查詢工具。

<div class="flex">
<img src="./assets/examples/book.jpg" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/book2.jpg" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

# 與 AI 合作：先建立共同認知

我想先借用 Ethan Mollick《工作者的AI共智模式：讓AI成為第二專長，加速專業升級》（Co-Intelligence）的四個原則，建立今天的共同語言。

<div class="grid grid-cols-2 gap-4 mt-6">
  <div class="callout">
    <div class="section-tag mb-2">Always invite AI to the table</div>
    永遠邀請 AI 上桌，先問問它能不能幫忙拆問題、補盲點。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">Keep a human in the loop</div>
    保持人在迴圈中，重要決策與最後驗證仍然由人負責。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">Treat AI like a person</div>
    把 AI 當成協作者，清楚告訴它角色、背景、限制與輸出格式。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">This is the worst AI you'll ever use</div>
    假設今天用到的是最差的一次 AI，流程要能隨著模型進步而升級。
  </div>
</div>

<div v-click class="callout mt-5">
  這四句話也是後面五個觀察的底層前提：AI 要被納入工作流，但人要設計邊界與驗證方式。
</div>

---

<div class="big-num">01</div>

# AI 開始接手哪些工作？

<div class="section-tag mt-6">CHANGE 01</div>

<div class="text-xl opacity-75 mt-6">
  我先從「低風險、重複性高、容易驗證」的工作開始導入 AI。
</div>

---

<div class="section-tag">01</div>

# AI 開始接手哪些工作？

第一個改變，是我開始把一些工作先交給 AI 做，再由人來判斷與收斂。

<div class="grid grid-cols-2 gap-4 mt-8">
  <div class="callout">
    <div class="section-tag mb-3">適合交給 AI</div>
    <ul class="space-y-2">
      <li>會議摘要、issue 轉寫、資料整理</li>
      <li>文件初稿、SOP 草稿、格式轉換</li>
      <li>可規則化、可驗證、重複性高的工作</li>
    </ul>
  </div>
  <div class="callout">
    <div class="section-tag mb-3">先保留給人類</div>
    <ul class="space-y-2">
      <li>高風險決策與最後拍板</li>
      <li>需要脈絡判斷與跨部門協調</li>
      <li>目標還不清楚、需要先定義問題的任務</li>
    </ul>
  </div>
</div>

<div v-click class="callout mt-6">
  我的做法是：先從低風險、重複性高、容易檢查的工作開始，再慢慢往更複雜的流程推進。
</div>

---

<div class="section-tag">01 · 案例 CASE STUDY</div>

# 以 Claude Skills 為例

我把重複的工作流程寫成 Skill，讓 AI 自己判斷什麼時候該用、怎麼用。

<div class="flex gap-2 mt-6">
<img src="./assets/examples/skills-in-claude.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/skills-practice.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

<div class="section-tag">01 · 案例 CASE STUDY</div>

# 以 gitea-mcp 為例

另一個例子，是把 Gitea 整合進 AI 工作流程，讓 AI 不只回答問題，也能直接讀取專案脈絡。

---

Prompt:

```
請用 gitea-mcp 工具幫我抓取這個 issue 至 issue 資料夾，並儲存成 md 檔。
```

<br>

這裡的重點不只是「讓 AI 讀到內容」，而是讓 AI 走完一段可重複的流程：讀取、整理、輸出、回寫。

<div class="flex gap-2">
<img src="./assets/examples/gitea-mcp-use.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/gitea-view-online.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

# gitea-mcp

把 Gitea 帶進 AI 工作流程的 MCP Server

<div class="grid grid-cols-3 gap-4 mt-10">
  <div class="callout">
    <div class="section-tag mb-3">讀取脈絡</div>
    讓 AI 直接看 repo、issue、PR、commit，而不是只靠我們手動貼內容。
  </div>
  <div class="callout">
    <div class="section-tag mb-3">執行任務</div>
    把搜尋、整理、建立 issue、更新狀態這類動作接進同一段工作流程。
  </div>
  <div class="callout">
    <div class="section-tag mb-3">保留驗證</div>
    AI 可以先處理，但最後仍要回到專案脈絡中確認結果是否正確。
  </div>
</div>

<div class="abs-br m-6 text-xl opacity-50">
  接下來看三種運行模式
</div>

---

layout: two-cols
layoutClass: gap-8

# gitea-mcp 是什麼？

**gitea-mcp** 是一個 [MCP (Model Context Protocol)](https://modelcontextprotocol.io) Server。對我來說，它的價值是讓 AI 助手能直接和 Gitea 倉庫互動。

<br>

### 核心功能

- 📁 瀏覽倉庫檔案與目錄結構
- 🔍 搜尋程式碼與 Issues
- 🔀 查看 Pull Requests 與 Commits
- 📝 建立與更新 Issues
- 🏷️ 管理 Labels 與 Milestones

::right::

<div class="mt-8">

### 支援三種模式

```
gitea-mcp
├── HTTP Mode     ← 傳統請求/回應
├── SSE Mode      ← 即時串流事件
└── Studio Mode   ← 視覺化介面
```

<br>

### 快速安裝

```bash
npx gitea-mcp --mode http
npx gitea-mcp --mode sse
npx gitea-mcp --mode studio
```

</div>

---

# HTTP 模式

HTTP 是最直覺的運行方式，透過標準 HTTP 請求與 MCP 客戶端溝通。

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

### 適合場景

- CI/CD 流程整合
- 腳本自動化呼叫
- 無持久連線需求的環境

### 啟動方式

```bash
gitea-mcp --mode http \
  --port 3000 \
  --gitea-url https://gitea.example.com \
  --token YOUR_API_TOKEN
```

</div>
<div>

### MCP 設定範例

```json
{
  "mcpServers": {
    "gitea-mcp": {
      "transport": "http",
      "url": "http://localhost:3000/mcp"
    }
  }
}
```

### 運作流程

```
Client → HTTP POST /mcp → gitea-mcp
       ←   JSON Response  ←
```

</div>
</div>

---

# SSE 模式

SSE 適合需要持續連線的情境，Server 可以主動把即時事件推送給客戶端。

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

### 適合場景

- 需要即時通知（Push Event）
- 長時間執行的操作（如 CI 狀態追蹤）
- 支援串流回應的 MCP 客戶端

### 啟動方式

```bash
gitea-mcp --mode sse \
  --port 3001 \
  --gitea-url https://gitea.example.com \
  --token YOUR_API_TOKEN
```

</div>
<div>

### MCP 設定範例

```json
{
  "mcpServers": {
    "gitea-mcp": {
      "transport": "sse",
      "url": "http://localhost:3001/sse"
    }
  }
}
```

### 運作流程

```
Client → GET /sse (保持連線)
       ← event: message    ←
       ← event: tool_result ←
       ← event: done        ←
```

</div>
</div>

---

# Studio 模式

Studio 模式比較適合開發與展示，可以在視覺化介面中直接測試與使用 gitea-mcp 工具。

<div class="grid grid-cols-2 gap-6 mt-4">
<div>

### 適合場景

- 開發與測試階段
- 非技術使用者操作
- 在 Claude.ai 介面中直接使用

### 啟動方式

```bash
gitea-mcp --mode studio \
  --gitea-url https://gitea.example.com \
  --token YOUR_API_TOKEN
```

Studio 模式會自動透過 `stdio` 與 Claude Desktop 或 Claude.ai 溝通。

</div>
<div>

### Claude Desktop 設定

```json
{
  "mcpServers": {
    "gitea-mcp": {
      "command": "npx",
      "args": [
        "gitea-mcp",
        "--mode",
        "studio",
        "--gitea-url",
        "https://gitea.example.com",
        "--token",
        "YOUR_TOKEN"
      ]
    }
  }
}
```

</div>
</div>

---

# 三種模式比較

<div class="section-tag mb-6">如何選擇，不是看哪個最強，而是看場景需要什麼</div>

| 模式       | 傳輸協定               | 連線方式           | 適用情境                 |
| ---------- | ---------------------- | ------------------ | ------------------------ |
| **HTTP**   | HTTP POST              | 短連線，請求/回應  | 自動化腳本、CI/CD        |
| **SSE**    | HTTP GET (EventStream) | 長連線，伺服器推送 | 即時通知、串流輸出       |
| **Studio** | stdio                  | 行程間通訊         | Claude Desktop、本地開發 |

<br>

<div v-click class="text-lg opacity-70">
  實務上，我會依照使用場景選擇模式，而不是先預設某一種最好
</div>

---

<div class="section-tag">CASE STUDY · DEMO</div>

# 🎬 實機 DEMO

<div class="demo-box mt-8 mx-auto" style="max-width: 700px;">
  <div class="text-4xl">▶</div>
  <div>接下來我會用 gitea-mcp 走一次實際操作流程</div>
  <div class="text-sm opacity-60">從 issue 讀取，到整理成 Markdown，再回到專案脈絡中檢查</div>
</div>

---

# 什麼變了？什麼沒變？

<div class="grid gap-5 mt-8">
  <div class="flex items-center gap-4">
    <div class="badge badge-same">目標與挑戰 不變</div>
    <div>我們還是要快速、正確地解決問題，交付真正有價值的軟體。</div>
  </div>
  <div class="flex items-center gap-4">
    <div class="badge badge-same">原則與本質 不變</div>
    <div>Clean Code、測試、命名、重構、架構設計、Domain Knowledge，仍然會決定最後品質。</div>
  </div>
  <div class="flex items-center gap-4">
    <div class="badge badge-changed">瓶頸與限制 變了</div>
    <div>我感受到的瓶頸，正在從「寫程式」轉移到「設計 Workflow」。</div>
  </div>
  <div class="flex items-center gap-4">
    <div class="badge badge-changed">基準與基礎 變了</div>
    <div>工作重心從「動手實作」移向「定義問題、驗證結果」，人類判斷力的門檻反而提高。</div>
  </div>
</div>

<div class="section-tag mt-8">概念參考 [1]：Flow 不死，AI 時代 DevOps 的不變本質</div>

---

# Flow 不死：DevOps 的四個不變本質

AI 改變了軟體開發的速度與工具，但沒有改變我們真正要解決的問題。

<div class="grid grid-cols-2 gap-4 mt-7">
  <div class="callout">
    <div class="section-tag mb-2">Flow</div>
    讓需求到交付的路徑暢通，看見整體流程裡的瓶頸與浪費。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">Feedback</div>
    讓資訊能被即時看見，問題能被快速顯現與檢驗。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">Automation</div>
    把規則明確、定期重複、可檢核的事交給機器。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">Collaboration</div>
    消除人與人、人與流程、人與工具之間的摩擦，放大集體能力。
  </div>
</div>

<div v-click class="callout mt-5">
  不變的是目標：更頻繁、更快速、持續地交付高品質產品，為客戶帶來價值。
</div>

<div v-click class="callout mt-3">
  以前自動化、可觀測性常被視為理想狀態；現在有 AI 輔助，這些能力更像是該要有的基本配備。
</div>

---

# Flow：從需求到交付

在 AI 時代，我會更在意一件事：整條價值流是不是看得見、流得動、回饋夠快。

<div class="grid grid-cols-3 gap-4 mt-8">
  <div class="callout">
    <div class="section-tag mb-3">看見流程</div>
    用 VSM 或類似方式，把需求、開發、測試、部署、回饋串成一張圖。
  </div>
  <div class="callout">
    <div class="section-tag mb-3">找出瓶頸</div>
    系統變快後，瓶頸會逐層浮現：需求、環境、測試、審查、協作都可能卡住。
  </div>
  <div class="callout">
    <div class="section-tag mb-3">加快回饋</div>
    Log、metric、測試、review、AI 輔助分析，都是不同頻率與角度的 Feedback。
  </div>
</div>

<div v-click class="callout mt-6">
  系統越快，承擔的風險就越高，也就需要更快速、更頻繁的回饋。
</div>

---

<div class="big-num">02</div>

# 真正的瓶頸，開始從「寫程式」變成「設計流程」

<div class="section-tag mt-6">CHANGE 02</div>

<div class="text-xl opacity-75 mt-6">
  當 AI 變快，慢下來的地方反而是：流程怎麼拆、工具怎麼接、結果怎麼驗。
</div>

---

<div class="section-tag">02</div>

# 真正的瓶頸，開始從「寫程式」變成「設計流程」

AI 能完成的工作越來越多，但我也越來越常卡在另一件事：怎麼把 Workflow 設計好。

<div class="grid grid-cols-3 gap-4 mt-8">
  <div class="callout">
    <div class="section-tag mb-3">1. 定義輸入</div>
    先說清楚資料來源、限制、格式與成功標準。
  </div>
  <div class="callout">
    <div class="section-tag mb-3">2. 串接工具</div>
    把搜尋、整理、執行、回寫接成一段穩定流程。
  </div>
  <div class="callout">
    <div class="section-tag mb-3">3. 驗證輸出</div>
    讓人類能快速檢查、修正與回饋，形成閉環。
  </div>
</div>

<div class="callout mt-6">
  所以瓶頸不再只是「會不會寫」，而是「能不能把工作拆成 AI 可以穩定完成、而且人類能有效驗證的流程」。
</div>

---

<div class="big-num">03</div>

# 工作的重心正在改變

<div class="section-tag mt-6">CHANGE 03</div>

<div class="text-xl opacity-75 mt-6">
  實作不再是唯一核心，定義問題與驗證結果開始變成更關鍵的能力。
</div>

---

<div class="section-tag">03</div>

# 工作的重心正在改變

當 AI 開始接手一部分實作，人類的工作重心就會往前後兩端移動：定義問題、設計流程、驗證結果。

---

如果用 **V-Model（V 型開發模型）** 來看，左邊是需求與設計，右邊是對應的驗證與測試，中間才是實作。當 AI 接手更多中間的實作，人類的重心自然會往左右兩端移動：定義問題（左）與驗證結果（右）。

<img src="./assets/examples/v-model.png" class="rounded-lg border border-white/20 mt-6 mx-auto block" style="max-height: 380px; object-fit: contain;" />

---

<div class="big-num">04</div>

# 不是所有問題，都只有一個 AI 答案

<div class="section-tag mt-6">CHANGE 04</div>

<div class="text-xl opacity-75 mt-6">
  AI 的答案不是單一真理，而是一組需要比較、驗證與判斷的候選方案。
</div>

---

<div class="section-tag">04</div>

# 不是所有問題，都只有一個 AI 答案

第四個改變，是我開始更清楚感受到：不同模型、不同 Prompt，甚至不同 Context，都可能帶來不同結果。

我會特別留意幾個問題：

<v-clicks>

- 哪些問題不同模型回答都很接近？
- 哪些問題不同模型會有完全不同的觀點？
- 哪些工作可以相信 AI？
- 哪些工作需要交叉驗證？
- 哪些議題仍需要人類做最後判斷？

</v-clicks>

<div v-click class="callout mt-6">
  我的結論是：不是所有工作都適合完全交給 AI，人類的判斷力反而變得更重要。
</div>

---

<div class="section-tag">04 · 案例 CASE STUDY</div>

# 相近答案的例子

當我問「Ethan Mollick《工作者的AI共智模式：讓AI成為第二專長，加速專業升級》的四個原則是什麼」，Gemini、ChatGPT、Claude 給出的方向很接近。

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="text-center">

<img src="./assets/examples/similar-gemini.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 100%;" />

<div class="section-tag mt-2">Gemini</div>

</div>

<div class="text-center">

<img src="./assets/examples/similar-chatgpt.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 100%;" />

<div class="section-tag mt-2">ChatGPT</div>

</div>

<div class="text-center">

<img src="./assets/examples/similar-claude.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 100%;" />

<div class="section-tag mt-2">Claude</div>

</div>

</div>

---

<div class="section-tag">04 · 案例 CASE STUDY</div>

# 答案不一樣的例子

但當我問「如何正確地做 code review 來減少 bug」，Gemini、ChatGPT、Claude 的切入角度就明顯不同。

<div class="grid grid-cols-3 gap-4 mt-4">

<div class="text-center">

<img src="./assets/examples/different-gemini.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 100%;" />

<div class="section-tag mt-2">Gemini</div>

</div>

<div class="text-center">

<img src="./assets/examples/different-chatgpt.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 100%;" />

<div class="section-tag mt-2">ChatGPT</div>

</div>

<div class="text-center">

<img src="./assets/examples/different-claude.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 100%;" />

<div class="section-tag mt-2">Claude</div>

</div>

</div>

---

<div class="big-num">05</div>

# AI 越強，軟體工程反而越重要

<div class="section-tag mt-6">CHANGE 05</div>

<div class="text-xl opacity-75 mt-6">
  AI 會加速產出，也會放大系統裡原本好的或不好的工程習慣。
</div>

---

<div class="section-tag">05</div>

# AI 越強，軟體工程反而越重要

最後一個觀察是：AI 會放大生產力，也會放大我們原本的工程品質。

這些基本功會變得更重要：

<div class="grid grid-cols-3 gap-3 mt-6 font-mono text-center">
  <div v-click class="callout">Clean Code</div>
  <div v-click class="callout">測試</div>
  <div v-click class="callout">命名</div>
  <div v-click class="callout">重構</div>
  <div v-click class="callout">架構設計</div>
  <div v-click class="callout">Domain Knowledge</div>
</div>

<div v-click class="callout mt-6">
  我的體會是：AI 可以協助實作，但好的軟體工程，仍然決定最終品質。
</div>

---

# 我們可以刻意學習什麼？

如果 AI 讓產出變快，那更值得刻意練習的，會是那些能提高判斷品質與協作品質的能力。

<div class="grid grid-cols-2 gap-4 mt-7">
  <div class="callout">
    <div class="section-tag mb-2">定義問題</div>
    把模糊需求拆成清楚的目標、限制、輸入、輸出與驗收標準。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">設計回饋</div>
    讓測試、log、metric、review、AI 輔助檢查形成更快的 Feedback loop。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">拆解流程</div>
    把工作拆成 AI 能穩定處理、人類能有效驗證的小步驟。
  </div>
  <div class="callout">
    <div class="section-tag mb-2">保留判斷</div>
    練習比較不同答案、辨識風險，並在關鍵決策上負責任地拍板。
  </div>
</div>

<div v-click class="callout mt-5">
  參考觀點：未來的差異不只是「誰比較會用 AI」，而是誰更能把 AI 放進好的流程、好的回饋、好的協作裡。
</div>

---

# 參考資料

<div class="grid gap-4 mt-8 font-mono">
  <div class="callout">
    [1] Flow 不死：AI 時代 DevOps 的不變本質<br/>
    <a href="https://speakerdeck.com/cheng_wei_chen/flow-bu-si-ai-shi-dai-devops-de-bu-bian-ben-zhi" target="_blank" class="text-sm opacity-70">speakerdeck.com/cheng_wei_chen/flow-bu-si-ai-shi-dai-devops-de-bu-bian-ben-zhi</a>
  </div>
  <div class="callout">
    [2] 延伸資料<br/>
    <a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2YvYy82OGIyNDY3NDYwN2M2OWQ5L0lnQmoxYTMxelNxRlJvdFpDLXJXaTdZcEFVRGFHdW0zaE1hZWExcEp2RkhmV0hVP2U9UUc3YmVj&cid=68B24674607C69D9&id=68B24674607C69D9%21s4f8ce1504f5b4d74837374c054e41fe2&parId=68B24674607C69D9%21sf5add5632acd46858b590bead68bb629&o=OneUp" target="_blank" class="text-sm opacity-70 break-all">OneDrive 共享連結</a>
  </div>
</div>

---

# Q&A

<div class="text-xl opacity-70 mt-4">你最近看到哪些 AI 帶來的改變？</div>

<div class="grid grid-cols-3 gap-4 mt-10">
  <div class="callout">哪些工作已經可以交給 AI？</div>
  <div class="callout">哪些地方反而更需要人判斷？</div>
  <div class="callout">你的團隊下一步想先改哪個流程？</div>
</div>

<div class="section-tag mt-10">THANKS</div>
