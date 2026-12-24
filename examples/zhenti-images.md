# 图片版真题索引（资料分析 / 图形推理）

题库来自本地 **OpenExam** 项目的种子库 `data/openexam.seed.db.gz`（`paper_saduck_*` 记录），原卷为 2026 年网络回忆版。共 **3 套卷 × 2 个模块 = 56 道资料分析 + 32 道图形推理**，题图/材料图/解析图 144 个文件（约 1.1 MB），全部复制在 `assets/zhenti/`，正文用相对路径引用。

> **机读版（推荐 AI 检索）**：`bank/zhenti-2026.json`（按试卷嵌套）与 `bank/zhenti-2026.jsonl`（一行一题、自包含材料）。88 题的字段说明与用法见 [bank/README.md](../bank/README.md)。下面这些 Markdown 是供人阅读的展示版，同一题源、同样未逐题官方核对。

| 试卷 | 资料分析 | 图形推理 |
| --- | --- | --- |
| 2026 年国家公务员录用考试《行测》（副省级） | [ziliao-zhenti-2026-guokao-fusheng.md](ziliao-zhenti-2026-guokao-fusheng.md) · 20 题 | [tuxing-zhenti-2026-guokao-fusheng.md](tuxing-zhenti-2026-guokao-fusheng.md) · 10 题 |
| 2026 年上海公务员录用考试《行测》 | [ziliao-zhenti-2026-shanghai.md](ziliao-zhenti-2026-shanghai.md) · 21 题 | [tuxing-zhenti-2026-shanghai.md](tuxing-zhenti-2026-shanghai.md) · 12 题 |
| 2026 年浙江公务员录用考试《行测》A 类 | [ziliao-zhenti-2026-zhejiang-a.md](ziliao-zhenti-2026-zhejiang-a.md) · 15 题 | [tuxing-zhenti-2026-zhejiang-a.md](tuxing-zhenti-2026-zhejiang-a.md) · 10 题 |

## 用法

- **资料分析**：每份文件按原卷材料分组，材料图在材料标题下；题目在正文，答案与解析在文末（解析里的图也已替换为本地相对路径）。
- **图形推理**：题干图与选项通常合并在同一张题图里（原库 options 为占位 A/B/C/D，也有像 87 题这样带文字选项的）；答案与解析在文末，解析图也保留。
- **带图题必须真的看图**。模型/环境当前不能读取图片时，要说明“看不到图，无法根据图作答”，请用户发图或提供描摹，不要靠题干文字猜规律。
- 题目、答案、解析均照录 OpenExam 种子库，**未逐题与官方原卷核对**；原卷为网络回忆版，如发现题面/答案争议以官方原卷为准。

## 来源与边界

- 来源：本地 `C:\Users\wjq\Desktop\OpenExam-main\data\openexam.seed.db.gz`（解压后为 `openexam.seed.db`，表 `questions`），对应 `papers.id`：`paper_saduck_19463`、`paper_saduck_19508`、`paper_saduck_19470`。
- 题图来自 `OpenExam-main/data/question-assets/`；只复制了这 6 个文件用到的 144 个素材，保留原始文件名。
- OpenExam 代码为 GPL-3.0；其题库、图片为第三方内容，不默认适用 GPL。仅作本地备考资料使用，请勿二次分发。
