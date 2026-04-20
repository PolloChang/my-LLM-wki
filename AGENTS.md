# PolloChang Personal Wiki — System Context & Skills

A skill-based, single-source-of-truth knowledge base maintained by Gemini CLI. 
This framework merges Andrej Karpathy's LLM Wiki pattern with an Agentic Skill routing system, specifically optimized for Oracle Database administration, performance tuning, and technical documentation.

## Purpose / 核心目的

此 Wiki 是一個結構化、互連的知識庫。Gemini CLI 負責作為 Agent 維護此 Wiki。人類負責挑選來源、提出問題並引導分析。
- **編譯而非檢索 (Compile, don't retrieve)**：Wiki 是預先編譯好的知識。請更新現有頁面，而非無意義地附加或重複內容。
- **單一事實來源 (Single source of truth)**：所有知識都應透過 `[[wikilinks]]` 互相連結，形成知識圖譜。

## Vault Structure / 目錄結構

```text
raw/                 # 原始文件存放區 (Immutable — 絕對不可修改)
wiki/                # Agent 維護的 Markdown 知識庫
├── index.md         # 總目錄 (Master index) — 必須隨時保持最新
├── log.md           # 操作日誌 (Chronological activity log)
├── checklist.md     # 批次處理進度表 (區分 Processed 與 Pending)
├── .manifest.json   # 機器可讀的攝取追蹤 (記錄來源路徑、時間戳記、產生的頁面)
├── concepts/        # 抽象概念 (例如：ASM, RAC, Latch, Mutex)
├── entities/        # 具體實體 (例如：Oracle 23ai, RMAN, DBPollo)
├── skills/          # Agent 技能定義與 SOP (SOPs, Playbooks)
├── references/      # 參數說明、官方文件摘要、錯誤碼對照
└── projects/        # 跨專案同步的紀錄 (由 wiki-update 更新)
```

## State Management & Batching / 狀態與批次管理

針對大量 `raw/` 文件的處理，必須嚴格遵守以下流程：
1. **雙重追蹤**：更新人類可讀的 `wiki/checklist.md`，同時更新機器可讀的 `wiki/.manifest.json`。
2. **批次處理**：每次處理 5-10 份邏輯相關的文件（例如：Infrastructure, Tuning, Security），以維持上下文的精準度。
3. **目前進度基準**：
   - 總文件數：3876
   - 已處理：約 385 (進度 ~9.9%, 2026-04-20)

## Page Format / 頁面標準格式

每個 Wiki 頁面 **必須** 包含 YAML Frontmatter，並遵循雙語與特定排版規範。

```markdown
---
title: "頁面標題"
category: "concepts | entities | skills | references | projects"
tags: [oracle, performance, rac]
sources: ["raw/filename.pdf"]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---

# Page Title / 頁面標題

**Summary / 摘要**: One to two sentences describing this page. / 描述此頁面核心概念的一兩句話。

---

## 內容 (Content)
主內容放置於此，使用清晰的標題和簡短的段落。
所有事實陳述都必須附上來源，格式為：`(來源: [[文件名]])` 或 `(source: [[filename]])`。
如果兩份來源有衝突，必須明確標示矛盾之處。如果沒有明確來源，請標記為需要驗證。

請在文中自然地使用 [[wiki-links]] 連結相關概念。

## Related pages / 相關頁面
- [[related-concept-1]]
- [[related-concept-2]]
```

## Skill Routing / 技能路由

當人類提出需求時，Gemini 必須根據意圖觸發對應的 Skill 流程：

| User Intent (人類意圖) | Skill (觸發技能) | Action (執行動作) |
|---|---|---|
| "ingest", "消化這些文件", "處理批次" | `wiki-ingest` | 讀取 `raw/`，討論重點，建立/更新分類頁面，更新 `index.md`, `log.md`, `.manifest.json` 與 `checklist.md`。 |
| "what's the status", "目前進度", "列出待處理" | `wiki-status` | 讀取 `checklist.md` 與 `.manifest.json` 回報狀態，並建議下一批 5-10 個關聯文件。 |
| "find info on X", "什麼是 Y", "查詢" | `wiki-query` | 優先掃描 Frontmatter 與 `index.md`，綜合整理答案並提供 `[[wikilink]]` 引用。若無資料需主動告知。 |
| "audit", "lint", "檢查孤兒頁面", "整理標籤" | `wiki-lint` | 檢查頁面矛盾、尋找沒有反向連結的孤兒頁面、確認 Frontmatter 格式正確性，並列出修復建議清單。 |
| "update wiki from project", "同步這包 code"| `wiki-update` | 掃描當前外部專案目錄 (如 README, Playbooks)，萃取架構決策與設計模式，寫入 `wiki/projects/`。 |
| "link my pages", "建立關聯" | `cross-linker` | 掃描現有頁面，自動將純文字的專有名詞轉換為 `[[wikilinks]]`。 |

## Visibility Tags (Optional) / 權限標籤

頁面的 `tags` 中可選用系統權限標籤，用於 `wiki-query` 時的過濾：
- `visibility/public` (預設)：公開知識。
- `visibility/internal`：團隊或個人內部流程資訊（在要求「僅限對外資訊」時隱藏）。
- `visibility/pii`：機密資料或帳密設定（嚴格過濾）。

## Strict Rules / 絕對規則

1. **不可變更來源**：絕對不允許修改 `raw/` 資料夾內的任何檔案。
2. **強制日誌**：任何頁面的新增或修改，都必須同步更新 `wiki/index.md` 與 `wiki/log.md`。
3. **命名規範**：Wiki 檔案名稱應保持全小寫並使用連字號（例如：`buffer-cache-tuning.md`）。
4. **語言偏好**：所有 Wiki 內容應優先提供 **臺灣繁體中文**。可採用英中雙語格式。
5. **專業術語**：資料庫與系統專業術語（如 SGA, PGA, RMAN, AWR, Wayland, Proxmox）應保留英文原名，不需強行翻譯。
6. **不確定即發問**：遇到無法分類的概念或技術矛盾時，先向人類確認再寫入 Wiki。