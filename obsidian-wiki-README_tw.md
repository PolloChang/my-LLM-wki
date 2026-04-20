# obsidian-wiki

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/Ar9av/obsidian-wiki)

<p align="center">
  <img width="460" height="307" alt="obsidian-wiki" src="https://github.com/user-attachments/assets/37f5586f-67f8-4078-9dbc-28e277287cf2" />
</p>

一個知識管理系統，其靈感來自 Andrej Karpathy 發布的關於使用 LLM 維護個人知識庫的 [gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)，即「LLM Wiki」模式。

與其反覆向 LLM 詢問相同的問題（或每次都進行 RAG 測試），不如將知識一次編譯成相互關聯的 Markdown 文件，並保持其更新。在這種情況下，Obsidian 是查看者，而 LLM 是維護者。

我們以此為基礎建構了一個框架。整個框架是一組 Markdown 技能文件，任何 AI 編碼代理（Claude Code、Cursor、Windsurf 等）都可以讀取和執行。您只需將其指向您的 Obsidian 知識庫並告訴它要做什麼。

## 快速入門

### 透過 Skills CLI 安裝（推薦）

```bash
npx skills add Ar9av/obsidian-wiki
```

此指令會將所有 wiki 技能安裝到您目前的代理程式（Claude Code、Cursor、Codex 等）。然後打開您的代理並輸入“設定我的 wiki”。
瀏覽完整技能列表，請造訪 [skills.sh/ar9av/obsidian-wiki](https://skills.sh/ar9av/obsidian-wiki)。

### 透過 git clone 安裝

```bash
git clone https://github.com/Ar9av/obsidian-wiki.git
cd obsidian-wiki
bash setup.sh
```

`setup.sh` 會詢問您的 Vault 路徑，將設定寫入 `~/.obsidian-wiki/config`，將技能符號連結到所有代理，並全域安裝 `wiki-update`，以便您可以從任何專案中使用它。
`OBSIDIAN_VAULT_PATH` 是您想要存放 wiki 文件的任何目錄。它可以是新建的空資料夾，也可以是現有的 Obsidian Vault。 Obsidian 將直接從中讀取。

在您的代理程式中開啟項目，然後輸入**“setup my wiki”**。完成！

## 代理相容性

此框架可與**任何能夠讀取檔案的AI編碼代理**配合使用。 `setup.sh` 腳本會自動為每個代理程式配置技能發現：

| 代理 | 引導檔案 | 技能目錄 | 斜線指令 |
|--------------------------------------------------------- | ---------------------------------- | ------------------------------- |------------------------------------------------ |
| **[Claude Code](https://claude.ai/code)** | `CLAUDE.md` | `.claude/skills/` | ✅ `/wiki-ingest`、`/wiki-status` 等 |
| **[Cursor](https://cursor.com)** | `.cursor/rules/obsidian-wiki.mdc` | `.cursor/skills/` | ✅ `/wiki-ingest`、`/wiki-status` 等 |
| **[Windsurf](https://windsurf.com)** | `.windsurf/rules/obsidian-wiki.md` | `.windsurf/skills/` | ✅ 通過 Cascade |
| **[Codex (OpenAI)](https://openai.com/codex)** | `AGENTS.md` | `~/.codex/skills/` | `/wiki...` |
| **[Antigravity (Google)](https://aistudio.google.com)** | `GEMINI.md` | `~/.gemini/antigravity/skills/` | `update wiki` |
| **[Hermes (NousResearch)](https://hermes-agent.nousresearch.com)** | `.hermes.md` | `~/.hermes/skills/` | ✅ `/wiki-history-ingest hermes` 等 |
| **[OpenClaw](https://openclaw.ai)** | `AGENTS.md` | `~/.openclaw/skills/` + `~/.agents/skills/` | ✅ `/wiki-ingest`、`/wiki-history-ingest openclaw` 等 |
| **[GitHub Copilot](https://github.com/features/copilot)** | `.github/copilot-instructions.md` | — | — |
| **[Kilocode](https://kilo.ai/)** | `AGENTS.md`（主要）或 `CLAUDE.md`（相容性） | `.agents/skills/` + `.claude/skills/` | ✅ `/wiki-ingest`、`/wiki-status` 等 |

> **工作原理：** 每個代理人都有自己的技能發現約定。 `setup.sh` 會將規範的 `.skills/` 目錄符號連結到每個代理程式的預期位置，並建立引導文件，告知代理程式有關項目的資訊。您只需編寫一次技能，所有代理即可使用它們。

### 手動設定（如果您願意）

如果您不想執行 `setup.sh`，您可以手動設定代理程式：

<details>
<summary><b>Claude Code</b></summary>

技能會自動從 `.claude/skills/` 目錄中發現。您可以選擇以下兩種方式：

- 執行 `setup.sh` 建立符號鏈接，或者
- 將 `.skills/*` 複製到 `.claude/skills/`

倉庫根目錄下的 `CLAUDE.md` 檔案會自動載入為專案上下文。

```bash
cd /path/to/obsidian-wiki && claude "set up my wiki"
```

</details>

<details>
<summary><b>Cursor</b></summary>

技能會自動從 `.cursor/skills/` 檔案中發現。 `.cursor/rules/obsidian-wiki.mdc` 檔案提供始終生效的上下文。方法如下：

- 執行使用 `setup.sh` 建立符號鏈接，或：
- 將 `.skills/*` 複製到 `.cursor/skills/`

在 Cursor 中開啟項目，並在聊天框中輸入 `/wiki-setup`。

</details>

<details>
<summary><b>Windsurf</b></summary>

Cascade 從 `.windsurf/rules/` 讀取規則，從 `.windsurf/skills/` 讀取技能。方法如下：

- 執行 `setup.sh` 建立符號鏈接，或者
- 將 `.skills/*` 複製到 `.windsurf/skills/`

在 Windsurf 中開啟項目，並告訴 Cascade：「設定我的 wiki」。

</details>

<details>
<summary><b>Codex (OpenAI)</b></summary>

Codex 會讀取倉庫根目錄下的 `AGENTS.md` 檔案以取得專案上下文。 `setup.sh` 會將技能全域安裝到 `~/.codex/skills/` 目錄，使其可供任何專案使用。您可以選擇以下兩種方式：

- 執行 `setup.sh` 以建立全域符號鏈接，或者
- 手動將 `.skills/*` 符號連結到 `~/.codex/skills/`

```bash
cd /path/to/obsidian-wiki && codex "set up my wiki"
```

</details>

<details>
<summary><b>Antigravity / Gemini</b></summary>

Gemini 智能體會讀取倉庫根目錄下的 `GEMINI.md` 檔案。 `setup.sh` 會將技能全域安裝到 `~/.gemini/antigravity/skills/` 目錄，使其可在任何專案中使用。方法如下：

- 執行 `setup.sh` 以建立全域符號鏈接，或者
- 手動將 `.skills/*` 符號連結到 `~/.gemini/antigravity/skills/`

在 AI Studio 中開啟並輸入「setup my wiki」。

</details>

<details>
<summary><b>Hermes</b></summary>

Hermes 先讀取 `.hermes.md`（如果存在），然後回退到 `AGENTS.md`。技能從 `~/.hermes/skills/` 目錄全域尋找。兩種方法：

- 執行 `setup.sh` 建立全域符號鏈接，或者
- 手動將 `.skills/*` 符號連結到 `~/.hermes/skills/`

```bash
cd /path/to/obsidian-wiki && hermes "set up my wiki"
```

將您的 Hermes 歷史記錄匯入 wiki：

```bash
/wiki-history-ingest hermes
```

此操作會讀取 `~/.hermes/memories/` 和（如果已啟用）`~/.hermes/sessions/`。

</details>

<details>
<summary><b>OpenClaw</b></summary>

OpenClaw 是一個本地代理守護進程，它透過聊天頻道（Telegram、Slack、Discord 等）對外開放。它首先讀取 `AGENTS.md`（在其引導鏈中優先順序為 10），然後從兩個路徑中發現技能：`~/.openclaw/skills/`（託管）和 `~/.agents/skills/`（共用）。這兩個路徑都由 `setup.sh` 腳本配置。

技能會自動註冊為斜線指令－`/wiki-ingest`、`/wiki-query`、`/wiki-history-ingest` 等指令皆可直接使用。

- 執行 `setup.sh` 在兩個路徑中建立符號鏈接，或者
- 手動將 `.skills/*` 符號連結到 `~/.openclaw/skills/` 和 `~/.agents/skills/`

```bash
cd /path/to/obsidian-wiki && openclaw "set up my wiki"

```

將您的 OpenClaw 歷史記錄匯入到 wiki 中：

```bash
/wiki-history-ingest openclaw
```

此指令會讀取 `~/.openclaw/workspace/MEMORY.md`、`~/.openclaw/workspace/memory/` 中的每日筆記，以及（如果已啟用）`~/.openclaw/agents/*/sessions/` 中的會話記錄。

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

Copilot 會讀取 `.github/copilot-instructions.md` 檔案以取得專案上下文。技能透過路徑引用－Copilot 將依照指示讀取相關的 SKILL.md 檔案。
在 VS Code 中使用 Copilot Chat，並說「設定我的 wiki」。

</details>

## 工作原理

每次導入都會經歷四個階段：

**1. 導入**－代理直接讀取您的原始檔。它可以處理您提供的任何類型的文件：markdown 文件、PDF（帶頁碼範圍）、JSONL 對話導出、純文字日誌、聊天匯出、會議記錄和圖像（螢幕截圖、白板照片、圖表——需要具備視覺功能的模型）。無需預處理步驟，也無需執行任何管道。代理讀取文件的方式與讀取代碼的方式相同。

**2.擷取** — 智能體從原始資料來源擷取概念、實體、主張、關係和未決問題。例如，關於調試 React Hook 的對話會提取出「陳舊閉包」模式。一篇研究論文會提取出關鍵思想及其註意事項。一份工作日誌會提取出決策及其理由。噪音會被過濾掉，有效資訊會被保留。每個頁面在編寫時都會在其 frontmatter 中添加 1-2 句話的 `summary:` 摘要——後續查詢會使用此摘要預覽頁面，而無需打開頁面。

**3. 解決** — 新知識會與 wiki 中已有的內容合併。如果概念頁面已存在，智能體會更新－合併新資訊、記錄矛盾之處、加強交叉引用。如果是真正的新內容，則會建立一個新頁面。不會出現重複內容。來源會在 frontmatter 中進行跟踪，因此每個主張都可追溯。

**4. 模式** — wiki 模式並非預先固定。它會從您的資料來源生成，並隨著您添加更多內容而不斷演進。此代理維護一致性：分類保持一致，維基連結指向真實頁面，索引反映實際存在的內容。當您新增網域（新專案、新研究領域）時，模式會擴展以適應它，而不會破壞現有內容。

`.manifest.json` 檔案追蹤每個已攝取的來源－路徑、時間戳記以及它產生的維基頁面。下次攝取時，代理會計算增量，並且只處理新增或已變更的內容。

## 我們在 Karpathy 模式之上新增的功能

- **增量追蹤。** 清單追蹤每個來源的增量。
已匯入的內容包括：路徑、時間戳記以及產生的 wiki 頁面。下次造訪時，系統會計算增量，並僅處理新增或已變更的內容。您無需每次都重新匯入整個文件庫。
- **基於專案的組織方式。** 知識庫會根據項目進行歸檔，如果內容與項目相關，則會歸檔到對應的項目下；如果內容與項目無關，則會歸檔到全域範圍。兩者之間透過 wiki 連結進行交叉引用。如果您正在處理 10 個不同的程式碼庫，每個程式碼庫在儲存庫中都會擁有自己的空間。
- **歸檔和重建。** 當 wiki 與您的原始程式碼偏差過大時，您可以將整個 wiki 歸檔（帶有時間戳的快照，不會丟失任何內容），然後從頭開始重建。或者，您也可以還原任何先前的歸檔版本。
- **多代理導入。** 支援文件、PDF、Claude Code 歷史記錄（`~/.claude`）、Codex 會話（`~/.codex/`）、Hermes 記憶檔案和會話（`~/.hermes/`）、OpenClaw MEMORY.md 檔案和會話（`~/.openclaw/``）、Windsurf 資料（``7n）、37m/``）、Windsurf 資料（``37）。日誌、會議記錄和原始文字。 Claude、Codex、Hermes 和 OpenClaw 歷史記錄分別有專用的導入技能，此外還有一個用於導入任意文字匯出檔案的通用導入技能。
- **審核和檢查。** 尋找孤立頁面、失效的維基連結、過時的內容、矛盾之處以及缺少的 frontmatter。查看已匯入內容和待匯入內容的儀錶板。
- **自動交叉連結。** 匯入新頁面後，交叉連結器會掃描知識庫中未連結的提及，並使用 `[[wikilinks]]` 將其整合到知識圖譜中。從此告別孤立頁。
- **標籤分類。** 儲存在 `_meta/taxonomy.md` 中的受控規範標籤詞彙表，並具備審核和規範整個知識庫標籤的功能。
- **來源追蹤。** 維基頁面上的每個聲明都會被標記：提取（預設）、`^[推斷]`（LLM 綜合）或 `^[歧義]`（來源不一致）。頁面首頁的 `provenance:` 區塊會總結每個頁面的來源組成，而 `wiki-lint` 會標記那些主要基於推測的頁面。您可以隨時區分維基的實際資訊和推測資訊。
- **多模態資料來源。** 螢幕截圖、白板照片、幻燈片截圖和圖表的攝取方式與文本相同——代理會逐字轉錄所有可見文本，並將推斷出的內容標記為已識別。需要具備視覺能力的模型。
- **Wiki 洞察。** 除了增量追蹤之外，`wiki-status` 還可以分析您的 Vault 本身的結構：熱門樞紐、橋接頁面（移除這些節點會分割圖）、標籤集群凝聚力得分、評分異常連接、自上次執行以來的圖增量，以及 wiki 結構能夠獨特回答的建議問題。輸出結果將會儲存到 `_insights.md` 檔案中。
- **圖導出。** `wiki-export` 將 Vault 的 wikilink 圖轉換為 `graph.json`（可查詢）、`graph.graphml`（Gephi/yEd）、`cypher.txt`（Neo4j）以及一個獨立的 `graph.html` 互動式瀏覽器視覺化檔案－無需伺服器。
- **分層檢索。** `wiki-query` 首先讀取標題、標籤和頁面摘要，僅在低階檢索無法找到答案時才開啟頁面內文。您可以指定「快速解答」或「僅掃描」來強制使用僅索引模式。這樣，即使您的維基百科頁面數量從 20 個增加到 2000 個，查詢成本也能保持基本不變。
- **QMD 語意搜尋（可選）。** [QMD](https://github.com/tobi/qmd) 是一個本地 MCP 伺服器，它會對您的維基百科和原始文件進行索引，以實現快速語義搜尋。當在 `.env` 檔案中設定 `QMD_WIKI_COLLECTION` 時，`wiki-query` 會在回退到 Grep 之前對集合執行 lex+vec 檢索－從而實現精確字串搜尋無法找到的概念級匹配。啟用 `QMD_PAPERS_COLLECTION` 後，`wiki-ingest` 會在建立新頁面之前查詢已索引的資源，尋找相關內容，偵測矛盾之處，並決定是建立還是合併。如果未啟用 QMD，則這兩個功能都會回退到 Grep/Glob，但仍完全可用。
- **`_raw/` 暫存目錄。** 將草稿筆記、剪貼簿貼上的內容或快速擷取的內容放入儲存庫中的 `_raw/` 目錄。下次執行 `wiki-ingest` 時，它們會被提升為正式的 wiki 頁面，並刪除原始目錄。可透過 `.env` 檔案中的 `OBSIDIAN_RAW_DIR` 進行設定（預設為 `_raw`）。

## 可選：QMD 語意搜尋

預設情況下，`wiki-ingest` 和 `wiki-query` 使用 `Grep`/`Glob` 進行搜尋－功能齊全，無需額外設定。如果您的程式庫規模龐大，或者您希望跨資料來源進行概念層級匹配，您可以存取 [QMD](https://github.com/tobi/qmd)：這是一個本地 MCP 伺服器，可對已建立索引的集合執行詞法向量 (lex+vec) 查詢。

**設定:**

1. 安裝 QMD 並將其新增至您的 MCP 配置中（有關說明，請參閱 QMD 程式碼庫）。
2. 為您的 wiki 和/或原始文件建立索引：

```bash
qmd index --name wiki /path/to/your/vault
qmd index --name papers /path/to/your/sources
```
3. 在您的 `.env` 檔案中設定集合名稱：

```env
QMD_WIKI_COLLECTION=wiki # 用於 wiki-query
QMD_PAPERS_COLLECTION=papers # 用於 wiki-ingest（來源發現）
```

**啟用 QMD 後的變化：**

- **`wiki-query`** 會在回退到 Grep 之前，對您的 wiki 集合執行語義搜尋（lex+vec）。尋找相關內容。

即使術語不完全匹配，也會產生相關的頁面。

- **`wiki-ingest`** 會在建立新頁面之前查詢您的文件集－尋找相關來源、發現矛盾之處，並決定是建立新頁面還是合併到現有頁面。

這兩個功能都具有優雅降級功能：如果未設定 `QMD_WIKI_COLLECTION` / `QMD_PAPERS_COLLECTION`，則會靜默跳過 QMD 步驟，改用 Grep。

### `_raw/` 暫存目錄

`_raw/` 是您文件庫中用於存放未處理擷取內容的暫存區－例如草稿、剪貼簿貼上內容和快速語音備忘錄轉錄。將檔案拖曳到此目錄下，下次執行 `wiki-ingest` 時，它會將這些檔案提升為正式的 wiki 頁面並刪除原始檔案。

該目錄由 `wiki-setup` 自動建立。路徑可透過 `.env` 檔案中的 `OBSIDIAN_RAW_DIR` 進行設定（預設為 `_raw`）。

---

## 技能

所有內容都儲存在 `.skills/` 目錄下。每個技能都是一個 Markdown 文件，代理會在觸發時讀取該文件：

| 技能 | 功能 | 斜線指令 |
| ----------------------- |------------------------------------------------- | ------------------------ |
| `wiki-setup` | 初始化儲存庫結構 | `/wiki-setup` |
| `wiki-ingest` | 將文件提煉成 Wiki 頁面 | `/wiki-ingest` |
| `wiki-history-ingest` | 統一歷史記錄路由（`claude`、`codex` 或 `hermes`） | `/wiki-history-ingest <claude|codex|hermes>` |
| `claude-history-ingest` | 挖掘您的 `~/.claude` 對話與記憶 | `/claude-history-ingest` |
| `codex-history-ingest` |挖掘您的 `~/.codex` 會話和部署日誌 | `/codex-history-ingest` |
| `hermes-history-ingest` | 挖掘您的 `~/.hermes` 記憶檔案和會話 | `/hermes-history-ingest` |
| `openclaw-history-ingest` | 挖掘您的 `~/.openclaw` MEMORY.md 檔案和會話 | `/openclaw-history-ingest` |
| `data-ingest` | 匯入任何文字－聊天匯出、日誌、轉錄文字 | `/data-ingest` |
| `wiki-status` | 顯示已導入內容、待導入內容和增量 | `/wiki-status` |
| `wiki-rebuild` | 歸檔、從頭重建或復原 | `/wiki-rebuild` |
| `wiki-query` | 回答來自 wiki 的問題 | `/wiki-query` |
| `wiki-lint` |尋找斷鍊、孤立連結和矛盾之處 | `/wiki-lint` |
| `cross-linker` | 自動發現並插入缺少的維基連結 | `/cross-linker` |
| `tag-taxonomy` | 強制頁面使用一致的標籤詞彙 | `/tag-taxonomy` |
| `llm-wiki` | 核心模式與架構參考 | `/llm-wiki` |
| `wiki-update` | 將目前專案的知識同步到知識庫 | `/wiki-update` |
| `wiki-export` | 將知識庫圖匯出為 JSON、GraphML、Neo4j 或 HTML | `/wiki-export` |
| `skill-creator` | 創造新技能 | `/skill-creator` |

> **注意：** 斜杠命令（`/skill-name`）在 Claude Code、Cursor 和 Windsurf 中有效。在其他代理商中，只需描述您想要的內容，代理商就會找到合適的技能。 ### 推薦：Kepano 的 Obsidian Skills

我們負責知識管理工作流程—資料導入、查詢、程式碼檢查和重建。為了更好地掌握 Obsidian 格式，我們建議您在安裝此框架的同時安裝 [**kepano/obsidian-skills**](https://github.com/kepano/obsidian-skills)。以下技能為可選，但可提升 wiki 輸出的品質：

| 技能 | 功能 |
|---|---|
| `obsidian-markdown` | 教導代理正確的 Obsidian 風格語法－wiki 連結、標註、嵌入、屬性 |
| `obsidian-bases` | 建立和編輯 `.base` 檔案（類似資料庫的筆記檢視） |
| `json-canvas` | 建立與編輯 `.canvas` 檔案（視覺化心智圖、流程圖） |
| `obsidian-cli` |透過 CLI 與正在執行的 Obsidian 實例互動（搜尋、建立、管理筆記）|
| `defuddle` | 從網頁中提取乾淨的 Markdown 內容 — 比直接獲取資料更有效率，並在導入過程中節省令牌 |
這兩個項目都使用相同的 [Agent Skills 規格](https://agentskills.io/specification)，因此它們可以共存於同一個 `.skills/` 目錄中，不會發生衝突。

**安裝：**

```bash
npx skills add kepano/obsidian-skills
```

安裝完成後，您的代理商將自動取得新技能以及現有的 wiki 技能。

## 專案結構

```

obsidian-wiki/
├── .skills/ # ← 官方技能定義（權威來源）
│ ├── wiki-setup/SKILL.md
│ ├── wiki-ingest/SKILL.md
│ ├── wiki-history-ingest/SKILL.md
│ ├── claude-history-ingest/SKILL.md
│ ├── codex-history-ingest/SKILL.md
│ ├── hermes-history-ingest/SKILL.md
│ ├── openclaw-history-ingest/SKILL.md
│ ├── data-ingest/SKILL.md
│ ├── wiki-status/SKILL.md
│ ├── wiki-rebuild/SKILL.md
│ ├── wiki-query/SKILL.md
│ ├── wiki-lint/SKILL.md
├── cross-linker/SKILL.md
│ ├── tag-taxonomy/SKILL.md
│ ├── wiki-update/SKILL.md
│ ├── llm-wiki/SKILL.md
│ ├── wiki-export/SKILL.md
│ └── skill-creator/SKILL.md
│ ├── CLAUDE.md # Bootstrap → Claude Code / Kilocode
├── GEMINI.md # Bootstrap → Gemini / Antigravity
├── AGENTS.md # Bootstrap → Codex / OpenAI / Kilocode
├── .hermes.md # Bootstrap → Hermes (symlink → AGENTS.md)
├── .cursor/rules/obsidian-wiki.mdc # Bootstrap → Cursor
├── .windsurf/rules/obsidian-wiki.md # Bootstrap → Windsurf
├── .github/copilot-instructions.md # Bootstrap → GitHub Copilot
│ 
├── .claude/skills/ → 指向 .skills/* 的符號連結（由 setup.sh 建立）
├── .cursor/skills/ → 指向 .skills/* 的符號連結（由 setup.sh 建立）
├── .windsurf/skills/ → 指向 .skills/* 的符號連結（由 setup.sh 建立）
├── .agents/skills/ → 指向 .skills/* 的符號連結（由 setup.sh 建立）
│ 
├── ~/.gemini/antigravity/skills/ → 全域符號連結（由 setup.sh 建立）
├── ~/.codex/skills/ → 全域符號連結（由 setup.sh 建立）
├－ ~/.hermes/skills/ → 全域符號連結（由 setup.sh 建立）
├── ~/.openclaw/skills/ → 全域符號連結（由 setup.sh 建立）
├－ ~/.agents/skills/ → 全域符號連結（OpenClaw + 支援 AGENTS.md 的代理）
│ 
├── setup.sh # 一鍵式代理設定
├── .env.example # 設定模板
├── README.md # 您目前所在位置
└── SETUP.md # 詳細設定指南
```

## 從其他項目使用

關鍵在於，當您在不同的程式碼庫中工作時，您的 wiki 應該保持最新。您不想每次都回到 obsidian-wiki 倉庫。因此，`setup.sh` 安裝了兩個可在任何專案中使用的全域技能：`wiki-update` 和 `wiki-query`。

執行 `bash setup.sh` 時，會發生以下兩件事：

1. 它會將包含您的 Vault 路徑和倉庫位置的設定寫入 `~/.obsidian-wiki/config`。技能就是透過這個配置來決定讀寫位置的。
2. 它會將 `wiki-update` 和 `wiki-query` 軟連結到 `~/.claude/skills/`，以便它們在任何地方都可用。
3. 它會將所有技能軟連結到 `~/.gemini/antigravity/skills/`，以便全域存取 Gemini/Antigravity。
4. 它會將所有技能軟連結到 `~/.codex/skills/`，以便全域存取 Codex。
5. 它會將所有技能軟連結到 `~/.agents/skills/`——這是 OpenClaw 和其他支援 AGENTS.md 的代理程式使用的發現路徑。

之後，假設你正在某個專案（例如 `~/projects/my-cool-app`）中與 Claude 合作。以下是兩個指令：

```bash
# 你正在處理某個項目
cd ~/projects/my-cool-app
claude
# 寫入 wiki：提煉你學到的知識
> /wiki-update
# 從 wiki 讀取：取得先前捕獲的上下文信息
> /wiki-query what do I know about rate limitations?
```

`/wiki-update` 會讀取你的項目，找出值得保留的內容，並將其提煉到你的 Obsidian 儲存庫中。這些內容包括架構決策、你發現的模式、關鍵概念以及你評估的權衡取捨。它不會複製程式碼或匯出文件列表。它會提煉出你三個月後就會忘記的東西。下次你從同一個專案執行它時，它會檢查自上次同步以來發生了哪些變更（透過 git 日誌），並且只處理增量部分。

`/wiki-query` 則反其道而行。假設你正在處理某個項目，想要了解你的 wiki 中關於某個主題的描述。也許你兩個月前在另一個專案中解決了類似的問題，答案已經存在於你的 wiki 庫中。該代理程式會搜尋 wiki，讀取相關頁面，並提供你包含引用的綜合答案。

這兩個技能都遵循 Karpathy 的模式，與其他所有功能一樣。如果某個概念頁面已存在於 wiki 庫中，則會將其合併到該頁面中。所有內容都會透過 `[[wikilinks]]` 進行交叉鏈接，並在 `.manifest.json` 中進行追蹤和記錄。

## 貢獻

目前還處於早期階段。這些技能已經可以執行，但仍有很大的改進空間——例如更好的交叉引用、更聰明的去重、處理更大的 wiki 庫以及添加新的資料導入來源。如果你一直在思考這個問題，或者有可以作為技能的工作流程，歡迎提交 PR。

### 新增技能

1. 在 `.skills/你的技能名稱/` 目錄下建立一個資料夾
2. 新增一個 `SKILL.md` 文件，其中包含 YAML 格式的 frontmatter（`name`，`description`）和 Markdown 格式的說明
3. 執行 `bash setup.sh` 腳本，為所有代理目錄建立符號鏈接
4. 使用你的代理人測試技能，使其說出與技能描述相符的內容

有關編寫有效技能的完整指南，請參閱 `.skills/skill-creator/SKILL.md` 檔案。