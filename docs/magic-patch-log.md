# Sub2API 魔改记录

## 目的
这个文件用于记录 **相对官方 upstream 的本地差异**，帮助后续：
- 理解为什么要改
- 找到改过哪些文件
- 在 rebase 时快速定位高风险冲突区
- 避免重复踩坑

## 记录规则
每次真实魔改后，至少补充以下信息：
- 日期
- 背景 / 目标
- 影响文件
- 改动摘要
- 为什么不能直接接受官方默认行为
- rebase 时需要特别注意什么
- 验证结果

## 当前基线状态

### 2026-04-23：魔改底座初始化
**类型**：基础设施初始化（非业务源码魔改）

**背景**：
- 需要保留旧生产 `sub2api` 不动
- 同时新起一套可持续 rebase 的魔改环境
- 新环境要适配当前 RackNerd + Cloudflare + NPM + Docker 内网架构

**当前结果**：
- 新源码仓：`/root/sub2api-modded`
- 官方远程：`upstream`
- 本地维护分支：`magic/main`
- 新依赖环境：`/root/sub2api-modded-deploy`
- 新数据目录：`/root/sub2api-modded-data`
- 新服务：`sub2api-modded.service`
- 新监听：`172.19.0.1:18081`
- 新依赖内网：
  - PostgreSQL：`172.23.0.10`
  - Redis：`172.23.0.11`

**说明**：
- 这一阶段主要是运行底座改造
- 源码仓尚未引入明确的业务逻辑差异补丁时，可视为“代码层接近上游，基础设施层已分叉”

**后续提醒**：
- 一旦开始改网关逻辑、上游路由、鉴权、头处理、调度、计费、前端页面等，请在这里逐条补记

---

### 2026-04-24：同步 upstream 并清理本地产物噪音
**类型**：运维适配 / 仓库卫生

**背景**：
- `magic/main` 在同步前落后 `upstream/main` 53 个提交
- 工作区同时存在本地临时脚本与构建产物，影响同步前后的状态判断
- 需要在不动旧生产目录的前提下，安全跟进官方更新并保持魔改仓可维护

**影响文件**：
- `.gitignore`
- `docs/magic-patch-log.md`

**改动摘要**：
- 先暂存本地脏工作区，再将 `magic/main` 快进同步到最新 `upstream/main`
- 在 `.gitignore` 中补充忽略 `bin/` 与 `backend/.tmp_admin_hash.go`
- 保留本地已有的 `.narrafork/`、`.worktrees/` 忽略规则

**与官方差异原因**：
- `bin/` 是本地构建输出目录，不应长期污染工作区
- `backend/.tmp_admin_hash.go` 是一次性管理员密码哈希辅助脚本，不属于正式源码
- 若不忽略，这类本地噪音会干扰后续 rebase、状态检查与补丁识别

**rebase 风险点**：
- 若 upstream 后续调整 `.gitignore` 末尾规则，需要留意这些本地忽略项是否仍应保留
- 临时脚本若后续转正为正式工具，应迁移到明确目录并重新评估忽略策略

**验证结果**：
- `magic/main` 已同步到 `upstream/main` 最新提交
- 已按文档执行 build / restart / health check / 日志检查 / 依赖检查
- 同步后工作区状态应不再因 `bin/` 与 `backend/.tmp_admin_hash.go` 持续报脏

---

### 2026-04-25：免费层级 OAuth 生图恢复 web2api 路由
**类型**：修复 / 上游路由容错

**背景**：
- image2 平台调用 Sub2API `/v1/images/generations` 时，free 账号被送到新版 Codex Responses `image_generation` 工具链路，上游返回 400：`Tool choice 'image_generation' not found in 'tools' parameter.`
- 旧版本文生图支持过 ChatGPT 网页 `backend-api/f/conversation`（历史提交中称 web2api）；free 层级账号应走该链路，而不是付费/团队账号使用的 Responses 图片工具。

**影响文件**：
- `backend/internal/service/openai_images_responses.go`
- `backend/internal/service/openai_images_web2api.go`
- `backend/internal/service/openai_images_test.go`
- `docs/magic-patch-log.md`

**改动摘要**：
- 恢复 ChatGPT web2api 文生图链路：`chat-requirements`、`conversation/init`、`conversation/prepare`、`f/conversation`、conversation 轮询、file-service/sediment 下载并转成 OpenAI Images 兼容 `b64_json` 响应。
- OAuth free 账号（`credentials.plan_type=free`）的非流式 `/v1/images/generations` 自动走 web2api；team/plus/pro/API Key 继续走现有 Responses / OpenAI Images 链路。
- 增加 `extra.openai_images_transport` / `credentials.openai_images_transport` 覆盖：`web2api` 强制走 web2api，`responses` 强制走 Responses。
- 保留专用 failover：当 Responses 链路遇到 `image_generation` tool 不可用时，仍可换同组其他账号。
- 补充单元测试覆盖 free 路由、手动覆盖、stream guard、web2api conversation body。

**与官方差异原因**：
- 当前环境明确需要 free 层级 OpenAI OAuth 账号也能做文生图；新版 Codex Responses `image_generation` 工具对这类账号不可用。
- web2api 依赖 ChatGPT 网页接口，官方默认不保证稳定，但它是 free 账号可用性的必要兼容层。

**rebase 风险点**：
- 如果 upstream 后续调整 OpenAI Images OAuth 转发、ChatGPT backend-api 参数、sentinel/PoW 或 file-service 下载逻辑，需要重点保留并复核 `openai_images_web2api.go`。
- web2api 目前只自动接管 free 账号的非流式文生图；流式/编辑图仍不自动切到该链路，除非后续确认网页接口稳定支持。

**验证结果**：
- `/usr/local/go1.26.2/bin/go test ./internal/service -run 'TestShouldUseOpenAIImagesWeb2API|TestBuildOpenAIImageConversationRequestUsesWeb2APIPictureHint|TestOpenAIGatewayServiceForwardImages_OAuth'` 通过。
- `/usr/local/go1.26.2/bin/go test ./...` 通过。
- 已使用 `-tags embed` 构建 `/root/sub2api-modded/bin/sub2api` 并重启 `sub2api-modded.service`。
- 宿主机与 `npm-app` 容器访问 `/health` 均返回 `{"status":"ok"}`。

---

### 2026-04-27：跟进 upstream v0.1.119 并保留本地补丁
**类型**：上游同步 / rebase / 冲突处理

**背景**：
- 官方 `upstream/main` 从 `9d1751ec` 更新到 `c92b88e3`，包含 `v0.1.119`、OpenAI Images 显式 session、Claude/Anthropic 兼容修复、EasyPay/Zpay 退款处理、邀请返利等改动。
- 本地分支包含 OpenAI free OAuth 生图 web2api、轻量探测、EasyPay ezfpy 兼容、CI 部署适配等补丁，需要 rebase 到最新官方主线。
- 当前仓库实际维护分支为 `main`；未发现本地 `magic/main` 分支。

**影响文件**：
- `backend/internal/payment/provider/easypay.go`
- `backend/internal/payment/provider/easypay_sign_test.go`
- `backend/internal/payment/provider/easypay_refund_test.go`
- `docs/magic-patch-log.md`
- OpenAI Images 相关补丁文件（rebase 后复核，无冲突）：
  - `backend/internal/service/openai_images_responses.go`
  - `backend/internal/service/openai_images_web2api.go`
  - `backend/internal/service/openai_images_test.go`

**改动摘要**：
- 已 fetch 官方更新并将本地 `main` rebase 到 `upstream/main=c92b88e3`。
- 解决 `fix(payment): support ezfpy easypay compatibility` 与官方 `Fix Zpay refund endpoint handling` 在 `easypay.go` 的冲突。
- EasyPay 合并策略：保留官方退款 URL 归一化、退款响应错误处理、`out_trade_no`/`trade_no` 重试；同时保留本地 ezfpy 兼容的成功码 `200`、旧成功码 `1`、`qrcode`/`code_url` 兼容、`findorder` 查询模式和 fallback。
- OpenAI free OAuth 生图 web2api 补丁顺利重放，继续保留 `credentials.plan_type=free` 或 `openai_images_transport=web2api` 时走 ChatGPT web2api 的本地行为。

**与官方差异原因**：
- 官方更新增强了 OpenAI Images 显式 session 与 EasyPay/Zpay 退款处理，但本地仍需要支持 free OAuth 生图 web2api 以及 ezfpy EasyPay 返回格式。
- ezfpy 的创建支付与查询返回可能使用 `code=200`、`code_url`、`/api/findorder`，不能只保留官方默认的 Zpay 行为。

**rebase 风险点**：
- 后续 upstream 若继续调整 OpenAI Images OAuth session、Responses failover 或 scheduler cache，需要复核 free 账号是否仍默认走 web2api。
- 后续 upstream 若继续调整 EasyPay/Zpay，需同时保留官方退款健壮性和本地 ezfpy 兼容矩阵。
- `origin/main` 仍是 rebase 前历史，当前本地 `main` 相对 `origin/main` 会显示大幅 ahead/behind；推送时需要按用户确认后的策略处理。

**验证结果**：
- `pnpm install --frozen-lockfile && pnpm run build` 通过，前端已产出到 `backend/internal/web/dist`。
- `/usr/local/go1.26.2/bin/go test ./internal/payment/provider` 通过。
- `/usr/local/go1.26.2/bin/go test ./internal/service -run 'TestShouldUseOpenAIImagesWeb2API|TestBuildOpenAIImageConversationRequestUsesWeb2APIPictureHint|TestOpenAIGatewayServiceForwardImages_OAuth'` 通过。
- `/usr/local/go1.26.2/bin/go test ./...` 通过。
- `/usr/local/go1.26.2/bin/go build -tags embed -o /root/sub2api-modded/bin/sub2api ./cmd/server` 通过。
- `systemctl restart sub2api-modded.service` 后服务为 `active`，日志显示 `Server started on 172.19.0.1:18081`。
- 宿主机与 `npm-app` 容器访问 `/health` 均返回 HTTP 200 / `{"status":"ok"}`。

---

### 2026-04-30：跟进 upstream v0.1.120+3 并保留本地补丁
**类型**：上游同步 / rebase / 冲突处理

**背景**：
- 官方 `upstream/main` 从 `c92b88e3` 更新到 `094e1171`；官方 tag `v0.1.120` 位于 `8bf2a7b8`，当前 upstream head 还包含 tag 后 3 个提交。
- 本次官方更新包含 OpenAI Fast/Flex Policy、Codex/Responses 兼容修复、OpenAI Images API Key versioned base URL、scheduler snapshot/sticky session 修复、Vertex Service Account、请求体压缩解码与流错误处理增强等改动。
- 本地分支包含 OpenAI free OAuth 生图 web2api、轻量探测、EasyPay ezfpy 兼容、CI 部署适配、图片能力 scope、GPT-5.5 fast 计费和 TTFT trace 等补丁，需要 rebase 到最新官方主线。
- 当前仓库实际维护分支仍为 `main`；rebase 后 `HEAD=3e2ed41b`，共同基点为 `upstream/main=094e1171`。

**影响文件**：
- `backend/internal/service/openai_images_test.go`
- `backend/internal/service/openai_images_web2api.go`
- `backend/internal/service/openai_images_responses.go`
- `backend/internal/repository/scheduler_cache.go`
- `backend/internal/repository/scheduler_cache_unit_test.go`
- `.github/workflows/build.yml`
- `backend/internal/payment/provider/easypay.go`
- `docs/magic-patch-log.md`
- TTFT trace 相关文件（rebase 后复核）：
  - `backend/internal/config/config.go`
  - `backend/internal/repository/http_upstream.go`
  - `backend/internal/handler/openai_gateway_handler.go`
  - `backend/internal/handler/openai_chat_completions.go`
  - `backend/internal/service/openai_first_token_trace.go`
  - `backend/internal/service/openai_gateway_service.go`
  - `backend/internal/service/openai_gateway_chat_completions.go`

**改动摘要**：
- 已 fetch 官方更新并将本地 `main` rebase 到 `upstream/main=094e1171`。
- 解决 `openai_images_test.go` 多轮冲突：同时保留官方 API Key Images versioned base URL 测试，以及本地 free OAuth web2api、capability、advanced 参数拒绝、failover 等测试。
- 解决 `openai_images_web2api.go` add/add 冲突：保留本地 `validateOpenAIImagesWeb2APIRequest` 防护、`openAIImagesDefaultModel` 默认模型和 free 账号 basic-only 路由；避免旧补丁回退为任意非流式 generation 都走 web2api。
- 解决 `.github/workflows/build.yml` add/add 冲突：保留本地部署 SSH 默认值和清晰错误输出；后续本地 CI 补丁继续跳过易碎 frontend test job，只构建 embed 前端。
- 解决 `easypay.go` 冲突：保留官方退款 URL 归一化、退款重试与非 JSON/HTML 错误处理；同时保留本地 ezfpy 兼容的成功码、`code_url`、`findorder` 查询与 fallback。
- duplicate/已上游化补丁由 rebase 自动丢弃或等价重放，例如 compact probe 暴露和 CI SSH 默认值相关提交。

**与官方差异原因**：
- 官方新增/修复了 OpenAI Images、Fast/Flex Policy、scheduler、Vertex 等能力，但本地仍需要 free OAuth 生图 web2api 兼容、TTFT trace 排障、GPT-5.5 fast 计费与 image2/CI/运维适配。
- CI 部署仍绑定当前 `sub2api-modded.service`、`172.19.0.1:18081` 与 NPM 回源验证流程，不能直接采用纯官方工作流。
- ezfpy EasyPay 返回格式与查询接口仍与官方默认 Zpay/EasyPay 行为存在差异，需要继续保留本地兼容矩阵。

**rebase 风险点**：
- upstream 的 OpenAI Fast/Flex Policy 会进入 `/responses`、chat completions 转 responses、WS/passthrough 等路径；后续需关注是否影响本地 GPT-5.5 fast 计费和 TTFT trace stage 覆盖。
- upstream 的 scheduler cache/sticky session 变更较大；后续若再改调度快照，必须确认 `plan_type`、`openai_images_transport`、账号组等本地调度元数据仍被保留。
- upstream 的 OpenAI Images base URL 与 OAuth session 逻辑继续演进；后续仍需确认 free OAuth basic 文生图默认 web2api，team/plus/pro/API Key/stream/advanced 请求仍走 Responses 或官方 API Key 路径。
- `origin/main` 仍是 rebase 前历史；如需推送，需要使用安全的 force-with-lease 策略，避免覆盖远端未知提交。

**验证结果**：
- OpenAI Images / Fast Policy / scheduler / EasyPay 等专项测试通过：
  - `/usr/local/go1.26.2/bin/go test ./internal/service -run 'TestBuildOpenAIImagesURL|TestShouldUseOpenAIImagesWeb2API|TestBuildOpenAIImageConversationRequestUsesWeb2APIPictureHint|TestOpenAIGatewayServiceForwardImages_OAuth|TestOpenAIGatewayServiceForwardImages_APIKey|TestOpenAIFastPolicy|TestNormalizeOpenAIServiceTier|TestExtractOpenAIServiceTier|TestOpenAIGatewayServiceRecordUsage_GPT55Priority'`
  - `/usr/local/go1.26.2/bin/go test ./internal/repository -run 'TestBuildSchedulerMetadataAccount|TestScheduler'`
  - `/usr/local/go1.26.2/bin/go test ./internal/payment/provider`
  - `/usr/local/go1.26.2/bin/go test ./internal/pkg/httputil ./internal/handler/admin`
- `/usr/local/go1.26.2/bin/go test ./...` 通过。
- `pnpm --dir frontend install --frozen-lockfile && pnpm --dir frontend run build` 通过；`backend/internal/web/dist/index.html` 已生成。
- `/usr/local/go1.26.2/bin/go build -tags embed -o /root/sub2api-modded/bin/sub2api ./cmd/server` 通过；二进制约 113M。
- `systemctl restart sub2api-modded.service` 后服务为 `active`，日志显示 `Server started on 172.19.0.1:18081`。
- 宿主机与 `npm-app` 容器访问 `/health` 均返回 HTTP 200 / `{"status":"ok"}`。
- 依赖容器 `sub2api-modded-postgres`、`sub2api-modded-redis` 均为 `healthy`。

---

### 2026-04-30：跟进 upstream v0.1.121 并切换为 GitHub Actions 验证
**类型**：上游同步 / rebase / 运维约束修正

**背景**：
- 官方 `upstream/main` 从 `094e1171` 更新到 `48912014`，tag `v0.1.121` 位于 `9d801595`。
- 本次官方更新包含 Anthropic 缓存 TTL 注入开关、管理员设置契约字段、表格分页大小 localStorage 持久化、OpenAI item references previous response 推断修复等改动。
- 本地 `main` 已 rebase 到 `upstream/main=48912014`，无源码冲突。
- 运维约束修正：后续不在服务器本机执行前端/后端构建、依赖安装或全量测试，默认通过 GitHub Actions 完成构建、测试、部署与健康检查。

**影响文件**：
- `backend/internal/config/config.go`
- `backend/internal/handler/dto/settings.go`
- `backend/internal/handler/admin/setting_handler.go`
- `backend/internal/service/settings_view.go`
- `frontend/src/views/admin/SettingsView.vue`
- `frontend/src/components/common/Pagination.vue`
- `frontend/src/composables/usePersistedPageSize.ts`
- `backend/internal/handler/openai_gateway_handler.go`
- `.claude/skills/sub2api-modded-rebase-playbook/SKILL.md`
- `.claude/skills/sub2api-modded-runtime-ops/SKILL.md`
- `docs/magic-patch-log.md`

**改动摘要**：
- 已 fetch upstream 并将本地 `main` rebase 到 `upstream/main=48912014`。
- rebase 过程没有出现需要手工解决的源码冲突；本地 OpenAI free OAuth web2api、图片能力 scope、GPT-5.5 fast 计费、TTFT trace、CI 部署适配等补丁自动重放。
- 更新 rebase/runtime SOP：禁止默认在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build`、手动 `systemctl restart sub2api-modded.service`；改由 GitHub Actions runner 构建测试，deploy workflow 负责受控重启、健康检查与失败回滚。

**与官方差异原因**：
- 官方继续演进设置项、OpenAI 转发和前端表格行为；本地仍需保留 free OAuth 生图 web2api、TTFT trace、计费与部署适配等魔改。
- 当前服务器承载运行环境，不应承担构建/测试负载；GitHub Actions 已具备前端 embed 构建、`go test ./...`、Linux 二进制构建、artifact 上传与远程部署回滚能力。

**rebase 风险点**：
- Anthropic 缓存 TTL 注入新增设置项，后续若继续调整设置契约，需关注前后端字段同步和默认值。
- OpenAI item references previous response 推断修复与本地 TTFT trace/OpenAI gateway 补丁同属转发路径，后续继续关注冲突。
- 本地 rebase 后 `origin/main` 仍在旧历史；如需上线，应推送到 GitHub 触发 Actions，而不是本机构建。

**验证结果**：
- 已完成源码级 rebase，无手工冲突。
- 本机曾误触发部分 Go 测试命令；因服务器重启/中断，结果不作为本次验证依据。后续不再在服务器本机执行构建或测试。
- 待 GitHub Actions 验证：前端 embed 构建、`go test ./...`、后端 Linux 二进制构建。
- 待 GitHub Actions deploy：上传二进制、备份旧二进制、重启 `sub2api-modded.service`、宿主机 `/health` 与 `npm-app` 回源健康检查；失败由 workflow 自动回滚。

### 2026-05-05：跟进 upstream v0.1.122/v0.1.123 并保留本地补丁
**类型**：上游同步 / rebase / 冲突处理

**背景**：
- 官方 `upstream/main` 从 `48912014` 更新到 `a1106e81`，包含 tag `v0.1.122`（`c129825f`）与 `v0.1.123`（`df722c9`）之后的合并提交。
- 本次官方更新包含 OpenAI Compact 批量编辑与专属模型映射、APIKey 上游不支持 Responses 时 raw Chat Completions 直转、OpenAI unknown model fallback 收紧、图片生成分组控制/并发/计费、OpenAI Messages/Claude Code 兼容增强、usage billing drain/zero usage 修复、邀请返利后台记录、ops cleanup 设置修复、Select/GroupSelector 搜索和 axios 更新等。
- 本地分支包含 free OAuth 生图 web2api、图片能力 scope、GPT-5.5 fast 计费、TTFT trace、EasyPay ezfpy、GitHub Actions 部署适配、低额充值 preset、Image2 UI 边界等补丁，需要 rebase 到最新官方主线。
- 当前仓库实际维护分支仍为 `main`；rebase 后本地 `main` 基于 `upstream/main=a1106e81`。

**影响文件**：
- `backend/internal/service/openai_images_test.go`
- `frontend/vite.config.ts`
- `backend/internal/service/openai_images.go`
- `backend/internal/handler/openai_chat_completions.go`
- `backend/internal/service/openai_gateway_chat_completions.go`
- `backend/internal/service/openai_gateway_service.go`
- `docs/magic-patch-log.md`
- rebase 后复核的本地补丁区域：
  - `backend/internal/service/openai_images_web2api.go`
  - `backend/internal/service/openai_images_responses.go`
  - `backend/internal/service/billing_service.go`
  - `backend/internal/service/openai_gateway_record_usage_test.go`
  - `.github/workflows/build.yml`
  - `frontend/src/views/user/PaymentView.vue`
  - `frontend/src/components/payment/AmountInput.vue`
  - `frontend/src/i18n/locales/en.ts`
  - `frontend/src/i18n/locales/zh.ts`

**改动摘要**：
- 已 fetch upstream 并将本地 `main` rebase 到 `upstream/main=a1106e81`。
- 解决 `openai_images_test.go` import 冲突：同时保留官方 streaming/client disconnect 测试需要的 `errors` 与本地 web2api conversation body 测试需要的 `encoding/json`。
- 解决 `frontend/vite.config.ts` 冲突：保留本地轻量构建策略，不重新开启 `checker.typescript`，同时保留 build 阶段禁用 checker 的说明与 `enableBuild: false`。
- 解决 `openai_images.go` 图片尺寸计费冲突：保留官方 `int64` 维度解析、`×` 归一和有效尺寸校验；同时恢复本地按官方尺寸白名单与 2K 像素阈值划分自定义有效尺寸的语义，避免 `1024x768` / `1280x768` 被误记为 1K、`2560x1600` / `3840x1024` 被误记为 2K。
- 解决 TTFT trace 与官方 OpenAI gateway 大改的冲突：保留官方 raw Chat Completions / stream drain / client disconnect 继续读取 usage / Messages bridge 等逻辑，同时保留本地 TTFT trace 的 account select、build upstream、http do、first SSE、first token、first chat chunk 等埋点。
- 复核 OpenAI OAuth legacy /responses 的 upstream context detach：该语义来自官方 `72d5ee4c`，本次 rebase 合并时曾误退回 stream-only detach，后续已恢复，避免客户端取消导致上游请求 `context canceled` 并丢失可计费结果。
- OpenAI free OAuth 生图 web2api 补丁保留：`shouldUseOpenAIImagesWeb2API(account, parsed)` 仍在 OAuth images 分支中生效，`plan_type=free` 与 `openai_images_transport` 覆盖项继续存在，Responses `image_generation` tool 不可用的专用 failover 判断仍保留。
- OpenAI usage billing 合并官方 unknown model fail-closed 与本地合法映射要求：`RecordUsage` 对无法定价的 token 模型返回错误，不再写 0 元伪成功记录；同时保留官方 `usageBillingModelCandidates` / compact alias / upstream fallback，避免误伤合法映射或上游模型计费。
- CI 部署 workflow 保留本地 GitHub Actions 构建、测试、artifact、远程部署、健康检查与失败回滚流程。
- Image2 边界保留：没有恢复已删除的独立 Image2 产品 UI；官方新增的图片生成分组/计费配置属于 Sub2API 管理能力，已随上游保留。

**与官方差异原因**：
- 官方增强了 OpenAI 兼容、图片生成控制、usage billing 与前端管理能力，但本地仍必须支持 free 层级 OpenAI OAuth 账号通过 ChatGPT web2api 做基础文生图。
- 本地需要继续保留 TTFT trace 以定位 OpenAI gateway 首包耗时；官方默认不包含这些细粒度埋点。
- 当前部署流程绑定 `sub2api-modded.service`、`172.19.0.1:18081`、`npm-app` 回源健康检查和 GitHub Actions 远程部署回滚，不能直接采用纯官方发布方式。
- 本地低额充值 preset 和 EasyPay ezfpy 兼容仍属于当前支付运营需求。
- Image2 是独立平台，不能把 Image2 产品工作台重新嵌回 Sub2API 前端。

**rebase 风险点**：
- 官方 OpenAI gateway/compat 改动很大，后续若继续调整 `Forward`、`ForwardAsChatCompletions`、Messages bridge、raw CC 或 streaming drain，需确认 TTFT trace 与 usage 计费仍同时生效。
- 官方 unknown model fail-closed 语义必须继续保留，避免未知 OpenAI 模型按默认模型误扣费；同时要保留 explicit mapping、channel mapping、`BillingModel`、`UpstreamModel`、compact alias 的合法计费候选。
- 官方图片生成控制与本地 free OAuth web2api 会共同影响 `/v1/images/generations`，后续需确认 free OAuth basic 路由、分组图片开关、图片 capability scope、size tier 与 image billing mode 不互相覆盖；size tier 冲突时保留本地语义：官方尺寸白名单精确分类，自定义/未知有效尺寸按是否超过 `2560*1440` 像素阈值划为 2K/4K，长边至少 3840 且短边不超过 1024 的宽屏/高屏尺寸仅用于 billing 分级时也可按阈值归为 4K，非法、双边超约束或无法解析尺寸回退 2K。
- OpenAI gateway rebase 时如出现 `detachStreamUpstreamContext(ctx, reqStream)` 与 `detachUpstreamContext(ctx)` 的冲突，应确认是否误丢官方 `72d5ee4c` 引入的 OAuth legacy /responses detach 语义；至少保持 `TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 通过。
- `origin/main` 如落后于本地 rebase 后历史，推送前应先检查远端 SHA 并使用 `--force-with-lease`，由 GitHub Actions 验证/部署，避免本机构建或手动重启。

**验证结果**：
- 已完成源码级 rebase，并解决手工冲突：`openai_images_test.go`、`frontend/vite.config.ts`、`openai_images.go`、`openai_chat_completions.go`、`openai_gateway_chat_completions.go`、`openai_gateway_service.go`。
- 已完成轻量检查：`git diff --check` 通过；关键 grep 确认 free OAuth web2api、unknown model fail-closed/合法计费候选、GitHub Actions deploy 健康检查入口仍存在。
- 未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或 `systemctl restart`。
- 2026-05-05 首次推送 `79faa177` 后，GitHub Actions `Build sub2api modded` 在 `go test ./...` 阶段失败，deploy job 因无 artifact 被跳过；失败点集中在图片尺寸分级期望与 OAuth legacy passthrough client cancel detach。
- 后续修复 `fabce79c` 恢复图片尺寸分级主语义与 OpenAI OAuth legacy /responses detached context；其中 OAuth detach 属于官方 `72d5ee4c` 已有语义，本次失败是 rebase 合并时误退回 stream-only detach。
- 补充修复 `8543f268` 覆盖 oversized image billing tier 边界：`3840x3840` 等双边超约束尺寸回退 `2K`，`3840x1024` / `4096x1024` 等长边大且短边不超过 1024 的宽屏/高屏尺寸按像素阈值归为 `4K`。
- GitHub Actions 最终验证通过：`8543f268` 对应 `CI` success、`Build sub2api modded` success、`Security Scan` success；`Build sub2api modded` 已完成前端构建、嵌入式后端二进制构建、artifact 上传、远程部署、服务重启与健康检查。

### 2026-05-12：跟进 upstream v0.1.124/v0.1.125 并保留本地补丁
**类型**：上游同步 / rebase / 冲突处理

**背景**：
- 官方 `upstream/main` 从 `a1106e81` 更新到 `33db04fb`，包含 tag `v0.1.124`（`f3577bc6`）与 `v0.1.125`（`a466e80e`）及后续修复提交。
- 本次官方更新包含 Codex image bridge 控制、OAuth 账号导入优化、登录注册条款确认、GitHub/Google 邮箱快捷登录、内容审计风控中心、thinking beta injection 默认关闭、Anthropic passthrough timeout 稳定性修复、模型白名单更新、CI 安全与 lint 修复等。
- 本地分支包含 free OAuth 生图 web2api、图片尺寸计费分级、OAuth detach、TTFT trace、probe-models、available models、EasyPay ezfpy、GitHub Actions 部署适配等补丁，需要 rebase 到最新官方主线。
- 当前仓库实际维护分支仍为 `main`；rebase 后本地 `main` 基于 `upstream/main=33db04fb`，39 个本地 commit 全部 replay。

**影响文件（冲突解决）**：
- `frontend/src/i18n/locales/en.ts`
- `frontend/src/i18n/locales/zh.ts`
- `frontend/src/stores/app.ts`
- `frontend/src/views/admin/SettingsView.vue`
- `backend/internal/server/api_contract_test.go`

**改动摘要**：
- 已 fetch upstream 并将本地 `main` rebase 到 `upstream/main=33db04fb`。
- 解决 5 个文件的冲突，均为"两个新功能区块同位置插入"模式：官方新增 `availableModels` 功能区块与本地已有的 `riskControl` 区块在同一位置，两者都保留。
- 冲突策略：i18n 文案、store 默认值、SettingsView card、api_contract_test 期望 JSON 中同时保留 `risk_control_enabled` 和 `available_models_enabled`。
- 本地所有关键补丁（web2api 路由、size tier 计费、OAuth detach、probe-models、TTFT trace）经 rebase 后自动重放，无需手工修改。

**与官方差异原因**：
- 官方新增了 Codex image bridge、风控中心、邮箱快捷登录等功能，但本地仍需保留 free OAuth 生图 web2api、TTFT trace、图片尺寸计费分级、probe-models 等魔改。
- 本地 `risk_control_enabled` 设置项来自官方本次更新的风控中心功能，与本地 `available_models_enabled` 并存无冲突。

**rebase 风险点**：
- 官方新增 `codex_image_generation_bridge` 控制（Codex image bridge toggle），后续需确认该开关与本地 free OAuth web2api 路由不互相覆盖；当前两者作用于不同账号类型（bridge 针对 Codex 账号，web2api 针对 free OAuth 账号）。
- 官方 `stop default redact thinking beta injection` 修改了 gateway beta 参数注入逻辑，后续若继续调整 beta/thinking 参数，需确认不影响本地 TTFT trace 的 stage 覆盖。
- 官方 OAuth 账号导入优化与本地 probe-models 功能同属 admin/account 路径，后续若继续调整 account handler/wire，需关注冲突。

**验证结果**：
- 已完成源码级 rebase，解决 5 个文件手工冲突。
- 关键 grep 确认：web2api 路由、size tier 计费、OAuth detach、probe-models handler 均完好。
- 待 GitHub Actions 验证：前端 embed 构建、`go test ./...`、后端 Linux 二进制构建、远程部署与健康检查。

---

### 2026-07-22：Rebase 到 upstream v0.1.126（18790386）
**类型**：上游同步 / rebase

**背景**：
- 上游从 `33db04fb` 推进到 `18790386`（tag `v0.1.126`），约 20+ 提交
- 本地 67 个魔改提交需要 replay

**上游主要变化**：
- `cache_control` 改写默认关闭，新增 `rewriteMessageCacheControlIfEnabled` 配置开关
- OpenAI unpriced model 记录零成本（`isUsagePricingUnavailableError`）
- OpenAI 429 plan type 同步（`syncPlanTypeFromUsageLimitError`）
- OpenAI messages multi-tool continuation 保留多工具上下文
- Antigravity UA 可配置版本
- tool name 改写测试完善
- Airwallex 支付 + 多币种支持
- deploy docker-compose 移除宿主机端口映射
- 前端大量重构（删除 AvailableModelsView、AnnouncementsView 等）
- `collectCacheControlPaths` 新增 `toolPaths` 返回值，`enforceCacheControlLimit` 优先移除工具断点

**冲突文件与解决策略**：
1. `backend/internal/service/setting_service.go`
   - 冲突原因：上游在 `GetAvailableChannelsRuntime` 后加了 `GetAntigravityUserAgentVersion`，我们在同位置加了 `AvailableModelsRuntime`
   - 解决：保留两者，上游的 `GetAntigravityUserAgentVersion` 在前，我们的 `AvailableModelsRuntime` 在后
2. `backend/internal/service/gateway_messages_cache.go`
   - 冲突原因：上游加了 `"context"` import，我们加了 `"bytes"` import
   - 解决：两个 import 都保留

**本地补丁影响评估**：
- kiro_gateway.go：不受影响（纯本地文件，上游无此文件）
- openai_images_web2api.go：不受影响（纯本地文件）
- openai_images_capability.go：不受影响（纯本地文件）
- openai_first_token_trace.go：不受影响（纯本地文件）
- 非 mimicry 路径 prompt caching 补丁：不受影响（我们直接调用 `stripMessageCacheControl` + `addMessageCacheBreakpoints`，不经过上游新增的配置开关）
- OAuth context detach：确认保留（`detachUpstreamContext` 仍在 openai_gateway_service.go 中）
- web2api 路由分支：确认保留（`shouldUseOpenAIImagesWeb2API` / `shouldFailoverOpenAIImagesOAuthResponse` 仍在）

**验证结果**：
- 源码级 rebase 完成，67 个提交全部成功 replay，仅 2 个冲突已手工解决
- 关键 grep 确认：kiro stream fix、web2api 路由、OAuth detach、images capability 均完好
- 待 GitHub Actions 验证：前端 embed 构建、`go test ./...`、后端 Linux 二进制构建、远程部署与健康检查

---

### 2026-05-24：跟进 upstream v0.1.127-v0.1.130 并保留本地补丁
**类型**：上游同步 / rebase / 冲突处理

**背景**：
- 官方 `upstream/main` 从 `18790386` 推进到 `63b0631a`，最新 tag 为 `v0.1.130`。
- 官方更新包含：OpenAI/Codex UA 与 Responses 路由修复、OpenAI 账号 cooldown 调度、Chat Completions 测试路径、风险控制按模型生效、邮箱白名单通配符、邮件模板/通知、渠道监控 API 模式、Bedrock Claude Code 兼容、用户用量按平台/日明细、OpenAI Images `n` 参数与图片错误透传、反代真实 IP/ACL、依赖安全修复等。
- 本地 `main` 的 69 个魔改提交需要继续 replay 到官方主线。

**冲突文件与解决策略**：
- OpenAI Images / web2api / 图片计费：保留本地 free OAuth 非流式文生图默认走 `web2api`；采用 upstream 新的统一图片计费 helper 入口，但恢复本地语义：只有官方 `1024x1024` 算 `1K`，自定义/未知有效尺寸最低 `2K`，超过 `2560*1440` 像素或超宽/超高边界按 `4K`，非法/双边超约束回退 `2K`。
- OpenAI TTFT trace：保留本地 `openai.ttft_trace` 埋点；合并 upstream 在 account slot 释放上的 defer 语义，避免重复释放；保留 stream 首 SSE、首 chat chunk、forward_ms 等 trace 字段。
- OpenAI OAuth legacy `/responses`：确认继续保留 upstream detached upstream context 语义，避免客户端断开影响上游收尾/计费。
- Account scheduled test：同时保留 upstream APIKey 不支持 Responses 时的 Chat Completions 测试路径，以及本地 OAuth 定时轻量探测 `wham/usage` 语义。
- `setting_service.go`：同时保留 upstream OpenAI Codex UA 设置缓存和本地 Available Models runtime 开关。
- Kiro 相关：保留 Kiro 401 临时冷却、OpenAI 格式端点兼容、白名单+映射同时生效、credits 用量记录与展示；合并 upstream 用量表图片尺寸字段和本地 `kiro_credits` 字段。

**本地补丁影响评估**：
- `openai_images_web2api.go`、`shouldUseOpenAIImagesWeb2API`、`shouldFailoverOpenAIImagesOAuthResponse` 语义需在 Actions 后重点确认。
- `NormalizeImageBillingTierOrDefault` 现在是 OpenAI Images 与其他图片路径共用入口；后续 upstream 若继续改图片尺寸分级，要优先保护本地 1K/2K/4K 分级规则。
- `openai_first_token_trace.go` 与 handler/service trace 埋点仍为本地排障能力；后续 OpenAI gateway 冲突需继续防止丢失。
- Kiro credits 迁移 `backend/migrations/136_add_usage_log_kiro_credits.sql` 与 usage log 50 列插入/扫描顺序需要由 CI/Actions 验证。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=63b0631a` 已成为当前 `main` 祖先。
- 已执行轻量检查：`gofmt` 处理手工合并过的 Go 文件；`git diff --check` 通过；backend/frontend 源码未发现真实冲突标记。
- 未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或 `systemctl restart`。
- 待 GitHub Actions 验证：前端 embed 构建、`go test ./...`、后端 Linux 二进制构建、远程部署与健康检查。

---

### 2026-06-07：Rebase 到 upstream v0.1.133 (aa69e394)
**类型**：upstream 跟进

**背景**：
- 上游从 v0.1.130 (f7ac5e59) 推进到 v0.1.133 (aa69e394)，约 60 个 first-parent 提交
- 主要变化：Codex Responses ↔ Chat Completions 桥接重构、WS Codex 生图桥接修复、OpenAI OOM 处理、failover 请求体重映射、WS usage dedup、OAuth refresh enrichment (#2881)、添加账号时同步上游模型、用量窗口/tooltip 修复、Claude Code count_tokens 修复、admin usage 优化、platform quota 连接优化、Gemini 消息工具排序修复、账号配额阈值自动暂停、定价元数据更新
- 上游还做了大量 gateway 重构：introduce request body refs、remove parsed request object graphs、introduce OpenAI request view、defer request map decoding、snapshot usage worker inputs

**冲突解决摘要**：
- `gateway.go` 路由：保留本地 embeddings 路由 + 采纳上游 `/images/capability` 路由
- `openai_images.go`：采纳上游 `RequiredCapability` 检查，保留本地 `requestModel` 变量
- `openai_account_scheduler.go`：保留本地 native→basic 回退逻辑（free OAuth web2api 所需）
- `openai_images_test.go`：保留双方测试（error body read limit + capability unsupported params）
- `openai_chat_completions.go` / `openai_gateway_handler.go`：合并上游 `QuotaPlatform` 签名 + 本地 TTFT trace 计时
- `openai_gateway_service.go`：只保留 TTFT trace timing，去掉已被上游重构废弃的 body re-serialize 块
- `setting_service.go`：保留双方（本地 Codex plugin 缓存 + 上游 Available Models runtime）
- `CreateAccountModal.vue`：保留 probe-models button + 本地 `:sync-credentials` prop
- `EditAccountModal.vue`：保留 pool mode retry status codes 解析 + probingModels ref
- `ratelimit_service.go`：保留上游详细注释 + handleAuthError/break + 本地 Kiro 类型判断
- `openai_oauth_service.go` / `wire.go`：保留 `resolveChatGPTSubscriptionAccountID` + `enrichTokenInfoFromWhamUsage` + `ProvideOpenAIOAuthService`

**跳过的本地补丁**：
- `fix(gateway): retry once on upstream empty stream for Responses/CC paths` — 上游对 gateway forward 做了 request body refs 重构，旧的 `attemptOnce` 闭包实现与新代码结构不兼容。需要在新上游代码结构上重新实现。

**待办**：
- [ ] 在新上游代码结构上重新实现 empty stream retry（检测空流→同账号重试一次→对客户端透明）
- [ ] 待 GitHub Actions 验证：前端 embed 构建、`go test ./...`、后端 Linux 二进制构建、远程部署与健康检查

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=aa69e394` 已成为当前 `main` 祖先
- 本地 83 个补丁 commit 在 upstream/main 之上
- 源码无残留冲突标记
- 未在服务器本机执行构建/测试/重启
- 待 GitHub Actions 验证

---

### 2026-06-07：Rebase 到 upstream v0.1.134 (f868f7cb)
**类型**：upstream 跟进 / rebase / 源码级冲突修复

**背景**：
- 上游从 `v0.1.133` (`aa69e394`) 推进到 `v0.1.134` (`f868f7cb`)，first-parent 约 43 个提交。
- 主要变化包括：Go patch version bump 到 `1.26.4`、Responses/Chat Completions stream lifecycle 修复、OpenAI image upstream error passthrough、OpenAI image ratelimit cooldown failover、OpenAI Messages terminal event failover、DeepSeek/CC Responses bridge、sticky account / scheduler snapshot sync、usage cache token split、usage error requests、proxy quality pass、DB pool/leader lock/Postgres DSN 修复、Redis replicate commands 兼容、CWE stored XSS/key oracle 修复等。
- 本地需要在新上游基础上继续保留：free OAuth 生图 web2api、图片尺寸计费分级、OAuth legacy /responses detached upstream context、TTFT trace、Kiro/Antigravity/available models/usage credits、empty stream retry 与 GitHub Actions 部署流程。

**冲突解决摘要**：
- `backend/internal/payment/provider/easypay.go`：合并上游 query 响应解析增强与本地 ezfpy findorder/code_url 兼容，保留 fallback 查询与 metadata pid。
- `openai_chat_completions.go` / `openai_gateway_handler.go`：保留上游严格 `stream` 字段类型校验，并补回本地 `MaybeStartOpenAITTFTTrace`。
- `openai_gateway_chat_completions.go` / `openai_gateway_service.go`：合并上游 stream failover/terminal event 语义与本地 TTFT trace 标记，保留空流/failed event failover 与模型替换、图片输出归一化。
- `frontend/src/stores/app.ts` / `frontend/src/types/index.ts`：同时保留上游 `service_quota_enabled` 与本地 `available_models_enabled` public setting 字段。
- `UsageTable.vue` / `UsageView.vue`：合并上游图片/Token 计费 tooltip 与本地 Kiro credits 展示、CSV 导出、空值安全。
- `backend/cmd/server/wire_gen.go`：解决 token refresh 补丁与当前 OpenAI OAuth provider 构造冲突，保留单一 `ProvideOpenAIOAuthService(..., privacyClientFactory)`。
- `backend/internal/service/wire.go`：rebase 后补正 provider set，使用 `ProvideOpenAIOAuthService` 替代直接 `NewOpenAIOAuthService`，避免未来重新生成 wire 时丢失 privacy factory 注入。

**关键本地补丁复核**：
- OpenAI free OAuth 生图 web2api 路由仍在：`shouldUseOpenAIImagesWeb2API(account, parsed)` 仍接入 OAuth images 分支，`plan_type=free` 与 `openai_images_transport` 覆盖项保留。
- 图片尺寸计费分级仍在：`normalizeOpenAIImageSizeTier` / `NormalizeImageBillingTierOrDefault` 与相关 size tier 测试仍存在。
- OAuth legacy `/responses` detached upstream context 仍在：OAuth 账号路径保留 `detachUpstreamContext(ctx)`，防止客户端 cancel 影响上游计费语义。
- Empty stream retry 已保留在新结构：`gateway_forward_as_responses.go` 与 `gateway_forward_as_chat_completions.go` 的 buffered path 继续在空流时同账号重试一次。
- 文生图适配代码未被本次冲突直接破坏；上游新增 image error passthrough / ratelimit cooldown failover 与本地 web2api 路由并存。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=f868f7cb` 已成为当前 `main` 祖先。
- 已执行 `git diff --check` 通过。
- 本地定向 Go 测试尝试未作为验证依据：上游 `go.mod` 已 bump 到 `go 1.26.4`，当前服务器未缓存对应 toolchain，`go test` 下载/编译多次超时；按 playbook 交由 GitHub Actions 完成全量验证。
- GitHub Actions 首轮/二轮发现并修复 rebase 语义错位：EasyPay 查询状态优先级、billing token breakdown 测试 helper。
- GitHub Actions 第三轮验证已通过：`CI` success（frontend、unit tests、integration tests、golangci-lint）、`Build sub2api modded` success（frontend embed、`go test ./...`、Linux amd64 二进制构建、artifact 上传）、`Security Scan` success。
- 未在服务器本机执行前端构建、后端全量测试、后端构建或手动重启。
- 部署：`workflow_dispatch deploy=true` 因当前 GitHub token 权限不足返回 HTTP 403；改用 `[deploy]` 提交触发 build workflow 的受控部署路径。
- GitHub Actions deploy run `27084212652` 已成功：`Detect changed areas`、`Build embedded Linux binary`、`Deploy built binary to server` 全部 success；artifact `sub2api-linux-amd64-3252167f3af8066a12624c3a4da1d5aa5083339f` 上传成功，远端安装后 `systemctl is-active sub2api-modded.service` 返回 `active`，宿主机 health 与 `npm-app` 回源 health 均通过 workflow 判定。

---

### 2026-06-15：Rebase 到 upstream v0.1.136 (e34ad2b1)
**类型**：upstream 跟进 / rebase / 源码级冲突修复

**背景**：
- 上游从 `v0.1.134` (`f868f7cb`) 推进到 `v0.1.136` (`e34ad2b1`)，first-parent 24 个提交。
- 主要变化包括：`v0.1.135`/`v0.1.136` 版本同步、admin compliance acknowledgement gate、账号分组调度索引、OpenAI body replacement 预计算修复、idempotency UTF-8 截断、gateway upstream error double-write 修复、debug log loop 优化、Bedrock beta token/error passthrough 修复、Claude Fable 5、admin users 按 API key 分组过滤、非流式响应 Content-Type 修复、5h ResetsAt 同步、代理有效期与失败回退、exclusive group access/sticky group 校验、OpenAI 跨组 previous_response_id 保护、prompt cache key 传递等。
- 本地需要继续保留：OpenAI free OAuth 生图 web2api、图片尺寸计费分级、OAuth legacy `/responses` detached upstream context、empty stream retry、TTFT trace、Kiro credits、available models、GitHub Actions 构建与受控部署流程。

**冲突解决摘要**：
- `frontend/src/api/admin/accounts.ts`：本地 `probeModels` 导出与上游 `revertProxyFallback` 导出在 `accountsAPI` 对象末尾冲突；合并策略为同时保留两者，避免丢失本地模型探测入口或上游代理回退入口。
- 其余提交自动重放；未发现未解决冲突文件。

**关键本地补丁复核**：
- OpenAI free OAuth 生图 web2api 仍在：`shouldUseOpenAIImagesWeb2API(account, parsed)` 继续接入 OAuth images 分支；`plan_type=free` 默认走 web2api，`openai_images_transport=web2api/responses` 覆盖项仍生效；API key、team/plus/pro 与流式/高级参数请求继续走原链路。
- web2api failover 仍在：`shouldFailoverOpenAIImagesOAuthResponse` 继续识别 `Tool choice 'image_generation' not found in 'tools' parameter.` 类错误并触发 failover。
- 图片尺寸计费分级仍在：`ClassifyImageBillingTier` / `NormalizeImageBillingTierOrDefault` 继续保持本地语义，仅 `1024x1024` 为 `1K`，自定义有效尺寸最低 `2K`，超过 `2560*1440` 像素为 `4K`，非法尺寸回退 `2K` 且不阻断 passthrough。
- OAuth legacy `/responses` detached upstream context 仍在：OAuth 上游请求继续使用 `detachUpstreamContext(ctx)`；TTFT `build_upstream_ms` 埋点仍围绕构建上游请求设置。
- Empty stream retry 仍在：`gateway_forward_as_responses.go` 与 `gateway_forward_as_chat_completions.go` 的 buffered path 仍会在空流时同账号重试一次，streaming client path 不重试。
- Kiro / usage / available models / TTFT trace 仍在：`AccountTypeKiro`、`credits_per_dollar`、`usage_logs.kiro_credits` 迁移与 repository insert/scan、usage DTO/前端 Kiro credits 展示与 CSV 导出、available models 页面/侧栏/public flag、`openai.ttft_trace` 与 `first_token_ms` 链路均静态复核存在。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=e34ad2b1` 已成为当前 `main` 祖先。
- 已执行轻量检查：`git diff --check` 通过；backend/frontend/docs 源码未发现真实冲突标记；`frontend/src/api/admin/accounts.ts` 已确认同时导出 `revertProxyFallback` 与 `probeModels`。
- 未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或手动 `systemctl restart`；生产部署通过 GitHub Actions `[deploy]` 提交触发完成。
- GitHub Actions 已通过：`Security Scan` run `27524175751` success（backend-security / frontend-security）；`CI` run `27524175740` success（frontend / test / golangci-lint）；`Build sub2api modded` run `27524175765` success（Detect changed areas / Build embedded Linux binary / Deploy built binary to server）。
- Build workflow 已执行 `pnpm --dir frontend install --frozen-lockfile`、`pnpm --dir frontend run build`（embed 前端产物 `backend/internal/web/dist/index.html` 验证通过）、`go test ./...`、`go build -tags embed -trimpath -ldflags "-s -w"`，并上传 artifact `sub2api-linux-amd64-a625edd3fc6fa75ce567baaddf8b386ae84c8b83`（artifact ID `7629231569`，size `27923229` bytes，zip digest `sha256:fad104a9a4ad7d4db7f03f0a5d9a8989be4ca03843caa5117f291cbc73ce3a8b`）。
- Deploy job 下载该 artifact 后安装到远端并重启 `sub2api-modded.service`；日志显示服务状态 `active`。宿主机 `http://172.19.0.1:18081/health` 与 `npm-app` 容器回源 health 均在 workflow 脚本中作为硬性条件通过，否则 job 会回滚并失败；本次 deploy job success，可判定远端健康检查通过。

---

### 2026-06-16：Rebase 到 upstream v0.1.137 (4a5665da)
**类型**：upstream 跟进 / rebase / 源码级冲突修复

**背景**：
- 上游从 `v0.1.136` (`e34ad2b1`) 推进到 `v0.1.137` (`4a5665da`)，本次 diff 涉及 176 个文件、约 11000 行新增。
- 主要变化包括：国产 LLM 兜底定价（GLM / Kimi / MiniMax、DeepSeek V4 Pro/Flash、kimi-for-coding、doubao-embedding-vision 图文差别）、thinking-protocol 协议感知的 thinking-block 过滤、国产模型 `thinking.type=enabled` 自动填充 `reasoning_effort` 默认值、DeepSeek `reasoning_effort` `max`→`xhigh` 归一化、OpenAI 账号配额查询/重置（`openai_quota_service` + 前端 `OpenAIQuotaResetCell`）、`cyber_policy` 硬阻断全链路透传/审计/计费、`cyber_session_block` 开关、渠道监控检测间隔随机抖动、scheduler outbox dedup_key 去重与清理、token refresh 重试退避、上游 zstd 响应体解压、non-JSON 2xx failover、账号列表展示 account id、Claude OAuth system prompt blocks 配置、OpenAI `/responses` 能力探测增加工具调用校验、Anthropic 429 窗口冷却保留、antigravity system role 合并、IP ACL 拒绝消息含 client ip、`form-data` 依赖 bump 等。
- 本地需要继续保留：OpenAI free OAuth 生图 web2api、图片尺寸计费分级、OAuth legacy `/responses` detached upstream context、empty stream retry、TTFT trace、Kiro 账号类型/credits 计费、Kiro probe-models + account_id 保存凭据探测、available models、GitHub Actions 构建与受控部署流程。

**冲突解决摘要**（本次仅 3 个文件产生文本冲突，其余 98 个提交自动重放）：
- `backend/internal/server/api_contract_test.go`：上游新增 `cyber_session_block_enabled` / `cyber_session_block_ttl_seconds` 字段与本地 `available_models_enabled` 字段在公开设置契约 JSON 中相邻冲突；该断言使用 `require.JSONEq`（字段集合比较，顺序无关），合并策略为三字段全部保留，与 `settings_view.go` 中同一结构体的实际序列化字段集合一致。
- `frontend/src/api/admin/accounts.ts`：`accountsAPI` 导出对象末尾，上游新增 `queryOpenAIQuota` / `resetOpenAIQuota` 与本地 `probeModels` 冲突；合并策略为三者同时保留，函数定义本身（probeModels:631、queryOpenAIQuota:783、resetOpenAIQuota:791）由自动合并保留。
- `backend/internal/service/gateway_forward_as_chat_completions.go`：上游 `a05d9e87`（国产模型 thinking-enabled 填充默认 `reasoning_effort`）在原单一执行路径插入 `extractCCReasoningEffortFromBody` + `ApplyThinkingEnabledFallback`，与本地 `480d9142`（empty stream retry 把 buffered path 包成重试循环、并将路径拆为 streaming/buffered）结构冲突。合并策略：将 `ApplyThinkingEnabledFallback(reasoningEffort, body, mappedModel)` 上移到两条路径共享的 `reasoningEffort` 声明处（第 134/138 行），使 streaming 与 buffered 路径都受益于国产模型默认 effort 补充；冲突区只保留本地 buffered 重试循环，去掉上游重复的 `reasoningEffort` 声明。对应的 `gateway_forward_as_responses.go` 由自动合并正确保留了上游 `ApplyThinkingEnabledFallback`（第 83 行）与本地 empty stream retry（第 172 行）共存。

**关键本地补丁复核**（rebase 后只读源码自检，7 项全部存在且语义正确）：
- OpenAI free OAuth 生图 web2api 仍在：`shouldUseOpenAIImagesWeb2API`（openai_images_web2api.go:38）transport 覆盖优先、回退 `isOpenAIFreePlan`；`shouldFailoverOpenAIImagesOAuthResponse`（openai_images_responses.go:1327）仍按 400 + `tool choice`/`image_generation`/`not found`/`tools` 子串组合识别并 failover。
- 图片尺寸计费分级仍在：`ClassifyImageBillingTier` / `NormalizeImageBillingTierOrDefault`（image_billing_size.go）保持本地语义——仅 `1024x1024` 为 `1K`，官方白名单 2K/4K，自定义有效尺寸最低 `2K`，超过 `2560*1440` 像素为 `4K`，宽屏超长边（longSide≥3840 且 shortSide≤1024）按 oversize 归 `4K`，非法尺寸回退 `2K` 且不阻断 passthrough。（注：原 patch log 提及的 `parseOpenAIImageSizeDimensions` 标识符已是历史名，等价实现为 `parseImageBillingDimensions`，功能完整。）
- OAuth legacy `/responses` detached upstream context 仍在：`openai_gateway_service.go` OAuth 分支继续使用 `detachUpstreamContext(ctx)`（:2978）；`openai_oauth_passthrough_test.go` 的 `TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 仍在。
- Empty stream retry 仍在：`gateway_forward_empty_stream.go`（`maxEmptyStreamRetries`、`isEmptyStreamResult`）被 responses/CC 两路 buffered path 使用，streaming client path 不重试。
- Kiro probe-models + account_id 修复仍在：`ProbeModelsRequest.APIKey` 已取消 `binding:"required"` 并新增 `AccountID`；api_key 为空时按 account_id 读 `account.GetCredential("api_key")`；安全约束：使用保存 key 时 Kiro 账号无保存 base_url 直接 400、不回退默认 Anthropic URL，请求 base_url 与账号 base_url 不一致也 400；成功响应只返回 `{models,count}` 不回传 key；测试 `account_handler_available_models_test.go` 覆盖 provided key / account 凭据回退 / 跨 base_url 拒绝 / Kiro 无 base_url 拒绝 / 缺 key 400，并 `NotContains` 校验不泄露 key。
- Kiro 账号类型/计费仍在：`AccountTypeKiro`（domain/constants.go:35）、credits-based billing、前端 `EditAccountModal.vue` Kiro 探测传 `account_id`、`types/index.ts` AccountType union 含 `'kiro'`。
- available models 页面/侧栏/public flag 仍在（契约测试已含 `available_models_enabled`）。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=4a5665da`（v0.1.137）已成为当前 `main` 祖先，`backend/cmd/server/VERSION=0.1.137`。
- 已执行只读自检：全仓 tracked 文件无整行冲突标记（`<<<<<<<`/`>>>>>>>` 均无命中；`=======` 唯一命中为 antigravity 提示词模板字符串字面量，非冲突标记）；上述 3 个冲突文件已确认无残留标记；所有关键本地补丁 commit 在 rebase 后历史中完整保留。
- 已创建备份分支 `backup/pre-rebase-v0.1.137-20260616` 指向 rebase 前的 `main`。
- 未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或手动 `systemctl restart`。
- **GitHub Actions 验证（commit `9303c092`，无 `[deploy]`，仅验证）**：
  - `Security Scan` run `27659367368` success（form-data advisory 由上游 bump 到 >=4.0.6 + 本地 audit 例外双重消除）。
  - `CI` run `27659367398` success（frontend / test / golangci-lint，`go test ./...` 通过，证明 rebase 后合并语义正确）。
  - `Build sub2api modded` run `27659367353` success：`Detect changed areas` success、`Build embedded Linux binary` success（embed 前端构建 + `go build -tags embed`，artifact `sub2api-linux-amd64-9303c0922fd801380951f5ef825e0dd59efcd021`，id `7683902110`，size `28010500` bytes）、`Deploy built binary to server` skipped（未带 `[deploy]`，生产未变更）。
- **部署触发**：随后以带 `[deploy]` 的提交推送，由 Build workflow 的 deploy job 下载 artifact、安装到远端并重启 `sub2api-modded.service`，宿主机 `http://172.19.0.1:18081/health` 与 `npm-app` 容器回源 health 作为硬性条件校验，失败则自动回滚。

---

### 2026-06-18：管理员账号清理页面
**类型**：功能 / 管理员工具 / 本地魔改

**背景**：
- 需要管理员在 Sub2API 左侧平级菜单进入“账号清理”页面。
- 管理员可指定源分组，并自行选择需要清理的账号状态。
- 清理动作支持删除账号，或将账号移动到指定目标分组；移动时按本地需求覆盖账号全部原分组，仅保留目标分组。

**影响文件**：
- 新增后端隔离文件：
  - `backend/internal/service/account_cleanup.go`
  - `backend/internal/handler/admin/account_cleanup_handler.go`
  - `backend/internal/server/routes/account_cleanup.go`
- 最小后端接入：
  - `backend/internal/server/routes/admin.go`
- 新增前端隔离文件：
  - `frontend/src/api/admin/accountCleanup.ts`
  - `frontend/src/views/admin/AccountCleanupView.vue`
  - `frontend/src/i18n/locales/modded/zh.ts`
  - `frontend/src/i18n/locales/modded/en.ts`
- 最小前端接入：
  - `frontend/src/api/admin/index.ts`
  - `frontend/src/router/index.ts`
  - `frontend/src/components/layout/AppSidebar.vue`
  - `frontend/src/i18n/index.ts`

**改动摘要**：
- 新增 `/api/v1/admin/accounts/cleanup/preview` 和 `/api/v1/admin/accounts/cleanup`。
- 预览接口按源分组、账号状态、平台、类型、搜索条件匹配账号，并返回分页列表与状态/平台统计。
- 执行接口支持 `delete` 与 `move`；删除要求 `confirm_text=DELETE`；移动使用 `BindGroups(accountID, []targetGroupID)` 覆盖原有全部分组。
- 后端没有扩展 `AdminService` 主接口，而是新增窄接口 `AccountCleanupService` 并由 handler 类型断言调用，避免大量测试 stub 跟随修改。
- 前端新增管理员平级菜单“账号清理”和独立页面；页面强制先预览，再确认执行。
- 本地新增 i18n overlay，避免直接修改巨大 upstream locale 文件。

**与官方差异原因**：
- 官方未提供管理员按分组与状态批量清理上游账号的工作流。
- 当前本地运营需要快速隔离或删除不可用账号，并明确允许移动时覆盖账号原分组。

**rebase 风险点**：
- 主要逻辑集中在新增文件，后续 rebase 通常不应与 upstream 冲突。
- 需要保留 `routes/admin.go` 中 `registerAccountCleanupRoutes(accounts, h)` 这一行本地插桩。
- 需要保留 `AppSidebar.vue` 的 `/admin/account-cleanup` 平级菜单项。
- 需要保留 `router/index.ts` 的 `AdminAccountCleanup` route block。
- 需要保留 `frontend/src/i18n/index.ts` 对 `locales/modded/*` overlay 的加载合并逻辑；后续本地文案优先放 overlay，避免反复改 `zh.ts` / `en.ts`。

**验证结果**：
- GitHub Actions 验证提交：`5520e6d7 feat(admin): add account cleanup page`。
- Security Scan run `27745348424` success：`frontend-security`、`backend-security` 均通过。
- CI run `27745348427` success：`frontend`、`test`、`golangci-lint` 均通过。
- Build run `27745348431` success：`Build embedded Linux binary` 通过，`Deploy built binary to server` 因提交未带 `[deploy]` 被跳过。
- 交互会话中误触发的本地 Go 定向测试/编译已停止或超时，无有效验证结果，不作为本补丁验收依据。
- 生产可见性需要后续带 `[deploy]` 的 GitHub Actions 部署提交完成远端部署与健康检查。

---

### 2026-06-23：Rebase 到 upstream v0.1.138 (85a3b122)
**类型**：upstream 跟进 / rebase / 源码级复核

**背景**：
- 上游从 `v0.1.137` (`4a5665da`) 推进到 `upstream/main=85a3b122`，官方 tag `v0.1.138` 位于 `69366878`，head 还包含 VERSION 同步与 sponsors 更新。
- 本次上游更新重点包括：图片生成 `response.incomplete` 软失败识别与 failover、Gemini tool schema 清理、Vertex Anthropic beta 过滤、OpenAI chat-only API key upstream endpoint 日志、Claude Code 新 CLI billing block 识别、GLM reasoning effort 映射、auto mode Claude Code IDE entrypoint 识别、usage cache token tooltip、邮箱绑定后缀白名单、订阅邀请返利、promo 过期时间清空、prefer soonest reset 调度选项、Docker SELinux bind mount label、Node 24/pnpm workflow 调整等。
- 本地需要继续保留：OpenAI free OAuth 生图 web2api、图片尺寸计费分级、OAuth legacy `/responses` detached upstream context、empty stream retry、TTFT trace、Kiro 账号类型/credits 计费、Kiro probe-models + account_id 保存凭据探测、available models、管理员账号清理页面、GitHub Actions embed 构建与受控部署流程。

**rebase 结果**：
- 已 fetch upstream，并将本地 `main` rebase 到 `upstream/main=85a3b122`；本轮 108 个本地提交自动重放，无文本冲突。
- 已创建 rebase 前备份分支：`backup/main-before-upstream-0.1.138-20260622-235646`。
- 上游删除/调整的官方 workflow 与文档文件没有覆盖本地部署工作流；`.github/workflows/build.yml` 仍保留 `workflow_dispatch deploy` 与 push commit message `[deploy]` 触发部署规则。
- `backend/cmd/server/VERSION` 已随上游为 `0.1.138`。

**关键本地补丁复核**：
- OpenAI free OAuth 生图 web2api 仍在：`openai_images_web2api.go`、`shouldUseOpenAIImagesWeb2API(...)`、`openai_images_transport` override、free plan 非流式 generation 路由与相关测试均存在。
- 上游新增的图片 `response.incomplete` 识别已与本地 web2api/Responses failover 共存：`openai_images_responses.go` 中 `response.incomplete`、`summarizeOpenAIImagesNoOutputBody` 和 `openai_images_incomplete_test.go` 均存在。
- 图片尺寸计费分级仍在：`normalizeOpenAIImageSizeTier` / `NormalizeImageBillingTierOrDefault` 与 `TestResolveOpenAIResponsesImageBillingConfigSupportsOfficialAndCustomSizes` 等测试仍存在。
- OAuth legacy `/responses` detached upstream context 仍在：OAuth 分支继续使用 `detachUpstreamContext(ctx)`，`TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 仍存在。
- 管理员账号清理页面仍在：后端 `account_cleanup` handler/service/routes、`registerAccountCleanupRoutes(accounts, h)`、前端 `/admin/account-cleanup` route、左侧平级菜单与 `locales/modded/*` i18n overlay 均存在。
- Kiro probe-models、available models public flag、Kiro 账号类型/credits 计费等长期本地补丁仍可在源码中定位。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=85a3b122` 已成为当前 `main` 祖先。
- 已执行轻量源码检查：全仓 tracked 文件无整行冲突标记；`git diff --check` 通过。
- 未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或手动 `systemctl restart`。
- **GitHub Actions 验证（commit `fc159b20`，无 `[deploy]`，仅验证）**：
  - `Security Scan` run `28002083800` success：`frontend-security`、`backend-security` 均通过。
  - `CI` run `28002083804` success：`frontend`、`test`、`golangci-lint` 均通过。
  - `Build sub2api modded` run `28002083802` success：`Detect changed areas` 与 `Build embedded Linux binary` 均通过，`Deploy built binary to server` 因提交未带 `[deploy]` 被跳过。
  - Build artifact：`sub2api-linux-amd64-fc159b20895924228f2647cfd84dcb4dfccf5739`，artifact id `7811501249`，size `28038729` bytes，digest `sha256:0878c11416e6fac1663a6d69a02aa21327a44529158e87664fee93eeb7b6b961`。
- **部署提交（commit `2df198f8`，带 `[deploy]`）**：
  - `Security Scan` run `28002455916` success：`backend-security`、`frontend-security` 均通过。
  - `CI` run `28002455988` success：`frontend`、`test`、`golangci-lint` 均通过。
  - `Build sub2api modded` run `28002455935` success：`Detect changed areas`、`Build embedded Linux binary`、`Deploy built binary to server` 全部通过。
  - Deploy artifact：`sub2api-linux-amd64-2df198f809193d9f1022b1635efdffca000e09af`，artifact id `7811560486`，size `28038732` bytes，digest `sha256:1eb5fc672cb1d6b0e0cc254b1f3df7d840a0016b7158abae9db1c517b3430cd6`。
  - Deploy job `82877807728` 的 `Install, restart and verify` step success；按 workflow 硬性校验，远端二进制已安装并重启 `sub2api-modded.service`，宿主机 `/health` 与 `npm-app` 容器回源 health 均通过，否则该 job 会失败并回滚。

---

### 2026-06-28：Rebase 到 upstream v0.1.139 (c99112a9)
**类型**：upstream 跟进 / rebase / 源码级冲突修复

**背景**：
- 上游从 `v0.1.138` 基线（本地上一轮 rebase 记录的 `upstream/main=85a3b122`）推进到 `upstream/main=c99112a9`，官方 tag `v0.1.139` 位于 `9a0fbcc8`，后续还包含 `VERSION=0.1.139` 同步和多项修复合并。
- 本次上游更新范围较大，涉及 274 个文件，重点包括：Grok OAuth/订阅/配额探测与前端管理能力、OpenAI Codex PAT auth、codex_cli_only 检测加固与 engine fingerprint 信号、OpenAI quota headroom 调度权重、Codex image bridge `tool_choice=auto` 与 Spark 剥离 `image_generation`、OpenAI text-only `/v1/responses` 避免误记图片计费、OpenAI chat transport error failover、refresh_token_invalidated 非重试、passthrough function call args 去重、Responses/Anthropic custom tool schema 规范化、API key 列设置与 unlimited quota 修复、ops system logs API key 过滤、订阅/支付币种与汇率修复、余额预扣防透支、admin usage cache token breakdown、前端 API base 直连修复、source compile docs 与 sponsors 更新等。
- 本地需要继续保留：OpenAI free OAuth 生图 web2api、图片尺寸计费分级、OAuth legacy `/responses` detached upstream context、empty stream retry、TTFT trace、Kiro 账号类型/credits/probe-models、available models、管理员账号清理页面、OpenAI OAuth refresh 不使用 WHAM plan 覆盖、GitHub Actions embed 构建与受控部署流程。

**rebase 结果**：
- 已创建 rebase 前备份分支：`backup/main-before-upstream-0.1.139-20260628-221543`。
- 已将本地 `main` rebase 到 `upstream/main=c99112a9`；`backend/cmd/server/VERSION` 已随上游为 `0.1.139`。
- 文本冲突已手工解决：
  - `frontend/src/types/index.ts`：合并上游 `grok` account platform 与本地 `kiro` account type，最终同时保留 `AccountPlatform = ... | 'grok'` 与 `AccountType = ... | 'kiro'`。
  - `backend/internal/pkg/apicompat/responses_to_anthropic_request.go`：合并上游/本地 Responses→Anthropic tool 转换；保留 `custom` tool schema 规范化、`web_search` 转 Anthropic native `web_search_20250305`，继续跳过 file_search/code_interpreter 等无等价工具。
  - `frontend/src/components/admin/usage/UsageTable.vue`：合并上游 image billing tooltip 与本地 Kiro credits tooltip，使用 `getDisplayBillingMode(...)` 避免 image/credits/token 展示互相覆盖。
  - `backend/internal/service/openai_oauth_service_refresh_test.go`、`backend/internal/service/openai_oauth_service.go`、`backend/internal/service/ratelimit_service.go`、`backend/internal/service/wire.go` 等：保留本地“撤销 WHAM plan 覆盖 OpenAI OAuth refresh”语义，同时保留上游 Grok provider wiring；`openai_wham_usage.go` 按本地既有最终语义继续删除。
  - 历史 patch-log 提交触发的 `wire.go` 上下文冲突：保留 `ProvideOpenAIOAuthService` 与上游新增 `NewGrokOAuthService` / Grok token/quota provider wiring。

**关键本地补丁复核**：
- OpenAI free OAuth 生图 web2api 仍在：`shouldUseOpenAIImagesWeb2API(account, parsed)`、`openai_images_transport` override、free plan 非流式 generation 路由、Responses `image_generation` tool 不可用 failover 及相关测试均可定位。
- 图片尺寸计费分级仍在：`normalizeOpenAIImageSizeTier` / `parseOpenAIImageSizeDimensions` / `resolveOpenAIResponsesImageBillingConfig*` 与 `TestResolveOpenAIResponsesImageBillingConfigSupportsOfficialAndCustomSizes`、`TestOpenAIGatewayServiceParseOpenAIImagesRequest_NormalizesOfficialAndCustomSizes`、`TestOpenAIGatewayServiceParseOpenAIImagesRequest_UnknownSizesDoNotBlockPassthrough` 均存在。
- OAuth legacy `/responses` detached upstream context 仍在：OAuth legacy `/responses` 分支继续使用 `detachUpstreamContext(ctx)`，`TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 仍存在，TTFT `build_upstream_ms` 埋点仍在 upstream request 构造周围。
- Empty stream retry、TTFT trace、Kiro 账号类型/credits/probe-models、available models 与管理员账号清理页面均在 rebase 后保留。
- 本地 OpenAI OAuth refresh 不再用 WHAM usage 覆盖 `plan_type` 的语义保留：`fetchOpenAIWhamUsageWithReqClient` / `enrichTokenInfoFromWhamUsage` / `persistOpenAIObservedPlanType` 在 service 代码中无命中。
- 上游新增 Grok 能力已保留：`NewGrokOAuthService`、`ProvideGrokTokenProvider`、`ProvideGrokQuotaService`、Grok gateway/前端 OAuth/配额探测相关文件均在 rebase 后存在。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=c99112a9` 已成为当前 `main` 祖先。
- 已执行轻量源码检查：`git diff --check` 通过；backend/frontend/docs 源码无整行冲突标记；关键 grep 确认上述本地补丁与上游 Grok wiring 均存在。
- 未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或手动 `systemctl restart`。
- GitHub Actions 首轮验证暴露两个 rebase 合并问题并已修复：`openai_images_capability.go` 调用 `listSchedulableAccounts` 未传平台参数；Responses→Anthropic tools 合并时误给 `web_search` server tool 添加 `input_schema` 且误跳过未知 tool 类型。修复提交分别为 `100054c6`、`bd2e7cde`。
- **GitHub Actions 验证（commit `bd2e7cde`，无 `[deploy]`，仅验证）**：
  - `Security Scan` run `28345369938` success：`backend-security` / `frontend-security` 均通过。
  - `CI` run `28345369911` success：`frontend`、`test`、`golangci-lint` 均通过，其中 unit tests 与 integration tests 均已执行。
  - `Build sub2api modded` run `28345369888` success：`Detect changed areas` 与 `Build embedded Linux binary` 通过，完成 frontend embed 构建、`go test ./...`、`go build -tags embed`、artifact 上传；`Deploy built binary to server` 因提交未带 `[deploy]` 被跳过。
  - Build artifact：`sub2api-linux-amd64-bd2e7cde74864da65c195a576f653a1b29ce29ea`，artifact id `7941622996`，size `28163233` bytes，digest `sha256:e6b0f580ce43fd0e0a0e098538fbe9d7dd62b3e480773b60ec2cb05a5342835a`。
- **部署提交（commit `5865ad22`，带 `[deploy]`）**：
  - `Security Scan` run `28345700561` success：`backend-security` / `frontend-security` 均通过。
  - `CI` run `28345700588` success：`frontend`、`test`、`golangci-lint` 均通过。
  - `Build sub2api modded` run `28345700555` success：`Detect changed areas`、`Build embedded Linux binary`、`Deploy built binary to server` 全部通过。
  - Deploy artifact：`sub2api-linux-amd64-5865ad222f49dbdf8705970f84539c2d6bb2c6cd`，artifact id `7941670423`，size `28163232` bytes，digest `sha256:16c3a2e7fa99d6886b75e36571f681d741dfac5b48d513f4fc6ba26937eb906c`。
  - Deploy job `83968727444` 的 `Install, restart and verify` step success；按 workflow 硬性校验，远端二进制已安装并重启 `sub2api-modded.service`，宿主机 `/health` 与 `npm-app` 容器回源 health 均通过，否则该 job 会失败并回滚。

---

### 2026-07-02：Rebase 到 upstream v0.1.142 (9caa3c9c)
**类型**：upstream 跟进 / rebase / 源码级冲突修复

**背景**：
- 官方 `upstream/main` 从上一轮 `v0.1.139` 基线 `c99112a9` 推进到 `9caa3c9c`，最新 tag 为 `v0.1.142`，`backend/cmd/server/VERSION` 已随上游同步为 `0.1.142`。
- 本次官方增量较大：`c99112a9..upstream/main` 共 342 个文件变化，约 21577 行新增、2815 行删除。
- 官方主要更新范围包括：OpenAI/Grok media 与 imagine alias、Grok group media generation、OpenAI Spark shadow account、OpenAI WS `http_bridge`、Codex compact/image bridge 修复、GPT-5.5/GPT-5.5 Pro/Codex 模型处理、OpenAI count_tokens bridge、Kiro/Anthropic 兼容相邻路径、usage IP geolocation、用户 usage analytics 与 admin 对齐、group peak-rate multiplier、订阅恢复/退款 pending/支付金额显示、平台 quota/Grok quota、前端管理页和 sponsors 更新等。
- 本地仍需继续保留：OpenAI free OAuth 生图 web2api、图片尺寸计费分级、OAuth legacy `/responses` detached upstream context、empty stream retry、TTFT trace、Kiro 账号类型/credits/probe-models/模型映射、available models、管理员账号清理页面、OpenAI OAuth refresh 不使用 WHAM plan 覆盖、Spark shadow 防写保护，以及 GitHub Actions embed 构建与受控部署流程。

**rebase 结果**：
- 已创建 rebase 前备份分支：`backup/main-before-upstream-0.1.142-20260702-065407`。
- 已将本地 `main` rebase 到 `upstream/main=9caa3c9c`；`git merge-base --is-ancestor upstream/main HEAD` 已通过。
- 文本冲突已手工解决，主要包括：
  - `backend/internal/repository/scheduler_cache.go`：合并上游 `plan_type` / `openai_images_transport` 与本地 `compact_model_mapping`，确保调度快照既支持 free OAuth 图片路由，又保留 compact/model mapping。
  - `backend/internal/server/routes/gateway.go`：合并上游 `/images/capability` 与本地 Grok images/videos handler，保留 OpenAI capability 路由和 Grok media 入口。
  - `backend/internal/service/billing_service.go`：合并 GPT-5.5 fast/priority 2.5x 修复与本地 GPT-5.5 Pro 兜底/长上下文计费策略。
  - `backend/internal/service/openai_gateway_chat_completions.go`：同时保留 TTFT `first_sse_line_ms` / `first_chat_chunk_ms` 埋点与上游流式非 failover 错误处理变量。
  - `backend/internal/service/openai_gateway_service.go`：保留 OAuth legacy `/responses` detached `upstreamCtx`，并保留 Spark shadow 不写 `codex_*` 全局头快照的本地保护。
  - `frontend/src/api/admin/accounts.ts`：合并 `createSparkShadow` 与 `probeModels` 导出，避免 Spark shadow 与 Kiro probe-models 互相覆盖。
  - `backend/internal/service/ratelimit_service.go`：合并 Kiro 401 临时冷却、Spark shadow 凭据 owner 401 处理、OpenAI 429 plan_type 防写 shadow、以及“不再写回 `expires_at` 以避免 refresh_token 回滚”的本地语义。
  - `frontend/src/components/admin/usage/UsageTable.vue` 与 `frontend/src/views/user/UsageView.vue`：保留上游 usage/IP geolocation/analytics 结构，同时保留 Kiro credits 展示、筛选和 CSV 导出字段；用户页继续使用本地共享 `UsageTable` 架构，避免回退到旧内联表格。
  - `backend/internal/service/openai_wham_usage.go`：按本地既有最终语义继续删除，不恢复“WHAM usage 覆盖 OAuth refresh plan_type”的临时实现；OpenAI 429 plan_type 观测仍保留并加 Spark shadow 防写保护。
  - `backend/internal/handler/admin/account_handler_available_models_test.go`：合并 Spark shadow model_mapping 可用模型测试与 Kiro saved-account probe-models 安全测试。

**关键本地补丁复核**：
- OpenAI free OAuth 生图 web2api 仍在：`shouldUseOpenAIImagesWeb2API`、`openai_images_transport` override、free plan 非流式 generation 路由、Responses `image_generation` tool 不可用 failover 与相关测试均可定位。
- 图片尺寸计费分级仍在：`normalizeOpenAIImageSizeTier` / `parseOpenAIImageSizeDimensions` / `resolveOpenAIResponsesImageBillingConfig*` 与官方/自定义尺寸测试仍存在。
- OAuth legacy `/responses` detached upstream context 仍在：OAuth 分支继续使用 `detachUpstreamContext(ctx)`，TTFT `build_upstream_ms` 仍围绕 upstream request 构造记录。
- TTFT trace 保留：`MaybeStartOpenAITTFTTrace`、HTTP trace wrapper、`first_sse_line_ms`、`first_token_ms`、`first_chat_chunk_ms` 等埋点仍可定位。
- Kiro 账号类型、credits-based billing、probe-models、saved Kiro API key 安全限制、前端创建/编辑表单字段仍保留。
- Spark shadow 本地保护保留：shadow 账号不刷新自身凭据、不导出自身凭据、不写 `codex_*` 全局快照、不写 429 `plan_type` 到 shadow credentials。
- OpenAI OAuth refresh 不使用 WHAM plan 覆盖 `plan_type` 的本地语义保留：`fetchOpenAIWhamUsageWithReqClient` / `enrichTokenInfoFromWhamUsage` / `persistOpenAIObservedPlanType` 在 service 代码中无命中。
- 上游新增能力已保留：Grok media/imagine alias、Spark shadow account、OpenAI WS `http_bridge`、count_tokens bridge、usage IP geolocation、group peak-rate multiplier、subscription recovery/refund pending 等源码路径仍存在。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=9caa3c9c` 已成为当前 `main` 祖先。
- 已执行轻量源码检查：`git diff --check` 通过；关键 grep 确认上述本地补丁与上游新增能力均可定位。
- 未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或手动 `systemctl restart`。
- GitHub Actions 验证：待提交并推送后执行；当前状态为**待 GitHub Actions 验证**。
- 部署：待 Actions 首轮验证通过后，再按受控 `[deploy]` 流程触发并记录实际结果。

---

### 2026-07-10：Rebase 到 upstream v0.1.149+28 (8b96acde9)
**类型**：upstream 跟进 / rebase / 源码级冲突修复

**背景**：
- 本次从中断的 interactive rebase 继续执行；中断点最初基于 `upstream/main=12d811bd`（`chore: sync VERSION to 0.1.149 [skip ci]`）。
- 继续期间重新 fetch 后，官方 `upstream/main` 又推进到 `8b96acde9`（`Merge pull request #3898 from Arron196/feat/gpt-5.6-cache-billing-stats`），`git describe upstream/main` 为 `v0.1.149-28-g8b96acde9`。
- 官方新增/修复范围包括：GPT-5.6 cache billing stats、WS passthrough reasoning_effort 模型候选、user breakdown request_type 解析、audit 并发恢复、locale missing keys、parallel tool calls compat、compact/max 相关修复等。
- 本地仍需继续保留：BatchImageConfig、可用模型页/入口、TTFT trace、OAuth legacy `/responses` detached upstream context、free OAuth 生图 web2api、图片尺寸计费分级、Kiro/Antigravity、Kiro credits billing、empty stream retry、管理员账号清理页、GitHub Actions embed 构建与受控部署流程。

**rebase 结果**：
- 已完成原中断 interactive rebase，并继续将本地 `main` rebase 到最新 `upstream/main=8b96acde9`；`git merge-base --is-ancestor upstream/main HEAD` 已通过。
- 本轮没有使用 `abort` / `reset --hard`；按现有 rebase 状态逐个语义解决冲突。
- 主要冲突处理策略：
  - `backend/internal/service/setting_service.go`：保留官方拆分后的 `setting_public.go` / `setting_update.go` / `setting_parse.go` / `setting_gateway_runtime.go` 结构，不恢复旧 monolith；确认 `available_models_enabled`、`GetFrontendURL`、`GetAvailableModelsRuntime`、`GetCyberSessionBlockRuntime` 等语义均已在拆分文件中存在。
  - `backend/internal/repository/usage_log_repo.go`：保留拆分后的 usage repo 结构，不恢复旧 monolith；将 `kiro_credits` 迁移到 `usage_log_repo_query.go` / `usage_log_repo_insert.go` 的 select、insert、scan、prepared args、批量 insert 与 best-effort insert 路径。
  - `frontend/src/i18n/locales/en.ts` / `zh.ts`：继续按模块化 locale 结构删除旧顶层文件；把本地新增的 Kiro credits、公告中心与充值到账 U 文案补入模块化 `dashboard.ts`、`admin/resources.ts`、`common.ts`、`misc.ts`。
  - `frontend/src/utils/billingMode.ts`、`UsageFilters.vue`、`UsageTable.vue`、`views/user/UsageView.vue`：同时保留 `video` 和 `credits` billing mode；保留 Kiro credits 展示/筛选/CSV 导出，不回退为单一模式。
  - `backend/internal/service/gateway_service.go`、`antigravity_gateway_service.go`、`ratelimit_service.go`、`EditAccountModal.vue` 等：按语义合并 Kiro/Antigravity 调度、401 临时冷却、header override reset 与 API key/base_url 初始化。
  - `backend/internal/service/upstream_models.go`：保留统一 `buildOpenAIEndpointURL(base, "/v1/models")` helper，避免恢复重复 URL 归一化逻辑。

**关键本地补丁复核**：
- OpenAI free OAuth 生图 web2api 仍在：`shouldUseOpenAIImagesWeb2API`、`openai_images_transport` override、free plan 非流式 generation 路由与 Responses `image_generation` tool 不可用 failover 保留。
- 图片尺寸计费分级仍在：官方固定尺寸与本地自定义尺寸 1K/2K/4K 分级逻辑保留；未知有效尺寸最低 2K，超阈值按 4K。
- OAuth legacy `/responses` detached upstream context 仍需由 Actions 覆盖验证；本地不主动回退为 stream-only detach。
- TTFT trace、empty stream retry、Kiro credits、available models、管理员账号清理页、GitHub Actions 受控部署 workflow 均在 rebase 后保留。
- 设置与 locale 均保持上游拆分/模块化结构，避免重复定义和旧 monolith 回灌。

**验证结果**：
- 源码级 rebase 已完成，`upstream/main=8b96acde9` 已成为当前 `main` 祖先。
- 已执行轻量源码检查：全仓无整行冲突标记；Go 冲突文件已 `gofmt`；未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build` 或手动 `systemctl restart`。
- GitHub Actions 验证：待提交并推送后执行；当前状态为**待 GitHub Actions 验证**。
- 部署：待 Actions 首轮验证通过后，再按受控 `[deploy]` workflow 发布并记录实际结果。

---

### 2026-07-10：继续 Rebase 到 upstream v0.1.149+29 (0dec1ad29)
**类型**：upstream 跟进 / rebase 收尾 / 拆分文件语义合并

**背景**：
- 在上一轮记录 `upstream/main=8b96acde9` 后，官方 `upstream/main` 继续推进 1 个提交到 `0dec1ad29`（`fix(service): 消除 isOpenAIGPT56Model 重复声明，统一到 openai_model_alias.go`）。
- 当前 `git describe upstream/main` 为 `v0.1.149-29-g0dec1ad29`，上一轮基线为 `v0.1.149-28-g8b96acde9`。
- 本地 `main` 已继续 rebase 到该 upstream head；源码层还需要收敛上一轮 Actions 暴露的“拆分文件 + 旧 monolith 回灌”类重复定义/缺失 import 问题。

**影响文件**：
- `backend/internal/service/gateway_service.go`
- `backend/internal/service/gateway_usage_billing.go`
- `backend/internal/service/gateway_upstream_request.go`（作为保留拆分实现的语义目标，未直接改动）
- `backend/internal/service/antigravity_gateway_service.go`
- `docs/magic-patch-log.md`

**改动摘要**：
- 继续采用官方拆分后的 service 文件结构：
  - beta/upstream request helper 以 `gateway_upstream_request.go` 为准。
  - usage billing helper 与 `RecordUsage*` / `recordUsageCore` 以 `gateway_usage_billing.go` 为准。
  - `gateway_service.go` 保留主 gateway 逻辑，不再回灌旧 monolith 中已拆出的重复定义。
- 清理 `gateway_service.go` 中与拆分文件重复的 beta policy / beta token helper，避免与 `gateway_upstream_request.go` 重复声明。
- 清理 `gateway_service.go` 中与拆分文件重复的 usage billing 区块，避免 `RecordUsageInput`、`recordUsageCore`、`detachUpstreamContext`、`billingDeps`、`calculateRecordUsageCost` 等重复声明。
- 补回 rebase 后旧 monolith 片段缺失的 import：
  - `gateway_service.go` 补回 `gin`、`claude`、`ctxkey`、`sjson`、`uuid`、`io`、`syscall`、`net`、`urlvalidator`、`timezone`、`usagestats` 等主 gateway 仍使用的依赖。
  - `antigravity_gateway_service.go` 补回 `gin`、`log`、`mathrand`、`os`、`strconv`、`bufio`、`atomic` 等 Antigravity/Gemini stream 与重试逻辑仍使用的依赖。
- 修复 Kiro credits 在拆分后的实际计费路径中漏保留的问题：
  - 在 `gateway_usage_billing.go` 的 `recordUsageCore` 中补回 credits-based billing 覆盖，用 `kiro_credits / credits_per_dollar` 替代 token 费用。
  - 在 `gateway_usage_billing.go` 的 usage log 构造中写入 `KiroCredits: result.Usage.KiroCredits`。

**冲突策略 / 语义选择**：
- 不接受旧 monolith 回灌；优先保留 upstream 拆分文件结构，再把本地长期补丁迁移到拆分后的实际执行路径。
- 不用 `abort` / `reset --hard`；仅做源码级语义合并。
- 不在服务器本机跑编译、测试、依赖下载或构建；所有 Go/前端验证继续交给 GitHub Actions。
- 对上游 `isOpenAIGPT56Model` 去重提交保持兼容：本地不新增同名重复声明，后续由 Actions 编译验证最终确认。

**关键本地补丁复核**：
- `BatchImageConfig` 保留：`backend/internal/config/config.go` 中 `BatchImageConfig` 与 `Config.BatchImage` 仍存在。
- 可用模型入口保留：`AvailableModelHandler.List` 调用 `GetAvailableModelsForDiscovery`，`GatewayService.GetAvailableModels` / `GetAvailableModelsForDiscovery` 仍在。
- TTFT trace 保留：`OpenAITTFTTraceConfig`、`openai.ttft_trace` 输出、`build_upstream_ms`、`http_do_ms`、`first_sse_line_ms` / `first_token_ms` 等埋点仍可定位。
- OAuth legacy `/responses` detached upstream context 保留：HTTP upstream request 构造仍使用 `detachUpstreamContext(ctx)`，`TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 仍在。
- OpenAI free OAuth 生图 web2api 保留：`shouldUseOpenAIImagesWeb2API`、`openai_images_transport` override、free plan 非流式 generation 路由和 `Tool choice 'image_generation' not found` failover 测试仍可定位。
- 图片尺寸计费分级保留：`NormalizeImageBillingTierOrDefault` / `normalizeOpenAIImageSizeTier` / `resolveOpenAIResponsesImageBillingConfig*` 仍使用本地 1K/2K/4K 分级策略。
- Kiro credits 保留：`ClaudeUsage.KiroCredits`、Kiro response/SSE 解析、usage log `kiro_credits` 查询/写入、credits-based billing 覆盖均已迁移到拆分后的实际路径。

**验证结果**：
- 源码级 rebase 收尾已完成，`upstream/main=0dec1ad29` 已成为当前 `main` 祖先；当前本地 `HEAD` 描述为 `v0.1.149-144-g74f0b27c2`（尚含未提交收尾修改）。
- 已执行轻量文本/源码检查：
  - `git diff --check` 无输出。
  - `git diff --name-only --diff-filter=U` 无输出。
  - 严格冲突标记 grep `^(<<<<<<<|=======$|>>>>>>>)` 无匹配。
  - grep 确认 usage billing 相关定义只剩 `gateway_usage_billing.go`，beta/upstream helper 只剩 `gateway_upstream_request.go`。
- 本轮未在服务器本机执行 `pnpm install`、`pnpm run build`、`go test ./...`、`go build`、`govulncheck` 或手动重启服务；此前误触发的本机 Go 轻量编译检查不作为验证依据。
- GitHub Actions 验证：待提交并推送后执行；当前状态为**待 GitHub Actions 验证**。
- 部署：待 Actions 验证通过后，再按受控 `[deploy]` workflow 发布并记录实际结果。

**补充（2026-07-10 第二轮，提交 88dc4f7af 之后）**：
- 第二轮 Actions（Security Scan / `backend-security`）暴露真正根因：上一轮只清理了 `gateway_service.go` 的少量重复块，**低估了 upstream 的拆分范围**。upstream 实际把两个 monolith 大规模拆分，旧 monolith 与拆分文件产生海量 `redeclared in this block`：
  - `antigravity_gateway_service.go`（旧 3932 行）与 `antigravity_gateway_claude.go` / `_gemini.go` / `_retry.go` / `_streaming.go` / `_upstream.go` 重复。
  - `gateway_service.go`（旧 9729 行）与 `gateway_scheduling.go` / `gateway_upstream_request.go` / `gateway_upstream_response.go` / `gateway_claude_oauth_body.go` / `gateway_forward.go` / `gateway_bedrock.go` / `gateway_count_tokens.go` / `gateway_anthropic_passthrough.go` / `gateway_usage_billing.go` 重复。
- 修复策略（机械可回溯）：
  1. 用 `git show upstream/main:<file>` 把两个 monolith **恢复到 upstream 版本**（`antigravity_gateway_service.go`→639 行、`gateway_service.go`→1289 行），一次性消除全部跨文件重复定义。
  2. 恢复前用「单体独有函数/类型」差集分析确认唯一需保留的 monolith 独有补丁：**可用模型入口**（`getAvailableModels` 缓存实现、`GetAvailableModelsForDiscovery`、`listAccountsForAvailableModels`、`availableModelMatchesDiscoveryPlatform` 及 `availableModelsQueryResult` / `availableModelsCacheEntry` 类型）。恢复后在 `gateway_service.go` 用本地增强版整体替换 upstream 简化版 `GetAvailableModels` 并补回上述类型/函数。
  3. 补回 `ClaudeUsage.KiroCredits` 字段（upstream 未吸收，`ForwardResult.Usage` / kiro / antigravity 路径均引用）。
  4. 把 Kiro credits 流式/非流式解析补丁迁到 upstream 拆分文件 `antigravity_gateway_upstream.go` 的 `extractSSEUsage` / `extractClaudeUsage`。
- 其余长期补丁经确认**已在 upstream 拆分文件或独立文件中就位**，无需从 monolith 迁移：TTFT `FirstTokenMs`（`gateway_forward.go` / `gateway_bedrock.go` / `gateway_anthropic_passthrough.go` / `gateway_usage_billing.go`，且 upstream 已带 `ForwardResult.FirstTokenMs`）、图片尺寸计费（`antigravity_gateway_gemini.go` / `_streaming.go` 带 `normalizeOpenAIImageSizeTier`）、web2api / OAuth legacy detach / BatchImageConfig（各自独立文件）。
- 静态验证（本机仅文本级，不编译）：全 service 包跨文件顶层函数零重复；两个恢复文件相对上次提交零顶层 type/const/var/func 丢失；可用模型入口依赖的 repo 方法（`ListSchedulableByGroupIDAndPlatforms` 等）与 `IsMixedSchedulingEnabled` 均存在；`gofmt` 通过；`git diff --check` 无输出。
- 验证方式：推送验证分支 `verify/rebase-0dec1ad29` 触发 CI + Security Scan（不 force-push `main`），编译级结论以 Actions 为准。

**补充（2026-07-10 第三轮，Security Scan 已转绿后处理 CI 用例失败）**：
- 验证分支第二次推送后：**Security Scan 全绿**（redeclared 根因确认消除），但 **CI 的 `test` / `golangci-lint` 仍 failure**。
- `test` 失败定位到 `ratelimit_service_401_test.go` 的两个 antigravity 子用例：`antigravity_401_sets_temp_unschedulable`、`antigravity_no_refresh_token_sets_error`。该测试文件与 upstream **零差异**（纯 upstream 用例）。
- 根因：本地 `ratelimit_service.go` 的 401 分支带有一处**过时补丁**——用 `authAccount.Platform != PlatformAntigravity` 把 antigravity 排除出通用 OAuth 401 处理，注释称「antigravity 401 由 `applyErrorPolicy` 的 temp_unschedulable_rules 自行控制」。但同函数 line 209 明确 `if statusCode != 401` 时才走 `tryTempUnschedulable`，即 **401 根本不经过该规则**。排除的结果是 antigravity 401 既不 temp-unschedulable 也不 force token refresh（upstream 的 `antigravityForceTokenRefreshExtra` 标记逻辑变成死代码），既违背 upstream 新增用例，也是功能缺陷。
- 修复：将条件改为 `authAccount.Type == AccountTypeOAuth || authAccount.Type == AccountTypeKiro`，让 antigravity 重新进入通用 OAuth 401 逻辑（对齐 upstream：temp-unschedulable + force token refresh；无 refresh_token → SetError），**保留本地新增的 Kiro 401 冷却支持**。此项不属于必保长期补丁清单，属「本地过时补丁 vs upstream 演进」冲突，选择对齐 upstream。
- 关联测试均为纯 upstream（`ratelimit_service_401_db_fallback_test.go` / `error_policy_test.go` / `token_refresh_service_test.go` 与 upstream 零差异），依赖常量 `antigravityForceTokenRefreshExtraKey` 等在 `antigravity_token_refresher.go` 存在；对齐后应一并通过。`golangci-lint` 上一轮为重复定义导致的编译失败，随根因消除预期恢复，最终以 Actions 为准。

**补充（2026-07-10 第四轮，test 转绿后处理 golangci-lint）**：
- 第三次推送后：**Security Scan + CI `test` + CI `frontend` 全绿**，仅剩 CI `golangci-lint` failure，两类问题：
  1. `gateway_service.go:528` gofmt：补回 `ClaudeUsage.KiroCredits`（`float64`）字段后，同一连续字段块内 `int` 字段的 tag 列需要重新对齐，遗漏了 `gofmt`。已 `gofmt -w` 修正（`gofmt -l` 无输出）。
  2. `kiro_gateway.go` 的 `forwardKiro` / `streamKiroResponse` / `kiroStreamResult` / `replaceModelInSSELine` / `extractKiroSSEUsage` 全部 `unused`——**Kiro 转发入口丢失**（功能缺陷）：恢复 `gateway_service.go` 到 upstream 版时，原本在旧 monolith `Forward` 中「`if account.IsKiro() { return s.forwardKiro(...) }`」的分发点被一并删除，而 upstream 的 `Forward`（`gateway_forward.go`）不含 Kiro 分发。
- 修复：在 `gateway_forward.go` 的 `Forward` 中、`forwardBedrock` 分发之后补回 Kiro 分发 `if account != nil && account.IsKiro() { return s.forwardKiro(ctx, c, account, parsed, startTime) }`，与旧 monolith 语义一致。补回入口后整条 Kiro 链引用闭合（`forwardKiro`→`streamKiroResponse`→`kiroStreamResult`/`extractKiroSSEUsage`/`replaceModelInSSELine`），`unused` 消除。
- 说明：`unused` linter 是恢复后「本地补丁入口是否丢失」的权威交叉验证——它仅报出 Kiro 链一处，佐证其余长期补丁（可用模型入口、TTFT、图片尺寸计费、web2api、OAuth legacy detach、BatchImageConfig、Kiro credits 解析）的函数在恢复后均仍有引用、未丢失入口。
- Kiro credits 长期补丁至此完整闭环：解析（`kiro_gateway.go` / `antigravity_gateway_upstream.go`）+ 计费覆盖（`gateway_usage_billing.go`）+ 转发入口（`gateway_forward.go`）+ `ClaudeUsage.KiroCredits` 字段（`gateway_service.go`）。

**最终验证结果（2026-07-10，验证分支 `verify/rebase-0dec1ad29` @ `003a0016d`）**：
- **GitHub Actions 全绿**：
  - Security Scan：`backend-security`（govulncheck）+ `frontend-security` 均 success。
  - CI：`test` + `frontend` + `golangci-lint` 均 success。
- 四轮迭代逐个消除：① 两个 monolith 与 upstream 拆分文件的海量 `redeclared`；② `antigravity` OAuth 401 与 upstream 演进的语义冲突（test）；③ 补回 `ClaudeUsage.KiroCredits` 字段 gofmt + Kiro 转发入口 unused（golangci-lint）。
- 7 大长期补丁经复核 + `unused` linter 交叉验证全部保留：BatchImageConfig、可用模型入口、TTFT trace、OAuth legacy detach、free OAuth 生图 web2api、图片尺寸计费分级、Kiro credits。
- 待办：验证分支已全绿；`main` 的最终推送已获用户明确授权，执行 `git push --force-with-lease origin main` 并带 `[deploy]` 触发 `build.yml` 的 embed 前端构建 + 后端 embed 构建 + 受控部署（Actions 远程健康检查 / 自动回滚）。

**上线结果（2026-07-10，`main` @ `2166e1273`）**：
- `git push --force-with-lease origin main` 成功：`origin/main` 由 `f8521767d` forced-update 到 `2166e1273`；`fetch` 后 `HEAD...origin/main = 0/0`。
- `main` 上三条 workflow：
  - **Build sub2api modded**（run 29083285142）全 success：`Detect changed areas` → `Build embedded Linux binary`（embed 前端 + `go build -tags embed`）→ `Deploy built binary to server`。
  - **CI**（test/frontend/golangci-lint）success。
  - **Security Scan**（backend/frontend）success。
- 部署验证：systemd `sub2api-modded.service` 状态 `active`；部署脚本以 **npm-app 容器内 `curl /health`** 为健康判定（`npm_code != 200` 即回滚 + `exit 1`），Deploy job 判定 success 反证 `npm_code == 200`，即服务在当前 RackNerd/NPM 架构下可达且健康。日志中主机侧 `curl 172.19.0.1:18081`（docker 网桥地址）失败为预期，带 `|| true` 容错、非阻断。
- 至此 rebase 到 upstream v0.1.149+29 (0dec1ad29) 的收尾、验证与上线全部完成。

---

### 2026-07-10：Rebase 到 upstream v0.1.151 (e316ebf52)
**类型**：upstream 跟进 / rebase

**背景**：
- 官方 `upstream/main` 从 `0dec1ad29` 推进 32 个提交到 `e316ebf52`（含 tag `v0.1.150`、`v0.1.151`）。
- 本地 `main` 领先 122（本地补丁）、落后 32。`git describe upstream/main` = `v0.1.151-17-ge316ebf52`。
- 上游本轮主要范围：apicompat / tool_search / Codex MCP 工具桥（responses↔anthropic/chat 转换、namespace 摊平去重）、OpenAI gateway（grok reasoning effort、GPT-5.6 billing/usage、用户级 Fast/Flex 策略、ws forwarder v2）、setup-token 纳入后台刷新、pricing service、前端 settings / model whitelist / keys。

**影响文件**：
- 上游改动 80 个文件；与本地补丁面（130 文件）交集 12 个潜在冲突文件：`openai_gateway_forward.go`、`openai_gateway_passthrough.go`、`openai_gateway_response_handling.go`、`openai_oauth_passthrough_test.go`、`account_test_service.go`、`billing_service.go`、`settings_view.go`、`apicompat/anthropic_to_responses_response.go`、`handler/dto/settings.go`、前端 `SettingsView.vue` / `useModelWhitelist.ts` / `api/admin/settings.ts`。

**改动摘要 / 冲突策略**：
- `git rebase upstream/main`：122 个本地提交**一次性零冲突**重放到 `e316ebf52` 之上（3-way 自动合并，交集文件均无冲突标记）。
- rebase 前打 `pre-rebase-v0.1.151` tag 保留可回溯点；不用 `abort`/`reset --hard`。
- 不在本机跑编译 / 测试 / 构建 / 依赖下载；验证交给 GitHub Actions。

**本地补丁复核（静态）**：
- HEAD = `v0.1.151-139-g5d28900b6`，`HEAD...upstream/main = 122/0`（完整含 v0.1.151）。
- 全 service 包跨文件顶层函数**零重复**（无 monolith 回灌）。
- 7 大长期补丁全部保留：free OAuth 生图 web2api（`openai_images_web2api.go` + `shouldUseOpenAIImagesWeb2API`）、图片尺寸计费分级（`normalizeOpenAIImageSizeTier`）、OAuth legacy detach（`detachUpstreamContext` + `TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` @ line 621 + `openai_gateway_forward.go:694`）、Kiro 转发入口（`gateway_forward.go:125 IsKiro`）+ Kiro credits、可用模型入口（`GetAvailableModelsForDiscovery`）、antigravity 401 对齐（`ratelimit_service.go:274 Type==OAuth||Kiro`）、TTFT trace（`openai_first_token_trace.go` 等）、BatchImageConfig（`config/config.go`）。

**验证结果**：
- 验证分支 `verify/rebase-v0.1.151` @ `c32bd8cdd`：**GitHub Actions 全绿（一次通过）**——CI（`test` / `frontend` / `golangci-lint`）+ Security Scan（`backend-security` govulncheck / `frontend-security`）均 conclusion=success。
- 本轮零冲突 + 一次通过，佐证 v0.1.151 改动（apicompat/tool_search/openai gateway 等）与本地 7 大补丁的 3-way 自动合并干净、无语义/编译回归。
- `main` 最终推送已获用户明确授权：`git push --force-with-lease origin main` 并带 `[deploy]` 触发 `build.yml` embed 前端 + 后端 embed 构建 + 受控部署；`pre-rebase-v0.1.151` tag（= `3133d987f`）保留为回溯点。

**上线结果（2026-07-10，`main` @ `4b511151f`）**：
- `git push --force-with-lease origin main` 成功：`origin/main` 由 `3133d987f` forced-update 到 `4b511151f`；`fetch` 后 `HEAD...origin/main = 0/0`，`origin/main` 已含 upstream `e316ebf52`（v0.1.151）。
- `main` 上三条 workflow 全 success：
  - **Build sub2api modded**（run 29111159702）：`Detect changed areas` → `Build embedded Linux binary`（embed 前端 + `go build -tags embed`）→ `Deploy built binary to server` 全 success。
  - **CI**（test/frontend/golangci-lint）success；**Security Scan**（backend/frontend）success。
- 部署验证：systemd `sub2api-modded.service` 状态 `active`；部署脚本以 npm-app 容器内 `curl /health` 为判定（`npm_code != 200` 即回滚 + `exit 1`），Deploy job success 反证 `npm_code == 200`。主机侧 `curl 172.19.0.1:18081`（docker 网桥）失败为预期、`|| true` 非阻断。
- 至此 rebase 到 upstream v0.1.151 (e316ebf52) 的收尾、验证与上线全部完成。

---

### 2026-07-12：rebase 到 upstream v0.1.152 (a1930ea6f)
**类型**：上游同步 rebase

**背景**：
- upstream `e316ebf52`(v0.1.151）→ `a1930ea6f`(v0.1.152），新增 40 个提交。
- 上游主要改动：grok 大改（xAI API key 账户、OAuth 经 CLI proxy 路由、prompt caching、quota display、CLI 版本 guard）、Codex alpha/search 网页搜索按次计费、billing 三处按次计费修复、compact keepalive writer nil guard、Codex identity for OAuth Messages、OpenAI Fast/Flex 搜索策略用户维度、`openai_ws_v2` passthrough relay 新子包。
- 上游改动 120 文件，与本地 7 大补丁面交集 20 文件。

**影响文件 / 冲突解决**：
- 122 个本地补丁提交重放，**仅 2 处冲突**（均为补丁与上游相邻/语义交叉，非 monolith 回灌）：
  1. `backend/internal/repository/http_upstream.go`：TTFT 补丁 `withOpenAITTFTHTTPTrace` 与 upstream 新增 grok CLI proxy 函数（`applyGrokCLIProxyHeaders` / `isSupportedGrokCLIVersion`）插入同一位置。保留两者，给 `isSupportedGrokCLIVersion` 补回自身 `}`；import 已含 `net/http/httptrace`(TTFT) + `os`/`golang.org/x/mod/semver`(grok)。
  2. `frontend/src/components/account/CreateAccountModal.vue`：upstream 给 apiKeyHint 段加 `v-if="apiKeyHint"` 条件渲染，本地补丁在此插入 probe-models 按钮。采纳 upstream `v-if` + 保留 probe 按钮块。

**静态复核**：
- 全仓无遗留冲突标记（`request_transformer.go` 内 `====` 长串为 antigravity prompt 字符串常量，非标记）。
- service / repository 主包顶层函数**零真重复**：`init` 为 Go 合法多重；`openAICacheCreationTokensFromUsage` 分属 `service` 与新子包 `openai_ws_v2`（不同包）；`stubAntigravityAccountRepo` / `stubSmartRetryCache` 由 `//go:build !unit`(`antigravity_default_test_stubs_test.go`) vs `//go:build unit`(`antigravity_rate_limit_test.go` / `antigravity_smart_retry_test.go`) **互斥编译**，与 upstream 原生一致。
- 关键文件行数为 upstream 拆分版量级：`gateway_service.go` 1370、`antigravity_gateway_service.go` 639、`gateway_forward.go` 969、`openai_first_token_trace.go` 614。
- 7 大长期补丁全部保留：free OAuth 生图 web2api、图片尺寸计费分级、OAuth legacy detach（`applyCodexOAuthTransform` OAuth legacy path + `openai_oauth_passthrough_test.go`）、Kiro 转发入口（`gateway_forward.go IsKiro()`）+ Kiro credits、可用模型入口（`handleProbeModels`/probe 按钮）、antigravity 401 对齐、TTFT trace、BatchImageConfig。

**rebase 风险点**：
- grok 大改集中在 openai gateway / transport 层，与 TTFT trace 的 transport 埋点相邻，需确认 `http_upstream.go` transport 边界两个补丁共存不互相覆盖。
- billing 上游三处按次计费修复与本地图片尺寸计费分级同改 `billing_service.go`，靠 3-way 自动合并，需 CI 交叉验证无回归。

**验证结果**：
- 回溯 tag `pre-rebase-v0.1.152` = `f6286f046`（上轮 `origin/main`，v0.1.151-143）。
- rebase 后 HEAD = `29b2e055c`（v0.1.152-127），`HEAD...upstream/main = 126/0`。
- 验证分支 `verify/rebase-v0.1.152` @ `497ab3db7`：**GitHub Actions 全绿（一次通过）**——CI（`golangci-lint` / `frontend` / `test`）+ Security Scan（`backend-security` / `frontend-security`）全部 conclusion=success；非 main 分支未触发 `build.yml`（符合预期）。
- 本轮 40 个上游提交（grok 大改 / Codex 按次计费 / billing 修复 / compact writer nil guard）与本地 7 大补丁 3-way 自动合并干净，仅 2 处相邻/语义冲突，CI 交叉验证无回归。
- `main` force-push 已获用户明确授权：`git push --force-with-lease origin main` 并带 `[deploy]` 触发 `build.yml` embed 前端 + 后端 embed 构建 + 受控部署；`pre-rebase-v0.1.152` tag（= `f6286f046`）保留为回溯点。

**上线结果（2026-07-13，`main` @ `468f238e7`）**：
- `git push --force-with-lease origin main` 成功：`origin/main` 由 `f6286f046` forced-update 到 `468f238e7`；`main...origin/main = 0/0`，已含 upstream `a1930ea6f`（v0.1.152）。
- `main` 上三条 workflow 全 success：
  - **Build sub2api modded**（run 29226935199）：`Detect changed areas` → `Build embedded Linux binary`（embed 前端 + `go build -tags embed`）→ `Deploy built binary to server`（`Install, restart and verify`）全 success。
  - **CI**（golangci-lint/frontend/test）success；**Security Scan**（backend/frontend）success。
- 部署验证：systemd `sub2api-modded.service` 状态 `active (running)`（Main PID 85744）；部署 marker `last-github-actions-deploy.json` 记 `commit=468f238e7`、`health_code=200`、`npm_health_code=200`（npm-app 容器内 `/health` 判定为准），备份 `sub2api.bak.29226935199.1` 已保留。
- 至此 rebase 到 upstream v0.1.152 (a1930ea6f) 的收尾、验证与上线全部完成。

---

### 2026-07-13：rebase 到 upstream v0.1.153 (a2bc13374)
**类型**：上游同步 rebase

**背景**：
- upstream `a1930ea6f`（v0.1.152）→ `a2bc13374`（tag `v0.1.153`），新增 **45 个提交**；`git describe upstream/main` = `v0.1.153-5-g7d239d62e`（tag 后又续了 5 个 grok/codex 修复）。
- 上游本轮主要范围：openai-ws ingress 生命周期收敛（`openai_ws_pool.go`）、scheduler 按账号冷却 Codex plan-gated 模型 + 缓存异常时间修复（`ratelimit_service.go` / `scheduler_cache.go`）、apicompat（`response.completed` 填充 output + 过滤不支持工具、Read 工具参数实时流式、Anthropic max_tokens→incomplete / content_filter→finish_reason、Codex additional tools 桥接）、grok（OAuth 媒体走官方 API、第三方 API base、视频 edits/extensions）、池模式同账号重试次数生效、前端（账号 plan_type 编辑、DataTable 滑动选择/滚动、用量窗口本地日期分页、静态资源长效缓存、i18n 补齐）、部署新增 Apple container 支持。
- rebase 前本地 `main` @ `320f45dd7`（v0.1.152-… 顶端 docs commit），落后 upstream 45、领先 129（本地补丁）。

**影响文件**：
- 上游改动 101 文件；与本地补丁面（130 文件）交集 14 个潜在冲突文件：`wire_gen.go`、`config/config.go`、`config_test.go`、`openai_gateway_handler.go`、`apicompat/anthropic_to_responses_response.go`、`repository/scheduler_cache.go`、`scheduler_cache_unit_test.go`、`server/routes/gateway.go`、`service/account.go`、`account_test_service.go`、`ratelimit_service.go`、`EditAccountModal.vue`、`i18n/zh/misc.ts`、`.gitignore`。

**改动摘要 / 冲突策略**：
- `git rebase upstream/main`：129 个本地补丁提交重放到 upstream v0.1.153 之上，**仅 2 处冲突**（均为"两侧新增不同函数/字段恰好同位"的相邻冲突，非 monolith 回灌）：
  1. `backend/internal/repository/scheduler_cache_unit_test.go`（重放补丁 `763f076af fix(openai): resolve free image capability detection` → 新 hash `eeefc9aef`）：HEAD 侧（新基线）新增 scheduler cache 的 `newSchedulerCacheUnit` helper + 3 个 unencodable-time 测试，本地补丁新增 `TestBuildSchedulerMetadataAccount_KeepsOpenAIImageCapabilityFields`（验证 free web2api 账号 plan_type/openai_images_transport/model_mapping 保留、access/refresh token 脱敏）。两侧函数名不重叠，**全保留**，补回 HEAD 侧末尾 `}`。该补丁同时带出新文件 `openai_images_capability.go`。
  2. `backend/internal/pkg/apicompat/anthropic_to_responses_response.go`（重放补丁 `430bf3533 fix(responses): populate output ...` → 新 hash `b2a12854a`）：upstream 新增 `eventType`（completed/incomplete 判断，配 `Type: eventType`），本地补丁新增 `output := state.CompletedOutputs`（修复 Codex Desktop 空响应）。两段逻辑正交，**都保留**；`Output` 字段冲突采纳本地 `Output: output`（本 commit 意图正是用真实 output 替换空数组）。合并后 `eventType`/`output` 双变量均定义且被引用。
- rebase 前建回溯分支 `backup/pre-rebase-v0.1.153-20260713-094903` = `320f45dd7`；全程不用 `abort`/`reset --hard`。
- 不在本机跑编译 / 测试 / 构建 / 依赖下载；验证交给 GitHub Actions。

**本地补丁复核（静态）**：
- HEAD = `e2e3de826`（`v0.1.153-134-ge2e3de826`），`main...upstream/main = 129/0`（完整含 v0.1.153），`VERSION`(`backend/cmd/server/VERSION`) = `0.1.153`。全仓无遗留冲突标记。
- 4 大受保护补丁逐条确认（存在性 + 语义）：
  1. **free OAuth 生图 web2api**：`openai_images_web2api.go`(36KB) 在；`shouldUseOpenAIImagesWeb2API` 被 `openai_images_responses.go` 引用；`shouldFailoverOpenAIImagesOAuthResponse`(responses.go:1494) 函数体完整保留 failover 判据（`statusCode==400 && "tool choice" && "image_generation" && "not found" && "tools"`），responses.go:1593 + web2api.go:1038 双处调用。
  2. **图片尺寸计费分级**：`normalizeOpenAIImageSizeTier`(openai_images.go:573) 现委托 upstream 重构后的 `NormalizeImageBillingTierOrDefault`(image_billing_size.go:61)，分级表与 skill 约束逐条吻合——仅 `1024x1024=1K`；2K 白名单含 `1536x1024`/`2048x2048`/`2560x1440` 等；4K 含 `3840x2160`；像素阈值 `2560*1440` 升档 + `3840` 长边判断齐全。`resolveOpenAIResponsesImageBillingConfig*` 系列仍在 `image_generation_intent.go`。（`parseOpenAIImageSizeDimensions` 为改名/内联，维度解析语义未丢。）
  3. **OAuth legacy /responses detach**：`detachUpstreamContext`(gateway_usage_billing.go:478) 在；`openai_gateway_forward.go:693` 在 HTTP 转发重试循环中**无条件**调用（未被 `reqStream` 门控），且 `SetOpenAITTFTTrace(c,"build_upstream_ms",...)` 正好包裹在 detached context 构造请求周围；保护测试 `TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel`(openai_oauth_passthrough_test.go:623) 在。
  4. **TTFT trace**：`openai_first_token_trace.go` 等埋点文件齐全，`build_upstream_ms` 在。

**rebase 风险点**：
- upstream scheduler 按账号冷却 plan-gated 模型 + 缓存异常时间修复同改 `ratelimit_service.go` / `scheduler_cache.go`，与本地补丁面交集；靠 3-way 自动合并（无冲突标记），需 CI 交叉验证调度/限流无回归。
- apicompat `response.completed` 填充 output 与本地 Codex 空响应补丁语义交叉（本轮 2 号冲突已合并），需 Actions 验证 responses↔anthropic 流式转换无回归。
- 前端 `EditAccountModal.vue` 新增 plan_type 编辑与本地补丁交集，靠自动合并，需 frontend build 验证。

**验证结果**：
- 待 GitHub Actions 验证：回溯分支 `backup/pre-rebase-v0.1.153-20260713-094903`（= `320f45dd7`）保留为回溯点；rebase 后 HEAD = `e2e3de826`。
- 后续将推验证分支触发 CI（`test` / `frontend` / `golangci-lint`）+ Security Scan，全绿后再经用户授权 force-push `main` 带 `[deploy]` 触发 `build.yml` embed 前端 + 后端 embed 构建 + 受控部署与健康检查。
- 本机未跑 build/test（遵循 rebase-playbook：交互会话只做源码级 rebase / 冲突解决 / 文档记录）。
- **推送决定（2026-07-13）**：经用户明确授权，跳过验证分支，直接 `git push --force-with-lease origin main` 带 `[deploy]` 触发 `build.yml`（CI + embed 前端 + 后端 embed 构建 + 受控部署 + 健康检查）。回溯点 `backup/pre-rebase-v0.1.153-20260713-094903`（= `320f45dd7`）保留；`--force-with-lease` 以 `origin/main == 320f45dd7` 为前提，防止误覆盖远程未知提交。

**上线结果（2026-07-13，`main` @ `ce8e0a351`）**：
- `git push --force-with-lease origin main` 成功：`origin/main` 由 `320f45dd7` forced-update 到 `ce8e0a351526122993b4808d2d9b786d303fd955`（本地 HEAD = origin/main = 部署 marker commit 三者一致）。
- `main` 上三条 workflow 全 success（一次通过）：
  - **CI**（run 29256842536）：`frontend` / `golangci-lint` / `shell` / `test`(含 Integration tests) 全 success。
  - **Build sub2api modded**（run 29256842532）：`Detect changed areas` → `Build embedded Linux binary`（embed 前端 + `go build -tags embed`）→ `Deploy built binary to server` 全 success。
  - **Security Scan**（run 29256842581）：success。
- 部署验证：systemd `sub2api-modded.service` 状态 `active`；部署 marker `last-github-actions-deploy.json` 记 `commit=ce8e0a351526...`、`health_code=200`、`npm_health_code=200`（npm-app 容器内 `/health` 判定为准），备份 `sub2api.bak.29256842532.1` 保留。
- 本轮 45 个上游提交（openai-ws ingress / scheduler plan-gated 冷却 + 缓存异常时间 / apicompat response.completed / grok 媒体路由 / 池模式重试 / 前端 plan_type 编辑等）与本地 4 大受保护补丁 3-way 合并 + 2 处相邻冲突手工解决后，CI 全绿一次通过，佐证无编译/测试/lint 回归。
- 至此 rebase 到 upstream v0.1.153 (a2bc13374) 的收尾、验证与上线全部完成。

---

### 2026-07-16：rebase 到 upstream v0.1.156 (393a8fe56)
**类型**：上游同步 rebase（大版本跨越 + 冲突密集）

**背景**：
- upstream `a2bc13374`（v0.1.153）→ `393a8fe56`（含 tag `v0.1.155`、`v0.1.156`，`git describe upstream/main` = `v0.1.156-76-g393a8fe56`），跨两个 tag、约 279 个提交。
- rebase 前本地 `main` @ `f450fd559`（v0.1.153-137），落后 upstream 274/领先 132（本地补丁）。
- 上游本轮主要范围：**大安全特性**（操作审计日志 `audit_log` + 会话 IP/UA 绑定 + 敏感操作 step-up 2FA）、**异步图片任务**（结果落 S3 兼容对象存储 `ImageStorageConfig`）、按上游计费倍率调度 OpenAI 账号、usage_logs 单独记录图片输入 token 与费用（`image_input_tokens`/`image_input_cost`）、image-intent `/v1/responses` 只路由到 Responses-capable 账号、grok 第三方 API base + 视频 edits/extensions、openai-ws ingress 生命周期、账号 plan_type 编辑、调度快照账号载荷复用。
- 回溯点：`backup/pre-rebase-v0.1.156-20260716-043520`（= `f450fd559`）。

**影响文件**：
- 上游改动 591 文件；与本地补丁面（130 文件）交集 **66 个潜在冲突文件**（上次 v0.1.153 仅 14），冲突密集落在图片/计费/OAuth/TTFT/usage_log 区。

**改动摘要 / 冲突策略**：
- `git rebase upstream/main`：132 个本地补丁重放到 v0.1.156 之上，**8 个补丁 commit 出现冲突**，逐个手工解决（均保留本地补丁语义）：
  1. `eeefc9aef` free image capability：`openai_images.go`（HEAD 新增 `openAIImagesJSONKeepaliveInterval` + 补丁 `ImagesCapability` handler，两函数都留）、`scheduler_cache_unit_test.go`（两侧各新增测试，都留）。
  2. `0416a4dcb` GPT-5.5 fast billing：`billing_service.go` 单行语义融合——保留补丁 `computeTokenBreakdownForModel(model,...)`（GPT-5.5 2.5x 修正）+ 采纳新基线 `longContextBillingEnabled` 参数（替代补丁硬编码 `true`）。
  3. `c0283eac2` **TTFT trace**（受保护，6 文件 12 块）：`config.go`（ImageStorage + OpenAITTFTTrace 双字段/双类型都留）、`openai_chat_completions.go`（图片模型拒绝 + MaybeStartOpenAITTFTTrace 都留）、`http_upstream.go`（`withOpenAITTFTHTTPTrace(req)` 与新基线 `servertiming.Do` 包装融合）、`openai_gateway_forward.go`（TTFT 埋点与新基线 headerGuard 首字节超时逻辑交织，全保留）、`openai_gateway_passthrough.go`（埋点加进新基线 for 重试循环）、`openai_gateway_response_handling.go`（补丁旧块已被 upstream 重构，采纳 HEAD 空侧 + 把 3 行埋点重新定位到新基线 `!guardFirstOutput` record-first-token 块）。
  4. `c6926a41f` **OAuth detach**（受保护）：`openai_gateway_passthrough.go` 顶部 detach（补丁，已自动合并给 GetAccessToken）+ 循环内 detach（upstream，给 build）共存；两冲突块采纳 HEAD（build/错误处理已在循环内）。默认 lint 不查 shadow，功能正确。
  5. `c6c2f2a2d` 可用模型入口：`wire_gen.go`（ProvideHandlers 调用同时含 upstream `asyncImageHandler` + 补丁 `availableModelHandler`，middleware 用新基线带 `auditLogService` 签名）、`domain_constants.go`（两侧各加 SettingKey，都留）。
  6. `342779f3c` probe-models：`accounts.ts` export 列表两组都留。
  7. `7e2f7ae50` **kiro credit usage**（5 文件）：`types.go`/`mappers.go`（KiroCredits 字段 + upstream 的 LongContextBillingApplied/ImageInput* 都留）、`usage_log_repo_insert.go`（SQL 占位符精确数到 `$57`：合并列 57 = usageLogInsertArgTypes 57，容量用自适应 `len(usageLogInsertArgTypes)`）、`usage_log_repo_query.go`（3 块：SELECT 列清单 / 变量声明 / Scan 赋值，KiroCredits 锚点统一放 account_stats_cost 后、created_at 前，列序严格对齐）、`UsageTable.vue`（畸形三标记冲突，采纳补丁的 billing_mode 判断）。
  8. `630bdb90e` account cleanup page：`api/admin/index.ts`（3 块 import/注册/export，audit + accountCleanup 都留）。
- 全程不用 `abort`/`reset --hard`；4 个 go 冲突文件 gofmt 全部通过。

**本地补丁复核（静态）**：
- HEAD = `7064abf9d`（`v0.1.156-208-g7064abf9d`），`main...upstream/main = 132/0`（完整含 v0.1.156），`VERSION` = `0.1.156`，全仓无遗留冲突标记（go/vue/ts 扫描为空）。
- 4 大受保护补丁逐条确认（存在性 + 语义，重点行级核对冲突重灾区）：
  1. **free OAuth 生图 web2api**：`openai_images_web2api.go` 在；`shouldUseOpenAIImagesWeb2API` 被引用；`shouldFailoverOpenAIImagesOAuthResponse` 保留 `image_generation` failover 判据。
  2. **图片尺寸计费分级**：`normalizeOpenAIImageSizeTier` 委托 `NormalizeImageBillingTierOrDefault`；1K/2K/4K 分级 + `1024x1024` 白名单在。
  3. **OAuth legacy detach**：`detachUpstreamContext` 在；forward.go 行级确认 `buildUpstreamStart`(765)→`detachUpstreamContext(ctx)`(766)→`buildUpstreamRequest(upstreamCtx)`(773)→`build_upstream_ms` 埋点(777)，符合 skill「埋点在 detached context 构造请求周围」约束；保护测试 `TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 在。
  4. **TTFT trace**：`openai_first_token_trace.go` 在；`SetOpenAITTFTTrace` 跨 8 文件；`withOpenAITTFTHTTPTrace` 3 处；`OpenAITTFTTraceConfig` 3 处。

**rebase 风险点**：
- upstream 大安全特性（audit_log/2FA/会话绑定）改了 wire 依赖注入 + middleware 签名，`wire_gen.go` 是生成文件，ProvideHandlers/middleware 参数须精确匹配 `wire.go` 定义，靠 CI 编译验证。
- `usage_log_repo_insert.go` SQL 占位符与 `usage_log_repo_query.go` 的 SELECT 列序 / Scan 目标须一一对应，错位是运行时静默数据损坏（非编译错误），已按「列数=占位符数=Scan 参数数」逐一核对，仍需 CI + 集成测试交叉验证。
- passthrough OAuth detach 顶部 + 循环内共存产生变量 shadow（默认 lint 不拦），需 CI 确认无 govet 回归。

**验证结果**：
- 待 GitHub Actions 验证：回溯分支 `backup/pre-rebase-v0.1.156-20260716-043520`（= `f450fd559`）保留；rebase 后 HEAD = `7064abf9d`。
- 本机未跑 build/test（遵循 rebase-playbook：交互会话只做源码级 rebase / 冲突解决 / 文档记录）。因本轮冲突密集（尤其 SQL 占位符、wire 注入、context detach），**建议先推验证分支跑 CI，全绿后再经用户授权 force-push main 带 `[deploy]`**。
- **推送决定（2026-07-16）**：经用户明确授权，跳过验证分支，直接 `git push --force-with-lease origin main` 带 `[deploy]` 触发 `build.yml`（CI + embed 前端 + 后端 embed 构建 + 受控部署 + 健康检查）。`--force-with-lease` 以 `origin/main == f450fd559` 为前提防误覆盖；回溯点 `backup/pre-rebase-v0.1.156-20260716-043520` 保留。

**上线结果（2026-07-16，`main` @ `d110cd9f9`）**：
- **首轮 push（`4841bb083`）CI/Build/Security 全红**，暴露 2 处冲突解决错误（正是本轮建议先走验证分支的风险点，直接 deploy 的教训）：
  1. `billing_service.go:1005 computeTokenBreakdown undefined`：补丁把 `computeTokenBreakdown` wrapper 放在了测试文件 `billing_service_test.go`，但 upstream 新基线在主文件 1005 行调用它（非测试编译不可见）→ 主文件缺定义。修复：wrapper 移回主文件 `billing_service.go`，删除测试文件重复定义。
  2. `UsageTable.vue` 前端 typecheck 全量 unused：解决畸形三标记冲突时误删了 token-billing `<template>` 下的 `<div v-if="tooltipData && textInputTokens(tooltipData) > 0">` 开标签，模板结构破损。修复：按 upstream 结构补回该 `<div>`。
- 次轮修复后又暴露 `account_handler_available_models_test.go`：upstream 给 `NewAccountHandler` 加了第 14 个参数，补丁测试调用少 1 个 `nil`。补齐后第三轮（`d110cd9f9`）**CI / Build / Security 全绿**。
- `main` force-push 由 `f450fd559` → `d110cd9f9`（本地 HEAD = origin/main = 部署 marker 三者一致）。
- 部署验证：Deploy job success；systemd `sub2api-modded.service` `active`；marker `last-github-actions-deploy.json` 记 `commit=d110cd9f9`、`health_code=200`、`npm_health_code=200`（npm-app 容器内 `/health` 判定），备份 `sub2api.bak.29503562904.1` 保留。
- **教训**：本轮冲突密集（132 补丁 / 8 冲突 commit），SQL 占位符、wire 注入、wrapper 归属、Vue 模板结构等编译/测试期才暴露的错误，本机 gofmt/静态检查抓不全；本机 `go vet` 首次编译依赖树超时（10 分钟未完，属高资源命令，放弃）。此类大 rebase 后续应优先「先推验证分支跑 CI，全绿再 deploy」，而非直接 force-push main 带 `[deploy]`。
- 至此 rebase 到 upstream v0.1.156 (393a8fe56) 的收尾、验证与上线全部完成。

---

### 2026-07-20：rebase 到 upstream v0.1.161 (db4295d64)
**类型**：上游同步 rebase

**背景**：
- upstream `393a8fe56`（v0.1.156）→ `db4295d64`（含 tag `v0.1.157`~`v0.1.161`，`git describe` = `v0.1.161-223-g106789e1e`）。
- rebase 前本地 `main` @ `cbf5ca027`（v0.1.156-208 顶端 docs commit），落后 upstream 137、领先 137（本地补丁）。
- 上游本轮主要范围：**客户端 IP 解析重构**（自定义请求头 + trusted proxies BindEnv + 安全设置界面 + 审计/会话绑定统一取 IP）、安全开关默认关闭 + step-up 2FA 开关化、安全审计（完整 prompt 持久化、审计节点管理、一键过滤删除）、Grok 大批修复（客户端工具缓存、Trae 缓存路由、受保护视频内容代理、媒体资格调度缓存、免费探测加密恢复）、OpenAI（Codex call_id 长度归一化、OAuth system prompt 去重、models manifest 401 不可调度、HTTP bridge failover 安全化、WS turn 生命周期）、apicompat（Responses content_part 事件 + 完整 output、Anthropic message_start null stop_reason、Grok Claude Messages prompt-cache）、批量生图 handler 重构为 `ProvideBatchImageHandler`、异步生图对象存储改后台配置、粘性会话 force-cache-billing、订阅到期时间显示到分钟、GitHub release token 支持。
- 回溯点：`backup/pre-rebase-v0.1.161-20260720-030427`（= `cbf5ca027`）。

**改动摘要 / 冲突策略**：
- `git rebase upstream/main`：137 个本地补丁重放到 v0.1.161 之上，**仅 3 个补丁 commit 冲突**（比上轮 8 个大幅减少），逐个手工解决：
  1. `4ccc01f2b` **TTFT trace**（受保护）：`config.go`（HEAD 侧 upstream 新增 `MissingCredentialKeys` 与补丁 `OpenAITTFTTraceConfig` 共用结尾 `}` 的相邻冲突，两者都留）；`http_upstream.go` 两处（`Do` / `DoWithTLS`）：融合补丁 `withOpenAITTFTHTTPTrace(req)` 与 HEAD 侧已重放补丁的 `httpClientWithGrokAccessDeniedFallback` 包装，三行顺序为 trace→client 构造→fallback 包装→`servertiming.Do`。
  2. `1a954b042` 可用模型入口：`wire.go` / `wire_gen.go` 同型冲突——upstream 把批量生图 handler 换成 `ProvideBatchImageHandler`（多带 `openAIGatewayHandler` 参数），补丁在旧 `NewBatchImageHandler` 旁加 `NewAvailableModelHandler`。采纳 upstream 新 provider + 补上 `NewAvailableModelHandler`/`availableModelHandler`；`ProvideHandlers` 调用行自动合并已含 `availableModelHandler`。
  3. `f9e823223` responses completed output + 工具过滤：`anthropic_to_responses_response.go` **整体取 ours**——upstream #4468（v0.1.159）已自带更完整的等价实现（`Outputs`/`TextAccum`/`CurrentContent` 累积，覆盖 message/function_call/reasoning 三类），补丁第 1 部分（`CompletedOutputs` 版）被上游取代，自动合并混入的重复旧实现一并丢弃；补丁第 2 部分（`responses_to_anthropic_request.go` 过滤 Anthropic 不支持的工具类型避免 422）自动合并成功保留。该补丁重放后缩水为 1 文件 3+/7-。
- 全程不用 `abort`/`reset --hard`；5 个手工解决文件 gofmt 通过。

**本地补丁复核（静态）**：
- HEAD = `106789e1e`（`v0.1.161-223`），`main...upstream/main = 137/0`，`VERSION` = `0.1.161`，全仓（go/vue/ts）无遗留冲突标记。
- 受保护补丁逐条确认存在：web2api 路由 `shouldUseOpenAIImagesWeb2API` + failover `shouldFailoverOpenAIImagesOAuthResponse`（openai_images_responses.go）；图片尺寸分级 `normalizeOpenAIImageSizeTier`；OAuth legacy detach `detachUpstreamContext`（openai_gateway_forward.go）；TTFT trace（`openai_first_token_trace.go` + `withOpenAITTFTHTTPTrace` + `OpenAITTFTTraceConfig`）；Grok fallback `httpClientWithGrokAccessDeniedFallback`（http_upstream.go 与 trace 共存）；Kiro credits 计费 `IsCreditsBasedBilling`（gateway_usage_billing.go）；`available_model_handler.go`。

**rebase 风险点**：
- upstream 客户端 IP 重构改了 middleware/config 面，与本地补丁面交集靠 3-way 自动合并（无冲突标记），需 CI 交叉验证。
- `wire_gen.go` 为生成文件，`ProvideBatchImageHandler` 参数与 `wire.go` 定义须精确匹配，靠 CI 编译验证。
- apicompat 本地补丁第 1 部分让位 upstream 实现后，Codex Desktop 空响应场景依赖 upstream `Outputs` 版语义，需 Actions 的 apicompat 测试验证无回归。

**验证结果**：
- 按 v0.1.156 轮教训，本轮**先推验证分支跑 CI（push 任意分支即触发 CI + Security Scan），全绿后再经用户授权 force-push `main` 带 `[deploy]`**。
- 本机未跑 build/test（遵循 rebase-playbook）；仅做 gofmt / 冲突标记扫描 / 受保护补丁符号核对。

---

### 2026-07-22：rebase 到 upstream v0.1.163（60013c5f1）
**类型**：上游同步 rebase

**背景**：
- upstream 从 `db4295d64`（v0.1.161）前进到 `60013c5f1`；本轮包含 tag `v0.1.162`、`v0.1.163`，源码 `VERSION` 已为 `0.1.163`。
- 上游主要范围包括：OpenAI `/responses` 客户端工具 round-trip 与 hosted `image_generation` 计费、Grok OAuth 模型/缓存/403 策略、群组 reasoning policy、调度缓存与 API Key 解密失败处理、usage 筛选口径、Redis ACL、前端移动端与安全依赖更新。
- rebase 前本地 `main` 为 `9015bba18`；回溯分支 `backup/pre-rebase-v0.1.163-20260722` 已保留该提交。

**改动摘要 / 冲突策略**：
- `git rebase upstream/main` 已将 139 个本地补丁提交重放到 `60013c5f1` 之上，**无冲突**完成；rebase 后 HEAD 为 `e413fe14f`。
- 上游已无待合并提交；`main` 仍保留 139 个本地补丁提交。未改写、删除或折叠任何本地补丁以规避冲突。

**本地补丁复核（静态）**：
1. **free OpenAI OAuth 生图 web2api**：`openai_images_web2api.go` 仍按 OAuth + 非流式 `generations` + free `credentials.plan_type` 默认走 web2api；`extra`/`credentials.openai_images_transport` 的 `web2api` 与 `responses` 覆盖项仍生效。`openai_images_responses.go` 继续在进入 Responses 链路前调用 `shouldUseOpenAIImagesWeb2API`，并保留 `Tool choice ... image_generation ... not found ... tools` 的 400 failover 判据。
2. **OpenAI 图片尺寸计费**：`NormalizeImageBillingTierOrDefault` 仍仅将 `1024x1024` 归为 1K；自定义有效尺寸最低 2K，像素超过 `2560*1440` 升为 4K；未知值默认 2K。
3. **OAuth legacy /responses detached context**：`openai_gateway_forward.go` 仍在每次构造上游请求时调用 `detachUpstreamContext(ctx)`，并在 `buildUpstreamRequest` 后记录 `build_upstream_ms`；保护测试 `TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 仍在。
4. **TTFT trace**：`openai_first_token_trace.go`、`OpenAITTFTTraceConfig`、`openai.ttft_trace` 结构化日志以及 `SetOpenAITTFTTrace` 埋点均仍存在。

**rebase 风险点**：
- upstream 本轮直接触及 OpenAI Responses、图片计费、Grok 和调度缓存；本次虽无 3-way 冲突，仍以完整 CI、embed 构建和部署健康检查作为最终验收，而非仅凭静态核对。
- rebase 重写了带 `[deploy]` 的本地历史；经用户明确授权后，已使用 `--force-with-lease` 将 `main` 从 `9015bba18` 安全更新到 `d573478e2`，回溯分支仍保留。

**验证结果**：
- GitHub Actions 均针对 `d573478e2` 成功：Security Scan `29919961207`、CI `29919961230`、Build `29919961140`。CI 的前端 typecheck/critical vitest、Go unit/integration tests、golangci-lint 均通过；Build 的前端 embed、后端测试、嵌入式二进制构建与产物上传均通过。
- `[deploy]` 触发的 `Deploy built binary to server` job 成功完成上传、安装、重启与验证。部署后 `sub2api-modded.service` 为 `active`，宿主机 `/health` 和 `npm-app -> 172.19.0.1:18081/health` 均返回 HTTP 200。
- 本机未运行高资源构建或全量测试；验收由 GitHub-hosted runner 和受控部署流程完成。

---

### 2026-07-24：Kiro 原生上游复刻（`internal/kiro` 独立包，L1–L7b-1）
**类型**：功能 / 新平台原生化（本地长期受保护补丁）

**背景**：
- 官方 upstream **无 Kiro 平台**。此前本地 `AccountTypeKiro` 账号靠转发到本机独立的 `kiro-rs`（Rust）服务，再代理到 AWS CodeWhisperer / Kiro 上游。
- 目标：把 kiro-rs 的核心上游能力用 Go 原生复刻进 sub2api，让 Kiro 账号直连上游，不再依赖独立 kiro-rs 进程。
- 设计原则：核心逻辑全部收敛在 `internal/kiro` **独立包**，主干接缝**尽量薄**，登记为受保护补丁以抗未来 rebase。

**影响文件**：
- 新增独立包 `backend/internal/kiro/`（**36 个 Go 文件，约 6709 行含测试**）：types / anthropic_types / credentials / convert / convert_response / stream / stream_util / handler / provider / token / eventstream / events / machineid / model_map / count_tokens / config / effort / parse / profile / thinking_scan / sse / endpoint + 对应 `_test.go`。
- 主干接缝（薄，精确到行）：
  1. `backend/internal/domain/constants.go:26` 新增 `PlatformKiro = "kiro"`。
  2. `backend/internal/service/domain_constants.go:46` 新增别名 `PlatformKiro = domain.PlatformKiro`。
  3. `backend/internal/service/gateway_forward.go:125-126` 在 `Forward` 分发点按 `account.IsKiro()` 调 `s.forwardKiro(...)`。
  4. `backend/internal/service/gateway_service.go:699` 结构体加 `kiroTokenProvider *KiroTokenProvider` 字段；`:772` 构造器体内 `NewKiroTokenProvider(accountRepo)` 赋值（**不改 `NewGatewayService` 签名，该字段不经 Wire 注入**）。注意：后续 `NewKiroTokenProvider` 已注册进 `service.ProviderSet`，用于满足 `AccountUsageService` / `AccountTestService` 的独立依赖；这不改变 GatewayService 仍在构造器内自建 provider 的策略。
  5. 新增 `backend/internal/service/kiro_gateway.go`：`forwardKiro`(26 分发) / `forwardKiroNative`(43) / `streamKiroNative`(115) / `nonStreamKiroNative`(170) / `classifyKiroDisposition`(240) / `forwardKiroLegacy`(321)。
  6. 新增 `backend/internal/service/kiro_token_provider.go`：`NewKiroTokenProvider`(31) / `Resolve`(39 惰性刷新) / `ForceRefresh`(75) / `refreshAndPersist`(86)。
  7. 新增 `backend/internal/service/kiro_gateway_classify_test.go`（`classifyKiroDisposition` 纯函数表驱动测试）。

**改动摘要**：
- **四种凭证类型全部支持**：api_key / social / idc / external_idp（`kiro.ParseCredentials` 解析 + `Credentials.UsesNativeUpstream()` 判定原生/legacy）。
- **上游多端点重试**：IDE + CLI 两套端点按 `ide→cli` 顺序尝试（`internal/kiro` `Provider.Forward`）。
- **请求期惰性刷新**：`KiroTokenProvider.Resolve` 在 token 过期时刷新并持久化（复用主干 `persistAccountCredentials`），bearer 失效时 `ForceRefresh`。
- **Disposition→failover 映射**：`classifyKiroDisposition` 把上游处置分类映射为「同账号重试 / 跨账号 failover / 客户端错误」，桥接到主干 `UpstreamFailoverError`。
- **native/legacy 分发**：带原生 auth（kiro_api_key / refresh_token / 显式 auth_method）走 in-process CodeWhisperer；仅带 `base_url + api_key` 的旧凭证回退透明 passthrough 到外部 kiro-rs，**保留旧行为兼容**。

**与官方差异原因**：
- upstream 完全没有 Kiro 平台，这是纯本地能力；原生化后可去掉本机独立 kiro-rs 进程，降低运维面。
- 刻意把核心逻辑收进 `internal/kiro` 独立包 + 主干仅留 7 处薄接缝，正是为了让每轮 rebase 冲突面最小、可解释、可快速复核。

**身份键控（务必保持）**：
- 分发与凭证解析统一按 `Account.IsKiro()` 判定，其定义为 `a.Type == AccountTypeKiro`（`account.go:1214`）——即 **type=kiro**，不是 platform 键控。`gateway_forward.go` 分发与 `KiroTokenProvider` 均以此为准。

**rebase 时必须检查/保留（受保护补丁）**：
- `backend/internal/kiro/` 整包：upstream 从不触及，正常 rebase **不应产生冲突**；若出现冲突几乎必是误操作，应整体保留本地版。
- `gateway_forward.go` 的 `Forward` 中 `if account != nil && account.IsKiro() { return s.forwardKiro(...) }` 分发点：upstream 若重构 `Forward`，务必补回此分发（历史教训：monolith 恢复曾丢失 Kiro 分发入口，靠 `unused` linter 才发现）。
- `gateway_service.go` 的 `kiroTokenProvider` 字段(:699) + 构造器体内 `NewKiroTokenProvider(accountRepo)` 赋值(:772)：不得随 upstream 结构体/构造器演进而丢失；保持不改 `NewGatewayService` 签名、该字段不经 Wire 注入的薄接缝策略。`service.ProviderSet` 中的 `NewKiroTokenProvider` 注册则必须保留，用于 `AccountUsageService` / `AccountTestService`，不要因旧文“GatewayService 不入 wire”而误删。
- `domain/constants.go` 的 `PlatformKiro`、`service/domain_constants.go` 别名、`account.go` 的 `Account.IsKiro()` / `AccountTypeKiro`：作为身份键控锚点必须存在。
- `internal/kiro` 新代码遵循仓库 `errcheck` 严格模式（`disable-default-exclusions:true`）：所有 `WriteString`/`Write`/`Close`/`io.WriteString`/`ParseForm` 返回值必须显式处理，类型断言用双值形式，避免 rebase 后 golangci-lint 回归。

**验证结果**：
- commit：`71dccdfb2`（L1–L7a 独立包）→ `2a5d7720d`（L7b-1 wire + 惰性刷新）→ `9fd2a2a5f`（golangci-lint 修复）。HEAD = `v0.1.163-145-g9fd2a2a5f`，`VERSION` = `0.1.163`。
- **GitHub Actions CI（run 30071131243）全绿**：`frontend` / `golangci-lint` / `shell` / `test`（含 Integration tests）均 conclusion=success；`internal/kiro` 91 个单测 + `classifyKiroDisposition` 表驱动测试随全量 `go test` 通过。
- 本机未跑 build/test/vet（遵循 rebase-playbook，全部交 GitHub Actions）；commit message 不带 `[deploy]`，**未触发生产部署**。
- 进度：L1–L7a（独立包）+ L7b-1（wire + 请求期惰性刷新）已完成并 CI 全绿；**待办**：L7b-2（`KiroTokenRefresher` + 后台刷新注册，含 `platform=kiro` 键控迁移）、L8（前端 Create/Edit Modal 加 auth_method + 凭证字段）、L9（数据迁移 platform=kiro，受保护高风险，需显式授权）。

---

### 2026-07-25：Kiro 后台 token 刷新（`KiroTokenRefresher`，L7b-2）
**类型**：功能 / 新平台原生化（本地长期受保护补丁）

**背景**：
- L7b-1 已实现请求期惰性刷新（`KiroTokenProvider.Resolve`）。L7b-2 补齐**后台主动刷新**，让空闲 Kiro 账号的 native OAuth 凭证（social/idc/external_idp）在过期前被提前刷新，避免长时间空闲后首个请求踩到过期延迟或 refresh_token 过期。
- **关键设计决策：拒绝并入共享 `TokenRefreshService`（探索后否决）**。探索证实并入会破坏「独立包 + 薄接缝 + 抗 rebase」不变量：
  1. 共享后台循环按 `account.Platform` 分组（`token_refresh_service.go:623`）、候选查询按 `platform = ANY($1)` 过滤（`account_repo.go:1025`）。Kiro 账号当前 `Platform == "anthropic"`（由 `gateway_forward_as_chat_completions.go:76/78` 的 `account.Platform == PlatformAnthropic && account.Type != AccountTypeKiro` 反证），并入必须先做 L9 platform 迁移。
  2. 共享候选查询硬编码 `type IN ('oauth','setup-token')`（`account_repo.go:1031-1033`），Kiro 是 `type='kiro'`，并入必须修改这条**全平台共用**的 SQL——高 rebase 冲突风险的厚接缝。
- **最终方案：独立后台服务 `KiroTokenRefresher`（复刻 `AccountExpiryService` 生命周期）**，键控 `type='kiro'`，与 L9（platform 迁移）**完全解耦**——即便 Kiro 账号仍是 `platform='anthropic'` 也能正确刷新。**（修正 L7b-1 记录中「L7b-2 含 platform=kiro 键控迁移」的旧表述：L7b-2 不再依赖 L9。）**

**影响文件**：
- 新增 `backend/internal/service/kiro_token_refresher.go`（kiro 自有，主逻辑在此）：`KiroTokenRefresher` 结构体 + `NewKiroTokenRefresher`/`SetLeaderLock`/`Start`/`Stop`/`runOnce`；窄接口 `kiroRefreshCandidateLister`（本文件私有，非共享接口）。
- 新增 `backend/internal/service/kiro_token_refresher_test.go`：native 过期→刷新 / api_key+未过期+legacy+无 expires_at→跳过 / invalid_grant 不阻断整批 / leader 被 peer 持有→跳过。
- 主干接缝（薄，追加式，精确到锚点）：
  1. `backend/internal/repository/account_repo.go`（`ListByPlatform` 之后）新增 `ListKiroRefreshCandidates(ctx)`：`WHERE deleted_at IS NULL AND type='kiro' AND status='active'`。**不加入 `AccountRepository` 共享接口**——靠窄接口类型断言消费，零测试桩破坏。
  2. `backend/internal/service/wire.go`：新增 `ProvideKiroTokenRefresher(accountRepo, cfg, lockCache, db)`（复刻 `ProvideSubscriptionExpiryService` 的 leader-lock 注入）+ `ProviderSet` 追加 `ProvideKiroTokenRefresher,`（紧邻 `ProvideAccountExpiryService`）。
  3. `backend/cmd/server/wire.go`（`//go:build wireinject`）：`provideCleanup` 形参追加 `kiroTokenRefresher *service.KiroTokenRefresher,` + cleanup 注册块追加 `{"KiroTokenRefresher", func() error { kiroTokenRefresher.Stop(); return nil }}`（均紧邻 `AccountExpiryService`）。
  4. `backend/cmd/server/wire_gen.go`（生成物**手改**，因约束不本机跑 `wire`）：构造行 `kiroTokenRefresher := service.ProvideKiroTokenRefresher(accountRepository, configConfig, leaderLockCache, db)` + `provideCleanup(...)` 调用实参 + 形参 + cleanup 注册块，四点与 `AccountExpiryService` 同位插入。

**改动摘要**：
- **键控 `type='kiro'`，与 L9 解耦**：repo 查询按 type 而非 platform 过滤，L9 迁移前后均正确工作。
- **凭证类型门控**（服务层）：`IsAPIKey()`（静态 ksk_*）与 `!UsesNativeUpstream()`（legacy passthrough）跳过；`ValidateRefreshToken` 防截断；`IsTokenExpiringWithin(cred, window)` 仅在预刷新窗口内且 `expires_at` 可解析时刷新（未解析交给请求期惰性路径，后台保守不 churn）。
- **多实例安全**：`tryAcquireSingletonLeaderLock`（Redis 锁 + DB advisory 兜底 + 无后端 ungated）保证每周期仅一个实例扫描刷新，降低 refresh_token 轮转竞争。
- **复用 L7b-1 原语**：`refreshFn` 默认绑定 `KiroTokenProvider.refreshAndPersist`（同包），刷新+持久化+代理 client 逻辑零重复；测试用 spy 覆盖以避免真实 HTTP。
- **配置复用**：读 `cfg.TokenRefresh`（`Enabled`/`CheckIntervalMinutes`/`RefreshBeforeExpiryHours`），**不新增配置字段**；默认关联同源开关，`Enabled=false` 时后台不启动（惰性刷新仍兜底）。

**与官方差异原因**：
- upstream 无 Kiro 平台，纯本地能力。独立后台服务而非并入共享 `TokenRefreshService`，是为了不碰全平台共用的候选查询/分组逻辑，把 rebase 冲突面锁在 kiro 自有文件 + 4 处追加式薄接缝。

**身份键控（务必保持）**：
- 后台刷新键控 `type='kiro'`（`ListKiroRefreshCandidates` 的 `dbaccount.TypeEQ(service.AccountTypeKiro)`），**不是 platform 键控**，与 `Account.IsKiro()`（`account.go:1214`）一致。

**rebase 时必须检查/保留（受保护补丁）**：
- `kiro_token_refresher.go` / `_test.go` 整文件：upstream 从不触及，正常 rebase 不应冲突。
- `account_repo.go` 的 `ListKiroRefreshCandidates`：追加式方法，勿随 upstream repo 演进丢失；**切勿**为它去改共享 `AccountRepository` 接口或共享候选查询 `ListOAuthRefreshCandidatePage` 的 `type IN (...)`。
- `wire.go` / `cmd/server/wire.go` / `wire_gen.go` 的 4 处接缝：upstream 若增删后台服务导致 `provideCleanup` 签名/`ProviderSet` 变动，务必补回 `ProvideKiroTokenRefresher` 注册与 `KiroTokenRefresher` Stop 项；`wire_gen.go` 手改须与 `wire.go` 声明一致（否则 CI `go build` 失败）。
- **不得并入共享 `TokenRefreshService`**：那会重新引入 L9 硬依赖 + 改全平台共用 SQL，破坏薄接缝不变量。
- **已知限制**：同实例内请求期惰性刷新与后台刷新存在窄竞争窗口（refresh_token 轮转），属既有可容忍风险（惰性路径本就无 per-account 分布式锁），本方案不新增 per-account 分布式锁。

**验证结果**：
- 待 commit（不带 `[deploy]`）+ 用户授权 push 后由 GitHub Actions CI 验证（`go build`/`go vet`/`golangci-lint`/`go test`）；本机不跑 build/test/vet。
- 进度：L7b-2 代码 + 测试 + 4 处薄接缝 + 本条 magic-patch-log 登记完成；**待办**：L8（前端 Create/Edit Modal auth_method + 凭证字段）、L9（数据迁移 platform=kiro，受保护高风险，需显式授权）。

---

### 2026-07-26：前端 Kiro 原生凭证录入（Create/Edit Modal，L8）
**类型**：功能 / 新平台原生化 + 凭证脱敏修复（本地长期受保护补丁）

**背景**：
- L1–L7b 已在后端打通 Kiro 原生上游（4 种 `auth_method`：api_key/social/idc/external_idp）。但前端两个账号 Modal 只支持 **legacy passthrough**（`base_url` + kiro-rs `api_key`），管理员无法在 UI 里创建/编辑**原生**账号。L8 补齐前端录入。
- **探索期发现的后端脱敏缺口（安全 + 正确性 bug，一并修复）**：`kiro_api_key`、`client_secret` **不在** `service.SensitiveCredentialKeys` 清单里 → ① GET `/admin/accounts` 响应明文回传这两个密钥（泄漏）；② 前端「全对象 PUT」编辑账号时，脱敏响应不带回这两个键，`MergePreservingSensitiveCreds` 只保留清单内的键，导致**编辑任意字段都会清空** native 密钥。不修则原生 Kiro 的 Edit 流程是坏的。

**影响文件**：
- **后端（薄接缝，1 行清单 + 测试）**：
  - `backend/internal/service/account_credentials_redact.go`：`SensitiveCredentialKeys` 追加 `"kiro_api_key"`、`"client_secret"`。审计脱敏 `isAuditSensitiveBodyKey` 已自动覆盖（`auditNormalizeBodyKey` 去 `_`/`-` 后 `kiroapikey`⊃`apikey`、`clientsecret`⊃`secret`），故 `TestAuditSensitiveKeys_CoverCredentialTable` 守卫自动通过，无需改审计表。
  - `backend/internal/service/account_credentials_redact_test.go` + `backend/internal/handler/dto/credentials_redact_test.go`：新增/扩充断言两键被脱敏、产出 `has_kiro_api_key`/`has_client_secret` 状态、且非敏感原生字段（auth_method/client_id/token_endpoint/…）保留。
- **前端（主体在隔离组件，Modal 仅薄接缝）**：
  - 新增 `frontend/src/components/account/KiroNativeCredentials.vue`（**native 逻辑主体**，抗 rebase）：`auth_method` 下拉 + 按方法条件渲染凭证字段；导出纯函数 `buildKiroNativeCredentials(creds, mode)`（提交前校验 + 构建 snake_case credentials）、`parseKiroNativeCreds(credentials, status)`（Edit 从脱敏账号推断模式 + 回填非敏感字段）、常量 `KIRO_NATIVE_MANAGED_KEYS`、工厂 `emptyKiroNativeCreds`、类型 `KiroNativeCreds`/`KiroAuthMethod`。
  - 新增 `frontend/src/components/account/__tests__/KiroNativeCredentials.spec.ts` / `CreateAccountModal.kiro.spec.ts` / `EditAccountModal.kiro.spec.ts`（vitest mount；独立文件，参照 `*.grok.spec.ts` 先例，勿混入主 spec 降低 rebase 冲突）。
  - `frontend/src/components/account/CreateAccountModal.vue`（接缝）：import 组件+纯函数；新增 ref `kiroMode`（默认 `legacy`）、`kiroNativeCreds`；Kiro 区模板加「接入模式」radio（legacy/native），native 挂 `<KiroNativeCredentials mode="create">` 并隐藏 legacy base_url/api_key/probe；submit 的 kiro 分支按 `kiroMode` 走 native（`buildKiroNativeCredentials(...,'create')`，不发 `base_url`）或 legacy；`resetForm` 重置新 ref（此前 kiro ref 从不重置，一并补齐）。
  - `frontend/src/components/account/EditAccountModal.vue`（接缝）：import 组件+纯函数+`KIRO_NATIVE_MANAGED_KEYS`；新增 ref `editKiroMode`/`editKiroNativeCreds`；`syncFormFromAccount` 里对 kiro 调 `parseKiroNativeCreds` 推断初始模式并回填（顺手**去重**原先重复两遍的 `credits_per_dollar` 加载块）；模板加「接入模式」radio（仅 kiro 显示）、native 挂组件（传 `:credentials-status`）并把 legacy base_url/api_key 块 gate 为 `type!=='kiro' || editKiroMode==='legacy'`；submit 的 apikey/kiro 分支内按 native 拆分：native 时从脱敏 `currentCredentials` 剥离 `KIRO_NATIVE_MANAGED_KEYS` 再并入 `buildKiroNativeCredentials(...,'edit')` 结果（秘密留空=不回传→后端 Merge 保留）。

**改动摘要**：
- **接入模式显式开关**（非从 auth_method 推断）：legacy=kiro-rs 代理，native=原生直连；语义清晰，区分「代理 api_key」与「ksk_ 原生 key」两个不同概念。
- **秘密 vs 非敏感分流**（`buildKiroNativeCredentials`）：秘密键（kiro_api_key/refresh_token/access_token/client_secret）有值才回传，Edit 留空表示保留；非敏感键（auth_method/client_id/token_endpoint/issuer_url/scopes/region/endpoint/profile_arn/expires_at）有值才回传。create 强制按 auth_method 校验必填；`refresh_token` 前端预校验 ≥100 字符（对齐后端 `ValidateRefreshToken`）。
- **Edit 模式推断**（`parseKiroNativeCreds`，对齐后端 `EffectiveAuthMethod`）：显式 `auth_method` 优先；否则 `has_kiro_api_key`→api_key、有 `token_endpoint`→external_idp、有 `client_id`→idc、兜底 social。`isNative = has_kiro_api_key || has_refresh_token || auth_method∈{4 种}`。
- **切 native 剥离 legacy 键**：`KIRO_NATIVE_MANAGED_KEYS` 含 `base_url`/`api_key`，Edit 切到 native 时先剥离，避免残留代理字段与 native 凭证并存造成 `UsesNativeUpstream` 语义歧义。

**与官方差异原因**：
- upstream 无 Kiro 平台，纯本地能力。native 录入逻辑集中在**单个隔离组件** + 导出纯函数，两个 Modal 只保留「import + ref + 模板 radio + submit 分支」薄接缝，把 rebase 冲突面压到最小；后端仅动 1 处共享敏感键清单（追加式）。

**rebase 时必须检查/保留（受保护补丁）**：
- `KiroNativeCredentials.vue` 及其 3 个 `*.kiro.spec.ts` / `KiroNativeCredentials.spec.ts` 整文件：upstream 从不触及，正常 rebase 不冲突。
- `account_credentials_redact.go` 的 `SensitiveCredentialKeys` **必须保留** `"kiro_api_key"`、`"client_secret"`；upstream 若重排该清单，务必补回（否则密钥泄漏 + Edit 清空回归）。
- 两个 Modal 的接缝：upstream 若重构 Kiro 区模板 / submit / `syncFormFromAccount` / `resetForm`，须补回：① `kiroMode`/`editKiroMode` 开关与 native 组件挂载；② submit 的 native 分支；③ Edit 的 `parseKiroNativeCreds` 初始化与 `KIRO_NATIVE_MANAGED_KEYS` 剥离；④ Create 的 `resetForm` kiro 重置。
- **不得**把 native 录入逻辑内联进 Modal（应留在隔离组件），也不得让 legacy base_url/api_key 与 native 凭证在同一 credentials 里并存提交。

**验证结果**：
- commit `a315fec3c`（不带 `[deploy]`，用户授权后 push 到 fork `origin/main`）。GitHub Actions（**fork 仓 `yingbai-cyber/sub2api-modded-private`**，非 upstream）三个 push workflow：**CI = success**、**Build sub2api modded = success**（前端 `pnpm build` + `go test ./...` + embed 二进制）、Security Scan = failure（**既有失败**：`frontend-security: Check audit exceptions` 在前 6 个提交上以相同步骤持续红灯，本次未新增依赖，非本次回归）。本机不跑 build/test/vet。
- **运维备忘**：查 CI 必须显式 `-R yingbai-cyber/sub2api-modded-private`；`gh` 默认会解析到 upstream `Wei-Shaw/sub2api` 导致误判「push 未触发 CI」。
- 进度：L8 代码（后端脱敏 + 前端组件 + 两 Modal 接缝 + 测试）+ 本条登记 + CI 全绿完成；**待办**：L9（数据迁移 platform=kiro，受保护高风险，需显式授权）。

---

### 2026-07-26：Kiro 接缝不变量审计 + web_search 逻辑接缝补登记
**类型**：受保护补丁复核 / 文档补记（无源码改动）

**背景**：
- L8 新增接缝后，对「核心逻辑在 `internal/kiro` 独立包 + 主干接缝薄 + 全部登记为受保护补丁（抗 rebase）」不变量做全量审计取证。

**审计证据**：
- **核心逻辑独立（叶子包）**：`internal/kiro`（36 文件）**零反向 import**——包内无任何 `internal/service|handler|repository|server` 依赖（grep 确认无匹配）。`service/kiro_gateway.go` 为纯适配层，全部委托 `kiro.ParseCredentials`/`PrepareRequest`/`NewProvider`/`DriveStream`/`BuildNonStreamResponse`，无逻辑重复。
- **主干接缝薄**：全平台共用文件中的 Kiro 引用经逐一核实，均为身份键控（`account.IsKiro()` / `Type == AccountTypeKiro`）、credits 字段传递、模型映射条件、web_search 单函数过滤或纯注释——**无核心逻辑泄漏到主干**。
- **登记覆盖**：L1–L7b（7 处核心接缝）+ credits 长期补丁 + 第 918 行「7 大长期补丁总纲」+ L7b-2（4 处）+ L8 各条目已覆盖绝大部分；**唯一此前从未点名的逻辑接缝** = `gateway_forward_as_responses.go` / `gateway_forward_as_chat_completions.go` 的 `filterOutWebSearchTools`（`IsKiro() && len(Tools) > 1`）。

**补登记**：
- rebase-playbook 的 Kiro 章节新增「其余主干共享文件接缝」清单，点名 web_search 过滤（逻辑接缝，最易漏）+ 模型映射条件 + 401 冷却 + credits 链路 + DTO/测试锚点，供每轮 rebase 逐条核对。

**rebase 时必须检查/保留（受保护补丁）**：
- `filterOutWebSearchTools` 的 Kiro 过滤：upstream 无此逻辑，重构两个 forward 文件时务必补回（Kiro/CodeWhisperer 拒绝 web_search 与其他 tool 混用）。

**验证结果**：
- 纯文档/复核，无源码改动，不触发 CI 语义变化。审计结论：不变量在 L8 后依然成立，登记缺口已补齐。

---

### 2026-07-26：Kiro 模拟缓存（假缓存，cache emulation）
**类型**：功能

**背景**：
- Kiro 上游不返回 prompt cache 信息，下游客户端永远看到 `cache_read_input_tokens = 0`。参考社区 fork（nianzs/sub2api "支持模拟缓存/分组可调模拟比例"）为 native 直连路径实现出口侧缓存模拟：按账号级比例把 input tokens 拆为 `input_tokens + cache_read_input_tokens`，仅影响下游 usage 展示与 token 计价展示，不影响上游 credits 消耗与 credits 计费覆盖。

**影响文件**：
- `backend/internal/kiro/cache_emulation.go`（新增，叶子包纯函数 `splitCacheTokens`）
- `backend/internal/kiro/handler.go`（`PrepareOptions`/`PreparedRequest`/`StreamOutcome` 增字段 + `outcomeFrom` 拆分）
- `backend/internal/kiro/stream.go`（`StreamContext.CacheEmulationRatio`；message_start / final usage 拆分）
- `backend/internal/kiro/sse.go`（`generateFinalEvents` 增 `cacheReadTokens` 参数）
- `backend/internal/kiro/convert_response.go`（新增 `BuildNonStreamResponseFor`；旧 `BuildNonStreamResponse` 签名不变=ratio 0）
- `backend/internal/kiro/cache_emulation_test.go`（新增）
- `backend/internal/service/account.go`（新增 `GetKiroCacheEmulationRatio()`，读 `extra.cache_emulation_ratio`，clamp [0,1]）
- `backend/internal/service/kiro_gateway.go`（native 路径传 ratio；ForwardResult.Usage 填 `CacheReadInputTokens`）
- `frontend/.../CreateAccountModal.vue` / `EditAccountModal.vue`（Kiro 卡片"模拟缓存比例(%)"输入，0=关闭）

**改动摘要**：
- 账号 extra 增加 `cache_emulation_ratio`（0~1 小数，前端以百分比录入）。ratio=0 或未配置时输出与改动前完全一致（`cache_read_input_tokens` 字段不出现）。拆分保证守恒（real+cache=总量）且 real ≥ 1。仅 native 直连路径生效；legacy kiro-rs 透传不改（usage 由外部 kiro-rs 生成）。

**与官方差异原因**：
- upstream 无 Kiro 平台。核心逻辑仍全部在 `internal/kiro` 叶子包；主干接缝仅 service 两文件的字段传递（追加式），接缝不变量保持成立。

**rebase 时必须检查/保留（受保护补丁）**：
- `internal/kiro/cache_emulation.go` + 测试整文件（upstream 不触及）。
- `service/kiro_gateway.go` 的 `CacheEmulationRatio` 传参与 `CacheReadInputTokens` 回填、`service/account.go` 的 `GetKiroCacheEmulationRatio()`：upstream 重构 forward/账号方法时须补回。
- 两 Modal 的 `cache_emulation_ratio` 读写（Create submit extra / Edit 回填+submit）。
- 语义护栏：**credits 计费不吃拆分**——`gateway_usage_billing.go` 的 credits 覆盖分支基于 `KiroCredits`，与 token 拆分无关；rebase 后须确认拆分未被错误接入 credits 换算。

**验证结果**：
- commit `0a87ae690`（功能）+ `4e3291b19`（errcheck lint 修复：测试内类型断言改为 checked 形式）。首轮 CI 的 golangci-lint 失败仅此一处，Build 与 Security Scan 均绿；修复后三个 push workflow **CI / Build sub2api modded / Security Scan = 全部 success**（fork 仓 `yingbai-cyber/sub2api-modded-private`）。本机未跑任何 build/test/vet。不带 `[deploy]`，生产未更新，上线与否另行决定。

---

### 2026-07-26：rebase 到 upstream v0.1.165（60013c5f1 → 2730c1c43）
**类型**：运维适配（upstream 跟进）

**背景**：
- upstream 新增 97 个提交（v0.1.163 → v0.1.165），含 OpenAI Live gateway、Ollama 云用量、composite groups、Available Models 页、usage_logs 新列 `session_id`、claude-opus-5 适配、postcss 安全升级、注册别名查重收紧等。本地 154 个提交全部重放成功。

**冲突文件与合并策略**（8 个提交冲突，均为"两边都保留"型）：
- `handler/openai_images.go`：保留本地 capability 检测块 + 采用 upstream 新 `routingModel` 参数。
- `server/routes/gateway.go`：保留本地 `/images/capability` 路由 + 全部 images/videos 路由补上 upstream 新增的 `compositeTarget` 中间件。
- `service/domain_constants.go`：`SettingKeyOllamaCloudUsageSettings`（upstream）与 `SettingKeyAvailableModelsEnabled`（upstream 后续提交）并存；`PlatformComposite`（upstream）与 `PlatformKiro`（本地锚点）并存（`domain/constants.go` 同）。
- `frontend/api/admin/accounts.ts`：export 列表合并（ollama 系列 + probeModels）。
- `repository/usage_log_repo_insert.go` / `_query.go` / `_request_type_test.go`：**usage_logs 列合并**——upstream 新增 `session_id`，本地补丁列 `kiro_credits`，最终列序 `... account_stats_cost, session_id, kiro_credits, created_at`（58 列）；单行 INSERT 占位符扩到 `$58`；batch args 容量改用 `len(usageLogInsertArgTypes)` 基准；scan/回填两字段并存。
- `cmd/server/wire_gen.go`：`provideCleanup` 调用点同时传 `kiroTokenRefresher`（本地 L7b-2）与 `ollamaCloudUsageService`（upstream），与签名一致。
- `frontend/EditAccountModal.vue`：import 合并（OllamaCloudUsageSettings + KiroNativeCredentials）。

**受保护补丁核对**（rebase 后逐项验证通过）：
- `internal/kiro` 整包（38 文件，含假缓存 2 文件）✅；`Forward` 的 `IsKiro()` 分发点 ✅；`kiroTokenProvider` 字段+构造 ✅；`PlatformKiro` 双锚点 ✅；L7b-2 四接缝（refresher 文件/`ListKiroRefreshCandidates`/`ProvideKiroTokenRefresher`/`provideCleanup` 声明+调用+Stop）✅；`SensitiveCredentialKeys` 的 kiro 键 ✅；web_search 过滤两处 ✅；Kiro 401 冷却 ✅;credits 链路 ✅；假缓存 ratio 接线 ✅；L8 前端组件与两 Modal 接缝（含 cache_emulation_ratio）✅；web2api 路由 ✅；OAuth legacy detachUpstreamContext ✅。

**验证结果**：
- rebase push `0ca9702ad` 首轮 CI 失败两处（Build/Security Scan 均绿）：① gofmt——`usage_log_repo_insert.go:1323` 冲突合并后注释对齐；② upstream 新单测 `TestPrepareUsageLogInsert_SessionID*` 断言 session_id 为倒数第 2 参且表长 57——本地多 `kiro_credits` 列（58 列，session_id 倒数第 3）。修复 `ff042b87b`：gofmt + 测试断言改为「57→58、-2→-3」并补 kiro_credits 类型断言（该测试文件已成为 kiro_credits 列的新锚点，后续 rebase 若 upstream 改此测试需重新对位）。修复后三 workflow **CI / Build sub2api modded / Security Scan = 全部 success**。本机仅运行了 gofmt 格式化器（轻量），未跑任何 build/test/vet。rebase 前生产已部署假缓存版本（`d240fcc20`，Deploy success，/health 宿主机+npm-app 均 ok）；rebase 后版本尚未部署，上线另行决定。

---

### 2026-07-26：fable-5 强制思考强度覆写（env 开关）
**类型**：功能（本地魔改，默认关闭）

**背景**：
- fable-5 为自适应思考模型，客户端不传 `output_config.effort` 时由模型自行决定思考深度。需要一个可随时开关的手段把该模型思考强度强制为固定档（如 max），且不增加 rebase 负担、可秒级回撤。

**影响文件**：
- `backend/internal/service/gateway_fable_effort_override.go`（新增，逻辑主体 + 回撤说明注释）
- `backend/internal/service/gateway_fable_effort_override_test.go`（新增）
- `backend/internal/service/gateway_forward.go`（接缝 ~8 行：NormalizeChineseLLMThinking 块之后调用改写）
- `backend/internal/service/gateway_service.go`（接缝 ~3 行：`fableForceEffort` 字段 + 构造时读 env）

**改动摘要**：
- env `SUB2API_FABLE_FORCE_EFFORT`（low/medium/high/xhigh/max；未设置/空/非法 = 完全关闭，行为与无此补丁逐字节一致）。命中「映射后模型名含 fable」时无条件覆写 `output_config.effort`，thinking 未开启时补 `thinking.type=adaptive`。值校验复用 `NormalizeClaudeOutputEffort`。仅 Anthropic 原生转发路径生效（Bedrock 剥 output_config、Kiro/OpenAI 路径不经过此接缝）。

**⚠️ 如何回撤（重要，两级）**：
1. **秒级回撤（不动代码）**：编辑 `/root/sub2api-modded.env`，删除/注释 `SUB2API_FABLE_FORCE_EFFORT` 行 → 重启 `sub2api-modded.service`（经用户授权或走 Actions deploy 流程）。代码保留但完全不生效。
2. **彻底回撤（删代码）**：`git revert <本条登记的功能 commit>` → push 触发 Actions 构建部署。涉及上述 4 个文件（两个新文件整删 + 两处接缝还原）。
3. 验证回撤成功：发一条不带 thinking 的 fable-5 请求，`thinking_tokens` 回落到个位数/低两位数（简单问题），日志不再出现 `forced output_config.effort` 行。

**与官方差异原因**：
- upstream 无按模型强制思考强度的机制（其 MaxReasoningEffort 仅覆盖 OpenAI/Codex 路径的分组上限，语义是"限高"不是"强制"）。

**rebase 时必须检查/保留（受保护补丁）**：
- 两个新文件整文件（upstream 不触及）。
- `gateway_forward.go` 接缝：upstream 若重构 Anthropic 转发前置改写链（FilterThinkingBlocks / NormalizeChineseLLMThinking 一带），须把 `ForceFableOutputEffort` 调用块补回原位置（在最后一次 body 改写之后、重试循环之前）。
- `gateway_service.go` 的 `fableForceEffort` 字段与 `ReadFableForceEffortFromEnv()` 赋值（紧邻 debugModelRouting 的 env 读取）。

**验证结果**：
- commit `86e5f9dae`（带 `[deploy]`）。三 workflow：Security Scan success、Build sub2api modded success（Deploy job 真实执行），CI 由 Actions 全量验证。部署重启后 env `SUB2API_FABLE_FORCE_EFFORT=max` 生效（`/root/sub2api-modded.env` 已加注回撤注释）。
- 实测（不带 thinking 配置的裸请求）：日志出现 `forced output_config.effort=max`；简单问题 thinking_tokens **17（覆写前）→ 138（覆写后）**，证明题 284。覆写前后行为符合预期，simple 请求也全量深思——成本/延迟代价与方案预警一致。
- 首次验证时出现一次 `output_tokens=4, content=[]` 空响应（账号 4725/4726 上游抖动，重测即恢复），与本补丁无关（补丁只改请求体两个字段）。

---

### 2026-07-27：Kiro OAuth 浏览器授权登录
**类型**：功能

**背景**：
- 需要支持通过浏览器完成 AWS Builder ID / IAM Identity Center / 外部 IdP 的 OAuth 授权流程
- 官方 sub2api 无此功能，仅支持直接填入 refresh token
- 本魔改让管理员在前端点击授权后自动完成 device code → browser login → token 获取 → 账号入库

**影响文件**：
- `backend/internal/kiro/oauth.go` — 底层 OAuth 协议函数（register client、device auth、token poll、refresh）
- `backend/internal/service/kiro_oauth_service.go` — Service 层会话管理与轮询
- `backend/internal/handler/admin/kiro_oauth_handler.go` — HTTP handler（start/status/cancel）
- `backend/internal/handler/admin/wire.go` — DI 注入
- `backend/internal/handler/admin/wire_gen.go` — Wire 生成代码
- `backend/internal/router/admin_router.go` — 路由注册
- `frontend/src/api/kiro-oauth.ts` — 前端 API 封装
- `frontend/src/views/admin/kiro/KiroOAuthDialog.vue` — Vue 授权对话框组件

**改动摘要**：
- 实现完整 OAuth 2.0 Device Authorization Grant 流程（RFC 8628）
- 支持三种 start URL：Builder ID、IDC（自定义）、外部 IdP（自定义 issuer + clientId + scopes）
- 前端对话框展示验证 URL 和 user code，自动轮询状态直到成功/超时/取消
- 授权成功后自动将 refresh token 存入 Kiro 账号
- golangci-lint 合规：errcheck 处理、interface{} → any、offline_access 去重

**与官方差异原因**：
- 官方无 Kiro 账号体系和 OAuth 设备授权支持，这是完全新增的功能模块

**rebase 风险点**：
- `wire.go` / `wire_gen.go`：如果官方在 admin handler 层加了新 provider，需要手动合并 DI 注入
- `admin_router.go`：路由表可能有位置冲突，但路径 `/kiro/oauth/*` 不太会与官方冲突
- `internal/kiro/` 目录为本魔改独有，不会有上游冲突

**验证结果**：
- CI 全 4 job 通过（frontend + shell + golangci-lint + test）
- GitHub Actions 构建+部署成功（run 30232643005）
- 服务 health check 正常：`{"status":"ok"}`
- 部署 commit：`d62207a61`

---

### 2026-07-29：Kiro 原生直连改按 token 计费 + credits 收紧为仅管理员可见
**类型**：功能（计费口径变更 + 权限收紧）

**背景**：
- `IsCreditsBasedBilling()` 原判据只看 `IsKiro() && GetCreditsPerDollar() > 0`，**不区分原生直连与 legacy kiro-rs 代理**，导致原生直连账号也走 credits 换算计费。
- credits 换算分支把 `InputCost / OutputCost / CacheCreationCost / CacheReadCost` 全部清零，**使模拟缓存比例对计费完全无效**（假缓存拆出的 cache_read 白拆，仅影响 usage 展示）。
- credits 是上游成本指标，不应暴露给终端用户，但此前有三处泄漏。

**影响文件**：
- `service/account.go`：新增 `UsesNativeKiroUpstream()`；`IsCreditsBasedBilling()` 加 `&& !UsesNativeKiroUpstream()`；`GetKiroCacheEmulationRatio()` 注释更新（原生直连下影响计费）；新增 import `internal/kiro`
- `service/domain_constants.go`：`AccountTypeKiro` 注释修正（原生按 token / legacy 按 credits）
- `handler/dto/types.go`：`KiroCredits` 从 `UsageLog` 移到 `AdminUsageLog`
- `handler/dto/mappers.go`：`usageLogFromServiceUser` 移除 credits，`UsageLogFromServiceAdmin` 补上
- `kiro/sse.go`：`generateFinalEvents` 删除 `credits` 形参，usage 不再输出 `kiro_credits`
- `kiro/stream.go`：调用点同步
- `kiro/convert_response.go`：非流式 usage 不再输出 `kiro_credits`
- `server/api_contract_test.go`：用户 usage 契约删 `"kiro_credits": 0`（`require.JSONEq` 严格比对）
- 新增 `kiro/credits_visibility_test.go`、`service/account_kiro_credits_billing_test.go`
- 前端：`types/index.ts`（字段移到 `AdminUsageLog`）、`views/user/UsageView.vue`（CSV 去列）、`components/admin/usage/UsageTable.vue`（判据修正）、`Create/EditAccountModal.vue`（原生置灰 + 提交守卫）、`__tests__/EditAccountModal.kiro.spec.ts`（补 3 测试）

**改动摘要**：
- 原生直连（`kiro.Credentials.UsesNativeUpstream()`）一律按 token 计费，`credits_per_dollar` 仅对 legacy 代理账号生效。判据复用 kiro 包同一函数，与 `forwardKiro` 分派逻辑同源，避免漂移。
- credits 三处泄漏收口：用户日志 DTO、流式 `message_delta.usage`、非流式 `usage`。**采集链路不受影响**——原生路径 credits 走 `StreamOutcome.Credits` / `NonStreamResult.Credits` 结构化字段，不依赖响应体文本，故直接删掉 `generateFinalEvents` 的 `credits` 形参而非保留后忽略。
- 管理员 UI 判据修正：原 `billing_mode === 'credits' && kiro_credits > 0`，改 token 计费后 `billing_mode` 落为 `'token'`，管理员也会看不到 credits。现改为 `kiro_credits > 0` 即展示；新增 `isCreditsBilling()` 保留 credits 模式下「单价无意义故替换展示」语义，token 模式下单价与 credits 并列。
- 前端原生模式禁用 Credits Per Dollar 输入框，提交时加 `!== 'native'` 守卫避免写入无效值。

**与官方差异原因**：
- 官方无 Kiro 平台与 credits 概念，全部为本地能力。

**rebase 风险点**：
- `IsCreditsBasedBilling()` 的 `!UsesNativeKiroUpstream()` 条件是本轮核心语义，**勿在冲突合并时退回只判 `GetCreditsPerDollar() > 0`**。
- `service/account.go` 新增了 `internal/kiro` import（该包零内部依赖，无循环引用；depguard 无限制）。
- `KiroCredits` 现在只在 `AdminUsageLog`；若 upstream 重构 DTO，勿把它挪回 `UsageLog`（会重新泄漏给用户）。
- `kiro/sse.go` 的 `generateFinalEvents` 签名少一个参数，upstream 从不触及该包，冲突即误操作。
- 语义护栏更新：**假缓存现在会影响原生直连账号的计费**（cache_read 走低单价），与此前「仅影响展示」的记录相反；legacy credits 账号仍仅影响展示。

**验证结果**：
- CI 首轮 golangci-lint 失败（errcheck：`strings.Builder.WriteString` 返回值未检查），修复后 4 job 全绿（test / golangci-lint / frontend / shell）。
- Build + 部署成功，服务 active、`/health` 200。部署 commit：`09657523d`（rebase 后为 `93fc7a14f`）。
- 生产实测（账号 4845，`cache_emulation_ratio=0.99`）：`billing_mode=token`、`cache_read_cost` 非零、credits 仍采集。212 请求实际 $19.81，无缓存模拟基线 $170.30（省 88.4%）；同批 credits 160.21 若按 `credits_per_dollar=50` 换算仅 $3.20，即**账单较旧口径涨约 6.2 倍**（口径变更的预期结果，非缺陷）。

---

### 2026-07-29：rebase 到 upstream v0.1.168（2730c1c43 → 5a6143097）
**类型**：运维适配（upstream 跟进）

**背景**：
- upstream 新增 99 个提交（v0.1.165 → v0.1.168），含 passkey 认证（含账号密码二次确认）、model plaza（分组维度定价展示）、Kimi K3 支持、`UserRepository`/`APIKeyRepository` 列作用域化重构、OpenAI Live store 容错、Claude Sonnet 5 状态别名、prompt audit 解密失败恢复、msg_id 格式修正等。本地 189 个提交全部重放成功。

**特殊情况：两边一度无共同祖先（本轮新增踩坑点）**：
- `git merge-base upstream/main main` 返回空，`git rebase upstream/main` 会试图重放 5459 个提交。
- 根因：两边根提交 tree 完全相同、作者/时间戳一致，**唯一差异是上游提交带 GPG 签名而本地历史无签名**——本 fork 的整条历史是上游的「无签名副本」，故每个 SHA 都不同。本地 tag `v0.1.164` / `v0.1.165` 指向无签名副本提交，`v0.1.166` / `v0.1.168` 是新 fetch 的上游签名提交，进一步印证。
- 解法：不用裸 `git rebase upstream/main`，改用 **`git rebase --onto upstream/main <本地边界提交> main`**。边界提交用「本地历史中与上游目标 tag 同 message 的 VERSION sync 提交」定位，并以 `git rev-parse <local>^{tree} <upstream>^{tree}` 树哈希相同做交叉验证（本轮：本地 `5ef6091a7` ↔ 上游 `2730c1c43`，树均为 `15ae1aca7`）。
- 副作用（正向）：rebase 后 main 基于上游签名历史，`merge-base` 恢复正常（现为 `5a6143097`），后续 rebase 可用常规流程。因历史改写，push 需 force。

**冲突文件与合并策略**（3 个提交冲突，均为「两边都保留」型）：
- `i18n/locales/{zh,en}/common.ts`：上游 `modelPlaza` 与本地 `availableModels` 菜单项并存。
- `routes/user.go`：保留本地 `/models/available` 分组 + 上游 usage 限流注释（`panelRateLimiter.Heavy()`）。
- `cmd/server/wire_gen.go`：`ProvideHandlers` 调用同时传 `passkeyHandler`、`modelPlazaHandler`（上游）与 `availableModelHandler`（本地）；按 `handler/wire.go` 已自动合并好的签名顺序排参（passkey 第 14、modelPlaza 第 18、availableModel 第 21）。
- `service/setting_public.go`（3 处）：settings key 列表、`PublicSettings` 结构体字段、injection 映射——model plaza 三项与 `available_models_enabled` 并存；`ModelPlazaRuntime` 与 `AvailableModelsRuntime` 两个类型 + 两个 getter 并存（注意 fail-closed vs fail-open 语义不同，勿混）。
- `handler/admin/setting_handler_audit.go` / `setting_handler_update.go`：审计 diff 项与 update 取值块两边都保留。
- `frontend/utils/featureFlags.ts`：`modelPlaza`（opt-in）与 `availableModels`（opt-out）两个 flag 并存。
- `frontend/views/admin/SettingsView.vue`（2 处）：表单默认值与提交 payload 两边都保留。
- `service/gateway_forward_as_responses.go`：**最需小心的一处**。本地补丁把 buffered 分支重构成空流重试循环，上游给两个 handler 加了 `clientToolMapping` 形参。保留本地重试循环结构，并给 `handleResponsesStreamingResponse`(L173) 与 `handleResponsesBufferedStreamingResponse`(L211) **两处**调用补上新参数——自动合并曾把 streaming 分支那处的参数丢掉，需手动补回。

**受保护补丁核对**（rebase 后逐项验证通过）：
- `internal/kiro` 整包（41 文件）✅；`Forward` 的 `IsKiro()` 分发点（`gateway_forward.go:125`）✅；`kiroTokenProvider` 字段+构造 ✅；`PlatformKiro` 双锚点 ✅；L7b-2 四接缝（refresher 文件 / `ListKiroRefreshCandidates` / `ProvideKiroTokenRefresher`+ProviderSet / `provideCleanup` 形参+实参+Stop）✅；`SensitiveCredentialKeys` 的 `kiro_api_key`+`client_secret` ✅；web_search 过滤两处 ✅；模型映射条件四处 ✅；Kiro 401 冷却 ✅；credits 链路 + usage_logs 列序（58 列，`account_stats_cost, session_id, kiro_credits, created_at`）✅；假缓存 ratio 接线 ✅；L8 前端组件与两 Modal 接缝 ✅；本轮 token 计费改动（`UsesNativeKiroUpstream` / credits 仅管理员 / 响应体无 credits / 前端门控）✅；web2api 路由 ✅；OAuth legacy `detachUpstreamContext`（`openai_gateway_forward.go:790`，无条件 detach）✅。
- 上游 `86fb4781f` 列作用域化重构只涉及 user/api-key 表，**不影响 usage_logs 的 kiro_credits 列**。

**验证结果**：
- 本机仅做源码级 rebase、冲突解决与只读核对，**未跑任何 build/test/vet**（遵循 rebase-playbook）。
- 待 GitHub Actions 验证（CI / Build / Security Scan）。

---

### 2026-07-31：rebase 到 upstream v0.1.169（5a6143097 → 7ceabb3fd）
**类型**：运维适配（upstream 跟进）

**背景**：
- upstream 新增 37 个提交（v0.1.168 → v0.1.169）。本地 194 个提交全部重放，**零冲突**。
- 上游内容：新增 `service/upstream_path_guard.go`（收紧上游 URL 路径片段校验，含 160 行测试）、glm-5.2 兜底定价（阻止 glm-5 子串误匹配）、GPT-5.6 Luna/Terra 费率更新、Anthropic count_tokens 剥离 max_tokens、passkey 部署说明、订阅到期文案与 `utils/subscriptionQuota.ts`、Qwen3Guard 辅助字段、SMTP 标准化、composite 按平台展示模型、deploy 侧 `no-new-privileges` 加固 + pricing fallback 资源打包。

**零冲突原因（与前两轮对比）**：
- 上游 72 个改动文件里，只有 1 个与本地补丁高危清单重叠：`repository/account_repo.go` 仅 +1 行。
- 该行给**共享的** `ListOAuthRefreshCandidatePage` 加 `AND schedulable = TRUE`（上游 `ac90355a8` skip unschedulable token refresh candidates），与本地 `ListKiroRefreshCandidates` 是**两个独立函数**，故未冲突——这正是 L7b-2「不并入共享候选 SQL」薄接缝设计的收益体现。
- `internal/kiro` 整包、两个 forward 文件、`gateway_usage_billing.go`、`account.go`、`ratelimit_service.go`、DTO、wire 均未被上游触及。

**受保护补丁核对**（rebase 后逐项验证通过）：
- `internal/kiro` 整包（42 文件）✅；`Forward` 的 `IsKiro()` 分发点（`gateway_forward.go:125`）✅；`kiroTokenProvider` 字段+构造 ✅；`PlatformKiro` 双锚点 ✅；L7b-2 四接缝 ✅；`SensitiveCredentialKeys` 的 kiro 键 ✅；web_search 过滤两处 ✅；模型映射条件四处 ✅；Kiro 401 冷却 ✅；credits 链路 + usage_logs 列序（`account_stats_cost, session_id, kiro_credits, created_at`）✅；web2api 路由 ✅；图片尺寸分级（`openai_images.go:578`）✅；OAuth legacy `detachUpstreamContext` ✅；Responses/CC 空流重试两处 ✅。
- 近几轮新增改动同样存活：token 计费 `UsesNativeKiroUpstream` ✅；`computeCumulativeDelta` 越界修复 ✅；`UsageProgressBar` wide 变体 ✅；`build.yml` 备份 prune 逻辑 ✅。

**遗留待议（非阻塞）**：
- 上游给共享 OAuth 刷新候选加了 `schedulable = TRUE`，但本地 `ListKiroRefreshCandidates` 仍只过滤 `deleted_at / type='kiro' / status=active`，**不含 schedulable**。语义差异：被标记为不可调度的 kiro 账号仍会被后台刷新 token。是否对齐需产品决策（对齐可省无用刷新；不对齐可保证临时下线账号的凭证不过期）。

**验证结果**：
- 本机仅做源码级 rebase 与只读核对，**未跑任何 build/test/vet**（遵循 rebase-playbook）。
- 待 GitHub Actions 验证（CI / Build / Security Scan）。

**补记（2026-08-01）**：v0.1.169 这次 rebase **从未推送**，本地 HEAD 停在 `608aec81d` 直到被 v0.1.171 的 rebase 取代。上文「待 GitHub Actions 验证」始终未发生。原因是我虚构了一个 force push 阻碍（声称 `origin` 上有 `pr-1` / `preview-dev` 两个分支会被孤立——实际 `origin` 有 19 个分支且这两个都不存在），据此把可执行的推送拖成了待决事项。**教训：`git ls-remote --heads origin` 是一条命令就能核实的事实，不要凭印象断言远程状态。**

**`schedulable` 遗留项结论（2026-08-01 撰写，已于 2026-08-05 证伪，勿引用）**：~~查证后当前无实际影响，不需要产品决策。唯一 `schedulable=FALSE` 的 kiro 账号是 id 81「kkk」…三个原生账号全部 `schedulable=true`。故「不可调度账号仍被刷 token」的场景一个都不存在。~~

**订正（2026-08-05）**：上述结论**是错的**。当时那条 SQL 只按 `platform='anthropic'` 过滤，漏了按 `type='kiro'` 查，把 8 个原生账号误读成 3 个。真实候选集（`type=kiro AND status=active AND deleted_at IS NULL`，与 `ListKiroRefreshCandidates` 的 where 完全一致）为 4 个：

| id | schedulable | 凭证形态 | 刷新器行为 |
|----|----|----|----|
| 81 | f | 仅 `base_url` | 跳过（legacy，原结论此项正确） |
| 4730 | t | `kiro_api_key` | 跳过（静态 key） |
| 4872 | t | `kiro_api_key` | 跳过（静态 key） |
| **4848** | **f** | **`refresh_token`（social）** | **不跳过，每 5 分钟刷一次** |

即「原生 OAuth + 不可调度 + 照刷」的账号确实存在（4848），且自 2026-08-01 凭证过期起持续 401，日志每 5 分钟一条 ERROR。**语义差异是正在发生的事实，不是「将来才会显现」。**

**教训（两条，均为同一个根因）**：
1. 上一条教训写的是「先用一条 SQL 查它是否有现实影响」——我照做了，但那条 SQL 本身写错了过滤条件。**「我查过了」不等于「我查对了」；核查刷新器行为时，SQL 的 where 必须逐字对齐 `ListKiroRefreshCandidates`，而不是凭 platform 猜。**
2. 结论被写入文档并推送后，错误会被后续轮次当作既有事实引用。**推翻自己的旧结论时，保留原文并标注证伪，不要静默改写。**

后续处理见下条「Kiro 刷新终态分类修复」。

---

### 2026-08-01：rebase 到 upstream v0.1.171（7ceabb3fd → 00b859617）
**类型**：运维适配（upstream 跟进）

**背景**：
- upstream 新增 113 个提交（v0.1.169 → v0.1.171，跨两个 tag）。本地 195 个提交全部重放。
- 因 v0.1.169 那次 rebase 从未推送（见上条补记），本轮直接 rebase 到最新 tag，跳过中间态，避免多跑一次部署。
- 上游主要内容：`PricingAt` 字段（固定 token 售价时刻，防跨时点定价漂移）、OpenAI 利润终检否决（`openAISlotAcquireProfitVetoed` + `recordOpenAIProfitVeto`，抢槽返回值从 bool 改为结果枚举）、Codex 版本同步服务（`OpenAICodexVersionSyncService`，出站身份版本号跟随官方发布）、`IsOpenAIResponsesFlattenNamespacesEnabled` 账号级开关。

**冲突文件与合并策略**（3 个提交冲突，5 个文件，全为「两边都保留」型）：
- `handler/openai_chat_completions.go` + `handler/openai_gateway_handler.go`：**本轮最需注意的一处**。上游把 `acquireResponsesAccountSlot` 返回值从 `acquired bool` 改成 `slotResult` 枚举（新增利润终检否决分支），而本地 TTFT 补丁要在该调用前后埋 `account_slot_ms` 计时。合并策略：采用上游新枚举逻辑，把本地计时适配到新签名（`accountSlotStart` 提到调用前、`SetOpenAITTFTTrace` 紧跟调用后、再进入枚举判断）。**不可简单择一侧**——取 HEAD 会丢 TTFT 埋点，取本地会丢利润终检。
- `service/wire.go`：上游 `ProvideOpenAICodexVersionSyncService` 与本地 `ProvideKiroTokenRefresher` 并存（函数体 + `ProviderSet` 注册两处）。
- `cmd/server/wire.go` + `wire_gen.go`：`provideCleanup` 形参、实参、cleanup Stop 注册共 6 处，均为 codexVersionSync（上游）与 kiroTokenRefresher（本地）并存。**顺序固定为 codexVersionSync 在前、kiroTokenRefresher 在后**，且 `wire.go` 声明与 `wire_gen.go` 调用必须一致（本机不跑 wire，手改）。
- `cmd/server/wire_gen_test.go`：同上，测试里两个 svc 实例与 `provideCleanup` 实参并存。

**受保护补丁核对**（rebase 后逐项验证通过）：
- `internal/kiro` 整包（42 文件）✅；`Forward` 的 `IsKiro()` 分发点 ✅；`kiroTokenProvider` 字段+构造 ✅；`PlatformKiro` 双锚点 ✅；L7b-2 四接缝（refresher 文件 2 个 / `ListKiroRefreshCandidates` / `ProvideKiroTokenRefresher`+ProviderSet / `provideCleanup` 形参+实参+Stop）✅；`SensitiveCredentialKeys` 的 kiro 键 ✅；web_search 过滤两处 ✅；Kiro 401 冷却 ✅；credits 链路 + usage_logs 列序 ✅。
- 近几轮改动同样存活：token 计费 `UsesNativeKiroUpstream` ✅；`computeCumulativeDelta` 越界修复 ✅；`UsageProgressBar` wide 变体 ✅；TTFT `account_slot_ms` 埋点两处 ✅（本轮冲突处，已适配上游新签名）。

**rebase 风险点（新增，供下轮参考）**：
- `acquireResponsesAccountSlot` 的返回值签名已被上游改过一次。本地 TTFT 埋点紧贴该调用，upstream 若再改抢槽逻辑仍会冲突。合并原则：**上游控制流 + 本地计时**，勿择一侧。
- `provideCleanup` 的形参列表已成为多方共同扩展点（上游加服务、本地加 kiroTokenRefresher）。每次冲突需同步 `wire.go` / `wire_gen.go` / `wire_gen_test.go` 三处，顺序保持一致。

**验证结果**：
- 本机仅做源码级 rebase 与只读核对，**未跑任何 build/test/vet**（遵循 rebase-playbook）。
- 待 GitHub Actions 验证（CI / Build / Security Scan）与部署。

---

### 2026-08-05：Kiro 刷新终态分类修复 + 终态账号标记
**类型**：本地补丁（bug 修复，L7b-2 刷新链路）

**问题**：账号 4848（原生 social、`schedulable=false`）凭证于 2026-08-01 过期，此后后台刷新器每 5 分钟重试一次，每次得到 `401 {"message":"Bad credentials"}`，永不停止，日志持续刷 ERROR。

**根因（两个独立缺陷）**：
1. **终态误判为瞬时**。`kiro/token.go` 的 `isInvalidGrant` 只识别 `400 + "invalid_grant" + "Invalid refresh token provided"` 这一种签名。401 落到通用分支，被当作可重试错误。讽刺的是 `httpErrorMessage(401)` 返回的文案本就是 `"credential expired or invalid, re-auth required"`——代码知道这是终态，却没把它归类为终态。
2. **终态从不落地**。即使归类为 `invalid`，`kiro_token_refresher.go` 也只打一行日志、不改账号状态。而候选查询条件是 `status=active`，账号永远留在候选集里。**注意这个缺陷对原有的 400 `invalid_grant` 路径同样成立**，只是此前没有账号命中过。

**修复**：
- `kiro/token.go`：新增 `isTerminalRefreshStatus(status)`，401 判为终态；social 与 IdC 两条路径的非 2xx 分支都接上，包进 `ErrRefreshTokenInvalid`。**刻意排除 403**（上游权限/策略，服务端可恢复，不需重新授权）**、429、5xx**（瞬时）。
- `kiro_token_refresher.go`：新增窄接口 `kiroAccountErrorMarker`（只含 `SetError`），终态账号标记 `status=error`。`SetError` 是共享 `AccountRepository` 上的既有方法，会同时置 `schedulable=false`、写 `error_message`、入 scheduler outbox，因此账号退出候选集、管理界面直接显示需重新授权。

**两个设计取舍**：
- **接口拆两个而不是并到 `kiroRefreshCandidateLister`**：只实现 lister 的测试 stub 若遇到合并后的接口，类型断言会失败、整个 refresher 变惰性（`Start()` 直接 return），故障是静默的。拆开后 stub 最多丢失标记能力。
- **误标抑制**：一个周期内所有尝试过刷新的账号**全部**终态失败且数量 >1 时，判定为上游认证故障、不标记任何账号，下周期重新评估。单个账号终态失败仍然标记——只有一个候选时没有横向信号可区分两种情况，而「不标记」正是死循环的成因。跳过的账号（api_key / legacy）不计入 `attempted`，不影响该判据。
- 标记使用独立的 10s context：周期 context 此时可能已超时，标记必须落地。

**验证结果**：
- 本机**未跑 build/test/vet**。上一轮曾违反此约定在服务器跑构建，已纠正；本轮改动全部交 GitHub Actions 验证。
- 新增测试：`isTerminalRefreshStatus` 判据表（401 终态 / 400·403·429·5xx 可重试）、social 路径 401 终态、social 路径可重试状态不误判、终态标记、误标抑制、单账号终态标记、跳过类账号不被标记。

**待人工处理**：账号 4848 的 `refresh_token` 已实际失效，修复上线后它会被自动标记 `status=error`，需要重新授权才能恢复。这是凭证本身的问题，不是本次修复引入的。

---

### 2026-08-11：修复定时安全扫描新增的 nanoid 高危告警
**类型**：依赖安全修复 + 部署触发

**背景**：
- Kiro 刷新终态修复提交 `234a437e6` 于 2026-08-06 通过 CI（shell / test / frontend / golangci-lint）、Build 和当次 Security Scan。
- 该提交标题遗漏 `[deploy]`，因此 Build workflow 的部署 job 被跳过；旧二进制继续运行，账号 4848 尚未被新逻辑标记。
- 2026-08-10 的定时 Security Scan 新增失败：`nanoid 3.3.16` 命中 `GHSA-2v37-7h3g-55p8`（high，`customAlphabet` / 自定义生成器在 size=0 时可能无限循环）。此告警由 2026-07-29 新发布、2026-08-07 更新的 advisory 触发，不是 Kiro 修复引入。

**依赖路径**：`postcss 8.5.23 → nanoid 3.3.16`。业务源码没有直接 import `nanoid` / `customAlphabet` / `customRandom`，但已有官方补丁，不增加例外白名单。

**修复**：
- `postcss`：`8.5.23 → 8.5.26`（package spec 改为 `^8.5.26`）。
- `nanoid`：`3.3.16 → 3.3.17`（该 advisory 的首个 3.x 修复版）。
- pnpm overrides 同步收紧：`nanoid@<3.3.17 → >=3.3.17`、`postcss@<8.5.26 → >=8.5.26`，防后续传递依赖回退到漏洞版本。
- lockfile 按 npm 官方元数据同步版本、依赖关系与 integrity；**服务器未执行 pnpm install / build / test**，由 GitHub Actions 的 frozen-lockfile、frontend、audit 和完整 CI 验证。
- 本提交标题带 `[deploy]`，在所有 Actions 检查通过后由 workflow 受控部署 Kiro 修复与依赖修复。

---

### 2026-08-11：rebase 到 upstream v0.1.173 后主线（0f73203e3）
**类型**：上游同步 rebase / 冲突语义审计 / 刷新终态补漏

**背景**：
- `upstream/main` 从旧基线 `00b859617`（v0.1.171）推进到 `0f73203e3`：共 207 个提交（160 个非 merge），包含 tag `v0.1.172`、`v0.1.173`，并在 v0.1.173 后继续前进 36 个提交；源码 `VERSION` 为 `0.1.173`。
- 上游已包含 `nanoid 3.3.17` 等安全更新；本地此前的 PostCSS/nanoid 加固提交仍按原历史重放，最终锁文件继续交 Security Scan 验证，避免因传递依赖或 overrides 合并而回退。
- `git fetch upstream --tags --prune` 因上游重打若干旧 tag、Git 拒绝覆盖本地同名 tag而返回非零，但最新 `upstream/main` 与新 tag 已成功获取；主线 rebase 不受影响。

**改动摘要 / 冲突策略**：
- 将 198 个本地提交全部源码级重放到 `upstream/main=0f73203e3` 之上；rebase 完成时 HEAD 为 `57cc0117a`，且 `upstream/main` 已是当前 `main` 的祖先。
- 冲突统一采用“两边语义均保留”：`.gitignore` 同时保留 upstream `.vite/` 与本地 `.narrafork/`、`.worktrees/`、`bin/` 等；OpenAI chat-completions 同时保留本地 TTFT 首字节/首 chunk 埋点与 upstream Grok 搜索计数/observer；settings/wire 同时保留 Available Models、Channel Monitor V2 与 Kiro 服务。
- `gateway_service.go` 坚持以 upstream 当前拆分架构为底，只迁移仍有效的 Available Models、`ClaudeUsage.KiroCredits`、`AccountTypeKiro` token 接缝；丢弃历史提交里已废弃的约 6700 行 monolith 中间态，避免回灌旧架构。Kiro OpenAI-format 兼容同时补齐 `gateway_service.go` 的 `AccountTypeKiro` 分支与 `gateway_upstream_request.go` 的 API Key/Kiro `base_url` 共用路径。
- usage log 静态逐列核对：INSERT 60 个参数、最大占位符 `$60`；SELECT 61 列（含 `id`），`kiro_credits` 为第 60 列、`created_at` 为第 61 列。前端合并继续保留 `billing_mode`、`upstream_model_mismatch` 与 credits/image/video 展示接缝。
- Wire 审计发现源码/生成物不一致：`wire_gen.go` 已构造 `NewKiroTokenProvider`，但 `service/wire.go` 的 `ProviderSet` 漏注册。已补回 provider，并整理 `cmd/server/wire.go` 中 Channel Monitor cleanup 的缩进；`KiroTokenRefresher` 与 upstream `ChannelMonitorV2Aggregator` 的实例化、cleanup 参数及 Stop 注册均保留。
- Kiro 终态刷新审计发现 External IdP 路径遗漏：social/IdC 的 401 已进入 `ErrRefreshTokenInvalid`，但 `postExternalIDPTokenForm` 的 401 与 provider-specific `400 invalid_grant` 仍会落入可重试通用错误。已统一包裹为 `ErrRefreshTokenInvalid`，使后台 refresher 进入既有 `SetError` + `schedulable=false` 终态链；403、429、5xx 仍保持可重试。新增表驱动测试覆盖 401、400 invalid_grant、403 与 503。

**生产迁移预检**：
- 上游新增 migration 217–220。218/219/217 仅新增 nullable 定价列；220 会备份后清空非 Grok/非 composite 分组的视频价格。
- 已对当前生产 PostgreSQL 做只读预检：现有 `groups` 表只有三个 legacy `video_price_*` 列，尚无 `video_model_prices`；所有非 Grok/非 composite 分组的三个视频价格列均为 NULL，查询命中 0 行。因此 migration 220 当前不会清空任何已配置价格；未执行任何数据库写入。
- L9 `platform=kiro` 数据迁移仍是独立高风险生产操作，本轮不执行，继续等待显式授权。

**验证结果 / 待办**：
- 本机只运行了 gofmt、冲突标记/符号/列序等静态核对和生产数据库只读查询；**未运行 build/test/vet，也未安装依赖**。
- rebase 重写了 198 个本地提交，`origin/main` 仍为旧历史；最终只能使用 `git push --force-with-lease origin main`，不得普通 push。
- 待推送后由 GitHub Actions 完成 CI（shell/test/frontend/golangci-lint）、Security Scan、embed Linux binary 构建、受控部署与 host/npm health 验证；Actions 结果与部署 commit 待上线后补记。

---

### 2026-08-13：rebase 到 upstream v0.1.176 后主线（fbfdcef81）
**类型**：上游同步 rebase

**背景**：
- `upstream/main` 从上轮基线 `0f73203e3`（v0.1.173 后 36 提交）推进到 `fbfdcef81`：新增 76 个提交（48 个非 merge），159 文件 +6962/-467；新增 tag `v0.1.175`、`v0.1.176`（上游跳过了 `v0.1.174`），源码 `backend/cmd/server/VERSION` 由 `0.1.173` 升到 `0.1.176`。
- 上游本轮主要范围：
  - **Grok**：新增 `grok-4.6` 目录/官方定价/请求路径、从 JWT tier 识别订阅档位、分组逐模型定价与长上下文阶梯开关、SuperGrokPro 用 4.5 窗口区分 Heavy、未登记文本模型回退 `grok-4.5` 价卡、未知文本兜底排除 image/video/audio 媒体族、Realtime 仅在观察到音频后计费、独立 `/x_search` 与 Chat/Responses 往返保留 `x_search`。
  - **OpenAI/Codex**：OAuth 设备指纹收敛（减少上游可见设备数/会话数）、usage 路径优先级与嵌套 data usage envelope 解析、Responses 可见输出 TTFT 修正、ws 无 delta 的 TTFT 回退与终止事件排除、空 `response.completed` 流改判 failover、API key passthrough 剥离非法 reasoning item ID、OAuth 图片流错误 failover、指数级容量退避保留、池认证失败先重试再 failover、探测未跑完不再标记「上游不支持 Responses」、HTML 403 不再按账号级错误处罚账号、调度阈值跳过陈旧/重置的 Codex 快照。
  - **其他**：service-tier 定价计入账号成本、备份定时任务加 leader 锁、分组 platform 变更时失效渠道缓存、渠道定价冲突检测对齐缓存键、安全审计 websocket 日志恢复与 cyber policy 事件收敛、Gemini 工具 schema exclusive-minimum 归一化。

**改动摘要 / 冲突策略**：
- `git rebase upstream/main`：200 个本地提交**一次性零冲突**重放，HEAD = `0a7f83051`（`v0.1.176-205`），`upstream/main` 已是 `main` 的祖先，`upstream/main...HEAD = 0/200`。
- rebase 前打回溯分支 `backup/pre-rebase-<UTC 时间戳>`（指向旧 `origin/main` = `fce11e86d`），不使用 `abort` / `reset --hard`。
- 上游改动面（159 文件）与本地补丁面（201 文件）交集 28 个文件，全部由 3-way 自动合并完成，无人工改写：`openai_gateway_forward.go`、`openai_gateway_passthrough.go`、`openai_gateway_response_handling.go`、`openai_images_responses.go`、`ratelimit_service.go`、`billing_service.go`、`gateway_usage_billing.go`、`wire.go`/`wire_gen.go`、`handler/dto/{types,mappers}.go`、`server/routes/gateway.go` 及 7 个前端文件等。

**本地补丁静态复核（逐项通过）**：
- **Kiro 整包**：`backend/internal/kiro/` 42 文件完整（含 `cache_emulation.go` 及测试）。
- **Kiro 主干接缝**：`gateway_forward.go:126` 的 `IsKiro() → forwardKiro` 分发点；`gateway_service.go:749/825` 的 `kiroTokenProvider` 字段与构造器体内 `NewKiroTokenProvider(accountRepo)`；`service/wire.go:813` 的 `NewKiroTokenProvider` 与 `:854` 的 `ProvideKiroTokenRefresher` 均在 `ProviderSet` 内；`repository/account_repo.go:1279` 的 `ListKiroRefreshCandidates`（键控 `type='kiro'`，未并入共享接口）；`cmd/server/wire.go` 与 `wire_gen.go` 的 `provideCleanup` 形参逐项比对 **44 == 44 且完全一致**，`KiroTokenRefresher` Stop 注册两侧都在。
- **Kiro 逻辑接缝**：两个 forward 文件的 `IsKiro() && len(Tools) > 1 → filterOutWebSearchTools`（`gateway_forward_as_responses.go:63` / `gateway_forward_as_chat_completions.go:60`）；模型映射条件的 `AccountTypeKiro` 分支；`ratelimit_service.go:376` 的 Kiro 401 临时冷却（含 `Type != AccountTypeKiro` 的 refresh_token 缺失分支保护）。
- **Kiro credits 链路**：`ClaudeUsage.KiroCredits` → `kiro_gateway.go` / `antigravity_gateway_upstream.go` 的 `kiro_credits` 解析 → `gateway_usage_billing.go:865` credits 覆盖 → `usage_service.go` / `usage_log.go` → SQL 列 → DTO → 前端 `UsageTable.vue`。
- **usage log 列序静态核对**：INSERT 60 列、最大占位符 `$60`、含 `created_at` 收尾；SELECT 61 列，`Scan` 目标 61 个，`kiro_credits` 第 60、`created_at` 第 61，三者一致。
- **OpenAI 补丁**：`openai_images_web2api.go` 存在，`openai_images_responses.go:1711` 的 `shouldUseOpenAIImagesWeb2API` 仍排在 Codex `/responses` 图片路径之前；`shouldFailoverOpenAIImagesOAuthResponse` 的 `tool choice / image_generation / not found / tools` 四段判定完整；`normalizeOpenAIImageSizeTier` / `resolveOpenAIResponsesImageBillingConfig*` 尺寸计费分级在位。
- **OAuth detach + TTFT**：`openai_gateway_forward.go:824` 的 `detachUpstreamContext(ctx)` 与 `:835` 的 `build_upstream_ms` 埋点共存，且与 upstream 新增的 `openAIFirstOutputHeaderGuard` 正确嵌套；`http_upstream.go` 的 `withOpenAITTFTHTTPTrace` 两处调用保留。
- **其余长期补丁**：`GetAvailableModelsForDiscovery` + 前端 `handleProbeModels`、`account_credentials_redact.go:19` 的 `kiro_api_key`/`client_secret`、前端 `KiroNativeCredentials.vue` 与三份 spec、两个 Modal 的 `kiroMode`/`editKiroMode`/`cache_emulation_ratio` 接缝、`config.go` 的 `BatchImageConfig` 全部在位。
- **结构性检查**：全仓无冲突标记；`internal/service` 包跨文件顶层函数/方法**零重复**（无 monolith 回灌）。
- **回归风险预排查**：上轮 CI 曾因本地测试未纳入上游新增默认模型而失败，本轮已确认上游 76 个提交**未触及** antigravity/gemini 模型目录与默认映射，`TestGetAvailableModels_FiltersMixedAntigravityModelsByNativePlatform` 的 gemini-3.6 期望不受 `grok-4.6` 新增影响。

**rebase 风险点**：
- 上游对 OpenAI failover / TTFT / usage 解析改动密集，与本地 TTFT trace 埋点、OAuth detach 同处 `openai_gateway_forward.go` / `openai_gateway_passthrough.go` / `openai_gateway_response_handling.go`；虽 3-way 干净，仍需 CI 交叉验证无语义/编译回归。
- 上游 service-tier 定价计入账号成本改动 `billing_service.go` / `gateway_usage_billing.go`，与本地图片尺寸计费分级、Kiro credits 覆盖同文件，需 `go test ./...` 覆盖。
- L9 `platform=kiro` 数据迁移仍是独立高风险生产操作，本轮不执行，继续等待显式授权。

**验证结果 / 待办**：
- 本机只运行了 git 操作与只读静态核对（列序、符号、接缝、重复函数、冲突标记）；**未运行 build / test / vet，也未安装任何依赖**。
- rebase 重写了 200 个本地提交，`origin/main` 由 `fce11e86d` 经 `git push --force-with-lease=main:fce11e86d` 强制更新到 `cc50d9220`（显式 lease 目标，非裸 `--force`）。

**首轮 Actions：nanoid advisory 范围被上调（本轮唯一红灯）**：
- `cc50d9220` 的 Security Scan 失败于 `frontend-security → Check audit exceptions`：`nanoid (high) [GHSA-2v37-7h3g-55p8]` 缺少例外。
- 根因不是本地合并回退：lockfile 里 nanoid 实为 `3.3.17`，而 GitHub 在 **2026-08-13T15:43Z** 重新划定了该 advisory 的影响范围——3.x 的首个修复版由 `3.3.17` 上调为 `3.3.18`（另一条为 `>=4.0.0,<5.1.6 → 5.1.6`）。同一时刻 **upstream 自己在 `674570ca1` 上的 Security Scan 也因此失败**，属上游同源问题。
- 修复 `1dc8a465c`：`frontend/package.json` 的 pnpm override `nanoid@<3.3.17: >=3.3.17` → `nanoid@<3.3.18: >=3.3.18`；`pnpm-lock.yaml` 同步 overrides 行、包条目（version + 官方 `integrity`）、snapshot 键与 `postcss@8.5.26` 的依赖引用共 4 处。version/integrity 取自 npm registry 元数据，**服务器未执行 pnpm install**；Actions 的 `Install frontend dependencies`（frozen-lockfile）成功反证手改 lockfile 自洽。

**最终 Actions（`main` @ `1dc8a465c`）全绿**：
- **CI** run `31721033602`：`shell` / `frontend` / `golangci-lint` / `test` 均 success。
- **Security Scan** run `31721033576`：`backend-security`（govulncheck）/ `frontend-security`（audit + exceptions gate）均 success。
- **Build sub2api modded** run `31721033579`：`Detect changed areas` → `Build embedded Linux binary`（pnpm frozen-lockfile → 前端构建 → `Verify embedded frontend assets` → `go build -tags embed`）→ `Deploy built binary to server`（`Install, restart and verify`）全 success。

**上线验收（2026-08-13T16:34:36Z）**：
- 部署 marker：`commit=1dc8a465c14b5fa01ac4463145cd58064a9dba0c`、`sha256=69e30d150f0a…c68a27`、`health_code=200`、`npm_health_code=200`、备份 `bin/sub2api.bak.31721033579.1`。
- `sub2api-modded.service` = `active (running)`，MainPID `3351872`，`ActiveEnterTimestamp = 2026-08-13 12:34:32 EDT`；运行进程 `/proc/<pid>/exe` 与磁盘二进制 sha256 与 marker **三方完全一致**。
- 宿主机 `172.19.0.1:18081/health` = 200；`npm-app` 容器内回源 `/health` = 200。
- 新进程日志 0 条 ERROR、0 条 panic/fatal。日志中的 `Proxy Authentication Required`（OpenAI/Grok token refresh）为**既有环境问题**：部署前 30 分钟窗口内已出现 129 次，与本轮 rebase 无关。
- Kiro 账号状态未受影响：`type='kiro'` 共 18 个账号 platform 仍为 `anthropic`（L9 未执行），`4848` 仍为 `status=error / schedulable=false`，未出现重复刷新刷屏。

**生产迁移**：
- 本轮上游仅新增 `221_group_model_pricing.sql`，纯追加：`ADD COLUMN IF NOT EXISTS long_context_pricing_enabled BOOLEAN NOT NULL DEFAULT TRUE` + `model_pricing JSONB`，并把非 TRUE 的行回填为 TRUE（保持既有长上下文计费行为）。
- 部署后只读核验：两列均已存在（`long_context_pricing_enabled` default `true`、`model_pricing` jsonb），`long_context_pricing_enabled IS DISTINCT FROM TRUE` 命中 **0 行**，无分组被改变计费行为。
- L9 `platform=kiro` 数据迁移本轮仍未执行，继续等待显式授权。

---

### 2026-08-13：L9（`platform=kiro`）影响面盘点
**类型**：受保护高风险操作评估 / 只读调查（无源码改动，未执行任何数据库写入）

**背景**：
- L9 是 Kiro 原生化 L1–L9 的最后一项，内容是一条 SQL：`UPDATE accounts SET platform='kiro' WHERE type='kiro' AND deleted_at IS NULL`。
- 其原始动机（把 Kiro 并入按 `platform` 分组的共享 `TokenRefreshService`）在 L7b-2 已被否决——改为独立 `KiroTokenRefresher` 键控 `type='kiro'`。**L9 现存动机仅剩"让 platform 字段名副其实"**。
- 本次按之前承诺做一次完整影响面盘点，为「做 / 不做」提供依据。

**盘点方法**：
- 后端 `account.Platform` 读点共 804 处（非测试）。按「比较对象」分类，只有与 `PlatformAnthropic` 比较的 32 处对 Kiro 账号当前为 true、迁移后会翻转；其余与其他平台常量比较的分支迁移前后均为 false，无变化。
- 32 处中再按 `Type` 门控过滤：被 `Type == APIKey / OAuth / SetupToken / ServiceAccount / Bedrock` 排除的、以及作用于 **group** 而非 account 的，均不可达。
- 另查 ent/SQL 层 platform 过滤、DTO 校验白名单、前端联合类型与下拉，以及生产库全部 19 张含 `platform` 列的表。

**结论 1：真正会翻转且必须改代码的点（3 处）**
1. `service/account_usage_service.go:400` —— `Platform == PlatformAnthropic && Type == AccountTypeKiro` 分派到 `getKiroUsage()`。迁移后**直接失配**，Kiro 原生余量/credits 查询失效。必须改判据为 `account.IsKiro()`。
2. `service/gateway_scheduling.go:2574`（`isModelSupportedByAccount`）—— 当前 Kiro 命中 `Platform == PlatformAnthropic && Type != AccountTypeAPIKey`，请求模型先经 `claude.NormalizeModelID` 短 ID→长 ID 归一化再做 `IsModelSupported`。迁移后跳过归一化，短 ID 可能被判为不支持，账号被排除出候选。需为 Kiro 补等价归一化分支。
3. `service/gateway_count_tokens.go:102`（`ForwardCountTokens`）—— 同一套 `claude.NormalizeModelID` 前缀映射，且该函数**没有** Kiro 早返回，Kiro 账号确实会走到。迁移后模型名不再归一化。影响面小于前两条但真实存在。

**结论 2：看似危险但实际不可达（已逐一证伪）**
- `gateway_forward.go:132 / :289`：同在 `Forward` 内，但 `:126` 的 `IsKiro() → forwardKiro` 早返回在其之前，Kiro 不可达。
- `gateway_forward_as_responses.go:82` / `gateway_forward_as_chat_completions.go:78`：`Platform==Anthropic && Type!=Kiro`，迁移前因 `Type==Kiro` 为 false、迁移后因 `Platform!=Anthropic` 仍为 false，**净行为不变**（该 `Type != Kiro` 子句迁移后变成冗余）。
- `gateway_service.go:1236`：位于 `case AccountTypeServiceAccount:` 内，Kiro 有独立 case。
- `upstream_models.go:157` 的 `case account.IsAnthropic()`：调用链上游 `:90` 已有 `IsKiro()` 早返回并直接返回 `kiroSupportedModelIDs()`。
- `ratelimit_service.go:298 / :330 / :1132` 三处 Anthropic 专属分支：Kiro **native** 路径用自有 `classifyKiroDisposition` 处置错误，`forwardKiroLegacy` 也不走共享上游响应处理，均不调用 `HandleUpstreamError`。Kiro 进入 `HandleUpstreamError` 的唯一入口是 `gateway_count_tokens.go:201/300`，命中面很窄。
- `account.go` 的 `IsBedrock` / `IsAnthropicOAuth` / API Key 系判据：全部被 `Type` 门控排除。

**结论 3：调度候选是最大风险，但当前处于休眠态**
- `listSchedulableAccounts`（`gateway_scheduling.go:960`）与 `SchedulerSnapshotService.ListSchedulableAccounts`（`scheduler_snapshot_service.go:210`）走同一逻辑：`platforms := []string{请求platform, PlatformAntigravity}`，再交 `ListSchedulableByGroupIDAndPlatforms` 等按 platform 过滤。请求 platform 取自**分组的 platform**。
- 生产实测：7 个存活 Kiro 账号分布在 3 个分组——`1 kiro逆向`、`15 kiro-kk`、`19 速刷`，**三者 platform 均为 `anthropic`**。账号一旦改成 `kiro`，就会从这些分组的候选集中整体消失。
- **但当前休眠**：7 个账号（81、4848、4872–4876）的 `schedulable` 全部为 `f`，无 `temp_unschedulable_until`；最后一次真实调用是 2026-08-06/07（4848 停在 08-01，4876 从未调用过）。即已约一周无流量。因此现在执行迁移不会立刻打断线上请求，风险会在重新启用这些账号时才显现。

**结论 4：校验层与前端会挡路**
- `accounts.platform`：ent schema 为裸 `String`，账号 DTO 为 `binding:"required"` 无 `oneof` —— **DB 与 API 都接受 `kiro`，不挡**。
- `handler/admin/group_handler.go:101 / :169`：分组 platform 校验 `oneof=anthropic openai gemini antigravity grok composite`，**不含 kiro**。若同步把分组迁到 `platform='kiro'`，管理端此后编辑该分组任何设置都会 400。
- 前端 `types/index.ts:886 AccountPlatform` 与 `:529 GroupPlatform` 联合类型均不含 `'kiro'`；`AccountTableFilters.vue`、`OpsDashboardHeader.vue`、`AccountCleanupView.vue`、`SubscriptionsView.vue`、`ErrorPassthroughRulesModal.vue` 等 6 处平台下拉无 Kiro 选项（「全部平台」仍可见这些账号）。

**结论 5：数据面**
- 生产库 19 张表含 `platform` 列。当前取值分布：`accounts`（openai 4817 / grok 144 / anthropic 35 / antigravity 1）、`groups`（openai 14 / anthropic 4 / grok 1）、`user_platform_quotas`、`ops_*`、`channel_monitor_v2_*` 等，**均无 `kiro` 值**。
- 迁移只写 `accounts` 一张表 7 行，但 `ops_metrics_*`、`ops_error_logs`、`channel_monitor_v2_*` 是按 platform 聚合的历史序列：迁移后同一批账号的历史数据留在 `anthropic` 桶、新数据进 `kiro` 桶，**运营报表会出现口径断层**。

**最终结论：建议不做**
- 收益：`PlatformKiro` 常量目前**没有任何生产逻辑使用**（`domain_constants.go:47` 注释已写明仅供 unsupported-platform 阈值测试与 legacy 保留），迁移纯属字段语义整洁，不解决任何实际问题。
- 成本：3 个后端判据必改 + 分组策略二选一（给 mixed 列表加 kiro，或迁分组并放开 `group_handler` 的 oneof）+ 前端 2 个联合类型与 6 处下拉 + 一次生产 UPDATE + 报表口径断层。
- 若将来因产品需求（Kiro 作为独立平台在前端分组/筛选/报表中露出）而必须做，迁移顺序应为：**先改代码并经 Actions 全绿 → 再迁分组 platform → 最后迁账号 platform**；回滚为反向 `UPDATE accounts SET platform='anthropic' WHERE type='kiro'`（单表 7 行，可逆）。
- L9 任务本身继续保持 blocked，不因本次盘点而解除。

**验证结果**：
- 纯只读调查：全部为 grep / 源码阅读 / `SELECT` 查询，**未执行任何数据库写入，未运行 build/test/vet**。

---

### 2026-08-17：rebase 到 upstream v0.1.177（5253bb72b）
**类型**：上游同步 rebase

**背景**：
- `upstream/main` 从上轮基线 `fbfdcef81`（v0.1.176）推进到 `5253bb72b`：新增 28 个提交，187 文件 +13516/-715；新 tag `v0.1.177`，源码 `backend/cmd/server/VERSION` 由 `0.1.176` 升到 `0.1.177`。
- 上游本轮主要范围：
  - **国产供应商一等支持**：Kimi / Zhipu / DeepSeek 多协议（chat_completions / anthropic / responses）、分组入口、余额/配额监控、调度闸门、计费与 403 修复。
  - **渠道分时倍率定价**：`ChannelTimePricing` + `applyCostBreakdownMultiplier`，仅对渠道价源生效。
  - **分组用量日汇总**：migration 222/223 + rollup 仓储/触发器。
  - **OpenAI/Codex**：turn-state 透传、fingerprint 收敛改为 opt-in、remote compaction v2 路由分离、Fast/Flex 策略文案澄清。
  - **Go 1.26.6**：`go.mod` 与三个 Dockerfile 构建镜像对齐（与本地刚完成的 `5e098c6b0` 同源）。
- 本地 205 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20260817T171519Z`（指向旧 `origin/main` = `5e098c6b0`）。

**冲突文件与合并策略**（8 个提交冲突，全为「两边都保留」型）：
- `billing_service_unified_test.go`：上游分时定价测试与本地 4K 尺寸计费测试并存。
- `billing_service.go`：`calculateTokenCost` 采用本地 `computeTokenBreakdownForModel(input.Model, ...)`（GPT-5.5 fast 2.5x）**并且**接上上游 `applyCostBreakdownMultiplier(..., resolvedChannelTimeMultiplier(...))`。不可择一侧。
- `frontend/src/types/index.ts`：`AccountPlatform` 收下上游 `kimi/zhipu/deepseek`；`AccountType` 保留本地 `'kiro'`。**不把 kiro 加进 AccountPlatform**（L9 仍未授权）。
- `domain/constants.go`：上游 `PlatformKimi/Zhipu/Deepseek` + `AccountMode*` + `APIProtocol*` 与本地 `PlatformKiro` 并存。
- `cmd/server/wire_gen.go`（L7b-2）：`provideCleanup` 实参顺序与 `wire.go` 对齐为 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → kiroTokenRefresher`。
- `EditAccountModal.vue`：Kiro native 提交分支保留；`account_mode` / `api_protocol` 只写进 legacy/apikey `else` 分支，不污染 native 凭证。
- `cmd/server/wire_gen.go`（Kiro OAuth）：`ProvideAdminHandlers` 实参顺序与 `handler/wire.go` 对齐为 `...antigravityOAuth, kiroOAuth, grokOAuth, cnProvider...`。
- `AccountUsageCell.vue`：CN provider 配额/余额单元格与 Kiro credits 余额 UI 做成两个独立 `v-else-if`；`showUsageWindows` 两边条件都保留。
- `DEV_GUIDE.md`：两边都已是 1.26.6，采用上游更完整的 Dockerfile 同步说明。

**本地补丁静态复核（逐项通过，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro()` 分发点；`kiroTokenProvider` 字段+构造；`PlatformKiro` 双锚点；L7b-2 四接缝（含 `CNProviderBalanceCheckService` 并存）；`SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；Kiro 401 冷却；credits 链路；usage log 列序（INSERT 60 / SELECT 61，`kiro_credits` 在 `created_at` 前）；web2api 路由与 failover；图片尺寸分级；OAuth `detachUpstreamContext` + `build_upstream_ms`；`UsesNativeKiroUpstream`；L8 前端组件与两 Modal 接缝；`AccountUsageCell` 同时有 CN 与 Kiro 分支。
- `nanoid@<3.3.18: >=3.3.18` override 仍在 `frontend/package.json`。
- 全仓无冲突标记。

**生产迁移（本轮不在本机执行）**：
- 上游新增 222–225：分组用量日汇总、rollup 时区、`user_platform_quotas` 加 CN 平台、渠道模型分时定价。部署时由 Actions 受控跑迁移。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对，以及两处上游测试隔离修补；**未运行 build / test / vet，也未安装依赖**。
- rebase 重写了 205 个本地提交，以 `git push --force-with-lease=main:5e098c6b0` 更新 `origin/main`。

**首轮 Actions（`be888ec49`，带 `[deploy]`）**：
- **Security Scan** run `32049985703`：success。
- **Build sub2api modded** run `32049985682`：构建 success，**Deploy 真实执行** success。服务 `active`，宿主机 `172.19.0.1:18081/health` = 200 `{"status":"ok"}`，`ActiveEnterTimestamp=2026-08-17 13:30:15 EDT`。
- **CI** run `32049985656`：`shell` / `frontend` / `golangci-lint` success，**`test` failure**。失败测试与 upstream 源码 0 diff，属上游测试在 UTC runner 上的窗口问题：
  1. `TestGroupUsageRollupTriggerSerializesInsertTransactionAcrossMidnight` / `TestGroupUsageRollupTriggerKeepsWatermarkForTodayInsert`：223 后 trigger 用 session `TimeZone`，断言仍写死 `Asia/Shanghai`；17:29 UTC 时上海已是次日。
  2. `TestApplyCodexFingerprintClientMetadataRaw_MatchesMapVariant/session/object_with_extras`：map/raw 两路各调一次 `time.Now()`，`turn_started_at_unix_ms` 差 1ms。

**测试隔离修补（`8d917a92a`，无 `[deploy]`，不二次部署）**：
- rollup 集成测试事务钉死 `SET LOCAL TIME ZONE 'Asia/Shanghai'`。
- fingerprint 比较前剥离 `turn_started_at_unix_ms`。

**复验 Actions（`8d917a92a`）全绿**：
- **CI** run `32050944397`：`shell` / `test` / `frontend` / `golangci-lint` 均 success。
- **Security Scan** run `32050944343`：success。
- **Build** run `32050944375`：构建 success，**Deploy skipped**（提交标题无 `[deploy]`，沿用 `be888ec49` 已上线二进制）。

**生产迁移 / L9**：
- 上游新增 222–225 已随 `be888ec49` 部署由 Actions 受控执行。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

---

### 2026-08-19：rebase 到 upstream v0.1.178（49504adc9）
**类型**：上游同步 rebase

**背景**：
- `upstream/main` 从上轮基线 `5253bb72b`（v0.1.177）推进到 `49504adc9`：新增 92 个提交，190 文件 +10800/-612；tag `v0.1.178` 落在 `e0c48a19e`，其后还有 `chore: sync VERSION to 0.1.178 [skip ci]`。源码 `backend/cmd/server/VERSION` 由 `0.1.177` 升到 `0.1.178`。
- 上游本轮主要范围：
  - **渠道监控配额模式**：migration 226 + `ChannelMonitorQuotaFetcher`，监控可展示账号额度/余额快照；公开设置 `channel_monitor_show_quota`（默认关）。
  - **国产供应商渠道定价**：channel pricing 支持 kimi / zhipu / deepseek。
  - **OpenAI/Codex**：fingerprint 身份对齐真实客户端、`prompt_cache_key` map/raw 等价、WS HTTP bridge 恢复 client tools、Team 联动熔断、bulk account settings。
  - **Gemini / Antigravity**：`includeServerSideToolInvocations`、SSE `overloaded_error` 语义 529、混合 tool config。
  - **其它**：邀请码领取原子化、Grok 用量条、Ops 错误详情自定义时间、passthrough 模型发现。
- 本地 208 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20260819T003900Z`（指向旧 `origin/main` = `3e6841b93`）。

**冲突文件与合并策略**（4 个提交冲突，全为「两边都保留」型）：
- `setting_public.go`：上游 `ChannelMonitorShowQuota` 与本地 `AvailableModelsEnabled` 同写进 `PublicSettingsInjectionPayload`。
- `gateway_service.go`：上游 OpenAI passthrough「有透传账号则不让陈旧 mapping 定义白名单」短路，适配本地 `availableModelsQueryResult` 返回类型（不能再 `return nil`）；循环用本地 `for i := range accounts` + `availableModelMatchesDiscoveryPlatform`。
- `gateway_hotpath_optimization_test.go`：上游 passthrough 默认回退测试与本地 discovery / mixed Antigravity 测试并存为独立用例。
- `openai_codex_fingerprint_test.go`：上游 `cloneCodexFingerprintIDsForTest` / `prompt_cache_key` 等价与负例测试保留；本地 `stripCodexTurnStartedAt` 继续在 `rawVsMapClientMetadata` 比较前剥离 `turn_started_at_unix_ms`。rollup 时区隔离（`SET LOCAL TIME ZONE 'Asia/Shanghai'`）无冲突自动跟上。

**本地补丁静态复核（逐项通过，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro()` 分发点（约 127–128 行）；`kiroTokenProvider` 字段+构造；`PlatformKiro` 双锚点；L7b-2 四接缝（`provideCleanup` 顺序仍为 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → kiroTokenRefresher`，与 `wire.go` 一致）；上游新增的 `ChannelMonitorQuotaFetcher` 已进 `ProvideChannelMonitorRunner` / `wire_gen.go`。
- `SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；Kiro 401 冷却；credits 链路；web2api 路由与 failover；图片尺寸分级；OAuth `detachUpstreamContext`；L8 前端组件与两 Modal 接缝（spec 在 `__tests__/`）；`AccountUsageCell` 同时有 CN 与 Kiro 分支。
- `AccountPlatform` 含 `kimi/zhipu/deepseek`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- `nanoid@<3.3.18: >=3.3.18` override 仍在 `frontend/package.json`。
- Go 仍为 1.26.6；全仓无冲突标记。

**生产迁移（本轮不在本机执行）**：
- 上游新增 226：渠道监控配额模式。部署时由 Actions 受控跑迁移。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对，以及 `setting_public.go` 字段对齐手改；**未运行 build / test / vet，也未安装依赖**。
- rebase 重写了 208 个本地提交，以 `git push --force-with-lease=main:3e6841b93` 更新 `origin/main`。

**首轮 Actions（`239bcdaf6`，带 `[deploy]`）**：
- **Security Scan** run `32202326216`：success（frontend-security + backend-security / govulncheck）。
- **Build sub2api modded** run `32202326220`：构建 success，**Deploy 真实执行** success。产物 `sub2api-linux-amd64-239bcdaf6...`，`systemctl restart sub2api-modded.service`，宿主机与 NPM `/health` 均为 200。服务 `active`，`ActiveEnterTimestamp=2026-08-18 20:51:57 EDT`。
- **CI** run `32202326211`：`shell` / `test` / `frontend` success，**`golangci-lint` failure**（仅 `setting_public.go:640` gofmt：冲突合并后 `PublicSettingsInjectionPayload` 字段列未对齐）。

**gofmt 对齐修补（`32b7358bc`，无 `[deploy]`，不二次部署）**：
- 手改 `ChannelMonitorShowQuota` 一组 `bool` 字段对齐；生产继续沿用 `239bcdaf6` 已上线二进制。

**复验 Actions（`32b7358bc`）全绿**：
- **CI** run `32202951328`：`shell` / `test` / `frontend` / `golangci-lint` 均 success。
- **Security Scan** run `32202951297`：success。
- **Build** run `32202951303`：构建 success，**Deploy skipped**（提交标题无 `[deploy]`）。

**生产迁移 / L9**：
- 上游新增 226 已随 `239bcdaf6` 部署由 Actions 受控执行。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

---

### 2026-08-21：rebase 到 upstream v0.1.179（67380eafd）
**类型**：上游同步 rebase

**背景**：
- `upstream/main` 从上轮基线 `49504adc9`（VERSION sync `0.1.178`）推进到 `67380eafd`：新增 **164** 个提交，402 文件 +28392/-3259。tag `v0.1.179` 落在 `75f88be5f`（PR #5876），其后还有 `2bc139ab5 chore: sync VERSION to 0.1.179 [skip ci]`，再往后 main 仍超前 tag **87** 个提交。源码 `backend/cmd/server/VERSION` 由 `0.1.178` 升到 `0.1.179`。
- 上游本轮主要范围：
  - **Grok 4.6**：默认模型迁移、Realtime / 容量冷却 / compaction / 429 同号重试、tool-search、内联图片。
  - **OpenAI**：空 `openai_capabilities` 不再排除 OAuth 文本调度、sticky prefix、Responses 兼容、Chat 非流式缓冲 failover、WS 后续 turn 429、client tools 跨桥接保留。
  - **国产供应商**：CN Anthropic 协议账号测试、额度刷新入口、header overrides、DeepSeek responses/relay、Composite 纳入 CN / Codex。
  - **计费 / 渠道**：渠道服务层级与区间倍率（migration 228）、usage_log effective_model 索引（migration 226，与上轮 `226_channel_monitor_quota_mode.sql` **同号并存**）、Composite CN 路由（migration 227）。
  - **其它**：adaptive API protocol、可配置 proxy probe、model plaza 公开发现、Antigravity 官方 daily endpoint、monitor UI 配额语义。
- 本地 **211** 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20260821T164303Z`（指向旧 `origin/main` = `4913d9315`）。

**冲突文件与合并策略**（10 个提交冲突，全为「两边都保留」型）：
- `.gitignore`：保留上游 `.codegraph/` 与本地 `bin/` / `.narrafork/` 等忽略项。
- `account.go` `SupportsOpenAIImageCapability`：本地 Basic/Native 拆分 + free/web2api Native 判定，同时把上游 `AccountTypeSetupToken` 加进 Basic 与 Native 资格。
- `billing_service.go`：同时保留上游 `configuredServiceTierMultiplier` / `pricingWithPriorityMultiplier` / 官方 gpt-5.5 fallback 价，以及本地 `serviceTierCostMultiplierForModel` / `computeTokenBreakdownForModel`；else 分支先 configured，若仍是通用默认再走 model-specific。
- `openai_gateway_{chat_completions,forward,passthrough}.go`：上游网关控制流 + 本地 TTFT 埋点；passthrough 保留函数级 `detachUpstreamContext` 与 `requestedModel`。
- `gateway_forward_as_{chat_completions,responses}.go`：上游 `extractCCReasoningEffort` 新签名 / empty-stream 重试 + 本地 `AccountTypeKiro` 映射与 pool-mode 同号重试。
- `CreateAccountModal.vue` / `EditAccountModal.vue`：Kiro native 录入/提交与 CN adaptive `account_mode`/`api_protocol` 并存。
- `.github/audit-exceptions.yml`：上游 nanoid 例外与本地 form-data 例外都留。
- `group_usage_rollup_trigger_integration_test.go`：参数化 `TimeZone` helper + 无参 Asia/Shanghai wrapper；fingerprint `stripCodexTurnStartedAt` 自动合入。

**本地补丁静态复核（逐项通过，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro()` 分发点（约 137–138 行）；`kiroTokenProvider` 字段+构造；`PlatformKiro` 双锚点；L7b-2 四接缝（`provideCleanup` 顺序仍为 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → kiroTokenRefresher`，与 `wire.go` 一致）；`ChannelMonitorQuotaFetcher` 仍在 `ProvideChannelMonitorRunner` / `wire_gen.go`。
- `getAvailableModels` OpenAI passthrough 短路返回 `availableModelsQueryResult{}`，不是裸 `return nil`。
- `SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；Kiro 401 冷却；credits 链路；web2api 路由与 failover；图片尺寸分级；OAuth `detachUpstreamContext`；L8 前端组件与两 Modal 接缝（spec 在 `__tests__/`）；`AccountUsageCell` 同时有 CN 与 Kiro 分支。
- `AccountPlatform` 含 `kimi/zhipu/deepseek`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- Go 仍为 1.26.6；全仓无冲突标记。

**生产迁移（本轮不在本机执行）**：
- 上游新增：`226_add_usage_log_effective_model_indexes_notx.sql`（与已有 `226_channel_monitor_quota_mode.sql` 同号）、`227_composite_routes_add_cn_providers.sql`、`228_channel_pricing_multipliers.sql`。部署时由 Actions 受控跑迁移。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对，以及 `grokImagineGCD` 的 int64 适配手改；**未运行 build / test / vet / gofmt，也未安装依赖**。
- rebase 重写了 211 个本地提交，以 `git push --force-with-lease=main:4913d9315` 更新 `origin/main`。

**首轮 Actions（`f02593d5e`，带 `[deploy]`）**：
- **CI** run `32506120083`、**Security Scan** run `32506120234`、**Build** run `32506120231` 均 failure。
- 唯一编译错误：本地 `parseImageBillingDimensions` 返回 `int64`，上游 `grokImagineGCD` 仍是 `int`（`grok_media_image_geometry.go:115-116`）。未部署，生产仍停留在 `239bcdaf6`。

**GCD int64 适配（`e827dea43`，带 `[deploy]`）**：
- 将 `grokImagineGCD` 改为 `int64`，比值用 `strconv.FormatInt`；保留本地大尺寸计费解析。

**复验 Actions（`e827dea43`）全绿并部署**：
- **CI** run `32506452397`：`shell` / `test` / `frontend` / `golangci-lint` 均 success。
- **Security Scan** run `32506452399`：success。
- **Build** run `32506452417`：构建 success，**Deploy 真实执行** success。产物 `sub2api-linux-amd64-e827dea43b0d7cc92063367cf64f4c794eac1a22`，`systemctl restart sub2api-modded.service`，宿主机与 NPM `/health` 均为 200。服务 `active`，`ActiveEnterTimestamp=Fri 2026-08-21 13:15:10 EDT`，MainPID=`2189566`。
- 部署 marker：`commit=e827dea43…`，`sha256=a7963faf3a6c5c8d2a81c4cb0c7ec4c5f94aac937bd775222eb0fd2e0cbbaa80`，`deployed_at=2026-08-21T17:15:14Z`，备份 `bin/sub2api.bak.32506452417.1`。
- 本机只读：`172.19.0.1:18081/health` **200** `{"status":"ok"}`。

**生产迁移 / L9**：
- 上游新增 226（effective_model 索引，与已有 channel_monitor 226 同号）、227、228 已随 `e827dea43` 部署由 Actions 受控执行。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

---

### 2026-09-01：rebase 到 upstream v0.1.184（2ac784c51）
**类型**：上游同步 rebase

**背景**：
- `upstream/main` 从上轮基线 `67380eafd`（VERSION `0.1.179`）推进到 `2ac784c51`（`Merge pull request #6353`）：新增 **334** 个提交，595 文件 +45522/-3119。新 tag `v0.1.180` … `v0.1.184`；`v0.1.184` 落在 `e98ef32eb`，其后 main 仍继续前进。源码 `backend/cmd/server/VERSION` 由 `0.1.179` 升到 **`0.1.184`**。
- 上游本轮主要范围：
  - **Go 1.27.0**：`backend/go.mod` `go 1.26.6 → 1.27.0`；CI / Security Scan / Release 用 `go-version-file` 并 `grep go1.27.0`。
  - **插件系统**：migration `229_plugins.sql` / `230_plugin_artifacts.sql`，`PluginManager` 进 `provideCleanup` 与 `ProvideAccountTestService`，公开开关 `PluginManagementEnabled`，`.gitignore` 增加 `/plugins/`。
  - **usage_log / 分组**：`native_compaction_v2`、`requested_reasoning_effort`、用户限制公开分组；三个同号 `231_*.sql`（按 filename 主键都会执行）。
  - **计费 / Codex**：长上下文阶梯改为价格目录数据驱动、`override_file` 价格覆盖、Codex priority service tier、WS 容量/回收、Anthropic Responses 流生命周期。
  - **其它**：Grok Imagine 几何（上轮已本地适配 int64）、渠道/账号统计、delegation bootstrap、DB 启动瞬时重试。
- 本地 **213** 个提交全部重放到 `upstream/main` 之上（replay 过程中空的 README Go 1.26.6 提交被跳过，故相对 rebase 前 214 少 1）。rebase 前打回溯分支 `backup/pre-rebase-20260901T014908Z`（指向旧 `origin/main` = `0d4f36ad2`）。

**冲突文件与合并策略**（约 24 个提交冲突，全为「两边都保留」型）：
- `.gitignore`：上游 `/plugins/` + `.codegraph/` + `.vite/`；本地 `.narrafork/` / `.worktrees/` / `bin/` / `backend/.tmp_admin_hash.go`。
- `billing_service.go`：上游价格目录 / `applyCostBreakdownMultiplier` / `configuredServiceTierMultiplier` 与本地 GPT-5.5 fast 2.5x（`serviceTierCostMultiplierForModel` / `computeTokenBreakdownForModel`）并存。
- TTFT：`config.go` 的 `Plugins` + `OpenAITTFTTrace`；网关发送保留上游 `doOpenAIUpstream` 插件传输与本地 `http_do_ms` / `upstream_headers_ms`。
- 公开设置 / 前端：`PluginManagementEnabled` 与 `AvailableModelsEnabled` 并存；`CreateAccountModal` 的上游 `ModelWhitelistSelector` + 本地 `handleProbeModels`；EasyPay 文案保留 `1 RMB = {u} U`。
- usage_log / credits：INSERT 列为 `session_id, native_compaction_v2, kiro_credits, created_at`，占位符 `$1–$62`；`RequestedReasoningEffort` 与 `KiroCredits` 两边字段都留。
- 网关：empty-stream 重试走上游 `handleUpstreamTransportError`，同时保留 Kiro web_search 过滤、`AccountTypeKiro` 映射、pool-mode `RetryableOnSameAccount`。
- wire：`provideCleanup` 在 `openAICodexVersionSync` 后插入 `kiroTokenRefresher`，末参保留 `openAIQuotaAutoReset` + `pluginManager`；`ProvideAccountTestService` 同时收 `kiroTokenProvider` + `pluginManager`；`ProvideAdminHandlers` 顺序 `antigravityOAuth, kiroOAuth, grokOAuth, cnProvider` 并保留 `pluginHandler`。
- L8：`EditAccountModal` 的 Zhipu 团队版 / CN 凭据只写 legacy/apikey `else`；Kiro native 分支不污染。
- `UsageProgressBar.vue`：上游 `labelWidth` + 本地 `variant`/`footnote`；compact 用 `labelSizeClass`，wide 保留 Kiro 单条撑满；测试两边都留。
- `frontend/package.json` / lock：`nanoid@<3.3.18: >=3.3.18` + `postcss@<8.5.26` + 上游 `dompurify@<3.4.14`。
- README 三语：本地「升到 1.26.6」已过时，取上游 **Go 1.27.0**。
- `setting_public.go`：保留 `PluginManagementEnabled` 并对齐 bool 字段。

**本地补丁静态复核（逐项通过，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro()` 分发点（约 137–138 行）；`kiroTokenProvider` 字段+构造器体内 `NewKiroTokenProvider`；`PlatformKiro` 双锚点；L7b-2 四接缝（`provideCleanup` 顺序 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → kiroTokenRefresher`，与 `wire.go`/`wire_gen.go` 形参一致）。
- `ProvideChannelMonitorRunner` 仍带 `ChannelMonitorQuotaFetcher`。
- `SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；credits 链路；web2api 路由与 failover；图片尺寸分级；OAuth `detachUpstreamContext`；L8 前端组件与两 Modal 接缝；`AccountUsageCell` 同时有 CN 与 Kiro 分支。
- `AccountPlatform` 含 `kimi/zhipu/deepseek`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- `grokImagineGCD` 已是 `int64` + `strconv.FormatInt`（上轮 `912bae06e` 随 rebase 重放，本轮无需再改）。
- `stripCodexTurnStartedAt` 仍在 fingerprint 测试中。
- Go **1.27.0**；`nanoid@<3.3.18` override 仍在；全仓无冲突标记。

**生产迁移（本轮不在本机执行）**：
- 上游新增：`229_plugins.sql`、`230_plugin_artifacts.sql`、三份 `231_*.sql`（native_compaction_v2 / requested_reasoning_effort / restrict_public_groups）。部署时由 Actions 受控跑迁移；本仓库迁移 runner 以 **filename** 为主键，同号文件都会执行。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖**。
- rebase 重写了 213 个本地提交，以 `git push --force-with-lease=main:0d4f36ad2` 更新 `origin/main`。

**首轮 Actions（`b3eaae70c`，带 `[deploy]`）**：
- **CI** run `33461579446`、**Security Scan** run `33461579490`、**Build** run `33461579440` 均 failure。
- 编译：`fetchUpstreamModelList` 已改为 `([]string, []byte, error)`，Kiro 分支仍 `return models, nil`。
- 前端：`PaymentView` 充值预览测试期望 `{currency, usd}`，本地文案仍是 `1 RMB = {u} U`。未部署。

**跟进修复（均带 `[deploy]`，未在本机跑测试）**：
- `2a97e2d10`：Kiro 三返回值 + 预览同时传 `u` / `currency` / `usd`。
- `4ac19e200`：去掉测试文件里重复的 `computeTokenBreakdown`；native_compaction_v2 断言改到倒数第 3 槽（`kiro_credits` 在倒数第 2）。
- `f04e13a6f` / `eabaaf4a3`：usage_log 冲突残留 gofmt；曾误把 GPT-5.4/5.5 长上下文默认 272000 填回 fallback（与目录「显式 0 关闭阶梯」冲突，已撤回填值）。
- `2e7317338`：长上下文仍走目录；本地 `usesOpenAILegacyLongContextPricing` 只参与策略分支，不再回填阈值。

**复验 Actions（`2e7317338`）全绿并部署**：
- **CI** run `33463515357`：`shell` / `test` / `frontend` / `golangci-lint` 均 success。
- **Security Scan** run `33463515349`：success。
- **Build** run `33463515339`：构建 success，**Deploy 真实执行** success。产物 `sub2api-linux-amd64-2e73173388bf71bbc66fc1dea6fab58e618d63a8`，`systemctl restart sub2api-modded.service`，宿主机与 NPM `/health` 均为 200。服务 `active`，`ActiveEnterTimestamp=Mon 2026-08-31 22:49:38 EDT`，MainPID=`1701370`。
- 部署 marker：`commit=2e7317338…`，`sha256=81ece3acd37050d9673451d750a7862334e0df9e2b1863ebc25df9721300be9d`，`deployed_at=2026-09-01T02:49:42Z`，备份 `bin/sub2api.bak.33463515339.1`。
- 本机只读：`172.19.0.1:18081/health` **200** `{"status":"ok"}`；`docker exec npm-app curl` 亦为 200。

**生产迁移 / L9**：
- 上游新增 229–230 与三份 `231_*.sql` 已随 `2e7317338` 部署由 Actions 受控执行。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

---

### 2026-09-01：rebase 到 upstream v0.1.185（a2fb09260）
**类型**：上游同步 rebase（VERSION 对齐）

**背景**：
- 上一轮已把 `main` rebase 到 `2ac784c51`。该提交随后被官方打上 tag **`v0.1.185`**；当时源码 `VERSION` 仍为 `0.1.184`。
- `upstream/main` 再前进 1 个提交：`a2fb09260 chore: sync VERSION to 0.1.185 [skip ci]`，仅改 `backend/cmd/server/VERSION`（`0.1.184` → `0.1.185`），0 个业务文件。
- tag `v0.1.184` 实际落在更早的 `e98ef32eb`；上一轮按 VERSION 文件把 `2ac784c51` 记成 v0.1.184，代码内容与现 tag `v0.1.185` 相同。

**改动摘要 / 冲突策略**：
- rebase 前打回溯分支 `backup/pre-rebase-20260901T034722Z`（指向旧 `origin/main` = `17de9285b`）。
- `git rebase upstream/main`：220 个本地提交**一次性零冲突**重放；`upstream/main` 已是 `main` 祖先；`HEAD...upstream/main` 仅 VERSION 这一行在 rebase 前不同。
- 无源码冲突，无需择侧。本地补丁面相对上一轮部署提交无业务 diff。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro() → forwardKiro`；`ProvideKiroTokenRefresher` 在 `wire.go` / `wire_gen.go`；`grokImagineGCD` 仍为 `int64`。
- `AccountPlatform` 含 `kimi/zhipu/deepseek`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- 全仓无 git 冲突标记。

**生产迁移 / L9**：
- 本轮上游无新 migration。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做 fetch、rebase 与只读静态核对；**未运行 build / test / vet / gofmt / pnpm**。
- rebase 重写了 220 个本地提交，以 `git push --force-with-lease=main:17de9285b` 更新 `origin/main`。

**Actions（`f05054902`，带 `[deploy]`）全绿并部署**：
- **CI** run `33467559315`：`shell` / `test` / `frontend` / `golangci-lint` 均 success。
- **Security Scan** run `33467559325`：`backend-security` / `frontend-security` 均 success。
- **Build** run `33467559347`：构建 success，**Deploy 真实执行** success。产物 `sub2api-linux-amd64-f050549027c74144164277cc65cfa22462e65391`，`systemctl restart sub2api-modded.service`，宿主机与 NPM `/health` 均为 200。服务 `active`，`ActiveEnterTimestamp=Mon 2026-08-31 23:56:17 EDT`，MainPID=`1731197`。
- 部署 marker：`commit=f05054902…`，`sha256=9bb087a8e1118d16d99fe02c0c9af1db413d6df1b404de2dea79f9aa564eac25`，`deployed_at=2026-09-01T03:56:21Z`，备份 `bin/sub2api.bak.33467559347.1`。
- 本机只读：`172.19.0.1:18081/health` **200** `{"status":"ok"}`。
- 生产 VERSION 随该二进制升到 **0.1.185**。

---

### 2026-09-06：rebase 到 upstream v0.2.1（ab99d56e9）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `a2fb09260`（VERSION `0.1.185`）。本轮 `upstream/main` 推进到 `ab99d56e9 chore: sync VERSION to 0.2.1 [skip ci]`：新增 **142** 个提交（92 个非 merge），353 文件 +17374/-1402。新 tag **`v0.2.0`**（`aa2364883`）与 **`v0.2.1`**（`578785ee7`，VERSION 文件随后在 `ab99d56e9` 对齐）。源码 `backend/cmd/server/VERSION` 由 `0.1.185` 升到 **`0.2.1`**。Go 仍为 **1.27.0**。
- 上游本轮主要范围：
  - **GPT-6 Astra / Codex**：Astra 能力同步与 continuation、messages prompt cache、ultrafast service tier、pinned-accounts Codex model manifest、search capability。
  - **分组 / 计费**：group Fast 与 free Fast、reasoning effort 上限（deny-or-downgrade）、Anthropic reasoning effort 定价、Fable 5.1 `MaxReasoningEffortMultiplier`、自定义定价文件按内容哈希热重载。
  - **Kimi native OpenAI Responses**、GLM-5.3 thinking effort 归一、Gemini 自定义 native 模型列表。
  - **usage_log**：`upstream_request_id` 落库（migration `232_add_usage_log_upstream_request_id.sql` + `233_*_index_notx.sql`）。
  - **网关 / OpenAI**：转发失败立即释放会话槽、mapped-model 调度、passthrough reasoning、heartbeat/delegation bootstrap、生图 url→b64_json 回填（拒绝私网）、WS cyber / 空闲回收相关修。
  - **其它**：精简 admin 账号列表 DTO、Alipay 对账、Claude CLI version 覆盖与 billing fingerprint、sidebar 折叠。
- 本地 **222** 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20260906T154703Z`（指向旧 `origin/main` = `938638b43`）。

**冲突文件与合并策略**（8 个提交冲突，全为「两边都保留」型）：
- `http_upstream.go`：上游 `s.httpClientForUpstreamRequest` 方法化 + 本地 `withOpenAITTFTHTTPTrace`；Do / DoWithTLS 都先挂 TTFT httptrace 再走方法。
- `AppSidebar.spec.ts`：上游 collapsible groups 与本地 available channels/models 目录条目测试并存。
- `CreateAccountModal.vue`：上游 `withUpstreamRequestIdHeader(extra)` + 本地 `type === 'kiro'` 配额注入。
- `usage_log_repo_insert.go` / `usage_log_repo_query.go` / `UsageView.vue`：`upstream_request_id` 与 `kiro_credits` 并存；INSERT 占位符 `$1–$63`；导出表同时带 kiro credits 与上游 request id。
- `gateway_forward_as_{chat_completions,responses}.go`：取本地 empty-stream 重试循环；400 走已含 pool-mode `RetryableOnSameAccount` 的 helper。
- `billing_service.go`：上游 Fable 5.1 `needsMaxReasoningEffortMultiplier` 与本地 GPT-5.5 fast 2.5x / `usesOpenAILegacyLongContextPricing` 并存；**不**在 threshold==0 时回填 272000。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro()` 分发点（约 137–138 行）；`kiroTokenProvider` 字段+构造器体内 `NewKiroTokenProvider`；`PlatformKiro` 双锚点；L7b-2 四接缝（`provideCleanup` 顺序 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → kiroTokenRefresher`，末参 `pluginManager`）。
- `ProvideChannelMonitorRunner` 仍带 `ChannelMonitorQuotaFetcher`；`ProvideAccountTestService` 同时收 `kiroTokenProvider` + `pluginManager`。
- `SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；web2api 路由与 failover；OAuth `detachUpstreamContext`；L8 两 Modal 的 native 接缝；`AccountUsageCell` / `UsageProgressBar` 的 Kiro wide 变体。
- `AccountPlatform` 含 `kimi/zhipu/deepseek`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- `grokImagineGCD` 仍为 `int64` + `strconv.FormatInt`。
- `stripCodexTurnStartedAt` 仍在 fingerprint 测试中。
- `fetchUpstreamModelList` 仍为 `([]string, []byte, error)`，Kiro 分支三返回值。
- Go **1.27.0**；全仓无 git 冲突标记。

**生产迁移 / L9**：
- 上游新增同号 migration：四份 `232_*.sql`（usage_log upstream_request_id / channel cache 1h / group force openai fast / group reasoning effort over limit）、两份 `233_*.sql`、两份 `234_*.sql`。部署时由 Actions 受控跑迁移；本仓库迁移 runner 以 **filename** 为主键，同号文件都会执行。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖**。
- rebase 重写了 222 个本地提交，以 `git push --force-with-lease=main:938638b43` 更新 `origin/main`。

**首轮 Actions（`fc0acb7ff`，带 `[deploy]`）**：
- **Security Scan** run `34043844625`：success。
- **CI** run `34043844627`：`shell` / `frontend` / `golangci-lint` success；**test failure**（`TestPrepareUsageLogInsert_UpstreamRequestIDArgWiring` 仍按 `$62` 尾下标 -4 找 `upstream_request_id`，加入 `kiro_credits` 后该槽是 `session_id`）。
- **Build** run `34043844638`：二进制已编出，Deploy 因后续 push 被 cancelled。未部署。

**跟进修复（`2a86ff4ab`，带 `[deploy]`）**：
- `usage_log_repo_insert_shape_unit_test.go`：`upstream_request_id` 改为倒数第 5 槽（尾序 `created_at, kiro_credits, native_compaction_v2, session_id, upstream_request_id`）。未在本机跑测试。

**复验 Actions（`2a86ff4ab`）全绿并部署**：
- **CI** run `34044301654`：`shell` / `test` / `frontend` / `golangci-lint` 均 success。
- **Security Scan** run `34044301665`：success。
- **Build** run `34044301685`：构建 success，**Deploy 真实执行** success。产物 `sub2api-linux-amd64-2a86ff4ab7deb60f9c4acd9cfb47dfa34551d25e`，`systemctl restart sub2api-modded.service`，宿主机与 NPM `/health` 均为 200。服务 `active`，`ActiveEnterTimestamp=Sun 2026-09-06 12:11:46 EDT`，MainPID=`4066917`。
- 部署 marker：`commit=2a86ff4ab…`，`sha256=cd4f328da43fbdbc9c3de33a1f82de8f06c260b95e11363718b35f5d7b983fd3`，`deployed_at=2026-09-06T16:11:46Z`，备份 `bin/sub2api.bak.34044301685.1`。
- 本机只读：`172.19.0.1:18081/health` **200** `{"status":"ok"}`；`docker exec npm-app curl` 亦为 200。
- 生产 VERSION 随该二进制升到 **0.2.1**。

---

### 2026-09-18：rebase 到 upstream v0.2.5（efe9aab1e）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `ab99d56e9`（VERSION `0.2.1`）。本轮 `upstream/main` 推进到 `efe9aab1e Merge pull request #7246 ...`：新增 **430** 个提交，803 文件 +45954/-4308。新 tag **`v0.2.2`**（`5485f368b`）、**`v0.2.3`**（`8fa67d477`）、**`v0.2.4`**（`5de5e2bed`）、**`v0.2.5`**（`86f93c28e`）；VERSION 文件随后在 `881f32026` 对齐到 **0.2.5**，head 再超前 tag 53 个提交。Go 仍为 **1.27.0**。
- 上游本轮主要范围：
  - **新平台**：MiniMax（migration `237_*`）、OpenCode Go（`238_opencode_go_platform.sql`，账号模式 Zen/GO）。
  - **分组模型白名单**：`235_group_model_allowlist.sql` + `236_*_repair.sql`。
  - **配额**：`238_purge_unlimited_user_platform_quotas.sql`；站点计费模式 recharge/subscription。
  - **OpenAI / Codex**：GPT-6 Astra pro mode、gpt-image-2.5 OAuth、WS pool / 绑定 context、privacy CF challenge、plan-type 标签。
  - **Antigravity / Gemini**：Gemini 3.8 Flash、SSE 分隔、attribution 429、token cache 隔离、mixed model listing。
  - **DeepSeek / Grok**：官方模型名校验、native Responses 工具输出媒体、Grok media 槽位与 eligibility。
  - **其它**：grpc 1.83.2、兑换分页、OAuth 暂停账号继续刷新、大量前端可访问性/支付/分页修。
- 本地 **225** 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20260918T005604Z`（指向旧 `origin/main` = `d98a76709`）。

**冲突文件与合并策略**（9 个提交冲突，全为「两边都保留」型）：
- `openai_images_responses.go` / `openai_images_web2api.go`：本地 `shouldFailoverOpenAIImagesOAuthResponse` 与上游 `shouldFailoverOpenAIUpstreamResponse(account, ...)` 新签名并存。
- `frontend/package.json`：上游 `check:i18n` 进 `build`，本地保留 `build:fast` / `build:check`。
- `scheduler_cache.go`：`openai_images_transport` 与上游 `account_scheduling_threshold` 都留在 credentials 过滤键。
- `routes/gateway.go`：`GET /images/capability` 改用上游 `rootRoute` helper，不回退旧 `r.GET` 中间件链。
- `openai_gateway_chat_completions.go`：TTFT `SetOpenAITTFTTraceUpstreamStatus` + 上游 `cancelUpstream()` defer。
- `setting_handler.go` / `setting_public.go` / `AppSidebar.vue`：本地 `AvailableModelsEnabled` 与上游 `SubscriptionEnabled` / `ChannelMonitorHideUserRanking` 并存。
- `frontend/src/types/index.ts`：`AccountPlatform` 收 `minimax`/`opencode_go`；`AccountType` 仍含 `'kiro'`，**不含** kiro 平台。
- `domain/constants.go`：`PlatformMiniMax` / `PlatformOpenCodeGo` 与 `PlatformKiro` 并存。
- `EditAccountModal.vue`：Kiro native 提交分支 + OpenCode Zen vs GO 块放进 kiro legacy `<template>` 内，CN `account_mode` 用 `currentOpenCodeOrCNMode()`。
- `wire_gen.go`：`ProvideAdminHandlers` 插入 `kiroOAuthHandler`；不重复声明已前移的 `ollamaCloudUsageService`。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro()` 分发点（约 137 行）；`kiroTokenProvider` 字段+构造器体内 `NewKiroTokenProvider`；`PlatformKiro` 双锚点；L7b-2 四接缝（`provideCleanup` 顺序 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → kiroTokenRefresher`，末参 `pluginManager`）。
- `ProvideChannelMonitorRunner` 仍带 `ChannelMonitorQuotaFetcher`；`ProvideAccountTestService` 同时收 `kiroTokenProvider` + `pluginManager`。
- `SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；web2api 路由与 failover（新 `account` 首参）；OAuth `detachUpstreamContext`；L8 两 Modal 的 native 接缝；`AccountUsageCell` / `UsageProgressBar` 的 Kiro wide 变体 + 上游 `labelWidth`。
- `AccountPlatform` 含 `kimi/zhipu/deepseek/minimax/opencode_go`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- `grokImagineGCD` 仍为 `int64` + `strconv.FormatInt`。
- `stripCodexTurnStartedAt` 仍在 fingerprint 测试中。
- `getAvailableModels` 仍返回 `availableModelsQueryResult`，无 `return nil`。
- usage_log INSERT 仍 `$1–$63`，尾序 `upstream_request_id, session_id, native_compaction_v2, kiro_credits, created_at`。
- Go **1.27.0**；全仓无 git 冲突标记。

**生产迁移 / L9**：
- 上游新增同号 migration：`235_*` / `236_*`（分组模型白名单）、`237_*`（MiniMax）、两份 `238_*.sql`（OpenCode Go 平台 + 清洗 unlimited 配额）。部署时由 Actions 受控跑迁移；本仓库迁移 runner 以 **filename** 为主键，同号文件都会执行。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖**。
- rebase 重写了 225 个本地提交，以 `git push --force-with-lease=main:d98a76709` 更新 `origin/main`。

**首轮 Actions（`250ead1c3`，带 `[deploy]`）**：
- **Security Scan** run `35293882639`：success。
- **CI** run `35293882602`：`shell` / `golangci-lint` success；**frontend failure**（`localeKeyCompleteness` 英文缺 69 个本地 overlay key）；**test failure**（`TestGetAvailableModels_FiltersMixedAntigravityModelsByNativePlatform` 仍按 3.6 列表断言）。
- **Build** run `35293882614`：frontend `check:i18n` 同样失败，Deploy skipped。

**跟进修复**：
- `1d890eca4`：i18n completeness 测试合并 `locales/modded` overlay，并补 probe-models / available-models 文案。
- `1298cc5a5`：discovery 测试期望补上 Gemini 3.7/3.8 Flash passthrough。

**复验 Actions（`1298cc5a5`）全绿并部署**：
- **CI** run `35294825861`：`shell` / `frontend` / `golangci-lint` / `test`（unit + integration）均 success。
- **Security Scan** run `35294825849`：success。
- **Build** run `35294825788`：构建 success，**Deploy 真实执行** success。产物备份 `bin/sub2api.bak.35294825788.1`，服务 `active`，`ActiveEnterTimestamp=Thu 2026-09-17 21:26:48 EDT`，MainPID=`4170938`。
- 二进制 sha256=`1f61717caa0c4c33628c5780b211a4444d3293197f7b9158f7c44974439c3855`。
- 本机只读：`172.19.0.1:18081/health` **200** `{"status":"ok"}`；`docker exec npm-app curl` 亦为 200。
- 生产 VERSION 随该二进制升到 **0.2.5**。

---

### 2026-09-23：rebase 到 upstream v0.2.7（fd80b08c9）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `efe9aab1e`（VERSION `0.2.5`）。本轮 `upstream/main` 推进到 `fd80b08c9 Merge pull request #5616 ...`：新增 **255** 个提交，508 文件 +33297/-2176。新 tag **`v0.2.7`**（`aea725f2e`）；VERSION 文件对齐到 **0.2.7**，head 再超前 tag 237 个提交。Go 仍为 **1.27.0**。
- 上游本轮主要范围：
  - **OpenCode Go 用量窗口**：官方周/月配额查询、同 Key 组共享、自动刷新、列表 DTO。
  - **Claude Code CLI 版本同步**：出站身份版本跟随官方发布。
  - **新模型**：GPT-6 Sol / Luna、Claude Opus 5.5、Seedance native API（v0.2.7）。
  - **计费 / 调度**：渠道 reasoning effort 倍率（migration `239_*`）、simple-mode key spending window、scheduling rate fallback。
  - **运营**：线下提现登记、备份月度归档、日志保留、兑换/风控/支付前端修。
  - **网关**：Antigravity Gemini 裸模型 thinking 变体、SSE 注释心跳、HTTP/2 keepalive、Responses stream error schema。
  - **其它**：plugin host services status bridge、content moderation engine meta（`238b_*`）、affiliate ledger operation id（`240_*`）。
- 本地 **229** 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20260923T075937Z`（指向旧 `origin/main` = `d9cd1a014`）。

**冲突文件与合并策略**（全为「两边都保留」型）：
- `.gitignore`：上游 `issues/` 与本地 `bin/` / `.narrafork/` / `.tmp_admin_hash.go` 并存。
- `account.go`：上游独立 `OpenAIImagesCapabilityAPIKey` + 本地 Basic/Native 拆分；Basic/Native 资格含 `SetupToken`。
- `config.go` / `http_upstream.go`：本地 `OpenAITTFTTrace` 与上游 `SimpleModeKeyRateLimitEnabled` 并存；解压留在 `doUpstreamRequest`，Do/DoWithTLS 只记 TTFT 状态。
- `domain_constants.go`：上游 `SettingKeyOpenCodeGoUsageSettings` 与本地 `SettingKeyAvailableModelsEnabled` 并存。
- `gateway_service.go`：上游 `mixedListing*` helper 与本地 `availableModelsQueryResult` / `availableModelMatchesDiscoveryPlatform` 并存；passthrough 短路禁止 `return nil`。
- `frontend/src/api/admin/accounts.ts`：OpenCode Go usage API 与本地 `probeModels` 一并导出。
- `gateway_forward_as_{chat_completions,responses}.go`：上游「先映射再转换」+ Opus 5.5 校验保留；转换后补回 Kiro `web_search` 过滤；empty-stream 重试从 `forwardedBody` 取 effort；failover 事件补 `ProxyID`/`ProxyName`。
- `UsageView.vue`：上游 CSV `-` 转义与本地 Kiro Credits 导出列并存。
- `wire.go` / `wire_gen.go` / `service/wire.go` / `wire_gen_test.go`：`ClaudeCodeVersionSyncService` 与 `KiroTokenRefresher` 并存；`ProvideAdminHandlers` 同时传 `kiroOAuthHandler` 与 `openCodeGoUsageService`；`ProvideAccountTestService` 同时收 `kiroTokenProvider`、上游 `ProvidePluginManager` + `pluginKVStore`。
- `billing_service.go`：上游 Opus 5.5 Fast 2x、GPT-6 Sol/Luna cache-write premium 与本地 Fable 5.1 `MaxReasoningEffortMultiplier` 并存；**不**在 threshold==0 时回填 272000。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `internal/kiro` 整包 42 文件；`Forward` 的 `IsKiro()` 分发点；`kiroTokenProvider` 字段+构造器体内 `NewKiroTokenProvider`；`PlatformKiro` 双锚点；L7b-2 四接缝（`provideCleanup` 顺序 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → claudeCodeVersionSync → kiroTokenRefresher`，末参 `pluginManager`）。
- `ProvideChannelMonitorRunner` 仍带 `ChannelMonitorQuotaFetcher`；`ProvideAccountTestService` 同时收 `kiroTokenProvider` + `pluginManager`。
- `SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；web2api 路由与 failover（`account` 首参）；OAuth `detachUpstreamContext`；L8 两 Modal 的 native 接缝；`createAccountAndFinish` 先 `withUpstreamRequestIdHeader` 再对 `apikey|bedrock|kiro` 注入配额；`AccountUsageCell` 的 CN / OpenCode / Kiro 独立 `v-else-if`；`UsageProgressBar` 的 Kiro wide 变体 + 上游 `labelWidth`。
- `AccountPlatform` 含 `kimi/zhipu/deepseek/minimax/opencode_go`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- `grokImagineGCD` 仍为 `int64` + `strconv.FormatInt`。
- `stripCodexTurnStartedAt` 仍在 fingerprint 测试中。
- `getAvailableModels` 仍返回 `availableModelsQueryResult`，无 `return nil`。
- usage_log INSERT 仍 `$1–$63`，尾序 `upstream_request_id, session_id, native_compaction_v2, kiro_credits, created_at`。
- Go **1.27.0**；全仓无 git 冲突标记。

**生产迁移 / L9**：
- 上游新增 migration：`238b_content_moderation_engine_meta.sql`、`239_channel_reasoning_effort_multipliers.sql`、`240_affiliate_ledger_operation_id.sql`。部署时由 Actions 受控跑迁移；本仓库迁移 runner 以 **filename** 为主键。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖**。
- rebase 重写了 229 个本地提交，以 `git push --force-with-lease=main:d9cd1a014` 更新 `origin/main`（`3ff265cbc`）。该文档提交误带 `[deploy]`，已触发 Build+Deploy。
- **首轮 Actions（`3ff265cbc`）**：
  - **Security Scan** run `35837498441`：success。
  - **Build+Deploy** run `35837498480`：因误带 `[deploy]` 已执行；助手判定成功，sha256 / `/health` 未单独复核。
  - **CI** run `35837498426`：**失败**（Unit tests）。与 rebase 冲突无关，是上游测试语义盖过本地补丁：
    1. Fable 5.1：上游 `*HasNoImplicitReasoningMultiplier` 断言 xhigh==max（1x），本地仍保留 `MaxReasoningEffortMultiplier=3`，实际 0.30 vs 期望 0.10。
    2. multipart 生图：本地 `isOpenAIImageUploadContentType` 拒绝无 PNG magic 的 `"original-image-bytes"` / `"fixture-image"`，返回 400 `multipart file image must be an image`。
- **跟进修复**（`602e916b9`，**不带** `[deploy]`）：
  - 计费测试改回本地 3x 断言（`Fable51MaxEffortUsesTripleQuota` / `Fable51MaxEffortUsesDefaultMultiplier`）。
  - compatible / composite images 测试 fixture 换成带 PNG 签名的字节。
  - 实现层未改：Fable 3x 与图片校验都保留。
- **复验 Actions（`602e916b9`）**：
  - **Security Scan** run `35839406408`：success。
  - **Build** run `35839406432`：success（文档/测试提交，无 `[deploy]`，未再部署）。
  - **CI** run `35839406501`：Unit tests / frontend / golangci-lint 已过；**Integration tests 失败** `TestGroupReasoningPricingRoundTripAndBilling`：未配置 max 时本地 Fable 隐式 3x 得到 0.0042，上游断言 0.0014。
- **再修**（`26dbf45e0`，**不带** `[deploy]`）：该集成测试改用 `claude-sonnet-4`，避免和 Fable 隐式 3x 叠乘；实现仍保留 3x。
- **复验 Actions（`26dbf45e0`）全绿**（未再部署；生产二进制仍是误带 `[deploy]` 的 `3ff265cbc`）：
  - **CI** run `35840550917`：`shell` / `frontend` / `golangci-lint` / `test`（Unit tests + Integration tests）均 success。
  - **Security Scan** run `35840550872`：success。
  - **Build** run `35840550890`：构建 success，**Deploy skipped**（提交无 `[deploy]`）。
- **生产只读复核（`3ff265cbc` 那次误部署，run `35837498480`）**：
  - 备份 `bin/sub2api.bak.35837498480.1`；服务 `active`，`ActiveEnterTimestamp=Wed 2026-09-23 04:40:21 EDT`，MainPID=`34990`。
  - 二进制 sha256=`4351ddb1816c240ed923cdfd5590d2397e3e67eaa639924544f1a5f980d55653`。
  - `172.19.0.1:18081/health` **200** `{"status":"ok"}`；`docker exec npm-app curl` 亦为 200。
  - 测试修复未改产品代码，无需为 `602e916b9` / `26dbf45e0` 再部署。
- 本轮 rebase 到 upstream v0.2.7 **完成**（CI 复验通过；L9 仍未做）。

---

### 2026-09-28：Kiro IdC Profile 发现与用量/模型 REST 兼容
**类型**：反代适配 / 故障修复

**背景**：
- 新建 Kiro 账号 #5003（`type=kiro`、`platform=anthropic`）连接测试收到上游 HTTP 400，提示流式请求必须携带 `profileArn`；本地虽有 `ListAvailableProfiles`，此前没有接入调用路径。
- 参考 ZyphrZero/kiro.rs v0.9.0 的 Profile 发现和用量接口修复；该仓库是协议参考，**不是**本机停用的旧 Rust 服务来源。官方 sub2api 不提供此 Kiro 原生链路。

**改动摘要**（`ab990991d`）：
- `internal/kiro`：IdC/Social 缺 ARN 时跨地区扫描真实 Profile；完整空扫描后才允许流式 Builder ID / Social 兼容 ARN，REST 只带真实 ARN；推理区域按真实 ARN 选择，显式区域冲突时报错，不在部分扫描或身份不明时随意绑定。
- `service/kiro_token_provider.go` + `repository/account_repo.go`：同账号、同代理解析有效 token 后发现 Profile；按 `type='kiro'`（**不是** `platform='kiro'`）以 JSONB CAS 增量持久化 ARN / 刷新 token，并在同一 SQL 中写 scheduler outbox；只在 Profile-only 并发变化时复用或重试，失败不使用未落库的新 token。
- `internal/kiro/upstream_api.go`：用量 GET 增 `isEmailRequired=true`，模型与用量 GET URL 编码真实 `profileArn`；按 SSO 区域 US/EU 有限候选回退，只对 403 或带 ARN 时特定 400 继续，429/其他错误直接返回。Builder 占位 ARN 不进 REST。
- 账号连接测试复用原生 Provider 与账号代理；上游事件错误、解码失败、空内容不再假报成功。原生模型同步失败不再静态伪装为实时权限；用量结果含 Error 不再清除账号错误。保留 legacy `base_url + api_key` 透传行为。

**rebase 风险点**：
- Kiro 仍以 `type=kiro`、`platform=anthropic` 存储；若将来迁移 L9，须同步审查用量分派、调度组平台与账号类型判据。不得把 CAS 改回旧 credentials 整体覆盖，也不得把 REST 的 400 重试搬到推理 POST。
- `internal/kiro/` 是本地独立包；`service/kiro_token_provider.go`、账号测试/用量分派、模型同步与 `repository/account_repo.go` 的窄 CAS 接缝均需在上游 rebase 后保留。

**验证结果**：
- 本机仅做 gofmt、`git diff --check` 静态核验；**未在生产服务器运行构建或测试，未手动重启**。
- 首轮 `ab990991d`：Security Scan success；CI / Build 的 repository 单元测试因新增 sqlmock 用例未声明连接关闭期望而失败，Deploy skipped。`30c8ca8e9` 补上 `ExpectClose`，只改测试代码。
- `30c8ca8e9`：CI `36372975540` 的 lint / frontend / unit+integration / shell / release-helpers 全绿；Security Scan `36372975569` success；Build `36372975527` success，Deploy skipped（该提交不带 `[deploy]`）。
- 生产部署须由带 `[deploy]` 的 Actions 工作流受控执行，并核对新二进制、服务状态、宿主机与 NPM 回源健康；#5003 的真实连通仍待上线后验证。

---

### 2026-09-28：ListAvailableProfiles 对齐 runtime 0.9.2 指纹
**类型**：修复 / 反代适配

**背景**：
- 账号 #5003 连接测试在 token resolve 阶段 fail-closed：`us-east-1` 与 `eu-central-1` 的 `ListAvailableProfiles` 均返回 HTTP 403，发现被标为 incomplete。
- 对照 Zyphr `list_available_profiles` 与本仓库用量 GET：Q 端点使用 runtime `0.9.2` 指纹（`aws-sdk-js/1.0.0` + `api/codewhispererruntime#1.0.0`），不带 `Accept` / `x-amzn-codewhisperer-optout`。发现请求此前误用 IDE `aws-sdk-js/2.0.0` 指纹。

**影响文件**：
- `backend/internal/kiro/profile.go`
- `backend/internal/kiro/profile_test.go`
- `backend/internal/kiro/upstream_api.go`
- `backend/internal/kiro/config.go`
- `docs/magic-patch-log.md`

**改动摘要**：
- `ListAvailableProfiles` 复用用量 GET 的 `setRESTHeaders`，固定 `KiroIDE-0.9.2`，保留 JSON-RPC `Content-Type` / `X-Amz-Target`。
- 去掉发现请求上的 `Accept` 与 `x-amzn-codewhisperer-optout`。
- 双区域非 2xx 仍 fail-closed，不把部分结果当唯一 Profile 落库。
- 补指纹断言与双区 403 incomplete 回归测试。

**与官方差异原因**：
- 官方 sub2api 没有这条 Kiro 原生发现链路；Q 端对客户端指纹敏感，错误 UA 会直接 403，无法发现 IdC `profileArn`。

**rebase 风险点**：
- 不得把发现请求改回 IDE `aws-sdk-js/2.0.0` / `api/codewhisperer#2022-11-11` 指纹。
- `usageAPIKiroVersion` 必须与用量 GET 共用；不要改回 `DefaultConfig().KiroVersion`。

**验证结果**：
- 本机仅做 gofmt、`git diff --check` 静态核验；**未在生产服务器运行构建或测试，未手动重启**。
- 生产部署由带 `[deploy]` 的 Actions 工作流受控执行后，再核对 #5003 账号测试是否仍双区 403。

---

### 2026-09-28：Kiro profile 发现 403 对齐 Zyphr fail-open
**类型**：修复 / 反代适配

**背景**：
- 指纹对齐 `d758bfa4f` 上线后，#5003 仍在 `ensureProfile` 双区 `ListAvailableProfiles` HTTP 403 处 fail-closed，Generate 从未发出。
- 对照已跑通的 Zyphr kiro.rs v0.9.0：发现失败（非 429）只 warn，继续用 Social/BuilderID 占位 `profileArn` 打 `generateAssistantResponse`。

**影响文件**：
- `backend/internal/service/kiro_token_provider.go`
- `backend/internal/service/kiro_token_provider_test.go`
- `backend/internal/kiro/profile.go`
- `backend/internal/kiro/profile_test.go`
- `backend/internal/kiro/credentials.go`
- `backend/internal/kiro/endpoint.go`
- `backend/internal/kiro/endpoint_test.go`
- `backend/internal/kiro/config.go`
- `docs/magic-patch-log.md`

**改动摘要**：
- `ensureProfile`：IdC/Social 在发现非 429 错误时 fail-open，设置 `ProfileScanConfirmed` 走占位 ARN；**不落库、不负缓存**，下次请求仍重试发现。HTTP 429 仍 fail-closed。
- `ListAvailableProfiles` 本身仍在任一区非 2xx 时返回 incomplete（不把部分结果当唯一 Profile 落库），429 包装 `ErrProfileDiscoveryRateLimited`。
- IDE generate API 去掉 `x-amzn-kiro-profile-arn`（ARN 只进 JSON body，对齐 Zyphr `decorate_api`）。
- 默认 `systemVersion` 改为 Zyphr 的 `macos`。

**与官方差异原因**：
- 官方 sub2api 没有这条 Kiro 原生链路。Q 上 `ListAvailableProfiles` 对部分 IdC 会 403，但 Generate 仍接受占位 ARN；fail-closed 会把能通的账号整段拦住。

**rebase 风险点**：
- 不得把发现 403 改回阻断 Resolve。
- 不得把部分扫描结果重新落库。
- 不得把 `x-amzn-kiro-profile-arn` 加回 generate API。
- `usageAPIKiroVersion` 仍须与用量 GET 共用 0.9.2。

**验证结果**：
- 本机仅做源码修改与静态核对；**未在生产服务器运行构建或测试，未手动重启**。
- 待带 `[deploy]` 的 GitHub Actions 构建部署后，用 #5003 再打账号测试 / `/v1/messages`。

---

### 2026-09-28：rebase 到 upstream v0.2.9（9a62841fd）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `fd80b08c9`（当时 VERSION `0.2.7`；官方随后把该提交标成 **`v0.2.8`**）。本轮 `upstream/main` 推进到 `9a62841fd chore: sync VERSION to 0.2.9 [skip ci]`：新增 **71** 个提交（38 个非 merge），117 文件 +3133/-378。新 tag **`v0.2.8`**（`fd80b08c9`）与 **`v0.2.9`**（`4c00df2e0`）；VERSION 文件在 `9a62841fd` 对齐到 **0.2.9**。Go 仍为 **1.27.0**。
- 上游本轮主要范围：
  - **网关 / 协议**：Anthropic structured outputs beta 保留；OpenAI 桥接尊重 thinking disabled；Responses beta / message type / multi-agent beta；客户端断开统一标 499。
  - **透传模型发现**：OpenAI passthrough 账号不再用自身陈旧 mapping 整表收窄白名单，改为 skip mapping 后由 `supplementUnmappedOpenAIModels` 补默认集（PR #7526）。
  - **Antigravity**：MALFORMED_FUNCTION_CALL 空流重试、PDF inlineData、string const 约束、Signature-only 事件不算有效数据。
  - **计费 / 调度**：account stats 长上下文计费门槛、channel 图片价未设时继承目录价、Free Fast 缺价零成本仍写 usage log、OpenRouter Opus 5.5 别名、将来配额 reset 不误恢复。
  - **APICompat**：GPT-6 起视为 reasoning、空 final text 恢复、tool 参数在 content_block_start 带出、OpenCode Zen DeepSeek reasoning 占位。
  - **运营 / UI**：模型白名单 glob 通配、plaza 视频独立计费倍率、usage bar 空闲窗口倒计时、组弹窗清理、CCSwitch usage/Codex 路径、Windows Codex catalog `~/`、删掉废弃 rate-limit 默认。
- 本地 **239** 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20260928T151002Z`（指向旧 `origin/main` = `cc87a5add`）。

**冲突文件与合并策略**：
- `backend/internal/service/gateway_service.go`（重放 `a9cdeafee` 时，34/239）：上游 PR #7526 的 passthrough `continue` + `supplementUnmappedOpenAIModels` 与本地 `for i := range accounts` / `availableModelsQueryResult` / `availableModelMatchesDiscoveryPlatform` 并存。**不**把本地旧的「任一透传账号就整表 `return` 空结果」短路合回来。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `internal/kiro` 整包 44 文件；`Forward` 的 `IsKiro()` 分发点；`kiroTokenProvider` 字段+构造器体内 `NewKiroTokenProvider`；`PlatformKiro` 双锚点；L7b-2 四接缝（`provideCleanup` 顺序 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → claudeCodeVersionSync → kiroTokenRefresher`，末参 `pluginManager`）。
- `ProvideChannelMonitorRunner` 仍带 `ChannelMonitorQuotaFetcher`；`ProvideAdminHandlers` 同时传 `kiroOAuthHandler`、`cnProviderHandler`、`openCodeGoUsageService`（`ollamaCloudUsageService` 未在 handlers 前重复声明）。
- `SensitiveCredentialKeys` 的 kiro 键；web_search 过滤两处；web2api 路由与 failover（`account` 首参）；OAuth `detachUpstreamContext`；L8 两 Modal 的 native 接缝；`createAccountAndFinish` 先 `withUpstreamRequestIdHeader` 再对 `apikey|bedrock|kiro` 注入配额；`AccountUsageCell` 的 CN / OpenCode / Kiro 独立 `v-else-if`；`UsageProgressBar` 的 Kiro wide 变体 + 上游 `labelWidth`。
- `AccountPlatform` 含 `kimi/zhipu/deepseek/minimax/opencode_go`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- `grokImagineGCD` 仍为 `int64`；`stripCodexTurnStartedAt` 仍在 fingerprint 测试中；Fable 5.1 隐式 3x 与 PNG fixture、`TestGroupReasoningPricingRoundTripAndBilling` 用 `claude-sonnet-4` 都还在。
- `getAvailableModels` 仍返回 `availableModelsQueryResult`，passthrough 走 skip-continue，无 `return nil`。
- usage_log INSERT 仍 `$1–$63`，尾序 `upstream_request_id, session_id, native_compaction_v2, kiro_credits, created_at`。
- 计费：`needsOpus55FastMultiplier` + `needsMaxReasoningEffortMultiplier` + `usesOpenAILegacyLongContextPricing` 与 GPT-6 cache-write premium 并存；**不**在 threshold==0 时回填 272000。
- Go **1.27.0**；全仓无 git 冲突标记。

**生产迁移 / L9**：
- 上游本轮**无新增 SQL migration**（最新仍是 `238b_*` / `239_*` / `240_*`）。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖**。
- rebase 重写了 239 个本地提交，以 `git push --force-with-lease=main:cc87a5add` 更新 `origin/main`（`e3f1b1512`，**不带** `[deploy]`）。
- **Actions（`e3f1b1512`）全绿**：
  - **CI** run `36441967390`：`shell` / `golangci-lint` / `test`（Unit + Integration） / `frontend` / `release-helpers` 均 success。
  - **Security Scan** run `36441967388`：success。
  - **Build** run `36441967405`：构建 success，**Deploy skipped**（提交无 `[deploy]`）。
- 本轮无测试失败，不需要为跟上游补测试用例。
- **上线 v0.2.9**：`5bf74a06b chore: ignore local agent-tools dumps [deploy]`（同时把排障用的 `agent-tools/` 加进 `.gitignore`），Build+Deploy run `36508061448` 三段全 success。
  - 部署标记 `/root/sub2api-modded-data/deployments/last-github-actions-deploy.json`：`commit=5bf74a06b…`、`health_code=200`、`npm_health_code=200`、`deployed_at=2026-09-29T01:31:16Z`、`backup=bin/sub2api.bak.36508061448.1`。
  - 服务 `active (running)`，MainPID=`2277917`，`ActiveEnterTimestamp=Mon 2026-09-28 21:31:12 EDT`；二进制 sha256=`e98f5552d95307eabe21617d24dbda60348c7e9176158e8fa6486bb06e537932`。
  - `172.19.0.1:18081/health` **200** `{"status":"ok"}`；`docker exec npm-app curl` 亦 200。
  - 启动后 `token_refresh` 对 grok 账号 4685/4686/4693/4694/4695 报 `GROK_OAUTH_REQUEST_FAILED … Proxy Authentication Required`。**与本次升级无关**（代理认证问题，非 v0.2.9 引入），待代理侧处理。
- 本轮 rebase 到 upstream v0.2.9 **完成并已上线**（CI 复验通过；L9 仍未做）。

---

### 2026-09-29：修复 Kiro MapModel 把 Opus 5.5 静默降级成 Opus 5
**类型**：修复 / 反代适配

**背景**：
- 用户反馈 `claude-opus-5-5` 经 Cursor / kiro-rs 走 Kiro 时偶发「空回」（Cursor 报 `error decoding response body`，kiro-rs 报「end_turn 但无内容」）。
- 排查结论（本机 kiro-rs `usage_log` + `traces.db` 取证）：
  - **空回是上游行为、少数且间歇**：kiro-rs 侧 `claude-opus-5.5` 共 294 次、success 291、零输出仅 10（约 3.4%），输出中位数 223 token（高于 Opus 5 的 108）。零输出集中在大上下文（27k–52k input），`traces.db` 显示三类上游成因：400 `Invalid tool use format`、500 高负载、大上下文时 200 但 0 输出。**不是模型不被支持**，本地配置改不了这部分。
  - **另发现本地真 bug（本次修复对象）**：kiro-rs 把 `claude-opus-5.5`（点号）原样透传给 CodeWhisperer 且能正常出内容，说明上游认识 5.5；而 sub2api-modded 的 `internal/kiro` `MapModel` 因 `claude-opus-5-5` 含子串 `opus-5`，先命中 `opus-5` 分支被**静默降级成 `claude-opus-5`**。结果：走 sub2api 的 5.5 实际跑 Opus 5，却按 5.5 计费（`claude.IsOpus55` 用请求名判定）。

**影响文件**：
- `backend/internal/kiro/model_map.go`
- `backend/internal/kiro/model_map_test.go`

**改动摘要**：
- `MapModel` opus 分支在 `opus-5` 之前先判 `5-5` / `5.5`，映射到规范 upstream id `claude-opus-5.5`（对齐 kiro-rs 透传形态）。`-thinking` 变体同样命中。
- `ContextWindowSize` 把 `claude-opus-5.5` 纳入 1M 上下文集合。
- 补测试：`claude-opus-5-5` / `claude-opus-5.5` / `-thinking` → `claude-opus-5.5`；上下文 1M。`claude-opus-5` 仍映射自身，不受影响。
- **不改** effort：映射后 `FallbackSupportedEfforts("claude-opus-5.5")` 仍走 default→nil（legacy XML thinking）。计费侧 `claude` 包 `effort_catalog.go` 早已用归一化正确识别 `opus-5-5`（含 OpenRouter 点号），不受影响。
  - **更正（2026-09-29）**：此处原写「与 kiro-rs 对 Opus 5 系『跳过原生 effort』一致」是误判——kiro-rs 二进制里 `opus-5, skipping unsupported reasoning effort` 是两个相邻字符串拼接，不是规则。kiro.rs 实际对 Opus 5 系下发原生 effort；见下一条「Kiro effort 表补 Opus 5 / Sonnet 5」。

**与官方差异原因**：
- 官方 sub2api 无此 Kiro 原生链路与 `internal/kiro` MapModel；Opus 5.5 的规范化只存在于本地魔改。

**rebase 风险点**：
- opus 分支里 `5-5`/`5.5` 判断必须保持在 `opus-5`/`opus5` **之前**，否则又会被 `opus-5` 子串吞掉。
- 若上游后续出更高 opus 小版本，沿用「更具体的小版本先判」的顺序。

**验证结果**：
- 本机用 go1.27.0 toolchain 跑 `go test ./internal/kiro/`：ok；`go vet` / `gofmt` 干净。
- 空回的上游成因未改（非本地可控）；本次仅修正模型名映射与上下文窗口。
- 上线：`1c9d03865 …[deploy]`，Build+Deploy run `36510994556` 三段全 success。
  - 部署标记：`commit=1c9d03865…`、`sha256=e479fc61e8cc5a2ad1a29bd704029282b311b6572aecb876dbe3d72aaa739527`、`health_code=200`、`npm_health_code=200`、`deployed_at=2026-09-29T02:14:07Z`、`backup=bin/sub2api.bak.36510994556.1`。
  - 服务 `active (running)`，MainPID=`2303099`，`ActiveEnterTimestamp=Mon 2026-09-28 22:14:03 EDT`；`/health` 直连 + NPM 均 200。

---

### 2026-09-29：Kiro effort 表补 Opus 5 / 5.5 与 Sonnet 5 原生 effort
**类型**：修复 / 反代适配

**背景**：
- 用户问 11:20:31（北京时间）那条 `claude-opus-5.5` + `effort=max` 是否生效。`usage_logs` 记 `requested_reasoning_effort=max`、`reasoning_effort=max`，但这两列只记**客户端请求值**，不代表上游收到。
- 用生产同款 `kiro.PrepareRequest`（不传 `SupportedEfforts`，与 `kiro_gateway.go` 一致）复现：opus-5.5 三种形态都**不发**原生 `output_config.effort`——仅 effort 时被丢弃；adaptive+effort 退化成 system 里的 XML 提示 `<thinking_effort>max`；enabled+budget 用 `<max_thinking_length>`、effort 被忽略。对照 opus-4.8 三种形态都发原生 `effort: max`。
- 根因：`FallbackSupportedEfforts` 只认 opus 4.6/4.7/4.8 与 sonnet 4.6，Opus 5 系 / Sonnet 5 返回 nil → `DecideLegacy`。14 天内 Kiro 账号 199 条 opus-5.5 `effort=max` 请求均未按原生参数下发。
- 参照 kiro.rs master `src/anthropic/converter.rs` 的 `model_supports_native_reasoning`：`contains("opus-5")` / `contains("sonnet-5")` 下发原生 effort，xhigh 保留。本机 kiro-rs 跑 opus-5.5 294 次无 effort 相关 400。

**影响文件**：
- `backend/internal/kiro/effort.go`
- `backend/internal/kiro/effort_test.go`
- `backend/internal/kiro/handler_test.go`
- `backend/internal/service/kiro_gateway.go`

**改动摘要**：
- `FallbackSupportedEfforts`：opus 分支最前面加 `opus-5` / `opus5` → low/medium/high/xhigh/max；sonnet 分支加 `sonnet-5` / `sonnet5` → 同五档。`opus-5` 不会误中 `opus-4-5` / `opus-4.5`。
- 测试：5 系支持 xhigh/max；4.5 仍无 effort（防子串误伤）；`TestPrepareRequestOpus55NativeMaxEffort` 锁定三种形态都带 `output_config.effort=max` 且不再注入 legacy XML。
- `[Kiro] native` 日志（流式 / 非流式）加 `upstream_model=` 与 `native_effort=`（实际下发的原生档位，未下发为 `none`），以后「effort 生效没有」可以直接从日志回答。

**未改（有意）**：
- **Opus 4.6**：kiro.rs 注释称上游只在 adaptive 下接受 `output_config`、xhigh 需降到 high。2026-09-29 用临时 key 实测 4.6 的 enabled+budget / adaptive / 纯 effort 三种形态带 `effort=max` 均 200 正常出结果，该限制当前上游不复现；Kiro 账号 14 天 4.6 流量为 0、相关报错为 0。维持原逻辑。
- 默认档位：带 thinking 但**不带** effort 时，Go 版用全局默认 `medium`（kiro.rs 按 budget_tokens 推导），与既有 4.x 行为一致；本次不改。用户实际流量均显式 `effort=max`，不受影响。

**rebase 风险点**：
- opus 分支里 `opus-5` 判断须在 4.x 版本号判断之前；若改回只认 4.x，Opus 5 系会重新静默退回 legacy。
- `usage_logs.reasoning_effort` 是请求值；判断是否真正下发看 `[Kiro] native ... native_effort=`。

**验证结果**：
- 本机只跑过 `go test ./internal/kiro/`（ok）；随后在本机对 `internal/service` 跑 `go vet` 期间整机重启（2.4G 内存），服务自恢复、health 200。此后按用户要求**本机不再跑任何测试/构建**，编译、vet、全量测试交给 GitHub Actions。
- **Actions（`15c6060df`）全绿**：CI run `36518927901`（`golangci-lint` / `test`（Unit + Integration）/ `frontend` / `shell` / `release-helpers`）success；Security Scan run `36518927847` success；Build+Deploy run `36518927834` 三段 success。
- 上线：部署标记 `commit=15c6060df…`、`sha256=a3124dfd24ef5d97fd787e2a2d4658eb29172787b0066cecd25e7ee25bf4389d`、`health_code=200`、`npm_health_code=200`、`deployed_at=2026-09-29T03:58:46Z`、`backup=bin/sub2api.bak.36518927834.1`；服务 MainPID=`9785`，`ActiveEnterTimestamp=Mon 2026-09-28 23:58:43 EDT`。
- 线上确认：用户 NarraFork 请求（北京时间 2026-09-29 12:25:33，api_key 44 → 账号 5004）日志为 `[Kiro] native model=claude-opus-5.5 upstream_model=claude-opus-5.5 native_effort=max`，200、credits 0.607、duration 10349ms。对比修复前同会话 11:20:31（未发原生 effort）：首 token 3054→6869ms、总耗时 3700→10349ms、输出 44→79 token；轮次不同，仅作旁证。

---

### 2026-09-29：Kiro 原生链路流式可靠性六项修复（对齐 kiro.rs v0.9.0）
**类型**：修复 / 反代适配

**背景**：
- 用户反馈走 sub2api 的 opus-5.5 常见空回、输出截断、思考截断；同上游走本机 Zyphr kiro-rs v0.9.0 则正常。
- 取证（账号 5004，北京时间）：
  - 10:14 前 198 条 opus-5.x 中 35 条在 **63.4–66.7s** 被切断：首 token 3–6s、输出中位 7 token、0 credits。原因是上游静默约 60s 后被空闲断开，而 Kiro 原生路径静默期不发 ping（Zyphr 25s、网关其他路径 10s）。NPM 超时为 15m，已排除。kiro-rs 同上游 617 条 opus-5.x 流有 32 条超过 70s，最长 184s。
  - 11:58 后 167 条中 12 条是瞬间 400 空回：每串是同一段对话被客户端反复重发（共 5 段，含 opus-5）。网关只记状态码，并记成一条 0 token 的「成功」，看不到上游原因。
- 只读比对 kiro.rs v0.9.0 与 Go 版（移植自旧 hank9999 版）确认 Go 缺后续修复。

**影响文件**：
- `backend/internal/kiro/{handler,stream,stream_util,eventstream,events,convert_response}.go` 及对应测试；删除 `stream_util_test.go`
- `backend/internal/service/kiro_gateway.go`，新增 `kiro_gateway_stream_test.go`

**改动摘要**：
1. **保活 ping**：新增 `DriveStreamWithOptions`，上游在独立 goroutine 读取；向客户端静默满 `gateway.stream_keepalive_interval`（默认 10s）即发 `event: ping`。
2. **上游读取与客户端解绑**：流式请求用 `detachStreamUpstreamContext`（同 Anthropic 路径），客户端断开不再取消上游读取、不再丢尾部计量。上游停滞由 `gateway.stream_data_interval_timeout`（默认 180s）兜底，超时以错误事件结束。
3. **400 原因可见**：上游 4xx 原文写日志（`[Kiro] native upstream client error ... body=`），写入 Ops（`setOpsUpstreamError` + `appendOpsUpstreamError`）。`writeKiroClientError` 改为返回 error，不再记成 0 token 成功。
4. **原生 reasoning 原样透传**：删除 `computeCumulativeDelta`。Kiro `reasoningContentEvent.text` 是增量片段（kiro.rs 流式原样转发、非流式直接拼接），旧的累积去重会把恰好等于前文前缀或尾部的片段误丢，导致思考截断/乱码。非流式路径原先完全丢弃原生思考，现已收集（含 redacted）。
5. **流出错不再伪装正常结束**：AWS SDK 用 `io.Copy` 读 payload，短读当成功，帧中途断开只表现为普通 `io.EOF`，被当成正常结束。`EventDecoder` 现按字节计数，帧内 EOF 返回 `io.ErrUnexpectedEOF`。读取失败、连续 5 个坏帧、静默超时一律发 `error` 事件、不发 `message_stop`，并记 Ops（`MarkOpsStreamFailure`）与日志（`[Kiro] native stream failed`），部分用量照常计费。单个坏 payload 帧跳过（同 kiro.rs）。非流式遇上游错误事件改返回 502，不再返回截断的 200。
6. **thinking 块补 `signature_delta`**：每个 thinking 块在 `content_block_stop` 前发 `signature_delta`（上游签名，否则占位 `sub2api-kiro-thinking-signature`）。流式 5 条关闭路径统一走 `closeThinkingBlock`，签名用后即清。非流式 thinking 块带 `signature`。回放时转换器只读 `block.thinking`，占位不会发给上游（同 kiro.rs 766bd96）。

**未改（有意，另议）**：
- 原生 thinking 开块时不 flush inline 缓冲、不关闭已开 text 块（Zyphr 会做）。答案正文里若出现字面 `<thinking>` 仍可能被误当思考。
- Claude Code 的 noop-delta keepalive（Anthropic 路径对新版 Claude Code 用 delta 代替 ping）未接到 Kiro 路径。
- 400 的具体根因要等本次上线后从日志看到上游原文再定。

**rebase 风险点**：
- Kiro 流必须走 `DriveStreamWithOptions(..., s.kiroDriveOptions())`，不要退回无保活的 `DriveStream`。
- 流式 `provider.Forward` 必须用解绑后的 ctx。
- `EventDecoder` 的 `countingReader` 帧内 EOF 转 `io.ErrUnexpectedEOF` 不可去掉，否则截断又会被当成正常结束。
- 不要恢复 reasoning 的累积去重。

**验证结果**：
- 本机未运行任何构建或测试（按用户要求全部走 GitHub Actions）。
- 先推 `a21a90b26`（不带 `[deploy]`）跑全量 CI：CI run `36544043602`（`golangci-lint` / `test`（Unit + Integration）/ `frontend` / `shell` / `release-helpers`）全 success；Build run `36544043765` 构建 + 单测 success，Deploy skipped；Security Scan run `36544043654` success。
- CI 全绿后由 `d05e9a3f7 …[deploy]` 上线：Build+Deploy run `36545245413` 三段 success。部署标记 `commit=d05e9a3f7…`、`sha256=651e5a2b96f7fae899c77bf237aa35a6fdd62ca25c07543aa5ce8810420165a5`、`health_code=200`、`npm_health_code=200`、`deployed_at=2026-09-29T08:52:44Z`、`backup=bin/sub2api.bak.36545245413.1`。服务 MainPID=`121626`，`ActiveEnterTimestamp=Tue 2026-09-29 04:52:41 EDT`；二进制内已含新日志串与占位签名。
- 线上真实流量核对（pings / skipped_frames 字段、失败原因日志、400 原文）：待部署后第一批 opus-5.5 请求。

---

### 2026-10-04：rebase 到 upstream v0.2.13（b8dece900）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `9a62841fd`（VERSION `0.2.9`）。本轮 `upstream/main` 推进到 `b8dece900 chore: sync VERSION to 0.2.13 [skip ci]`：新增 **95** 个提交（65 个非 merge），310 文件 +14905/−915。新 tag **`v0.2.10`**（`2f3fed2fd`）、**`v0.2.11`**（`96f4c115c`）、**`v0.2.12`**（`510606571`）、**`v0.2.13`**（`3040209f2`）；VERSION 文件在 `b8dece900` 对齐到 **0.2.13**。Go 仍为 **1.27.0**。
- 上游本轮主要范围：
  - **TypeSafe / Jev System One**：一等平台、校验与模型列表、API-key 上游计费探测。
  - **Claude**：Sonnet 5.5、原生 reset credit 查询与兑换。
  - **OpenAI / Codex**：GPT-6.1 Sol、远程模型目录、订阅计划识别、Astra Ultrafast、OpenAI 分组省略 Codex catalog、流式 usage 转发、晚到 cache 扣减。
  - **计费**：在途余额预留、API key 删除后仍结算 usage、未定价别名估价。
  - **网关**：复合模型归属、白名单 mapping 冲突、tool name 单次改写、Antigravity 首包前保活与上游错误脱敏。
  - **运营 / UI**：API key 创建数量与频率限制、按分组名排序、账号优先级步进、充值赠送/折扣阶梯、仪表盘用量/花费切换、Claude Code-only 分组客户端与 OpenAI 兼容降级、风控白名单、公开订单校验限流、邮箱验证码原子化。
  - **依赖 / 安全**：Axios 1.20.0；新增 `.github/SECURITY.md`。Grok CLI 身份头对齐 1.0.46。
- 本地 **251** 个提交全部重放到 `upstream/main` 之上。rebase 前打回溯分支 `backup/pre-rebase-20261004T133931Z`（指向旧 `origin/main` = `4bbcc6b3a`）。

**冲突文件与合并策略**（均两边保留）：
- `backend/cmd/server/wire_gen.go`（重放 `818486ee4`，31/251）：补 `availableModelHandler`。**不**再声明已经在 `ProvideAdminHandlers` 前创建的 `idempotencyCoordinator`（上游把它提前给 `ClaudeResetCreditService`）。
- `frontend/src/types/index.ts`（`70636c318`，41/251）：`AccountPlatform` 保留上游 `typesafe`；`AccountType` 保留本地 `'kiro'`。
- `backend/internal/service/account.go` 的 `GetBaseURL`（`dd319a358`，50/251）：Kiro 空 `base_url` 返回空串；TypeSafe 回 `typesafe.DefaultBaseURL`；其余 API Key 才回 Anthropic。
- `frontend/src/i18n/locales/en/misc.ts`、`frontend/src/i18n/locales/zh/misc.ts`、`frontend/src/views/user/PaymentView.vue`（`719be98e8`，63/251）：上游充值赠送/折扣阶梯与本地「到账 U」、`estimatedCredit` 并存。到账行显示 `U`。
- `backend/internal/service/gateway_forward_as_chat_completions.go`（`f06338018`，87/251）：保留 empty-stream 重试。上游 `handleCCStreamingFromAnthropic` 已去掉 `includeUsage`，流式分支按当前签名调用。Responses 路径自动合上。
- `backend/cmd/server/wire_gen.go`（`c7eed4f13`，161/251）：`ProvideAdminHandlers` 同时传 `kiroOAuthHandler` 与上游末参 `claudeResetCreditService`。
- `backend/internal/handler/admin/account_handler.go` 的 `GetAvailableModels`（`aaf314a51`，180/251）：TypeSafe 单模型分支与 `kiroAvailableModels()` 各自 `return`。
- `backend/internal/service/billing_service.go`（`8d2938f97`、`f8d51da85`，217–219/251）：cache-write premium 保留 `IsGPT61SolModelSpelling`；长上下文仍不在 threshold==0 时回填 272000。Fable 隐式 3x 与 Opus 5.5 Fast 2x 不动。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `internal/kiro` 整包相对备份无差异；`Forward` 的 `IsKiro()` 分发点；`kiroTokenProvider` 字段与构造器体内 `NewKiroTokenProvider`；`PlatformKiro` 双锚点。L7b-2 四接缝仍在：`provideCleanup` 顺序 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → claudeCodeVersionSync → kiroTokenRefresher`，末参 `pluginManager`。
- `ProvideChannelMonitorRunner` 仍带 `ChannelMonitorQuotaFetcher`；`ProvideAdminHandlers` 同时传 `kiroOAuthHandler`、`cnProviderHandler`、`openCodeGoUsageService`、`claudeResetCreditService`（`ollamaCloudUsageService` 未在 handlers 前重复声明）。
- `SensitiveCredentialKeys` 的 kiro 键；两处 web_search 过滤；web2api 路由与 failover；OAuth `detachUpstreamContext`；`AccountUsageCell` 的 Kiro credits 与 CN 单元格仍是独立分支；`UsageProgressBar` 的 Kiro wide 变体仍在。
- `AccountPlatform` 含 `kimi/zhipu/deepseek/minimax/opencode_go/typesafe`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- `grokImagineGCD` 仍为 `int64`；`stripCodexTurnStartedAt` 仍在 fingerprint 测试中；Fable 5.1 隐式 3x 与 PNG fixture 仍在；`TestGroupReasoningPricingRoundTripAndBilling` 仍用 `claude-sonnet-4`。
- `getAvailableModels` 仍返回 `availableModelsQueryResult`，passthrough 走 skip-continue，再由 `supplementUnmappedOpenAIModels` 补默认集。
- usage_log INSERT 仍 `$1–$63`，尾序 `upstream_request_id, session_id, native_compaction_v2, kiro_credits, created_at`。
- 计费：`needsOpus55FastMultiplier` + `needsMaxReasoningEffortMultiplier` + `usesOpenAILegacyLongContextPricing` 与 GPT-6 / GPT-6.1 Sol cache-write premium 并存；**不**在 threshold==0 时回填 272000。
- Go **1.27.0**；全仓无 git 冲突标记。

**生产迁移 / L9**：
- 新增两份同号 migration，按 filename 主键都执行：`241_add_typesafe_platform.sql`（平台 CHECK 加入 `typesafe`）、`241_add_payment_order_bonus_amount.sql`（`payment_orders.bonus_amount`）。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖，未手动重启**。
- rebase 重写了 251 个本地提交，以 `git push --force-with-lease=main:4bbcc6b3a` 更新 `origin/main`（`aac12c411`，**不带** `[deploy]`）。
- **Actions（`aac12c411`）全绿**：
  - **CI** run `37209693959`：`shell` / `golangci-lint` / `test`（Unit + Integration）/ `frontend` / `release-helpers` 均 success。
  - **Security Scan** run `37209693946`：success。
  - **Build** run `37209693909`：前端 embed 构建、后端测试、embed 二进制构建均 success；**Deploy skipped**（提交无 `[deploy]`）。
- 本轮无测试失败，不需要为跟上游补测试用例。
- **上线 v0.2.13**：`e337219bf docs: deploy rebase onto upstream v0.2.13 [deploy]`，Build+Deploy run `37211689130` 三段全 success（Detect changed areas / Build embedded Linux binary / Deploy）。该次构建复用前端缓存，Build 作业跳过后端测试（仅文档变更）；全量单测与集成测试已在 `aac12c411` 的 CI run `37209693959` 通过。
  - 部署标记 `/root/sub2api-modded-data/deployments/last-github-actions-deploy.json`：`commit=e337219bf…`、`sha256=c020d9093171d9ad00425de9c454ec7c8547d08cda01e944a7f00745569a9f75`、`health_code=200`、`npm_health_code=200`、`deployed_at=2026-10-04T15:07:22Z`、`backup=bin/sub2api.bak.37211689130.1`。
  - 服务 `active (running)`，MainPID=`2200056`，`ActiveEnterTimestamp=Sun 2026-10-04 11:07:18 EDT`；`172.19.0.1:18081/health` 200 `{"status":"ok"}`。二进制内含版本串 `0.2.13`，sha256 与部署标记一致。
- 本轮 rebase 到 upstream v0.2.13 **完成并已上线**（L9 仍未做）。

---

### 2026-10-14：rebase 到 upstream v0.2.16（4d9ac3e48）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `b8dece900`（VERSION `0.2.13`，已上线 `e337219bf`）。本轮 `upstream/main` 推进到 `4d9ac3e48 chore: sync VERSION to 0.2.16 [skip ci]`：新增 **233** 个提交（142 个非 merge），472 文件 +33936/−2128。新 tag **`v0.2.14`**（`0363b8cdb`）、**`v0.2.15`**（`f2669c8cf`）、**`v0.2.16`**（`01842576b`）；VERSION 文件在 `4d9ac3e48` 对齐到 **0.2.16**。Go 从 **1.27.0** 升到 **1.27.2**。
- 上游本轮主要范围：
  - **平台**：Command Code、Cline；平台白名单改为应用层校验，前端平台列表改为开放字符串（`KnownAccountPlatform | (string & {})`）。
  - **Gemini**：显式上下文缓存（AI Studio / Vertex / 自建网关）、工具结果图片、Vertex API Key、3.6 Flash 兜底价。
  - **模型 / 计费**：Claude Haiku 5.5；GPT-6.1 Sol 生成上下文默认 500k，并取消其订阅长上下文附加费。
  - **网关**：`/v1/responses` 转 Anthropic 的统一协议分流；Antigravity 图片限流隔离；web_search 历史回放。
  - **运营**：分组多语言、国际额度端点、Ops 账号名与输出 TPS、监控样本门槛、fresh install 不再带可猜测管理员口令。
  - **依赖**：Go 1.27.2、x/net；前端 source-map-js / vue / xlsx 审计。
- 本地 **255** 个提交里 **254** 个重放到 `upstream/main` 之上。`2e7a839cc fix(test): repair v0.1.156 rebase test-compile errors` 的补丁内容已在上游，rebase 自动丢弃。rebase 前打回溯分支 `backup/pre-rebase-20261014T011440Z`（指向旧 `origin/main` = `e42ccfff3`）。

**冲突文件与合并策略**（均两边保留）：
- `backend/internal/repository/scheduler_cache.go`（重放 `2a953eb17`）：候选投影同时留 `openai_images_transport` 与 Gemini 显式缓存键。
- `frontend/src/types/index.ts`（`1c53d3eff`）：保留上游 `KnownAccountPlatform`（含 `typesafe` / `command_code` / `cline`）和开放 `AccountPlatform`；`AccountType` 保留 `'kiro'`。
- `frontend/src/components/account/EditAccountModal.vue`（`cd7424c93`）：`syncFormFromAccount` 先写 Gemini 显式缓存，再写 Kiro `credits_per_dollar`。
- `backend/internal/handler/gateway_models_test.go`（`6562217d9`）：保留 `ListSchedulableByGroupIDAndPlatforms` / `ListSchedulableByPlatforms` 测试桩，构造器跟上上游 composite resolver。
- `backend/internal/handler/admin/account_handler_available_models_test.go`（`5b7074679`）：上游 Antigravity 模型测试与本地五条 saved-key 探测测试都留。`setupProbeModelsRouter` 补上 `NewAccountHandler` 新增的 `tokenCacheInvalidator` 实参。
- `backend/internal/domain/constants.go`（`d2648d457`）：`PlatformCommandCode`、`PlatformCline`、`PlatformComposite` 与 `PlatformKiro` 并存。
- `backend/cmd/server/wire_gen.go`（`91cd9b51d`）：`provideCleanup` 在 Claude Code 版本同步之后传 `kiroTokenRefresher`，在幂等清理之后传上游 `geminiCachedContentService`。
- `frontend/src/components/account/EditAccountModal.vue`（`cbe86db81`）：通用多协议账号模式留在 Kiro legacy `<template>` 内，然后闭合模板。
- `backend/internal/handler/admin/account_handler.go`（`51b53070f`）：`antigravityAccountTestModels` 与 `kiroAvailableModels` 各自成函数；`GetAvailableModels` 里 TypeSafe 与 Kiro 仍各自 `return`。
- `frontend/package.json`、`frontend/pnpm-lock.yaml`（`ae0f72df3`）：overrides 同时留 nanoid `>=3.3.17`、postcss `>=8.5.26`、dompurify，以及上游 `source-map-js >=1.2.2`。Vue 编译器锁依赖取更高的 postcss `8.5.29` 与 source-map-js `1.2.2`。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `internal/kiro` 整包相对备份无差异；`Forward` 的 `IsKiro()` 分发点；`kiroTokenProvider` 字段与构造器体内 `NewKiroTokenProvider`；`PlatformKiro` 双锚点。L7b-2 仍独立于共享 `TokenRefreshService`。`provideCleanup` 顺序为 `accountExpiry → cnProviderBalanceCheck → openAICodexVersionSync → claudeCodeVersionSync → kiroTokenRefresher`，随后 `idempotencyCleanup → geminiCachedContent → batchImageCleanup`，末参 `pluginManager`。
- `SensitiveCredentialKeys` 的 kiro 键；两处 web_search 过滤；web2api 路由；OAuth `detachUpstreamContext`。
- `AccountPlatform` 是开放字符串，内置清单含 `kimi/zhipu/deepseek/minimax/opencode_go/typesafe/command_code/cline`，**不含 kiro**；`AccountType` 仍含 `'kiro'`。
- 计费：`needsOpus55FastMultiplier` + `needsMaxReasoningEffortMultiplier` + `usesOpenAILegacyLongContextPricing` 与 GPT-6 / GPT-6.1 Sol cache-write premium 并存；**不**在 threshold==0 时回填 272000，也**不**把上游取消的 GPT-6.1 Sol 订阅长上下文附加费加回去。Fable 5.1 隐式 3x、`TestGroupReasoningPricingRoundTripAndBilling` 的 `claude-sonnet-4`、PNG fixture 仍在。
- usage_log SELECT 尾序仍是 `upstream_request_id, session_id, native_compaction_v2, kiro_credits, created_at`。
- Go **1.27.2**；全仓无 git 冲突标记。

**生产迁移 / L9**：
- 新增 migration，同号按 filename 主键都执行：`242_drop_platform_check_constraints.sql`、`242_group_i18n.sql`，以及 `243_gemini_cached_contents.sql`、`244_gemini_cached_contents_channel_usage.sql`、`245_gemini_cached_contents_mutation_lease.sql`。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖，未手动重启**。
- 首次推送 `413ecfdbc`（不带 `[deploy]`）后，CI run `38495356079` 单元测试失败：`TestAccountTestFailureLogAttribution` 看不到 `account_test.failed`。同提交的 Security Scan run `38495356052` 与 Build run `38495356047` 成功，Deploy skipped。
- 修复提交 `d2a64f642`（不带 `[deploy]`）：失败日志挂在 gin.Keys 上，缺失账号的后台探测仍走 `TestAccountConnection`。OpenAI 轻量探针不变。
- **Actions（`d2a64f642`）全绿**：
  - **CI** run `38499057608`：`shell` / `golangci-lint` / `test`（Unit + Integration）/ `frontend` / `release-helpers` 均 success。
  - **Security Scan** run `38499057599`：success。
  - **Build** run `38499057617`：后端测试与 embed 二进制构建 success；**Deploy skipped**。
- **上线 v0.2.16**：`1aabc6819 docs: deploy rebase onto upstream v0.2.16 [deploy]`，Build+Deploy run `38508683139` 三段全 success（Detect changed areas / Build embedded Linux binary / Deploy）。该次构建复用前端缓存，Build 作业跳过后端测试（仅文档变更）；全量单测与集成测试已在 `d2a64f642` 的 CI run `38499057608` 通过。部署提交本身的 CI run `38508683119`（`shell` / `golangci-lint` / `test` Unit + Integration / `frontend` / `release-helpers`）与 Security Scan run `38508683134` 也 success。
  - 部署标记 `/root/sub2api-modded-data/deployments/last-github-actions-deploy.json`：`commit=1aabc6819…`、`sha256=45da6ae8c5ab21e675ba55d93e49b524be29c5d18b00aa3c60e18a2617bbc2b8`、`health_code=200`、`npm_health_code=200`、`deployed_at=2026-10-14T03:57:37Z`、`backup=bin/sub2api.bak.38508683139.1`。
  - 服务 `active (running)`，MainPID=`1506873`，`ActiveEnterTimestamp=Tue 2026-10-13 23:57:34 EDT`；`172.19.0.1:18081/health` 200 `{"status":"ok"}`。二进制内含版本串 `0.2.16`，sha256 与部署标记一致。新进程启动日志没有 panic 或迁移错误，并在 `172.19.0.1:18081` 开始监听。
- 本轮 rebase 到 upstream v0.2.16 **完成并已上线**（L9 仍未做）。

---

### 2026-11-18：rebase 到 upstream v0.2.22（69d2fae91）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `4d9ac3e48`（VERSION `0.2.16`，已上线 `1aabc6819`）。本轮 `upstream/main` 推进到 `69d2fae91`：新增 **552** 个提交（334 个非 merge），1080 文件 +95029/−5365。新 tag **`v0.2.17`** 至 **`v0.2.22`**；VERSION 在 `15871f904` 对齐到 **0.2.22**，其后还有 8 个提交。Go 从 **1.27.2** 升到 **1.27.4**。
- 本地 **259** 个提交逐个重放。重放后 `upstream/main..HEAD` 为 **258** 个：`[deploy] fix: gofmt usage_log scan stub in uncommented neighborhood` 的对齐已包含在前一个冲突解决里，rebase 丢弃了这个空提交。rebase 前打回溯分支 `backup/pre-rebase-20261118T021156Z`（指向旧 `origin/main` = `10af7908f`）。
- **未** force-push `origin/main`。验证走指向 `main` 的 pull request，让 GitHub Actions 跑测试和构建。本记录提交不带 `[deploy]`。

**冲突文件与合并策略**（均两边保留）：
- `openai_images_responses.go`：free OAuth 生图继续走 web2api，同时保留上游两参数 `detachUpstreamContext` 和 n>1 告警。
- `easypay.go`：保留上游 `ConfirmNotification`、金额容差、通知参数白名单和 GET+POST 查询；本地 ezfpy 的成功码 200、`findorder` 回退、`sitename`、`code_url`，以及 `HasTradeStatus`（显式 `trade_status` 不是 `TRADE_SUCCESS` 时保持 pending）。
- `usage_log` 插入/查询：尾序为 `upstream_request_id, session_id, native_compaction_v2, cache_creation_30m_tokens, cache_creation_12h_tokens, kiro_credits, created_at`，占位符到 `$65`。相关单测按这个尾序钉住列位置。
- `gateway_forward_as_{chat_completions,responses}.go`：空流只对 buffered 路径重试一次；两条路径都保留一次 401 token 轮换、SSE 错误转移和空闲超时。4xx 仍先执行账号策略，pool mode 的 `RetryableOnSameAccount` 不并进默认 failover 列表。Kiro `web_search` 过滤保留。
- `wire_gen.go`：`provideCleanup` 在 Claude Code 版本同步之后传 `kiroTokenRefresher`，并保留上游新增的 `usageBillingLaneCombiner`、`balanceNotifyService`、`digestSessionStore` 与 `geminiCachedContentService`。`KiroTokenRefresher` 不并入共享 `TokenRefreshService`。
- `PaymentView.vue`：赠送行和到账 `U` 保留；汇率预览继续用 `{u}`，并同时传入 `currency` / `usd`，与测试期望一致。
- `EditAccountModal.vue` / `CreateAccountModal.vue`：Kiro legacy/native 与国产 `account_mode` / `api_protocol` 并存。模型映射开关用上游 `isOpenAIModelRestrictionDisabled`（透传且未开模型过滤才关闭映射）。
- `account.go`：`AccountTypeSupportsQuota`（含 service_account）与 `GetKiroCacheEmulationRatio` 都留。
- `billing_service.go`：Fable 5.1 隐式 max 3x、Opus 5.5 Fast 2x、GPT-5.5 fast 2.5x，以及 GPT-6 / GPT-6.1 / GPT-6.2 的 cache-write premium 和 12h 写价并存。`usesOpenAILegacyLongContextPricing` 仍被调用，但 **不** 在 threshold==0 时回填 272000。
- `frontend/package.json` 与 `pnpm-lock.yaml`：overrides 同时留 nanoid `>=3.3.17`、postcss `>=8.5.26`、dompurify `>=3.4.17`、source-map-js、follow-redirects、decode-uri-component。锁文件里的 nanoid 已是 3.3.18/3.3.20，postcss 已是 8.5.26/8.5.29，未在本机重装依赖。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `KiroTokenRefresher` 在 `wire.go` / `wire_gen.go` 的构造、形参和 Stop 顺序里。`SensitiveCredentialKeys` 含 `kiro_api_key` 与 `client_secret`。Responses 转发在工具数大于 1 时过滤 Kiro `web_search`。
- `TestTryModelFilePricing_Fable51MaxEffortUsesTripleQuota` 仍在。全仓无 git 冲突标记。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决、只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖，未手动重启**。
- **待 GitHub Actions 验证**。当前 token 不能创建 pull request，也不能派发 `workflow_dispatch`。CI 与 Security Scan 已由推送 `rebase/upstream-v0.2.22` 触发。Build 只监听 `main` 和指向 `main` 的 PR，因此在该分支的 `build.yml` 里临时加入同名 push 触发；提交信息不含 `[deploy]`，Deploy 不会执行。`origin/main` 不改写。
- Security Scan `44224231651` 的 `govulncheck` 因编译错误失败，不是漏洞：`gateway_upstream_request.go` 的 `baseURL` 被限制在 URL 分支内，后续 Ollama clamp 和 API key 认证用不到；`fetchUpstreamModelListRequest` 已变成四个返回值，Kiro 分支少返回 `*http.Request`。已把实际出站 base 提到函数作用域，Kiro 静态列表和原生拉取都补上 `nil` request。`e54ac1a97` 上 Security Scan 已绿，但 Build `44224645576` 与 CI `44224645578` 仍失败。
- `d24999e28` 修了这些失败：Grok 诊断测试补上 `AntigravityGatewayService` 的 nil；查询订单只在 legacy 请求未完成或响应不是 JSON 时才回退 `findorder`，确认通知不回退；图片夹具改用 PNG 魔数；Gemini 默认清单断言改为 `gemini-3.5-flash`；GPT-5.5 退役测试补 `ListSchedulableByGroupIDAndPlatform`。该提交的 GitHub Actions 已通过：CI `44225984824`（shell / frontend / release-helpers / golangci-lint / test）、Build `44225984751`（含 backend tests 与嵌入式二进制；Deploy skipped）、Security Scan `44225984758`。
- `31769f7f7` 只补了上述记录，CI `44227640875`、Build `44227640846`、Security Scan `44227641537` 均成功，Deploy skipped。用户随后确认部署。`0eeec8f3c` 的提交信息含 `[deploy]`。Build `44232368384` 成功，Deploy 成功：2026-11-18T03:52:36Z 安装该 SHA，sha256 `388d81f2b2456d2b345abdbc59bbb62257bd1453f4a048b5cac33ab9dcec7cc2`，本机健康检查与 npm 反代健康检查都是 200，服务为 active。备份为 `sub2api.bak.44232368384.1`。`origin/main` 仍是 `10af7908f`，没有改写。

---

### 2026-12-17：rebase 到 upstream v0.2.29（3e3708377）
**类型**：上游同步 rebase

**背景**：
- 上一轮基线 `upstream/main` = `69d2fae91`（VERSION `0.2.22`，已在 `rebase/upstream-v0.2.22` 分支上线 `0eeec8f3c`，最后文档提交 `dd352144e`）。本轮 `upstream/main` 推进到 `3e3708377`：新增 **707** 个提交（430 个非 merge），959 文件 +91339/−5781。新 tag **`v0.2.23`** 至 **`v0.2.29`**（`b0d971761`）；`backend/cmd/server/VERSION` 为 **0.2.29**，tag 之后还有 58 个提交。Go 从 **1.27.4** 升到 **1.27.5**。
- 上游本轮主要范围：
  - **OpenAI / 媒体**：GPT-6.3 Astra、GPT Image 2.6 统一 `/v1/images/generations` 多图/mask/markup 输入、GPT-6.2/6.3 计费与 Ultra Fast 渠道覆写、Chat/Responses 空闲超时与流式失败临时不可调度、Header override 身份变量、API Key 忽略默认 tier 降级。
  - **Composite 账号池 / Ollama Cloud**：composite 跨平台账号池 per-attempt 平台配额预检与 reasoning effort 策略、Ollama Cloud 平台及 credits 模式月度额度、模型发现/列表白名单与 simple-mode 组隔离。
  - **Anthropic / Gemini / 国产平台**：Anthropic API Key 标准探针（`applyClaudeAccountTestHeaders`）、`mapCompatClientError` 兼容错误收敛、Gemini PDF/Responses grounding 与缓存计费、Kimi 429 过载短冷却、智谱团队额度前缀与重置时间、ClinePass 模型同步。
  - **运维 / 依赖**：Go 1.27.5、`golang.org/x/*` 升级、前端 `vue-i18n` 与 `dompurify@<3.5.0` 安全修复、新增 migration `243_ollama_cloud_channel_monitor_provider.sql` 与 `252_channel_pricing_ultrafast_multiplier.sql`。
- rebase 前打回溯分支 `backup/pre-rebase-20261217T025236Z`（指向 `dd352144e`），新开维护分支 `rebase/upstream-v0.2.29`；本地 **265** 个提交全部重放到 `upstream/main`（`3e3708377`）之上。
- **未** force-push 或改写 `origin/main`（仍为 `10af7908f`）。由于当前 token 无法建 PR 或派发 `workflow_dispatch`，将 `.github/workflows/build.yml` 的 push 分支触发由 `rebase/upstream-v0.2.22` 切换为 `rebase/upstream-v0.2.29` 以跑完整验证；提交信息不含 `[deploy]`，不会触发部署。

**冲突文件与合并策略**（均两边保留）：
- `backend/internal/service/openai_images.go`：`classifyOpenAIImagesCapability` 合并为 `req.IsEdits() || req.HasImageInputs()`，同时保留本地 multipart 校验（`isOpenAIImageUploadContentType`）和上游 unified `/v1/images/generations` 传图走 Native 能力判定。
- `backend/internal/handler/openai_chat_completions.go`、`backend/internal/handler/openai_gateway_handler.go`：保留上游 composite 账号池 reasoning effort 策略与 per-attempt 平台预检块，紧随其后保留本地 TTFT `accountSlotStart` / `account_slot_ms` 埋点。
- `backend/internal/repository/http_upstream.go`：`Do` / `DoWithTLS` 同时保留上游 `httpClientWithGzip` 与本地 `withOpenAITTFTHTTPTrace`。
- `backend/internal/service/openai_gateway_passthrough.go`：保留上游 `enforceOpenAIGPT63PersistentCeilingFromContext` 与 `actualModel` 传参，同时保留本地 `upstreamCtx`（`detachUpstreamContext`）。
- `backend/internal/service/gateway_service.go`：保留上游 `listModelCatalogAccounts`、`SimpleModeGroupIsolationEnabled`、Ollama Cloud 空映射 `allowed_models` 合并，以及 `ClaudeUsage` 新增 `thinkingTokens` / `promptTotal*` 字段；同时保留本地 `GetAvailableModelsForDiscovery`、`listAccountsForAvailableModels`（接入 simple-mode 隔离）和 `ClaudeUsage.KiroCredits`。
- `backend/internal/service/gateway_upstream_request.go`：在 `AccountTypeAPIKey || AccountTypeKiro` 分支同时保留上游 `anthropicUpstreamTargetURL` 与函数级 `baseURL = getAnthropicGatewayBaseURL(account)`（供 Ollama clamp 和 API Key auth 使用）。
- `backend/internal/pkg/apicompat/responses_to_anthropic_request.go`：保留上游 `strings.HasPrefix(t.Type, "web_search"), t.Type == "google_search"` 转换与未知工具归一化，Kiro 混用过滤仍在 service 层执行。
- `backend/internal/service/gateway_forward_as_{chat_completions,responses}.go`：保留本地 buffered 路径空流单次重试与 Kiro `web_search` 过滤，同时把上游 2xx `UpdateSessionWindow`、非 failover 错误的 Ops 记录 / passthrough 规则 / `mapCompatClientError` 完整合并进 `handleCCUpstreamError` / `handleResponsesUpstreamError`。
- `backend/internal/service/account_test_service.go`：在重构后的 `applyClaudeAccountTestHeaders` 中加入 `account.Type == AccountTypeKiro` 走 Bearer 认证与 Claude Code 默认头，同时保留上游官方 API Key 标准探针和 `ApplyHeaderOverrides(req.Context(), req.Header)`。
- `backend/internal/domain/constants.go`：`PlatformOllamaCloud`、`PlatformComposite` 与 `PlatformKiro` 并存。
- `backend/internal/service/wire.go`、`backend/cmd/server/wire_gen.go`：`ProvideAccountUsageService` 同时注入上游 `opsService` 与本地 `kiroTokenProvider`，`provideCleanup` 保留 `kiroTokenRefresher` 顺序。
- `frontend/src/components/account/EditAccountModal.vue`：Ollama Cloud `monthly_credit_usd` 控件留在 Kiro legacy `<template>` 内再闭合；submit 逻辑保留 Kiro native 分支，legacy/apikey 分支内合并上游 `monthly_credit_usd`、智谱团队组织/项目与国产协议字段且无重复写入。
- `frontend/src/components/account/AccountUsageCell.vue`：保留本地 Kiro credits 余额与计算属性，同时保留上游 `access_token_expired` / `unauthenticated` 错误标签。
- `frontend/src/components/account/UsageProgressBar.vue`：保留本地 `variant='wide'` 与 `footnote`，同时保留上游 `labelWidth` 与 `precisePercent`。
- `frontend/package.json`、`frontend/pnpm-lock.yaml`：overrides 取更严约束并集（`nanoid@<3.3.17`、`postcss@<8.5.26`、`dompurify@<3.5.0`、`source-map-js`、`follow-redirects`、`decode-uri-component`）；锁文件已解析到 `dompurify@3.5.1`、`nanoid@3.3.18/3.3.20`、`postcss@8.5.26/8.5.29`。
- `backend/internal/service/billing_service.go`：`ModelPricing` 同时保留上游 `UltrafastMultiplierOverride` 与本地 `MaxReasoningEffortMultiplier`；`applyModelSpecificPricingPolicyEx` 同时保留上游 `openai.GPT63ModelID(normalized) != ""`、`UltrafastMultiplier` 与本地 `needsMaxReasoningEffortMultiplier`（Fable 5.1 隐式 3x）及 `usesOpenAILegacyLongContextPricing`（threshold==0 不回填 272000）。

**本地补丁静态复核（抽查，未跑 build/test）**：
- `backend/internal/kiro/` 整包相对 `backup/pre-rebase-20261217T025236Z` 零差异；`gateway_forward.go` 的 `IsKiro()` 分发、`gateway_service.go` 构造器内 `NewKiroTokenProvider`、`SensitiveCredentialKeys` 含 `kiro_api_key`/`client_secret`、`KiroTokenRefresher` 在 `wire.go`/`wire_gen.go` 均完整。
- OpenAI free OAuth 生图 `shouldUseOpenAIImagesWeb2API`、OAuth legacy `/responses` `detachUpstreamContext`、两处 Kiro `web_search` 过滤、usage_log 尾列 `kiro_credits` 均存在。
- 全仓无 git 冲突标记；Go **1.27.5**；VERSION **0.2.29**。
- L9 `platform=kiro` 数据迁移仍未执行，继续等待显式授权。

**验证结果**：
- 本机只做源码级 rebase、冲突解决与只读静态核对；**未运行 build / test / vet / gofmt / pnpm，也未安装依赖，未手动重启**。
- 首次推送 `34198e6c7` 后，CI `49970120408`（`shell` / `frontend` / `release-helpers` 成功）、Build `49970120396`、Security Scan `49970120398` 均因 `internal/service/antigravity_gateway_service.go:126` 缺少 `github.com/gin-gonic/gin` import 编译失败（重放 Kiro 旧提交时自动合并移除了上游新增的 `gin` import）。
- 提交 `00f763c56` 补回 `gin` import 后：Security Scan `49970939690`（`frontend-security` + `backend-security`）与 CI `49970939739` 的 `shell` / `frontend` / `release-helpers` / `golangci-lint` 全通过；仅 `TestParseOpenAIImagesRequest_MultipartGenerationUploadUsesBasicWeb2API` 单测失败，原因是冲突合并 `classifyOpenAIImagesCapability` 时误把所有 `req.HasImageInputs()`（含 multipart 上传）判为 `Native`，与本地 image2 工作区 free OAuth web2api 上传参考图走 `Basic` 语义冲突。
- 提交 `5273dbe8f` 将 `classifyOpenAIImagesCapability` 精确化为：`req.IsEdits()`、JSON `InputImageURLs`、`Mask` 或 `Markup` 走 `Native`，而 `/v1/images/generations` 上不带 mask/markup 的纯 multipart 上传保持 `Basic`（同时在 `unsupportedOpenAIImagesWeb2APIParams` 中拒绝 `markup`）。
- **Actions（`5273dbe8f`）全绿**：
  - **CI** run `49972387911`：`shell` / `release-helpers` / `frontend`（typecheck + critical vitest）/ `golangci-lint` / `test`（Unit + Integration tests）全部 success。
  - **Build** run `49972387878`：Detect changed areas / Build embedded Linux binary（前端 embed 构建、全量后端测试、嵌入式二进制构建与产物上传）全部 success；**Deploy skipped**（提交不含 `[deploy]`）。
  - **Security Scan** run `49972387872`：`frontend-security`（pnpm audit + exceptions）/ `backend-security`（Go 1.27.5 + govulncheck）全部 success。
- 文档与追踪整理提交 `1cb15fb61` 的 CI `49974816122`、Build `49974816241`（Deploy skipped）、Security Scan `49974816195` 也全部 success。
- **上线 v0.2.29**：用户确认后推送 `983342c39 docs: deploy rebase onto upstream v0.2.29 [deploy]`，Build+Deploy run `49985284480` 三段全 success（Detect changed areas `154075786379` / Build embedded Linux binary `154075901916` 复用前端缓存并跑完后端测试与嵌入式二进制构建 / Deploy built binary to server `154079478877`）；同提交 Security Scan `49985284636` 也 success。
  - 部署标记 `/root/sub2api-modded-data/deployments/last-github-actions-deploy.json`：`commit=983342c39d8b8554af06d85a807605cd6bbca11a`、`sha256=5784bb3b2bfd4c05e13b99f17c8bf858d548302ca25c94f369b8854fb7a59ed7`（与 `/root/sub2api-modded/bin/sub2api` 实测 sha256 一致）、`deployed_at=2026-12-17T05:47:14Z`、`health_code=200`、`npm_health_code=200`、`backup=/root/sub2api-modded/bin/sub2api.bak.49985284480.1`。
  - `sub2api-modded.service` 为 `active (running)`（MainPID=`1270626`，`ActiveEnterTimestamp=Thu 2026-12-17 00:47:10 EST`），宿主机 `http://172.19.0.1:18081/health` 返回 HTTP 200 `{"status":"ok"}`，启动日志无 panic/迁移错误且已在 `172.19.0.1:18081` 监听。
  - `origin/main` 仍为 `10af7908f`，没有改写；L9 `platform=kiro` 迁移仍未执行。

### YYYY-MM-DD：补丁名称
**类型**：功能 / 修复 / 运维适配 / 反代适配 / 风控适配

**背景**：
- 

**影响文件**：
- 

**改动摘要**：
- 

**与官方差异原因**：
- 

**rebase 风险点**：
- 

**验证结果**：
- 
