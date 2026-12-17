---
name: sub2api-modded-rebase-playbook
description: 处理 sub2api-modded 跟官方 upstream 同步、rebase、冲突处理、补丁记录和升级后验证时优先使用。用于固定本项目的上游跟进流程。
---

# sub2api-modded Rebase 手册

当任务涉及以下任一主题时，优先加载本技能：
- 跟进官方 Sub2API 更新
- 把本地魔改 rebase 到官方主线
- 判断冲突该怎么处理
- 升级后如何重新构建与验证

## 当前 Git 事实
- 仓库路径：`/root/sub2api-modded`
- 官方远程：`upstream`
- 当前维护分支：`main`

## 推荐流程
### 1. 获取官方更新
```bash
git -C /root/sub2api-modded fetch upstream
```

### 2. 回到主维护分支
```bash
git -C /root/sub2api-modded checkout main
```

### 3. 执行 rebase
```bash
git -C /root/sub2api-modded rebase upstream/main
```

### 4. 解决冲突后验证与部署
默认不在服务器本机执行构建、全量测试或本地重启验证；应通过 GitHub Actions 完成测试、embed 前端构建、后端构建和部署。

推荐路径：
1. rebase 和冲突解决仅在源码层完成。
2. 更新 `docs/magic-patch-log.md` 记录 rebase 结果与“待 GitHub Actions 验证”。
3. 推送到 GitHub 后由 `.github/workflows/build.yml` 执行：
   - `pnpm --dir frontend install --frozen-lockfile`
   - `pnpm --dir frontend run build`
   - `go test ./...`
   - `go build -tags embed ...`
4. 如需上线，使用 workflow 的 deploy 流程发布二进制并由 Actions 远程执行最小化健康检查与自动回滚。

**本机不跑任何测试、vet、构建或依赖安装**：`go test`（含单包）、`go vet`、`go build`、`pnpm install` / `pnpm run build` 一律不在当前服务器执行。所有测试、lint（含 gofmt）、构建与部署都只走 GitHub Actions。本机只做源码修改、`git diff` 与只读核对。
原因：该机仅约 2.4G 内存。2026-09-29 在本机对 `internal/service` 跑 `go vet` 期间整机重启（kiro-rs / sub2api / NarraFork 全部中断后自恢复）。
除非用户明确要求，不要从交互会话手动 `systemctl restart sub2api-modded.service`。

## 高风险冲突区
优先关注：
- `frontend/src/**`
- `backend/internal/**`
- `backend/cmd/server/**`
- 配置默认值
- 网关行为、上游路由、头处理、响应过滤
- 任何和当前宿主机/NPM/Cloudflare 架构强绑定的差异化改动

国产供应商（Kimi / Zhipu / DeepSeek，自 v0.2.3 起含 MiniMax / OpenCode Go）与 Kiro 接缝高频重叠，rebase 时按「两边都保留」处理，不要择一侧：
- `domain/constants.go`：`PlatformKimi/Zhipu/Deepseek/MiniMax/OpenCodeGo` + `AccountMode*` + `APIProtocol*` 与 `PlatformKiro` 并存。自 v0.2.10 起上游另有 `PlatformTypeSafe`（Jev System One），自 v0.2.15 起再加 `PlatformCommandCode` / `PlatformCline`，都与 `PlatformKiro` 并存，不要为了 Kiro 删掉它们。
- `frontend/src/types/index.ts`：自 v0.2.15 起 `AccountPlatform = KnownAccountPlatform | (string & {})`，`KnownAccountPlatform` 收 CN 平台（含 `minimax` / `opencode_go`）以及上游 `typesafe` / `command_code` / `cline`；`AccountType` 保留 `'kiro'`。不要把 `kiro` 写进 `KnownAccountPlatform`（L9 未授权），也不要把开放字符串收窄回闭集。
- `cmd/server/wire.go` / `wire_gen.go`：`CNProviderBalanceCheckService` 与 `KiroTokenRefresher` 并存；`ProvideAccountUsageService` 同时收上游 `opsService` 与本地 `kiroTokenProvider`；`ProvideAdminHandlers` 同时传 `kiroOAuthHandler`、`cnProviderHandler`、`openCodeGoUsageService`，自 v0.2.11 起末参再加 `claudeResetCreditService`。`idempotencyCoordinator` 在 `ProvideAdminHandlers` 之前创建（给 Claude reset 用）；后面补 `availableModelHandler` 时不要再声明一次。上游若把 `ollamaCloudUsageService` 前移，也不要在 handlers 前再声明一次。自 v0.2.7 起 `provideCleanup` 顺序为 `AccountExpiryService → CNProviderBalanceCheckService → OpenAICodexVersionSyncService → ClaudeCodeVersionSyncService → KiroTokenRefresher`；自 v0.2.16 起 `idempotencyCleanup` 与 `batchImageCleanup` 之间再加 `GeminiCachedContentService`，不要挤掉 Kiro，也不要丢掉 Gemini 显式缓存。插件管理走 `ProvidePluginManager` + `pluginKVStore`，不要退回 `NewPluginManager`。`NewAccountHandler` 自上游加 `tokenCacheInvalidator` 后，探测测试的 `setupProbeModelsRouter` 必须把这个 nil 实参补上。
- `CreateAccountModal.vue` / `EditAccountModal.vue`：Kiro native 提交分支与 CN `account_mode`/`api_protocol` 并存；CN 字段只写进 legacy/apikey 分支。OpenCode Zen vs GO 块必须留在 kiro legacy `<template>` 内，然后 `</template>`。自 v0.2.15 起通用多协议账号模式（`isGenericMultiProtocolAccount`）留在这段里再闭合模板。上游若再加 longContext / adaptive protocol / `api_base_urls`，与 native 组件 import、submit native 分支一起留。`syncFormFromAccount` 先写 Gemini 显式缓存字段，再写 Kiro `credits_per_dollar`。自 v0.2.0 起 `createAccountAndFinish` 的 `extra` 先走上游 `withUpstreamRequestIdHeader`，再对 `apikey|bedrock|kiro` 注入配额；不要把 kiro 从配额分支拿掉，也不要绕过 request-id header。
- `AccountUsageCell.vue`：CN 配额/余额单元格与 Kiro credits UI 做成两个独立 `v-else-if`。
- `billing_service.go`：本地 `computeTokenBreakdownForModel(input.Model, ...)` 与 `serviceTierCostMultiplierForModel`（GPT-5.5 fast 2.5x）必须与上游 `applyCostBreakdownMultiplier` / 分时定价 / `configuredServiceTierMultiplier`（渠道 Fast/Flex）同时保留。官方 gpt-5.5 fallback 价走上游 `pricingWithPriorityMultiplier`，不要退回「复制 gpt-5.4 价」。else 分支先 configured，若仍是通用默认再走 model-specific。自 v0.1.184 起长上下文阶梯由价格目录驱动：`usesOpenAILegacyLongContextPricing` 可留在策略分支里，但**不要**在 threshold==0 时回填 272000（显式 0 表示关闭阶梯）。自 v0.2.0 起上游 Fable 5.1 `needsMaxReasoningEffortMultiplier` 必须与上述本地策略同时保留；自 v0.2.7 起再叠加上游 Opus 5.5 `needsOpus55FastMultiplier`（Fast 2x）与 GPT-6 Sol/Luna 以及自 v0.2.11 起的 GPT-6.1 Sol（`openai.IsGPT61SolModelSpelling`）cache-write premium，不要择一侧。上游 v0.2.7 把 Fable 测试改名为 `*HasNoImplicitReasoningMultiplier` 并断言 xhigh==max（1x）；rebase 后必须改回本地 3x 断言（`Fable51MaxEffortUsesTripleQuota` / `Fable51MaxEffortUsesDefaultMultiplier`），不要跟着上游删掉隐式倍率。`TestGroupReasoningPricingRoundTripAndBilling` 若仍用 `claude-fable-5-1`，未配置 max 时会被隐式 3x 打穿——改成非 Fable 模型（如 `claude-sonnet-4`），不要为迁就测试关掉 3x。
- `openai_images.go` 的 `isOpenAIImageUploadContentType`（image2 工作区补丁）会拒绝无图片 magic 的 multipart。上游 `openai_images_compatible_test.go` / `composite_images_compatible_test.go` 仍写 `original-image-bytes` / `fixture-image`；rebase 后必须换成带 PNG 签名的 fixture，不要关掉校验。另外 `classifyOpenAIImagesCapability` 中：所有 `/images/edits`、以及 `/images/generations` 上的 JSON `InputImageURLs` / `mask` / `markup` 归 `Native`，但 `/images/generations` 上不带 mask/markup 的纯 multipart 上传参考图必须保持 `Basic`（供 free OAuth web2api 工作区使用），不要直接写成 `req.HasImageInputs()` 一刀切。
- `account.go` 的 `SupportsOpenAIImageCapability`：保留本地 Basic/Native 拆分与 free/web2api Native 判定，同时把上游 `AccountTypeSetupToken` 加进 Basic 与 Native 资格（SetupToken 与 OAuth 一样走 ChatGPT/Codex 协议）。自 v0.2.7 起上游还有独立 `OpenAIImagesCapabilityAPIKey` 分支，与 Basic/Native 并存，不要把 APIKey 并回 Basic。`GetBaseURL` 在空 `base_url` 时：Kiro 返回空串，TypeSafe 返回 `typesafe.DefaultBaseURL`，其余 API Key 才回 Anthropic 默认；不要让任一侧的 fallback 覆盖另一侧。`GetAvailableModels` 里 TypeSafe 单模型分支与 `kiroAvailableModels()` 各自 `return`。`antigravityAccountTestModels` 与 `kiroAvailableModels` 两个辅助函数都留。`scheduler_cache.go` 的候选投影同时保留 `openai_images_transport` 与 Gemini 显式缓存键（`base_url`、`auth_mode`、`GeminiExplicitCacheUpstreamCredentialKey`）。
- `setting_public.go` 的 `PublicSettingsInjectionPayload`：上游与本地常在相邻位置各加一个公开开关（如 `ChannelMonitorShowQuota` + `AvailableModelsEnabled` + `ModelPlazaEnabled` + 上游 `PluginManagementEnabled`），两边字段都留，映射函数一般会自动合上。冲突合并后注意 bool 字段列对齐，否则 golangci-lint/gofmt 会红。
- `gateway_service.go` 的 `getAvailableModels`：自 v0.2.8/v0.2.9 起上游不再在遇到 OpenAI passthrough 账号时整表清空，而是 `continue` 跳过该账号 mapping，让同组普通账号 mapping 仍进白名单，再由 `supplementUnmappedOpenAIModels` 补默认集。循环保持 `for i := range accounts` + `availableModelMatchesDiscoveryPlatform`，返回类型保持 `availableModelsQueryResult`（禁止再写 `return nil`）。不要把本地旧的「任一透传账号就 `return` 空结果」短路合回来。
- `openai_gateway_{forward,passthrough,chat_completions}.go`：上游新控制流都留，并在构造上游请求/发送附近保留本地 TTFT（`build_upstream_ms` / `conversion_body_ms` 等）；OAuth legacy /responses 与 passthrough 保留 `detachUpstreamContext(ctx)`。`config.go` 同时保留 `OpenAITTFTTrace` 与上游 `SimpleModeKeyRateLimitEnabled`。`http_upstream.go` 的解压已上移到 `doUpstreamRequest`，Do/DoWithTLS 成功路径只补 `SetOpenAITTFTTraceUpstreamStatusContext`，不要再解压一次。
- `gateway_forward_as_{chat_completions,responses}.go`：上游 `extractCCReasoningEffort` 等签名变更必须跟上，同时保留 `AccountTypeKiro` 映射、Kiro web_search 过滤、empty-stream 重试与 pool-mode `RetryableOnSameAccount`。自 v0.2.10 起 `handleCCStreamingFromAnthropic` 不再收 `includeUsage`，重放 empty-stream 补丁时按当前签名调用，不要把旧参数加回去。`handleCCUpstreamError` / `handleResponsesUpstreamError` 须保留上游非 failover 错误的 Ops 记录、passthrough 规则与 `mapCompatClientError`，并在 2xx 路径保留 `UpdateSessionWindow`。
- `account_test_service.go`：自 v0.2.23+ 上游把测试头逻辑抽进 `applyClaudeAccountTestHeaders` 后，必须保留 `account.IsOAuth() || account.Type == AccountTypeKiro` 走 Bearer 认证与 Claude Code 默认头，同时保留上游官方 API Key 标准探针和 `ApplyHeaderOverrides(req.Context(), req.Header)`。
- `openai_codex_fingerprint_test.go`：本地 `stripCodexTurnStartedAt`（比较前剥离 `turn_started_at_unix_ms`）是 CI flake 隔离，上游重写 fingerprint 测试时必须补回；`group_usage_rollup_trigger_integration_test.go` 的 `SET LOCAL TIME ZONE 'Asia/Shanghai'` 同理（若改成参数化 helper，保留无参 Asia/Shanghai wrapper 或默认值）。
- `.github/audit-exceptions.yml`：上游新增的 GHSA/nanoid 例外与本地 form-data 等例外都留，不要择一侧。
- `parseImageBillingDimensions` 本地返回 `(int64, int64, bool)`（自定义大尺寸计费）；上游 Grok Imagine 几何（`grok_media_image_geometry.go`）按 `int` GCD 调用。rebase 后把 `grokImagineGCD` 改为 `int64` 并用 `strconv.FormatInt`，不要把计费解析改回 `int`。
- `wire_gen.go` 自 v0.1.178 起 `ProvideChannelMonitorRunner` 多一个 `ChannelMonitorQuotaFetcher` 实参；补 `KiroTokenRefresher` 时不要把这个新参数弄丢。自 v0.1.180+ 起 `provideCleanup` 末参是 `pluginManager`，`ProvideAccountTestService` 同时收 `kiroTokenProvider` 与 `pluginManager`，不可择一侧。
- `usage_log` INSERT/SELECT：上游 `native_compaction_v2`、`requested_reasoning_effort`、`upstream_request_id` 与本地 `kiro_credits` 都在 `created_at` 前（顺序 `account_stats_cost, upstream_request_id, session_id, native_compaction_v2, kiro_credits, created_at`）；当前占位符 `$1–$63`。同号 migration（如三份 `231_*.sql`、四份 `232_*.sql`、两份 `238_*.sql`，以及 v0.2.13 的 `241_add_typesafe_platform.sql` 与 `241_add_payment_order_bonus_amount.sql`，v0.2.16 的 `242_drop_platform_check_constraints.sql` 与 `242_group_i18n.sql`）按 **filename 主键** 执行，不要当成 golang-migrate 数字冲突而删文件。`242_drop_platform_check_constraints.sql` 会去掉平台 CHECK，不要为了 Kiro 把约束加回去。上游 v0.2.16 取消了 GPT-6.1 Sol 订阅长上下文附加费，并把它的生成上下文默认提到 500k；不要把附加费补回去。前端 overrides 同时留 nanoid、更严的 postcss，以及上游 `source-map-js`；锁文件里 Vue 编译器依赖取更高的 postcss / source-map-js。
- `frontend/src/components/account/UsageProgressBar.vue`：上游 `labelWidth`（fixed/auto + `labelSizeClass`）与本地 Kiro `variant`/`footnote`（wide 单条撑满）并存；compact 走 `v-else` + `labelSizeClass`，不要退回写死 `w-[32px]`。
- `PaymentView.vue` 与 `i18n` 的 `payment`：上游充值赠送/折扣阶梯（`rechargeBonus`、`showBonusRow`）与本地「到账 U」、`estimatedCredit` 并存。到账金额用 `U`，赠送阶梯行留着。

## Rebase 必须保护的本地补丁与上游关键语义

### OpenAI 免费层级 OAuth 生图走 web2api
**背景**：官方 upstream 可能继续调整 OpenAI Images OAuth，让 `/v1/images/generations` 走 Codex Responses `image_generation` tool；但当前本地需求是：`credentials.plan_type=free` 的 OpenAI OAuth 账号，非流式文生图必须走 ChatGPT 网页 `backend-api/f/conversation`（历史称 web2api），否则 free 账号会因为缺少付费图片工具而失败。

**rebase 时必须检查/保留**：
- `backend/internal/service/openai_images_web2api.go`
- `backend/internal/service/openai_images_responses.go` 中 `shouldUseOpenAIImagesWeb2API(account, parsed)` 的路由分支
- `backend/internal/service/openai_images_responses.go` 中 `shouldFailoverOpenAIImagesOAuthResponse(...)` 对 `Tool choice 'image_generation' not found in 'tools' parameter.` 的 failover 判断。自上游给 `shouldFailoverOpenAIUpstreamResponse` 增加 `account` 首参后，web2api 与 images OAuth 两处都要写成 `shouldFailoverOpenAIImagesOAuthResponse(...) || s.shouldFailoverOpenAIUpstreamResponse(account, ...)`，不要退回旧三参签名。
- `backend/internal/service/openai_images_test.go` 中 web2api 路由、覆盖项和 conversation body 相关测试
- `docs/magic-patch-log.md` 中“免费层级 OAuth 生图恢复 web2api 路由”的记录

**语义约束**：
- “free”指 OpenAI OAuth 账号自身的 `credentials.plan_type=free`，不是 Sub2API 中名字叫 `free` 的用户分组。
- 账号分组只决定调度候选账号；真正是否走 web2api 由账号 `plan_type` 或 `openai_images_transport` 覆盖项决定。
- 默认：free OAuth + 非流式 `/v1/images/generations` 走 web2api。
- 默认：team/plus/pro OAuth、API Key、流式请求继续走现有 Responses/OpenAI Images 链路。
- 覆盖项：`extra.openai_images_transport` 或 `credentials.openai_images_transport` 为 `web2api` 时强制 web2api；为 `responses` 时强制 Responses。

**升级后验证**：
- 通过 GitHub Actions 跑后端验证；至少应覆盖：`TestShouldUseOpenAIImagesWeb2API|TestBuildOpenAIImageConversationRequestUsesWeb2APIPictureHint|TestOpenAIGatewayServiceForwardImages_OAuth`。
- 全量后端验证仍需由 GitHub Actions 运行：`go test ./...`。
- 部署由 GitHub Actions 完成后，让 image2 重新提交一张 free OAuth 生图任务，日志应出现 `transport=web2api`，不应再出现 free 账号走 Responses `image_generation` tool 的错误。

### OpenAI 图片尺寸计费分级
**背景**：本地计费需要稳定区分 `gpt-image-*` 的 `1K` / `2K` / `4K`，避免 rebase 后自定义尺寸被误归为过低档位。

**rebase 时必须检查/保留**：
- `normalizeOpenAIImageSizeTier` / `parseOpenAIImageSizeDimensions` / `resolveOpenAIResponsesImageBillingConfig*`
- `backend/internal/service/openai_images_test.go` 与 `backend/internal/service/image_generation_intent_test.go` 中 size tier 相关测试

**语义约束**：
- 官方固定尺寸按白名单精确分类；只有 `1024x1024` 是 `1K`。
- 自定义/未知有效尺寸最低按 `2K`，超过 `2560*1440` 像素按 `4K`；不要把 `1024x768` / `1280x768` 误计为 `1K`。
- 宽屏/高屏超长边尺寸按像素阈值计费，例如 `3840x1024` / `4096x1024` 可归 `4K`；双边超约束或非法尺寸回退 `2K`，不阻断 passthrough。

**升级后验证**：
- GitHub Actions `go test ./...` 必须覆盖并通过：`TestResolveOpenAIResponsesImageBillingConfigSupportsOfficialAndCustomSizes`、`TestOpenAIGatewayServiceParseOpenAIImagesRequest_NormalizesOfficialAndCustomSizes`、`TestOpenAIGatewayServiceParseOpenAIImagesRequest_UnknownSizesDoNotBlockPassthrough`。

### OpenAI OAuth legacy /responses upstream context detach
**背景**：这是官方 `72d5ee4c` 引入的计费正确性语义，不是本地单独定制补丁。本地 rebase 曾误把它合回 stream-only detach，导致 Actions 失败；以后遇到 OpenAI gateway 冲突时要防止再次误丢。

**rebase 时必须检查**：
- `OpenAIGatewayService.Forward` 的 HTTP /responses 分支中，OAuth 账号构造上游请求时应保留 `detachUpstreamContext(ctx)` 语义。
- `backend/internal/service/openai_oauth_passthrough_test.go` 中 `TestOpenAIGatewayService_OAuthLegacy_UpstreamRequestIgnoresClientCancel` 应通过。

**语义约束**：
- APIKey / 普通路径可按 stream 与否选择 context；OAuth legacy /responses 不能因为请求是非流式就重新绑定客户端 cancel。
- TTFT trace 的 `build_upstream_ms` 埋点要保留在 detached context 构造请求周围。

### Kiro 原生上游复刻（`internal/kiro` 独立包）
**背景**：upstream 无 Kiro 平台。本地把原 kiro-rs（Rust）的上游能力用 Go 原生复刻进 `backend/internal/kiro/`（独立包），Kiro 账号直连 AWS CodeWhisperer / Kiro 上游，主干仅留薄接缝。完整细节见 `docs/magic-patch-log.md` 2026-07-24 条目。

**rebase 时必须检查/保留**：
- `backend/internal/kiro/` **整包**（约 36 文件）：upstream 从不触及，正常 rebase 不应冲突；若冲突几乎必是误操作，整体保留本地版。
- `gateway_forward.go` 的 `Forward` 中 `if account != nil && account.IsKiro() { return s.forwardKiro(...) }` 分发点——upstream 若重构 `Forward` 务必补回（历史：monolith 恢复曾丢失该入口，靠 `unused` linter 才发现）。
- `gateway_service.go` 的 `kiroTokenProvider` 字段 + 构造器体内 `NewKiroTokenProvider(accountRepo)` 赋值（**不改 `NewGatewayService` 签名、不入 wire**）。
- 接缝文件 `service/kiro_gateway.go`、`service/kiro_token_provider.go` 完整；身份锚点 `PlatformKiro`（`domain/constants.go` + `service/domain_constants.go` 别名）、`Account.IsKiro()` / `AccountTypeKiro`（`account.go`）存在。
- **L7b-2 后台刷新（`KiroTokenRefresher`，详见 magic-patch-log 2026-07-25）4 处薄接缝**：① `service/kiro_token_refresher.go` + `_test.go` 整文件（kiro 自有，主逻辑）；② `repository/account_repo.go` 的 `ListKiroRefreshCandidates`（`ListByPlatform` 之后，键控 `type='kiro'`，**不加入 `AccountRepository` 共享接口**、**不改共享 `ListOAuthRefreshCandidatePage` 的 `type IN (...)`**）；③ `service/wire.go` 的 `ProvideKiroTokenRefresher` + `ProviderSet` 注册（紧邻 `ProvideAccountExpiryService`）；④ `cmd/server/wire.go` + `wire_gen.go` 的 `provideCleanup` 形参/实参 + cleanup Stop 注册（`wire_gen.go` 因不本机跑 wire 需手改且须与 `wire.go` 声明一致）。当前顺序为 `AccountExpiryService → CNProviderBalanceCheckService → OpenAICodexVersionSyncService → ClaudeCodeVersionSyncService → KiroTokenRefresher`；upstream 若再增删后台服务，务必按 `wire.go` 声明补回 `KiroTokenRefresher`，不可并入共享 `TokenRefreshService`。
- **不得把 Kiro 后台刷新并入共享 `TokenRefreshService`**：会重新引入 L9 platform 迁移硬依赖 + 需改全平台共用候选 SQL，破坏薄接缝不变量。
- **L8 前端原生凭证录入（详见 magic-patch-log 2026-07-26）**：① `frontend/src/components/account/KiroNativeCredentials.vue`（native 逻辑主体 + 导出纯函数 `buildKiroNativeCredentials`/`parseKiroNativeCreds`/`KIRO_NATIVE_MANAGED_KEYS`）及 `KiroNativeCredentials.spec.ts`/`CreateAccountModal.kiro.spec.ts`/`EditAccountModal.kiro.spec.ts` 整文件，upstream 从不触及；② `Create/EditAccountModal.vue` 的 Kiro 接缝（`kiroMode`/`editKiroMode` 开关、native 组件挂载、submit native 分支、Edit 的 `parseKiroNativeCreds` 初始化 + `KIRO_NATIVE_MANAGED_KEYS` 剥离、Create `resetForm` kiro 重置），upstream 若重构 Kiro 区模板/submit/`syncFormFromAccount`/`resetForm` 务必补回；③ **`service/account_credentials_redact.go` 的 `SensitiveCredentialKeys` 必须保留 `"kiro_api_key"`、`"client_secret"`**（否则 GET 明文泄漏 + Edit 全对象 PUT 清空 native 密钥回归）。native 录入逻辑须留在隔离组件、勿内联进 Modal；legacy `base_url`/`api_key` 不得与 native 凭证并存提交。
- **其余主干共享文件接缝（受 magic-patch-log 第 918 行「7 大长期补丁总纲」保护，此处补点名易漏项）**：这些是散落在全平台共用文件里的 Kiro 身份键控/逻辑接缝，upstream 重构对应文件时最易静默丢失，rebase 后须逐一核对：
  1. **web_search 过滤（逻辑接缝，此前未单列，最易漏）**：`gateway_forward_as_responses.go` 与 `gateway_forward_as_chat_completions.go` 均有 `if account.IsKiro() && len(anthropicReq.Tools) > 1 { filterOutWebSearchTools(...) }`——Kiro/CodeWhisperer 拒绝 web_search 与其他 tool 混用，upstream 无此逻辑，重构两个 forward 文件时务必补回。
  2. **模型映射条件**：两个 forward 文件的 `Type == AccountTypeAPIKey || ServiceAccount || Kiro` 走 `GetMappedModel`；`gateway_forward_as_chat_completions.go:76/78` 的 `Platform == PlatformAnthropic && Type != AccountTypeKiro`（也是「Kiro 当前 platform=anthropic」的反证，L9 迁移时需同步复核）。
  3. **Kiro 401 临时冷却**：`ratelimit_service.go` 的 `authAccount.Type == AccountTypeOAuth || AccountTypeKiro`（已在 magic-patch-log 多条 + 918 总纲登记）。
  4. **credits 链路**：`ClaudeUsage.KiroCredits` 字段（`gateway_service.go`）+ 解析（`kiro_gateway.go`/`antigravity_gateway_upstream.go` 的 `kiro_credits`）+ 计费覆盖（`gateway_usage_billing.go`）+ 传递（`usage_service.go`/`usage_log.go`）+ SQL 列（`usage_log_repo_insert.go`/`usage_log_repo_query.go`）+ DTO（`handler/dto/types.go`/`mappers.go`）+ 前端 `UsageTable.vue`（详见 magic-patch-log「Kiro credits 长期补丁」条目）。
  5. **DTO/测试锚点**：`handler/admin/account_handler.go` 的 `binding:"...oneof=...kiro"` + Kiro saved-key 判断；`account_test_service.go` 的 Kiro 账号定时测试路径（legacy base_url passthrough）。

**语义约束**：
- 分发与凭证解析统一按 `Account.IsKiro()`（即 `Type == AccountTypeKiro`，**type=kiro** 而非 platform 键控）；L7b-2 后台刷新同样键控 `type='kiro'`，**与 L9 platform 迁移解耦**（Kiro 账号当前 `platform='anthropic'` 也能刷新）。
- 四种凭证 api_key / social / idc / external_idp 全支持；native/legacy 由 `Credentials.UsesNativeUpstream()` 判定，legacy 回退外部 kiro-rs passthrough（保留旧凭证兼容）。后台刷新跳过 `IsAPIKey()`（静态 ksk_*）与 `!UsesNativeUpstream()`（legacy），仅刷 native 且在预刷新窗口内的凭证。
- `internal/kiro` 新代码须过仓库 `errcheck` 严格模式（`disable-default-exclusions:true`）：`WriteString`/`Write`/`Close`/`io.WriteString`/`ParseForm` 返回值显式处理，类型断言用双值形式，防止 rebase 后 golangci-lint 回归。

## 每次 rebase 后必须做的事
1. 更新 `docs/magic-patch-log.md`
   - 记录官方更新范围、版本/tag/head 差异
   - 记录冲突文件、合并策略、本地补丁是否受影响
   - 记录 GitHub Actions 实际跑过的测试、构建、部署与健康检查结果
   - 如果尚未触发 Actions，明确写成“待 GitHub Actions 验证”，不要写成本机已验证
2. 明确本次官方更新影响了哪些本地补丁
3. 通过 GitHub Actions 验证 embed 前端是否仍然正常
4. 通过 GitHub Actions 部署流程验证新服务可启动、可健康检查、可被 `npm-app` 容器访问
5. 判断是否需要更新本 skill
   - 如果只是一次性官方更新内容，不写进 skill，避免 skill 越来越臃肿
   - 如果出现新的长期规则、重复冲突模式、固定踩坑点或以后每次 rebase 都要遵守的语义约束，才补进 skill
   - skill 只记录可复用 SOP 和长期注意事项；具体版本流水账继续放在 `docs/magic-patch-log.md`

## 禁止事项
1. 不要直接在旧生产部署目录里做 rebase
2. 不要把生产容器当作源码维护环境
3. 不要在没记 patch log 的情况下长期积累隐形魔改
4. 不要用破坏性方式“清理一切再说”，先保留可回溯信息
5. 不要在服务器本机执行前端/后端构建、全量测试或依赖安装，除非用户明确临时授权
6. 不要从交互会话手动重启 `sub2api-modded.service`，除非用户明确要求；部署重启应交给 GitHub Actions 的受控流程

## 默认立场
`sub2api-modded` 的长期可维护性，核心就在于：
- 官方更新用 `upstream`
- 本地差异要可解释
- 每次 rebase 后都通过 GitHub Actions 重新构建、验证并按需部署到当前 RackNerd/NPM 架构
- 交互会话只做源码级 rebase、冲突解决、文档记录和轻量只读检查，避免在生产服务器上消耗构建/测试资源
