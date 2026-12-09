---
name: stellarepic-contributor
description: Read, research, render interactive timelines/graphs, and submit bilingual historical drafts, new entries, revisions, illustrations, and research leads to StellarEpic's editorial review queue via https://stellarepic.com/mcp (self-service contributor OAuth).
---

# StellarEpic 投稿与读写工作流（Contributor Read + Write）

通过 `https://stellarepic.com/mcp` 连接远程 MCP。该端点同时包含**全部 9 个研究与交互可视化工具**（`explore_nodes`、`search`、`get_article`、`get_timeline`、`get_outgoing_links`、`get_incoming_links`、`find_connection_path`、`render_chronicle`、`render_graph`）以及**普通贡献者读写工具**。

使用星辰史诗网站的自助 OAuth 登录授权，仅申请普通贡献者权限：`history:read`、`submissions:read`、`submissions:write`；需要离线继续时再申请 `offline_access`。密码与验证码只在网站填写，不交给 AI。所有提交内容均进入待审核队列，绝不自动公开发布。

> 如果用户只需要只读检索或画图、不想登录账号，改用免登录公开插件 `stellarepic@stellarepic`（`https://api.stellarepic.com/mcp/public`）。

先读取 `read_submission_contract` 的当前格式和 `writingGuidelines`，同一版本可复用。客户端工具缺少新接口或不接受当前字段时，先刷新该连接的工具定义；已有有效网站授权不需要重新同意权限。仅当服务端明确返回授权失效时才处理登录。

## 领取与写作

1. 使用 `list_tasks` 找选题，`read_task` 读取要求，再以当前 `expectedRevision` 调用 `claim_task`。记录返回的任务版本和 `claimID`。
2. 对自己领取的任务使用 `read_task_workspace` 读取接力进度与反馈；需要原文时使用 `read_task_source`。仅在来源与正文支持的范围内写作或翻译。
3. 复制任务的 `eventId`、`language`、`baseVersion` 和 `node`。保留时间坐标、精度与分类，不为年月不详的事件编造日期。翻译已有 `date.basis`、`date.period` 的说明文字。
4. 用 `save_task_checkpoint` 保存未完成稿，携带当前 `taskRevision`、`claimID` 和 `expectedCheckpointVersion`。保存不等于投稿，保存也不延长领取期限。
5. 每节 `sourceTitles` 与实际提交的 `references` 对应行逐字匹配；沿用任务原文中已有的参考资料题名或 label 时，使用返回的原标识。参考资料保留作者或机构、题名及已核实的出版信息；书籍、论文、报纸、报告和可靠机构网页均可，可附 HTTPS 原文链接，不要只填网址。

写作要求和正文限制以投稿协议、任务要求为准。文字直接叙述经过和影响，避免空泛总结，不把猜测、文本相似或共同参与写成已证明的因果。补另一语言可以独立组织结构，但应保留核实过的重要事实、限定条件与证据；明确要求完整翻译时，才逐节保留原文。

## 投稿、研究线索与反馈

- **任务稿件**：已领取的补语言任务，先读 `read_task_source`，核对其 `sourceArticle`，把返回的 `sourceLanguage`、`sourceVersion` 一起传给 `validate_node_draft` 和 `submit_node_draft`。仍保留原 `taskID`、`taskRevision`、`claimID`、`checkpointVersion` 和草稿，不释放任务或改用无任务语言投稿。
- **独立新词条**：无需先领任务，先 `validate_entry` 预检再 `submit_entry`（支持结构化 `sections` / `blocks` 与 `references`）。
- **缺失节点与关系线索**：研究过程中发现词库缺失的历史节点或可核实的历史关联，可调用 `submit_research_lead` 提交结构化书目线索至编辑候选池（不自动发布）。
- **待审稿原地修订（无需撤回）**：待审稿（`status: "pending"`）需修改标题、摘要、章节、内容块、参考资料或配图时，先 `read_my_submission` 读取当前 `revision`，再 `validate_submission_update` → `update_submission` 原地更新（保持 `submissionID` 不变，`revision + 1` 并保留 `revisionHistory`）。仅在确需把稿件拉回退回态重新接力时才用 `withdraw_submission`。
- **幂等与状态追踪**：相同内容重试复用同一 `requestID`；修改内容使用新的 `requestID`。通过 `list_my_submissions`、`read_my_submission`、`read_my_task` 查看本人投稿状态与反馈；投稿回执不代表已发布。退回后先 `start_task_revision` 再修改；暂停时先保存检查点再 `pause_task_revision`。

## 修正已发布文章与跨语言补全

- **局部修订已发布文章**：先 `read_article_for_revision` 取得当前 `baseVersion`，再 `validate_article_patch` → `submit_article_patch` 只传变更字段（`title`、`summary`、`sectionUpdates`/`Additions`/`Removals`、`blockUpdates`/`Additions`/`Removals`、`imageAdditions`/`Updates`/`Removals`、`references`/`addReferences`/`removeReferences`）；或整篇重写用 `validate_article_revision` → `submit_article_revision`；仅补图可用 `validate_article_images` → `submit_article_images`。
- **单段修正 / 补参考资料**：可用 `submit_correction`、`add_reference`。
- **无任务时为已有节点补另一语言**：先 `resolve_article_identity` 核实主体，再 `read_language_blueprint` 确认 `missingLanguage: true` 且 `baseVersion: 0`，独立撰写后用 `validate_language_article` → `submit_language_article`（通过 `dateLabels` 翻译已有 `basis`/`period`，不要编造日期或重传 `node`）。

## 正文配图

纯段落配图使用 `sections[].images`，富文本使用 `blocks` 中的图片块，不要把 HTML、Markdown 图片语法或 Base64 写进正文。只添加能帮助理解事实、可核实来源和许可的图片（全篇最多 8 张）。

1. **优先跨语言复用**：先检查 `read_language_blueprint` / `read_task_source` 返回的 `reusableImages` 或 `read_article_for_revision` 返回的 `otherLanguageImages`，已有 `IMG-...` 可直接跨语言复用，只需翻译 `alt` 和 `caption`。
2. **远程 HTTPS 直链导入（网页端 / 远程 Agent 推荐）**：调用 `import_article_image`，传公网 HTTPS 图片直链（JPEG、PNG、静态 WebP；`upload.wikimedia.org` 的 `.svg` 会自动解析为官方高清 PNG 渲染图）、稳定 `requestID` 及核实后的 `credit`、`sourceTitle`、`sourceUrl`、`license`、`licenseUrl`。
3. **本地文件二进制上传（CLI / 脚本客户端）**：调用 `prepare_article_image_upload` 后按返回地址和请求头 HTTP PUT 上传原始二进制；断线可查 `read_article_image` 并用 `renew_article_image_upload` 续签。
4. 导入/上传返回 `IMG-...` 后即可直接写入稿件并提交审核，无需等待 WebP 转换；可使用 `list_my_article_images` / `discard_article_image` 管理未使用的图片。

## 富文本与精简回执

- 可用 `convert_article_markup` 将 Markdown/HTML 转为受限 `blocks`（不保存、不抓取外链），或用 `export_article_markdown` 导出备份。
- `authorName` 为可选公开笔名；绝不把邮箱、账号 ID、令牌或私人记录放进正文、署名或参考资料。
- 传 `responseMode: "receipt"` 可返回精简回执与规范化 `contentHash`，减少上下文开销。

接入说明：[MCP 与 API](https://stellarepic.com/developers/)。
