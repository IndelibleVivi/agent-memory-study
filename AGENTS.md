# Agent Memory Study (`AMS`) — Repo Contract

本文件只记录这个 repo 的稳定工程边界。细节规则见 `docs/{authoring,study-workspace,research-practice,research-system,website}.md` 与 `experiments/README.md`。

## Canonical vs Generated Surfaces

| Surface | Owns |
| --- | --- |
| `study/` | 唯一公开作者真源（`programme/`、`entries/*.json` + Markdown 正文、`sources/`、`inquiries/`、`transfers/`、`map.json`、`catalog.json`） |
| `research/` | 各独立实证研究脚本、方法与历史 receipts（`research/questions` / 各自实现留在对应研究目录，不抽取跨研究框架） |
| `assets/` | 唯一静态站点渲染与共享逻辑：`app.js`（正文）、`seo.js`（route/meta）、`study-packets.js`、`study-desk.js`、`index-study.js`、`practice.js`、`research-map.js`（星图/三维研究体共享图真源）；`assets/fonts/` 为带 OFL notice 的子集字体 |
| `tools/` | `content.py`（唯一编译器）、`build.py`（生成物构建）、`verify_reader.py`（统一验证）、`author.py`、`seo_build.py` |
| **生成物（勿手改）** | `data/materials.json`、`assets/materials-data.js`、`agent-memory-study.rdf`、`dist/`（Git 忽略） |

## Hard Engineering & Privacy Boundaries

- **文章体裁边界**：`learning-note` / `research-essay` 只要求身份、署名、日期、简介与正文，不强求实验、来源数或固定章节；领域/方向是导航而非进度评级；论文作者与札记署名不可混同。
- **内容安全**：`tools/content.py` 禁 raw HTML、可执行链接、越界路径与 draft 标记；`tools/author.py` 草稿只生成在 repo 外且发布前必须核对署名与依据。
- **私人接续边界**：StudyDesk 私人接续只存在于页面内存和用户主动下载的 JSON/Markdown 中，**严禁进入 canonical、analytics、URL、localStorage、builds 或 Git**。
- **Zotero 边界**：书目操作优先用可用的 `Zotero` skill CLI/local API（不随意驱动 GUI）；区分 Zotero item key 与 BibTeX citation key；明确区分 native Zotero RDF 与 local-API-derived RDF 的 provenance；stage 前检查公开 RDF 绝不含 `file://`、本机绝对路径、private Zotero keys/notes/tags，同次构建同步生成 RDF 与 browser payload。
- **研究与 API 调用边界**：公开仓库仅使用原创合成材料与可公开依据；私人语料、项目映射、raw API 请求/响应与运行目录留在仓库外。带模型/API 执行脚本（如 `reader_api.py`、`natural_api.py`）默认不在普通构建或 `verify_reader.py` 中运行，调用需当次明确授权与预算检查，且不自动重试不明送达请求。`reportedFindings` 只承载论文报告结论，本站实测放入 `amsEvidence`。

## Verification & CI

- **日常构建与校验**：
  ```bash
  python3 -B tools/build.py --write-json
  python3 -B tools/verify_reader.py
  ```
- **Drift 检查**：`python3 -B tools/content.py --check` / `python3 -B tools/build.py --check-drift`（含 `--rdf-source` 当书目变化时）。
- **静态站点与浏览器**：改动 renderer / routes / metadata / UI 后运行 `node --test tools/test_seo.cjs`、`python3 -B tools/seo_build.py`、`python3 -B tools/test_static_reader.py` 及对应 `tools/test_*_browser.py`（需要 `tools/browser-requirements.txt` 与 Chromium），覆盖 desktop/mobile 与直接打开 URL。
- **CI (`.github/workflows/reader-validation.yml`)**：PR 构建不部署，main 仅发布验证通过的 artifact；runner 固定在当前 Playwright 支持的 Ubuntu 版本。修改 Pages account 设置仍是独立授权操作。
