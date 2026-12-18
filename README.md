# Rig 中文文档

[在线阅读中文版](https://qyn77.github.io/rig-zh/) · [升级与验证报告](https://qyn77.github.io/rig-zh/versions.html)

中文搜索、目录、代码复制和深浅色切换可离线使用。当前适配版本和验证日期见在线升级报告及 `validation.json`。本地先按下方命令构建，再双击 **打开中文版.html**。

初始 0.46.0 适配覆盖 52 页、319 个代码块，实际更新 **67 个代码块**；当时 **230 个 Rust 代码块全部通过编译检查**。片段附完整编译上下文，所有项目精确锁定对应 Rig 版本并附 Cargo.lock。

核心 5 个测试、航班 1 个测试，以及记忆、重放、审批、MCP、自定义 provider 等离线程序实际运行通过。**真实模型、外部数据库、云部署与本地模型权重未运行**，需要你自己的凭证、服务或模型文件。

详细改动、测试范围和逐页清单：[升级与验证](https://qyn77.github.io/rig-zh/versions.html)。初始快照中原站 17 张图片失效，仍保留缺失说明。

## 编译与运行

使用 `rust-toolchain.toml` 固定的 Rust 版本（初始为 1.97.1）。首次 Cargo 执行会联网下载依赖。

```sh
cd ~/Desktop/rig-docs-zh
python3 scripts/check_examples.py --core
# 全部检查额外需要 protoc、C/C++ 工具链，依赖较大
python3 scripts/check_examples.py
```

执行真实模型的完整快速入门（先配置 OPENAI_API_KEY）：

```sh
cargo run --locked --manifest-path examples/core/Cargo.toml --example p02_003
```

不需要把 API Key 写进代码或文档。每个 Rust 代码块下方的「完整代码与上下文」可用于定位对应文件；相关项目 Cargo.toml 给出依赖和 feature。

## 文件

- `dist/`：构建生成的本地网站与示例 ZIP，不提交到 Git。
- `assets/`：网站样式与交互脚本。
- `content/`：中文正文；`content/codes/` 为 0.46.0 代码。
- `source/`：未改写的官方英文快照。
- `examples/`：7 个编译项目、锁文件与离线回归。
- `validation.json`：230 个块到编译源文件的映射和哈希。
- `validation-logs/`：最终成功的编译与运行日志。
- `code-changes.diff`：原文代码和新版代码的实际差异。
- `VERSIONS.md`、`QA.md`：升级内容与验证边界。

## 本地生成网站

```sh
git clone https://github.com/Qyn77/rig-zh.git
cd rig-zh
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
python3 scripts/build.py
python3 scripts/verify.py
```

保留正文的代码和锚点占位符。若修改代码，需同时修改对应 `examples/` 输入并重新运行检查；验证器会拒绝网页与检查文件不一致的内容。`source/` 保留溯源，不用于生成新版代码。`fetch.py` 会覆盖英文快照，仅在准备重新核对所有译文时使用。

来源：[Rig 官网](https://www.rig.rs/docs)。非官方中文适配版，原作者 MIT 许可见 `LICENSE.upstream`。

## GitHub Pages 与手动更新

所有发布（包括手动推送 main）都先在 GitHub Actions 编译全部 **7 个 Cargo 项目**：`cargo check --locked --all-targets --all-features`，并运行既有离线回归。每个项目的检查证明都绑定同一份源文件哈希；全部通过后才生成、验证并部署网站。PR 只验证，不部署。

**本项目已移除定时自动更新工作流**：不会再有每日检查、自动调用 DeepSeek、自动提交和自动发布。Rig 版本更新完全由维护者手动决定和执行。

### 手动更新

本地可按需执行：

```bash
python scripts/detect_release.py
# 如需模型辅助，设置 DEEPSEEK_API_KEY 后运行；会产生 API 费用
python scripts/sync_deepseek.py
python scripts/candidate.py pack candidate.zip
```

生成候选后，先检查差异，再本地跑 `python -m unittest discover -s tests` 和相应 `cargo check --locked --all-targets --all-features`。确认无误后再提交推送到 `main`；`pages.yml` 会对推送做全量验证、生成并部署网站。

DeepSeek 相关脚本仍然保留，但不会再被任何定时任务调用。默认模型已改为 **deepseek-flash**（比 `deepseek-v4-pro` 便宜很多），仍可通过环境变量 `DEEPSEEK_MODEL` 覆盖。本地同步默认上限为 500 次请求、1500 万 token；达到阈值会停止，不会发布坏版本。

模型只获得文档和示例的受限编辑工具，不能修改工作流、验证脚本或现有测试基础设施。生成阶段只解析/下载 Cargo 依赖，不编译或执行生成代码；实际编译和离线程序放在不接收 DeepSeek 密钥的独立任务中运行。编译失败不会自动绕过或发布。

**验证边界**：编译和离线回归不能证明翻译绝对准确，也不能证明真实模型、数据库、云部署或本地权重可用。模型译文未经官方或人工审核。未来版本若移除现有 feature 或测试依赖，需要人工迁移。

实现：`.github/workflows/validate.yml`（全量验证）、`pages.yml`（普通提交发布）、`acceptance.yml`（仅手动触发的 DeepSeek 验收）。

协议参考：[DeepSeek 官方 API](https://api-docs.deepseek.com/) · [工具调用](https://api-docs.deepseek.com/guides/tool_calls/)。

### 可选的手动验收

如需验证 DeepSeek 凭证和代表性流程，可手动运行 [Accept DeepSeek credentials and migration](https://github.com/Qyn77/rig-zh/actions/workflows/acceptance.yml)。该工作流默认使用 `deepseek-flash`，最多 8 次请求、累计 6 万 token，会产生少量 API 用量；报告、译文和生成代码保留为 Actions 产物，不覆盖线上正文。

## SEO 与搜索引擎通知

全部正文页面自动生成独立标题、中文摘要、canonical 规范网址、Open Graph/Twitter 摘要以及 WebSite、WebPage、TechArticle 和面包屑结构化数据。摘要取自当前译文，新增章节自动进入 [站点地图](https://qyn77.github.io/rig-zh/sitemap.xml)。构建检查会拦截重复网址、缺失页面和元数据错误；样式展示页设置 noindex。

`site.json` 管理站点域名和公开验证标记。迁移域名时修改 `base_url`，并在搜索平台重新验证。当前站点位于 `/rig-zh/` 子目录，robots.txt 只在域名根目录生效，因此不生成无效的子目录 robots.txt；页面通过 robots 元标签允许抓取。

仓库 Actions Secret **INDEXNOW_KEY** 用于 IndexNow 所有权证明。构建时生成公开验证文件；普通发布与 Rig 自动升级发布完成后，`notify-search.yml` 核对线上站点地图和验证文件，再向 IndexNow 提交所有规范网址。HTTP 200/202 表示请求接收（202 尚待验证），不代表已经收录或保证排名。失败会在 Actions 显示，可手动重跑 [搜索通知](https://github.com/Qyn77/rig-zh/actions/workflows/notify-search.yml)；已部署的网站不会因此回滚。

Google Search Console 需要单独操作：添加网址前缀 `https://qyn77.github.io/rig-zh/`，选择 HTML 标记，把 content 值填入 `site.json` 的 `google_site_verification`。发布后在 Search Console 点击验证，提交 `sitemap.xml`。Bing Webmaster Tools 的验证值可填入 `bing_site_verification`。这些是公开站点验证码，不是账号密码。IndexNow 不替代 Google Search Console。

规则依据：[Google 站点地图](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap)、[robots.txt 位置规则](https://developers.google.com/crawling/docs/robots-txt/create-robots-txt)、[IndexNow 协议](https://www.indexnow.org/documentation)。

## 中文译文维护

[翻译规则](TRANSLATION.md)约定术语、简洁表达及技术说明边界；自动翻译、API 迁移和独立审校都会读取同一份规则。2026-11-10 的修订扫描了全部 52 篇正文，重点复核了调用重放、模型生成、钩子、工具、记忆与测试等章节，并统一目录和交叉链接。具体范围与源码依据见 [审校记录](TRANSLATION-REVIEW.md)。编译通过不等于翻译准确，自动审校也不能代替专家或官方审核。
