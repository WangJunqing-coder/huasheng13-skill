# 机读题库：2026 带图真题（资料分析 / 图形推理）

这两份文件是 `examples/*-zhenti-2026-*.md` 的**结构化机读版**，来自同一份 OpenExam 种子库（2026 国考副省、上海、浙江 A 三套卷），共 **88 题**（资料分析 56、图形推理 32）、**144 张图片**。

| 文件 | 结构 | 适合 |
|------|------|------|
| `zhenti-2026.json` | 顶层按试卷 → `materials[]` + `questions[]` | 程序按卷、按题号读取；一次加载全部 |
| `zhenti-2026.jsonl` | **一行一题，自包含 material**（嵌套成完整材料对象） | grep 一道题即得完整上下文；流式逐题读 |

## 字段

`papers[]`（JSON）/ 每行（JSONL）：

- `id`：OpenExam 原始题目 id，如 `paper_saduck_19463_q116`
- `paperId` / `paperSlug` / `paperName` / `year`：试卷标识（JSONL 扁平字段）
- `no`：原卷题号（整数，如 116 = 第 116 题）
- `module`：`ziliao` 或 `tuxing`；`moduleName`：资料分析 / 图形推理
- `subCategory`：源库细分（资料分析多为 `zonghe`）
- `materialId`：指向 `papers[].materials[].id`；`null` 表示材料/表格直接写在 `stem` 里（如上海卷第 90 题）
- `material`（仅 JSONL）：完整材料对象 `{id,label,noRange,text,images}`
- `stem`：题干**纯文本**（MathML 已转成普通公式文本，图片不在文本里）
- `stemImages`：题干图片，数组，如 `["assets/zhenti/xxx.webp"]`
- `options`：`[{key:"A", text:"153", images:[]}, ...]`；某选项若本身是图，则 `text` 为空、`images` 有值（如国考 133 的饼图选项）
- `optionsInImage`：`true` 表示选择题选项已画在题图里、`options` 为空（图形推理 27 题）；`false` 表示选项见 `options`
- `answer`：`A`–`D`
- `analysis`：解析纯文本；`analysisImages`：解析图数组

**所有图片路径均相对仓库根目录**，以 `assets/zhenti/` 开头；144 个文件都在该目录。题干/材料的文字已去掉 HTML 标签，不再含 `<img>` / `<math>`。

## 用法示例

- 取某卷某题：
  - `jq '.papers[] | select(.slug=="2026-guokao-fusheng") | .questions[] | select(.no==116)' bank/zhenti-2026.json`
  - 或 `Select-String -Path bank\zhenti-2026.jsonl -Pattern '"id": "paper_saduck_19463_q116"'`
- 只看资料分析带图选择题：JSONL 每行 `module=="ziliao"`；图形推理：`module=="tuxing"`。
- 准备给多模态模型看题：先取 `stem`、`options`、`material.text`，再按 `stemImages` / `options[].images` / `material.images` / `analysisImages` 去读 `assets/zhenti/` 的图片。
- 给用户读：索引 `examples/zhenti-images.md`，或 6 份 Markdown 展示版。

## 口径与限制

- 原卷是网络回忆版；题干、选项、答案、解析照录 OpenExam 种子库的 `content/content_html/options/answer/analysis/analysis_html`，**未逐题与官方原卷核对**，有争议以官方原卷为准。
- 资料分析每题带 `materialId`（或材料就在题干）；图形推理题图与选项通常在同一个 `stemImages` 图里。
- 不含 `analysis` 里的 LaTeX/HTML；公式已用纯文本近似（如 `(74+39+…)/473`）。个别源解析本身有笔误（例如国考 124 题源文有 `2⁻`），未擅改。
- JSONL 每行 ~1.9 KB，88 行；`material` 在题间有重复，这是为了每行自包含检索。
