---
theme: default
colorSchema: dark
background: none
title: AI 共智時代，我看到的五個改變
info: |
  ## AI 共智時代，我看到的五個改變
  分享近期導入 AI 工作流程後，觀察到的五個改變。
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

# 今天想聊的事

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

<div class="flex">
<img src="./assets/examples/book.jpg" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/book2.jpg" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

# 與 AI 合作：先建立共同認知

以 Ethan Mollick《工作者的AI共智模式：讓AI成為第二專長，加速專業升級》(Co-Intelligence) 提出的四個核心原則作為開場。

<div class="grid grid-cols-2 gap-4 mt-8">
  <div class="callout">永遠邀請 AI 上桌<br/><span class="text-sm opacity-70">Always invite AI to the table</span></div>
  <div class="callout">保持人在迴圈中<br/><span class="text-sm opacity-70">Keep a human in the loop</span></div>
  <div class="callout">把 AI 當人看待，並告訴它扮演什麼角色<br/><span class="text-sm opacity-70">Treat AI like a person</span></div>
  <div class="callout">假設這是你會用到最差的一次 AI<br/><span class="text-sm opacity-70">This is the worst AI you'll ever use</span></div>
</div>

---

layout: center
class: text-center

---

<div class="big-num">01</div>

# AI 開始接手哪些工作？

---

<div class="section-tag">01</div>

# AI 開始接手哪些工作？

分享近期導入 AI 的工作，以及哪些工作開始適合交給 AI。

<div class="img-placeholder mt-8">
  圖片預留區 · IMAGE PLACEHOLDER<br/>
  <span class="text-xs opacity-60">建議放入：工作項目 / Before-After 對照</span>
</div>

---

<div class="section-tag">01 · 案例 CASE STUDY</div>

# 以 Claude Skills 為例

把重複的工作流程寫成 Skill，AI 會自動判斷什麼時候該用、怎麼用。

<div class="flex gap-2 mt-6">
<img src="./assets/examples/skills-in-claude.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/skills-practice.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

<div class="section-tag">01 · 案例 CASE STUDY</div>

# 以 gitea-mcp 為例

一個實際導入 AI 工作流程的例子：把 Gitea 整合進 AI 工作流程的 MCP Server。

---

Prompt:

```
請用 gitea-mcp 工具幫我抓取這個 issue 至 issue 資料夾，並儲存成 md 檔。
```

<br>
<div class="flex gap-2">
<img src="./assets/examples/gitea-mcp-use.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/gitea-view-online.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

# gitea-mcp

將 Gitea 整合進 AI 工作流程的 MCP Server

<div class="abs-br m-6 text-xl opacity-50">
  三種運行模式
</div>

---

layout: two-cols
layoutClass: gap-8

---

# gitea-mcp 是什麼？

**gitea-mcp** 是一個 [MCP (Model Context Protocol)](https://modelcontextprotocol.io) Server，讓 AI 助手能夠直接與 Gitea 倉庫互動。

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

最基本的運行方式，透過標準 HTTP 請求與 MCP 客戶端溝通。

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

使用 Server-Sent Events，讓 Server 能主動推送即時事件給客戶端。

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

整合至 Claude.ai Studio，提供視覺化介面直接測試與使用 gitea-mcp 工具。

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

layout: center
class: text-center

---

# 三種模式比較

| 模式       | 傳輸協定               | 連線方式           | 適用情境                 |
| ---------- | ---------------------- | ------------------ | ------------------------ |
| **HTTP**   | HTTP POST              | 短連線，請求/回應  | 自動化腳本、CI/CD        |
| **SSE**    | HTTP GET (EventStream) | 長連線，伺服器推送 | 即時通知、串流輸出       |
| **Studio** | stdio                  | 行程間通訊         | Claude Desktop、本地開發 |

<br>

<div v-click class="text-lg opacity-70">
  根據你的使用環境選擇最合適的模式
</div>

---

layout: center
class: text-center

---

<div class="section-tag">CASE STUDY · DEMO</div>

# 🎬 實機 DEMO

<div class="demo-box mt-8 mx-auto" style="max-width: 700px;">
  <div class="text-4xl">▶</div>
  <div>此處插入 gitea-mcp 實際操作錄影</div>
  <div class="text-sm opacity-60">建議：HTTP / SSE / Studio 三種模式各示範一次</div>
</div>

---

# 什麼變了？什麼沒變？

<div class="grid gap-5 mt-8">
  <div class="flex items-center gap-4">
    <div class="badge badge-same">目標與挑戰 不變</div>
    <div>如何快速、正確地把問題解決掉，交付有價值的軟體。</div>
  </div>
  <div class="flex items-center gap-4">
    <div class="badge badge-same">原則與本質 不變</div>
    <div>Clean Code、測試、命名、重構、架構設計、Domain Knowledge，仍然決定最終品質。</div>
  </div>
  <div class="flex items-center gap-4">
    <div class="badge badge-changed">瓶頸與限制 變了</div>
    <div>瓶頸從「寫程式」轉移到「設計 Workflow」。</div>
  </div>
  <div class="flex items-center gap-4">
    <div class="badge badge-changed">基準與基礎 變了</div>
    <div>工作重心從「動手實作」變成「定義問題、驗證結果」，人類判斷力的門檻反而提高。</div>
  </div>
</div>

<div class="section-tag mt-8">概念參考 [1]：Flow 不死，AI 時代 DevOps 的不變本質</div>

---

layout: center
class: text-center

---

<div class="big-num">02</div>

# 真正的瓶頸，開始從「寫程式」變成「設計流程」

---

<div class="section-tag">02</div>

# 真正的瓶頸，開始從「寫程式」變成「設計流程」

AI 能完成許多工作，但 Workflow 的設計開始成為新的挑戰。

<div class="img-placeholder mt-8">
  圖片預留區 · IMAGE PLACEHOLDER<br/>
  <span class="text-xs opacity-60">建議放入：Workflow 設計示意圖</span>
</div>

---

layout: center
class: text-center

---

<div class="big-num">03</div>

# 工作的重心正在改變

---

<div class="section-tag">03</div>

# 工作的重心正在改變

AI 開始接手實作，人類開始負責定義問題、驗證結果與設計流程。

---

以 **V-Model（V 型開發模型）** 來看：左邊是需求與設計，右邊是對應的驗證與測試，中間才是實作。當 AI 接手了中間的實作，人類的重心自然往左右兩端移動——定義問題（左）與驗證結果（右）。

<img src="./assets/examples/v-model.png" class="rounded-lg border border-white/20 mt-6 mx-auto block" style="max-height: 380px; object-fit: contain;" />

---

<div class="big-num">04</div>

# 不是所有問題，都只有一個 AI 答案

---

<div class="section-tag">04</div>

# 不是所有問題，都只有一個 AI 答案

不同 AI 模型、不同 Prompt，甚至不同 Context，都可能得到不同的結果。

例如：

<v-clicks>

- 哪些問題不同模型回答都很接近？
- 哪些問題不同模型會有完全不同的觀點？
- 哪些工作可以相信 AI？
- 哪些工作需要交叉驗證？
- 哪些議題仍需要人類做最後判斷？

</v-clicks>

<div v-click class="callout mt-6">
  思考：不是所有工作都適合完全交給 AI，人類的判斷力反而變得更重要。
</div>

---

<div class="section-tag">04 · 案例 CASE STUDY</div>

# 相近答案的例子

同樣問「Ethan Mollick《工作者的AI共智模式：讓AI成為第二專長，加速專業升級》的四個原則是什麼」，Gemini、ChatGPT、Claude 給出的內容方向一致。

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

同樣問「如何正確的 code review 來減少 bug」，Gemini、ChatGPT、Claude 切入的角度明顯不同。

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

layout: center
class: text-center

---

<div class="big-num">05</div>

# AI 越強，軟體工程反而越重要

---

<div class="section-tag">05</div>

# AI 越強，軟體工程反而越重要

AI 能放大生產力，也會放大軟體工程品質。

例如：

<div class="grid grid-cols-3 gap-3 mt-6 font-mono text-center">
  <div v-click class="callout">Clean Code</div>
  <div v-click class="callout">測試</div>
  <div v-click class="callout">命名</div>
  <div v-click class="callout">重構</div>
  <div v-click class="callout">架構設計</div>
  <div v-click class="callout">Domain Knowledge</div>
</div>

<div v-click class="callout mt-6">
  思考：AI 可以協助實作，但好的軟體工程，仍然決定最終品質。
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

layout: center
class: text-center

---

# Q&A

<div class="text-xl opacity-70 mt-4">大家最近看到哪些 AI 帶來的改變？</div>

<div class="section-tag mt-12">THANKS</div>
