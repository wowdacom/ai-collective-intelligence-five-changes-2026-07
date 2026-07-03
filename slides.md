---
theme: default
colorSchema: dark
background: none
title: AI 共智時代，我看到的幾個改變
info: |
  ## AI 共智時代，我看到的幾個改變
  這是一份近期導入 AI 工作流程後的觀察筆記。
class: text-center
transition: fade
---

# AI 共智時代

### 我看到的幾個改變

<div class="section-tag mt-6">這次觀察的起點，是把 AI 當成一起工作的夥伴，而不只是查詢工具開始。</div>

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
  這四句話也是後面幾個觀察的底層前提：AI 要被納入工作流，但人要進行決策、設計邊界與驗證方式。
</div>

---

<div class="section-tag">00 · 案例 CASE STUDY</div>

# 故事，從這裡開始

<div class="grid grid-cols-2 gap-10 mt-10 items-center">
  <div>
    <p class="text-lg opacity-80 leading-relaxed">有一天，同事丟了一份用 AI 協作完成的專案問題改善方案，我看到後的第一反應是……</p>
    <div class="callout mt-6 text-xl">
      OS：「怎麼辦，這絕對不是人類寫的......」
    </div>
  </div>
  <img src="./assets/examples/issue-create.png" class="rounded-lg border border-white/20 mx-auto block" style="max-height: 360px; object-fit: contain;" />
</div>

---

<div class="big-num">01</div>

# AI 開始接手哪些工作？

<div class="section-tag mt-6">CHANGE 01</div>

<div class="text-xl opacity-75 mt-6">
  原本從「低風險、重複性高、容易驗證」的工作開始導入 AI，但水位隨著時間開始升高。
</div>
<img src="./assets/examples/v-model.png" class="rounded-lg border border-white/20 mt-6 mx-auto block" style="max-height: 200px; object-fit: contain;" />

---

<div class="section-tag">01</div>

# AI 開始接手哪些工作？

AI 從資料查詢工具變成提供解決方案的協作者。

<div class="grid grid-cols-2 gap-4 mt-8">
  <div class="callout">
    <div class="section-tag mb-3"> AI幫你</div>
    <ul class="space-y-2">
      <li>內容摘要、issue 撰寫、資料整理</li>
      <li>規格文件初稿、SOP 草稿</li>
      <li>資料格式轉換、語言轉換</li>
      <li>可規則化、可驗證、重複性高的工作 <br><span class="opacity-70 text-sm">例：Code Review 檢查、單元測試產生、報表格式轉換</span>
      </li>
    </ul>
  </div>
  <div class="callout">
    <div class="section-tag mb-3">先保留給人類</div>
    <ul class="space-y-2">
      <li>高風險決策與最後拍板<br><span class="opacity-70 text-sm">例如：硬體資源配置、檔案管理流程</span></li>
      <li>需求的脈絡判斷與跨部門協調</li>
      <li>目標還不清楚、需要先定義問題的任務</li>
    </ul>
  </div>
</div>

<div v-click class="callout mt-6">
  新的協作方式：人與人、人與AI、AI與AI
</div>

---

<div class="section-tag">01 · 案例 CASE STUDY</div>

# 以 Claude Skills 為例進行內容摘要

試著把重複的工作流程寫成 Skill，讓 AI 自己判斷什麼時候該用、怎麼用。

<div class="flex gap-2 mt-6">
<img src="./assets/examples/skills-in-claude.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/skills-practice.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

<div class="section-tag">01 · 案例 CASE STUDY</div>

# 以 gitea-mcp + Skill 進行 local 端 code review 自動化流程

這個案例展示的是：把特定 repo 的 PR 檔案上下文抓取，和 Skill 的流程判斷能力結合起來，讓 local 端 code review 可以自動化執行，並且回寫入留言。

Command:

```
1. 設定 token
2. claude mcp add gite-mcp -- C:\Users\user\Desktop\program2026\gitea-mcp\gitea-mcp.exe --H
https://gitea.housefun.com.tw --T [token] --p 9527
3. claude mcp list
```

---

# gitea token 權限設定

<img src="./assets/examples/gitea-token設定.png" class="rounded-lg border border-white/20 mt-6 mx-auto block" style="max-height: 200px; object-fit: contain;" />

---

# 使用 cli 介面

<div class="flex gap-2">
<img src="./assets/examples/gitea-mcp設定.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/gitea-mcp-in-cli.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

# 使用 VS Code

<div class="flex gap-2">
<img src="./assets/examples/gitea-mcp-use.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/gitea-view-online.png" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

# gitea-mcp 小結論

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
    AI 可以先處理草稿或發想，之後無論存成 MD 檔或 terminal 介面讀取，最後仍要回到專案需求中確認結果是否正確。
  </div>
</div>

---

# gitea-mcp

**gitea-mcp** 是一個 MCP Server，讓 AI 透過 MCP 工具直接與 Gitea 倉庫互動。

## 🚧 安裝

如果選擇從原始碼建置，先安裝 Go 和 make：

```bash
git clone https://gitea.com/gitea/gitea-mcp.git
cd gitea-mcp
make install
```

<br>

### 加入 PATH

建置或下載完成後，可將執行檔複製到系統 PATH 目錄，例如：

```bash
cp gitea-mcp /usr/local/bin/
```

---

## 三種模式

```
gitea-mcp
├── HTTP Mode // 需啟動 server
├── SSE Mode
└── Studio Mode //可直接需要時才執行
```

<br>
## HTTP Mode

```bash
./gitea-mcp --mode http \
  --port 3000 \
  --gitea-url https://gitea.example.com \
  --token YOUR_API_TOKEN
```

---

### 使用 gitea-mcp 與直接 fetch 頁面 / Gitea API 的差異

- gitea-mcp 提供 AI 可執行的工具介面，不僅是抓資料，還能直接執行搜尋、建立、更新等操作。
- 直接 fetch 頁面通常只拿到純內容，AI 需要自行解析 HTML / JSON，且流程不易重複或自動化。
- Gitea API 雖然可以取得資料，但 gitea-mcp 將 Gitea 功能包成 AI 可直接呼叫的完整流程工具。

---

# 什麼工作變了？什麼沒變？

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

<img src="./assets/examples/flow.png" class="rounded-lg border border-white/20" style=" object-fit: contain; width: 100%;" />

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

<img src="./assets/examples/資源爆炸問題.png" class="rounded-lg border border-white/20" style=" object-fit: contain; width: 100%;" />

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

<div class="callout mt-6">
  如何重新找回心流？
</div>

---

如果用 **V-Model（V 型開發模型）** 來看，左邊是需求與設計，右邊是對應的驗證與測試，中間才是實作。當 AI 接手更多中間的實作，人類的重心自然會往左右兩端移動：定義問題（左）與驗證結果（右）。

<img src="./assets/examples/v-model.png" class="rounded-lg border border-white/20 mt-6 mx-auto block" style="max-height: 380px; object-fit: contain;" />

---

<div class="big-num">04</div>

# 最後：不是所有問題，都只有一個 AI 答案

<div class="section-tag mt-6">CHANGE 04</div>

<div class="text-xl opacity-75 mt-6">
  AI 的答案不是單一真理，而是一組需要比較、驗證與判斷的候選方案。
</div>

---

<div class="section-tag">04</div>

# 不是所有問題，都只有一個 AI 答案

不同模型、不同 Prompt，甚至不同 Context，都可能帶來不同結果。

可以特別留意幾個問題：

<v-clicks>

- 哪些問題不同模型回答都很接近？
- 哪些問題不同模型會有完全不同的觀點？
- 哪些工作可以相信 AI？
- 哪些工作需要交叉驗證？
- 哪些議題仍需要人類做最後判斷？

</v-clicks>

<div v-click class="callout mt-6">
  結論是：不是所有工作都能完全交給 AI，人類的判斷力反而變得更重要。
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

# 書籍推薦

<div class="flex">
<img src="./assets/examples/book.jpg" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
<img src="./assets/examples/book2.jpg" class="rounded-lg border border-white/20" style="max-height: 380px; object-fit: contain; width: 50%;" />
</div>

---

# Q&A

<div class="text-xl opacity-70 mt-4">你最近看到哪些 AI 帶來的改變？</div>

<div class="grid grid-cols-3 gap-4 mt-10">
  <div class="callout">哪些工作已經可以交給 AI？</div>
  <div class="callout">哪些地方反而更需要人判斷？</div>
  <div class="callout">團隊下一步想先改哪個流程？</div>
</div>

<div class="section-tag mt-10">THANKS</div>
