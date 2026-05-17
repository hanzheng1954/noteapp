# ChatGPT.com 全量 API 端点深度分析文档

> **分析日期：** 2026-05-17
****数据来源：** JS Bundle 静态分析（568个chunk，18MB代码）+ robots.txt + OIDC Discovery + 逆向工程研究
****总计：** 570+ 个端点
****声明：** 本文档仅供学术研究参考，所有分析均来自公开技术手段。

---

## 目录

 1. [整体架构](#%E4%B8%80%E6%95%B4%E4%BD%93%E6%9E%B6%E6%9E%84)
 2. [Auth / OIDC 认证基础设施](#%E4%BA%8Cauth--oidc%E8%AE%A4%E8%AF%81%E5%9F%BA%E7%A1%80%E8%AE%BE%E6%96%BD)
 3. [注册/登录完整流程](#%E4%B8%89%E6%B3%A8%E5%86%8C%E7%99%BB%E5%BD%95%E5%AE%8C%E6%95%B4%E6%B5%81%E7%A8%8B)
 4. [前端路由 & Next-Auth](#%E5%9B%9B%E5%89%8D%E7%AB%AF%E8%B7%AF%E7%94%B1--next-auth)
 5. [backend-api（已登录）](#%E4%BA%94backend-api%E5%B7%B2%E7%99%BB%E5%BD%95)
    - [账号 & 用户](#51-%E8%B4%A6%E5%8F%B7--%E7%94%A8%E6%88%B7)
    - [设置](#52-%E8%AE%BE%E7%BD%AE)
    - [对话核心](#53-%E5%AF%B9%E8%AF%9D%E6%A0%B8%E5%BF%83)
    - [WebSocket / 实时](#54-websocket--%E5%AE%9E%E6%97%B6)
    - [文件 & 图片](#55-%E6%96%87%E4%BB%B6--%E5%9B%BE%E7%89%87)
    - [分享](#56-%E5%88%86%E4%BA%AB)
    - [搜索](#57-%E6%90%9C%E7%B4%A2)
    - [购物](#58-%E8%B4%AD%E7%89%A9)
    - [记忆](#59-%E8%AE%B0%E5%BF%86)
    - [GPTs / Gizmos](#510-gpts--gizmos)
    - [项目 & Hazelnut](#511-%E9%A1%B9%E7%9B%AE--hazelnut)
    - [支付 & 订阅](#512-%E6%94%AF%E4%BB%98--%E8%AE%A2%E9%98%85)
    - [工作区 & 团队管理](#513-%E5%B7%A5%E4%BD%9C%E5%8C%BA--%E5%9B%A2%E9%98%9F%E7%AE%A1%E7%90%86)
    - [Connectors & MCP & AIP](#514-connectors--mcp--aip)
    - [AIP Ledger 金融连接器](#515-aip-ledger-%E9%87%91%E8%9E%8D%E8%BF%9E%E6%8E%A5%E5%99%A8)
    - [CA 知识连接器/文件同步](#516-ca-%E7%9F%A5%E8%AF%86%E8%BF%9E%E6%8E%A5%E5%99%A8%E6%96%87%E4%BB%B6%E5%90%8C%E6%AD%A5)
    - [Agents（Hermes）](#517-agentshermes)
    - [Wham 代码审查Agent](#518-wham-%E4%BB%A3%E7%A0%81%E5%AE%A1%E6%9F%A5agent)
    - [CME 积分/企业管理](#519-cme-%E7%A7%AF%E5%88%86%E4%BC%81%E4%B8%9A%E7%AE%A1%E7%90%86)
    - [Hive 直播/实时](#520-hive-%E7%9B%B4%E6%92%AD%E5%AE%9E%E6%97%B6)
    - [会议录制](#521-%E4%BC%9A%E8%AE%AE%E5%BD%95%E5%88%B6)
    - [自动化 & 计划任务](#522-%E8%87%AA%E5%8A%A8%E5%8C%96--%E8%AE%A1%E5%88%92%E4%BB%BB%E5%8A%A1)
    - [TextDoc / Canvas](#523-textdoc--canvas)
    - [社交 & Calpico](#524-%E7%A4%BE%E4%BA%A4--calpico)
    - [Feed & 通知 & Amphora](#525-feed--%E9%80%9A%E7%9F%A5--amphora)
    - [邀请/推荐](#526-%E9%82%80%E8%AF%B7%E6%8E%A8%E8%8D%90)
    - [合规 & 其他](#527-%E5%90%88%E8%A7%84--%E5%85%B6%E4%BB%96)
 6. [backend-anon（匿名）](#%E5%85%ADbackend-anon%E5%8C%BF%E5%90%8D)
 7. [CES / 遥测 / AB测试](#%E4%B8%83ces--%E9%81%A5%E6%B5%8B--ab%E6%B5%8B%E8%AF%95)
 8. [静态资源 / 文件预览器](#%E5%85%AB%E9%9D%99%E6%80%81%E8%B5%84%E6%BA%90--%E6%96%87%E4%BB%B6%E9%A2%84%E8%A7%88%E5%99%A8)
 9. [反Bot 安全链路](#%E4%B9%9D%E5%8F%8Dbot-%E5%AE%89%E5%85%A8%E9%93%BE%E8%B7%AF)
10. [注册流程完整时序图](#%E5%8D%81%E6%B3%A8%E5%86%8C%E6%B5%81%E7%A8%8B%E5%AE%8C%E6%95%B4%E6%97%B6%E5%BA%8F%E5%9B%BE)

---

## 一、整体架构

```markdown
用户浏览器
    │
    ▼
Cloudflare WAF（Bot管理 / Turnstile 挑战 / DDoS防护）
    │
    ▼
chatgpt.com（Vite + React 前端 + Hono 后端）
    ├── /backend-api/*        ← 需要 Bearer Token（已登录用户）
    ├── /backend-anon/*       ← 匿名访问（无需登录）
    ├── /public-api/*         ← 公开内容
    ├── /api/*                ← Next-Auth / Estuary
    └── /ces/*                ← 遥测 / 事件追踪
    │
    ▼
auth.openai.com / auth0.openai.com（Auth0 托管 OIDC 服务器）
    │
    ▼
sentinel.openai.com（反Bot 风控 SDK）
    │
    ▼
ab.chatgpt.com（AB 实验平台）
```

**认证方式：**

| 场景 | 方式 |
| --- | --- |
| 已登录用户 | `Authorization: Bearer <JWT access_token>` |
| 匿名用户 | `oai-device-id: <UUID>` + Sentinel Token |
| 所有请求 | `oai-client-version: <版本号>` + `oai-language: <语言>` |

---

## 二、Auth / OIDC认证基础设施

### 2.1 OIDC 发现文档

```markdown
GET https://auth.openai.com/.well-known/openid-configuration
```

关键字段摘要：

| 字段 | 值 |
| --- | --- |
| issuer | `https://auth0.openai.com/` |
| authorization_endpoint | `https://auth.openai.com/authorize` |
| token_endpoint | `https://auth0.openai.com/oauth/token` |
| userinfo_endpoint | `https://auth0.openai.com/userinfo` |
| jwks_uri |  |
| scopes_supported | `openid profile offline_access name email email_verified picture phone address` |
| response_types | `code token id_token` |
| code_challenge_methods | `S256 plain` |
| token_signing_alg | `RS256 RS384 PS256` |

### 2.2 全部 Auth 端点

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `https://auth.openai.com/.well-known/openid-configuration` | OIDC 发现文档（公开） |
| `GET` |  | JWT 公钥集（RS256 验签） |
| `GET` | `https://auth.openai.com/authorize` | OAuth 2.0 授权入口（PKCE-S256） |
| `POST` | `https://auth0.openai.com/oauth/token` | code 换 access/refresh/id token |
| `POST` | `https://auth0.openai.com/oauth/device/code` | 设备授权码（CLI/IDE 使用） |
| `GET` | `https://auth0.openai.com/userinfo` | 获取用户 Profile |
| `POST` | `https://auth0.openai.com/mfa/challenge` | 多因素验证挑战 |
| `POST` | `https://auth0.openai.com/oidc/register` | 动态客户端注册 |
| `POST` | `https://auth0.openai.com/oauth/revoke` | Token 吊销 |
| `POST` | `https://auth0.openai.com/dbconnections/signup` | 用户名密码直接注册 |
| `POST` | `https://auth0.openai.com/dbconnections/change_password` | 密码重置 |

---

## 三、注册/登录完整流程

### 3.1 邮箱注册完整状态机

```markdown
步骤1  GET  https://auth.openai.com/authorize
            ?client_id=pdlLIX2Y72MIl2rhLhTE9VV9bN905kBh
            &redirect_uri=https://chatgpt.com/auth/callback
            &response_type=code
            &scope=openid+email+profile+offline_access
            &code_challenge=<SHA256_BASE64URL>
            &code_challenge_method=S256
            &state=<CSRF_STATE>
            &prompt=login
       → 重定向到登录页，返回 state 和 session cookie

步骤2  POST https://auth.openai.com/api/accounts/authorize/continue
            Body: { email: "user@example.com", state: "<state>" }
       → 返回 { type: "email_otp" | "password" | "social" }

步骤3A POST https://auth.openai.com/api/accounts/user/register
            Body: { password: "...", state: "<state>" }   ← 新用户设密码

步骤3B POST https://auth.openai.com/api/accounts/login/password
            Body: { password: "...", state: "<state>" }   ← 已有账号登录

步骤4  GET  https://auth.openai.com/api/accounts/email-otp/send
            ?state=<state>
       → 发送验证码到邮箱

步骤5  POST https://auth.openai.com/api/accounts/email-otp/validate
            Body: { otp: "123456", state: "<state>" }
       → 返回授权 code

步骤6  POST https://auth0.openai.com/oauth/token
            Body: {
              grant_type: "authorization_code",
              code: "<code>",
              code_verifier: "<PKCE_verifier>",
              client_id: "pdlLIX2Y72MIl2rhLhTE9VV9bN905kBh",
              redirect_uri: "https://chatgpt.com/auth/callback"
            }
       → 返回 { access_token, refresh_token, id_token, expires_in }
```

### 3.2 账号注册/登录专属端点

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET/POST` | `https://auth.openai.com/api/accounts/authorize` | 授权入口 |
| `POST` | `https://auth.openai.com/api/accounts/authorize/continue` | 提交邮箱 |
| `POST` | `https://auth.openai.com/api/accounts/user/register` | 设置密码（新用户） |
| `GET` | `https://auth.openai.com/api/accounts/email-otp/send` | 发送邮箱验证码 |
| `POST` | `https://auth.openai.com/api/accounts/email-otp/validate` | 验证 OTP |
| `POST` | `https://auth.openai.com/api/accounts/create_account` | 创建账户 |
| `POST` | `https://auth.openai.com/api/accounts/login/password` | 密码登录 |
| `GET` | `/accounts/mfa_info` | MFA 信息查询 |
| `POST` | `/accounts/mfa/enroll` | 注册 MFA |
| `POST` | `/accounts/mfa/user/activate_enrollment` | 激活 MFA 注册 |
| `POST` | `/accounts/mfa/user/disable_in_house` | 禁用内部 MFA |
| `POST` | `/accounts/mfa/user/update_factor_name` | 更新验证因子名称 |
| `POST` | `/accounts/passkey/challenge` | Passkey 挑战 |
| `GET` | `/accounts/security_settings/info` | 安全设置信息 |
| `POST` | `/accounts/security_settings/advanced_protection_mode/disable` | 高级保护模式 |
| `POST` | `/accounts/logout_all` | 退出所有设备 |
| `GET` | `/accounts/sessions` | 会话列表 |
| `POST` | `/accounts/sessions/revoke` | 吊销会话 |
| `PATCH` | `/accounts/users/locale` | 区域设置 |
| `GET` | `/accounts/domain-type` | 域类型检查 |
| `GET/POST` | `/accounts/data_usage_for_training` | 训练数据使用设置 |
| `POST` | `/accounts/social_graph/device` | 社交设备绑定 |
| `GET` | `/accounts/discoverable-workspaces` | 可发现工作区 |
| `GET` | `/accounts/codex_limit_incidents` | Codex 额度事件 |
| `POST` | `/accounts/backfill_workspace_owner_domains` | 反填工作区域名 |

### 3.3 邮箱变更流程

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/accounts/change_email/eligibility` | 变更邮箱资格检查 |
| `POST` | `/accounts/change_email/begin` | 开始变更邮箱 |
| `POST` | `/accounts/change_email/verify` | 验证新邮箱 |
| `POST` | `/accounts/add_email/begin` | 添加邮箱开始 |
| `POST` | `/accounts/add_email/verify` | 添加邮箱验证 |

### 3.4 第三方 SSO 登录

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/api/auth/signin/google` | Google SSO |
| `POST` | `/api/auth/signin/microsoft` | Microsoft SSO |
| `POST` | `/api/auth/signin/apple` | Apple SSO |
| `GET` | `https://chat.openai.com/aip/{id}/oauth/callback` | AIP OAuth 回调 |

---

## 四、前端路由 & Next-Auth

### 4.1 认证路由

| 路由 | 说明 |
| --- | --- |
| `/auth/login` | 登录页 |
| `/auth/login?next={url}` | 带跳转登录 |
| `/auth/logout` | 退出登录 |
| `/account/manage` | 账号管理页 |
| `/account-switch/switch` | 切换账号 |
| `/create-workspace` | 创建工作区 |
| `/business-free-workspace` | 免费业务工作区 |
| `/team-sign-up` | 团队注册 |
| `/accept-invite` | 接受邀请页 |
| `/continue_from_api?token={token}` | 从 API 继续会话 |

### 4.2 Next-Auth / Session API

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/api/auth/session` | 获取 Session（含 JWT accessToken） |
| `POST` | `/api/auth/signin` | 触发登录 |
| `POST` | `/api/auth/signin/{provider}` | SSO 登录（google/microsoft/apple） |
| `GET` | `/api/share/og/{id}` | 分享页 OG 元数据 |
| `GET` | `/api/public_content/` | 公开内容 |
| `ANY` | `/api/v2/{param}` | V2 通用接口 |

### 4.3 Estuary 文件服务

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `ANY` | `/api/estuary/` | Estuary 根 |
| `POST` | `/api/estuary/content` | 内容提交 |
| `POST` | `/api/estuary/upload_content_and_finalize` | 上传并完成 |
| `PUT` | `/api/estuary/upload_content_bytes` | 上传字节流 |
| `GET` | `/api/files/download` | 文件下载代理 |

---

## 五、backend-api（已登录）

> 所有端点前缀均为 `https://chatgpt.com/backend-api`
> 需要请求头：`Authorization: Bearer <access_token>`

### 5.1 账号 & 用户

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/me` | 当前用户信息 |
| `GET` | `/models` | 可用模型列表 |
| `GET` | `/models/config` | 模型配置详情 |
| `GET` | `/models/gpts` | GPTs 可用模型 |
| `GET` | `/accounts/check/{version}` | 账户功能/权限检查（v4-2023-04-27 等） |
| `GET` | `/accounts/optimized/check` | 优化版账户检查 |
| `GET` | `/conversation_limit` | 对话次数限制 |
| `GET` | `/user_segments` | 用户分组信息 |
| `GET/POST` | `/user_granular_consent` | 细粒度数据同意 |
| `POST` | `/user_system_messages` | 用户系统消息 |
| `GET` | `/personality_trait_types` | 人格特征类型 |
| `GET` | `/personality_types` | 人格类型列表 |
| `GET` | `/personality_settings_impression` | 人格设置印象 |
| `POST` | `/personality_onboarding` | 人格引导配置 |
| `GET` | `/client/strings` | 客户端本地化字符串 |
| `GET` | `/client_applications` | 客户端应用列表 |
| `GET` | `/client_applications/{id}` | 客户端应用详情 |
| `GET` | `/navlinks` | 导航链接 |
| `POST` | `/targeted_feedback` | 针对性反馈 |

### 5.2 设置

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET/PATCH` | `/settings/user` | 用户全局设置 |
| `GET/POST` | `/settings/account_user_setting` | 账户用户设置 |
| `POST` | `/settings/announcement_viewed` | 标记公告已查看 |
| `GET/POST` | `/settings/user_default_model_config` | 默认模型配置 |
| `GET/POST` | `/settings/user_last_used_model_config` | 上次使用模型配置 |
| `POST` | `/settings/clear_is_adult_caches` | 清除成人内容缓存 |
| `POST` | `/settings/clear_account_user_memory` | 清除用户记忆 |
| `GET/POST` | `/settings/is_adult` | 成人内容开关 |

### 5.3 对话核心

> 这是 ChatGPT 最核心的功能端点链，完整调用顺序如下：
>
> `sentinel/chat-requirements` → `conversation/init` → `f/conversation/prepare` → `f/conversation`

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/sentinel/chat-requirements` | **获取 Chat-Requirements Token**（反bot验证） |
| `POST` | `/sentinel/chat-requirements/prepare` | Chat Requirements 预准备 |
| `POST` | `/sentinel/heartbeat` | Sentinel 心跳保活 |
| `POST` | `/conversation/init` | **初始化对话**（获取配额/权限） |
| `POST` | `/f/conversation/prepare` | **获取 conduit_token**（灰度分桶决策） |
| `POST` | `/f/conversation` | **主对话流（SSE 流式响应）** |
| `POST` | `/f/conversation/resume` | 恢复中断的对话流 |
| `POST` | `/f/steer_turn` | 引导对话方向 |
| `POST` | `/stop_conversation` | 停止正在进行的对话 |
| `GET` | `/conversations` | 对话历史列表 |
| `POST` | `/conversations/batch` | 批量操作对话 |
| `GET` | `/conversation/{id}` | 对话详情 |
| `PATCH` | `/conversation/{id}` | 修改对话（标题/归档/删除等） |
| `GET` | `/conversation/{id}/url_safe` | 获取安全 URL |
| `POST` | `/conversation/{id}/async-status` | 异步任务状态轮询 |
| `GET` | `/conversation/{id}/stream_status` | Stream 状态检查 |
| `GET` | `/conversation/{id}/textdocs` | 对话文本文档列表 |
| `POST` | `/conversation/{id}/agent/resume` | Agent 恢复执行 |
| `POST` | `/conversation/{id}/agent/cancel_auto_proceed` | 取消 Agent 自动继续 |
| `POST` | `/conversation/{id}/agent/notify_viewing` | 通知 Agent 用户正在查看 |
| `POST` | `/conversation/{id}/audio_summary/synthesize` | 对话音频摘要合成 |
| `GET` | `/conversation/{id}/interpreter/download` | 代码解释器文件下载 |
| `GET` | `/conversation/{id}/agent_automation` | 对话 Agent 自动化信息 |
| `POST` | `/conversation/message_feedback` | 消息反馈（👍👎） |
| `POST` | `/conversation/implicit_message_feedback` | 隐式反馈（行为数据） |
| `POST` | `/conversation/voice/feedback` | 语音反馈 |
| `GET` | `/conversation/voice/status` | 语音状态 |
| `POST` | `/conversation/experimental/generate_autocompletions` | 输入自动补全 |
| `POST` | `/conversation/experimental/generate_trending_suggestions` | 热门建议生成 |
| `POST` | `/conversation/textdocs/infer_metadata` | 文档元数据推断 |
| `POST` | `/conversation/message/writing-blocks/magic-edit` | Canvas 魔法编辑 |
| `POST` | `/conversation/message/writing-blocks/feedback` | 写作块反馈 |
| `POST` | `/conversation/message/code-blocks` | 代码块操作 |
| `POST` | `/conversation/message/code-blocks/feedback` | 代码块反馈 |
| `POST` | `/conversation/message/code-blocks/magic-edit` | 代码块魔法编辑 |

### 5.4 WebSocket / 实时

| 端点 | 协议 | 说明 |
| --- | --- | --- |
| `/backend-api/realtime` | `WSS` | 实时语音对话（WebRTC / WebSocket） |
| `/celsius/ws/user` | `WSS` | Celsius 用户 WebSocket 长连接 |
| `POST` | `/transcribe` | 语音转文字（Whisper） |
| `POST` | `/synthesize` | 文字转语音（TTS） |
| `POST` | `/dictation/stream` | 实时听写流 |
| `GET/POST` | `/dictation/custom_dictionary` | 自定义词典 |
| `POST` | `/dictation/custom_dictionary/words` | 添加词汇 |
| `DELETE` | `/dictation/custom_dictionary/words/{id}` | 删除词汇 |
| `POST` | `/generate_audio_paragen` | 音频 Paragen 生成 |
| `POST` | `/paragen_audio_submission` | Paragen 音频提交 |
| `POST` | `/connect/v1/session/conversation/send_message` | Operator 对话消息发送 |
| `POST` | `/task/interrupt` | 中断当前任务 |

### 5.5 文件 & 图片

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/files` | 上传文件 |
| `GET` | `/files/{file_id}` | 获取文件信息 |
| `GET` | `/files/{file_id}/simple` | 文件简单信息 |
| `GET` | `/files/download/{file_id}` | 下载文件 |
| `POST` | `/files/process_upload_stream` | 处理上传流 |
| `GET/POST` | `/files/library` | 用户文件库 |
| `GET` | `/files/library/files/{id}` | 单文件详情 |
| `GET` | `/files/library/files/{id}/thumbnail` | 缩略图 |
| `GET` | `/files/library/files/{id}/versions` | 版本历史 |
| `POST` | `/files/library/files/{id}/versions/{v}/restore` | 恢复指定版本 |
| `POST` | `/files/library/files/{id}/delete_stream` | 删除文件流 |
| `GET` | `/files/library/nodes` | 文件库节点树 |
| `GET` | `/files/library/storage/usage` | 存储用量统计 |
| `GET` | `/images` | 图片列表 |
| `GET` | `/images/bootstrap` | 图片功能 Bootstrap |
| `GET` | `/images/init` | 图片初始化 |
| `GET` | `/images/styles` | 图片风格列表 |
| `GET` | `/images/image-tags/self` | 用户图片标签 |
| `GET` | `/my/recent/image_gen` | 最近生成图片 |
| `GET` | `/my/recent/media_gen` | 最近生成媒体 |
| `GET` | `/my/recent/uploaded_images` | 最近上传图片 |
| `GET` | `/my/recent/deep_research_reports` | 深度研究报告 |
| `GET` | `/my/recent/deep_research_reports/count` | 报告数量统计 |
| `GET` | `/my/image/{gen_id}/{param}` | 生成图片获取 |
| `POST` | `/internal/parser_fetch/image_proxy` | 图片代理（内部） |
| `GET` | `/library` | 媒体库主页 |

### 5.6 分享

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/share/post` | 创建分享帖子 |
| `GET` | `/share/post/{post_id}` | 获取分享帖子 |
| `POST` | `/share/post/link` | 生成分享链接 |
| `POST` | `/share/post/by_research_task/{task_id}` | 研究任务分享 |
| `POST` | `/share/prompt/link/copy` | 复制提示链接 |
| `GET` | `/share/codex/task_samples` | Codex 任务样本 |
| `GET` | `/share/{shared_id}` | 获取分享对话 |
| `GET` | `/share/{id}/file_from_message/{msg_id}` | 消息中的附件文件 |

### 5.7 搜索

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/search` | 全局搜索 |
| `POST` | `/search/browse_turn_products` | 浏览搜索商品 |
| `POST` | `/search/browse_turn_filters` | 搜索结果筛选 |
| `GET` | `/deep-research` | 深度研究主页 |

### 5.8 购物

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/shopping` | 购物主页 |
| `POST` | `/shopping/preview` | 购物预览 |
| `GET` | `/shopping/carts` | 购物车列表 |
| `POST` | `/shopping/cart/add` | 添加到购物车 |
| `POST` | `/shopping/cart/remove` | 从购物车移除 |
| `POST` | `/shopping/checkout` | 购物结账发起 |
| `POST` | `/shopping/checkout/{session_id}/complete` | 完成购物结账 |
| `POST` | `/shopping/checkout/{session_id}/update` | 更新结账信息 |
| `GET` | `/shopping/customer` | 购物客户信息 |
| `POST` | `/shopping/ecosystem/checkout_v2` | 生态系统结账 V2 |

### 5.9 记忆

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/memories` | 记忆列表 |
| `POST` | `/memories` | 创建记忆 |
| `GET` | `/memories/history` | 记忆历史 |
| `GET` | `/memories/current_memory_undo_id` | 当前撤销 ID |
| `POST` | `/memories/undo_memory_write` | 撤销记忆写入 |
| `GET` | `/memories/gizmos` | GPTs 记忆 |
| `GET` | `/memories/{id}` | 单条记忆详情 |
| `DELETE` | `/memories/{id}` | 删除记忆 |
| `GET` | `/memories/{id}/status` | 记忆状态 |
| `POST` | `/org-memory/fetch` | 组织记忆获取 |
| `GET` | `/org-memory/list_relations` | 记忆关系图 |
| `POST` | `/org-memory/search` | 搜索记忆 |
| `POST` | `/org-memory/memory/fetch_by_id` | 按 ID 获取记忆 |
| `POST` | `/org-memory/memory/nav_notes/fetch_by_id` | 获取导航笔记 |
| `POST` | `/org-memory/memory/{id}/admin/hide` | 管理员隐藏记忆 |

### 5.10 GPTs / Gizmos

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/gizmos/discovery` | GPT 发现页 |
| `GET` | `/gizmos/discovery/{category}` | 分类 GPT 发现 |
| `GET` | `/gizmos/discovery_anon` | 匿名 GPT 发现 |
| `GET` | `/gizmos/search` | 搜索 GPTs |
| `GET` | `/gizmos/categories` | 分类列表 |
| `GET` | `/gizmos/bootstrap` | GPTs Bootstrap 数据 |
| `GET` | `/gizmos/gen_category` | 生成分类 |
| `GET/POST` | `/gizmos` | GPT 列表/创建 |
| `GET` | `/gizmos/{id}` | GPT 详情 |
| `PATCH` | `/gizmos/{id}` | 更新 GPT |
| `DELETE` | `/gizmos/{id}` | 删除 GPT |
| `GET` | `/gizmos/{id}/about` | GPT 关于信息 |
| `POST` | `/gizmos/{id}/appeal` | 申诉 |
| `POST` | `/gizmos/{id}/cancel_appeal` | 取消申诉 |
| `POST` | `/gizmos/{id}/copy` | 复制 GPT |
| `POST` | `/gizmos/{id}/share` | 分享 GPT |
| `POST` | `/gizmos/{id}/promote` | 推广 GPT |
| `POST` | `/gizmos/{id}/feedback` | GPT 反馈 |
| `POST` | `/gizmos/{id}/remove_recent` | 移除最近记录 |
| `GET` | `/gizmos/{id}/conversations` | GPT 对话历史 |
| `GET` | `/gizmos/{id}/sidebar` | GPT 侧边栏 |
| `GET` | `/gizmos/{id}/versions` | 版本列表 |
| `GET` | `/gizmos/{id}/version/{v}` | 指定版本 |
| `POST` | `/gizmos/fetch_openapi` | 获取 OpenAPI 规范 |
| `POST` | `/gizmos/validate_openapi` | 验证 OpenAPI 规范 |
| `POST` | `/gizmos/oauth_redirect` | OAuth 重定向 |
| `GET` | `/gizmos/action_settings` | Action 全局设置 |
| `POST` | `/gizmos/user_action_settings` | 用户 Action 设置 |
| `GET` | `/gizmos/u/{uid}` | 用户创建的 GPTs |
| `GET` | `/gizmos/firstparty/sidebar` | 官方 GPT 侧边栏 |
| `GET` | `/gizmos/snorlax/sidebar` | Snorlax GPT 侧边栏 |
| `POST` | `/gizmos/snorlax/upsert` | Snorlax 更新 |
| `POST` | `/gizmos/snorlax/{id}/health-goals` | 健康目标设置 |
| `GET` | `/gizmo_creator_profile` | 创作者 Profile |
| `POST` | `/gizmo_creator_profile/socials/{type}` | 社交账号验证 |
| `GET` | `/gizmo_creators/{uid}/gizmos` | 创作者 GPT 列表 |
| `GET` | `/gizmo_reviews/{gizmo_id}` | GPT 用户评价 |

### 5.11 项目 & Hazelnut

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET/POST` | `/projects` | 项目列表/创建 |
| `GET` | `/projects/archived` | 已归档项目 |
| `POST` | `/projects/share` | 分享项目 |
| `GET/POST` | `/projects/{id}/files` | 项目文件 |
| `GET` | `/projects/{id}/files/{file_id}` | 单文件 |
| `GET/POST` | `/projects/{id}/saves` | 项目保存点 |
| `GET` | `/projects/{id}/saves/{save_id}` | 指定保存点 |
| `GET/POST` | `/projects/{id}/connector_scopes` | 连接器权限范围 |
| `POST` | `/projects/{id}/connector_scopes/{sid}/sync` | 同步范围 |
| `GET` | `/hazelnuts/{id}` | Hazelnut 详情 |
| `POST` | `/hazelnuts/draft` | 创建草稿 |
| `POST` | `/hazelnuts/draft/uploads` | 草稿文件上传 |
| `POST` | `/hazelnuts/uploads/create` | 创建上传任务 |
| `POST` | `/hazelnuts/uploads/finish` | 完成上传 |
| `POST` | `/hazelnuts/generate-description` | AI 生成描述 |
| `POST` | `/hazelnuts/gpts/{id}/convert` | 转换为 GPT |
| `GET` | `/hazelnuts/{id}/files/download` | 下载文件 |
| `POST` | `/hazelnuts/{id}/files/get_download_link` | 获取下载链接 |
| `POST` | `/hazelnuts/{id}/share` | 分享 Hazelnut |
| `GET` | `/hazelnuts/{id}/status` | 状态查询 |
| `POST` | `/hazelnuts/{id}/workspace-access` | 工作区访问设置 |
| `GET/POST` | `/hazelnuts/admin/{id}` | 管理员操作 |
| `POST` | `/hazelnuts/admin/{id}/owner` | 设置 Owner |
| `POST` | `/hazelnuts/admin/{id}/share` | 管理员分享 |
| `POST` | `/hazelnuts/admin/uploads/create` | 管理员上传 |
| `POST` | `/hazelnuts/admin/{id}/workspace-access` | 管理员工作区访问 |

### 5.12 支付 & 订阅

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/subscriptions` | 订阅信息 |
| `POST` | `/subscriptions/cancel` | 取消订阅 |
| `POST` | `/subscriptions/update` | 更新订阅计划 |
| `GET` | `/subscriptions/update/preview` | 预览更新费用 |
| `POST` | `/subscriptions/update/cancel_pending` | 取消待处理变更 |
| `POST` | `/subscriptions/renew` | 续订 |
| `GET` | `/subscriptions/renew/preview` | 预览续订费用 |
| `POST` | `/subscriptions/complete_payment` | 完成支付 |
| `GET` | `/subscriptions/complete_payment/invoice_details` | 发票详情 |
| `POST` | `/subscriptions/complete_payment/recovery_assignment` | 支付恢复分配 |
| `POST` | `/subscriptions/auto_top_up/enable` | 开启自动充值 |
| `POST` | `/subscriptions/auto_top_up/disable` | 关闭自动充值 |
| `GET/PUT` | `/subscriptions/auto_top_up/settings` | 自动充值设置 |
| `POST` | `/subscriptions/auto_top_up/update` | 更新自动充值 |
| `GET` | `/subscriptions/has_app_store_subscription_in_billing_retry` | AppStore 重试状态 |
| `POST` | `/subscriptions/workspaces/{id}/self_serve_business` | 企业自助订阅 |
| `GET` | `/subscriptions/workspaces/{id}/self_serve_business/preview` | 预览企业订阅 |
| `GET` | `/subscriptions/{org_id}/at_overage_limit` | 超额限制检查 |
| `POST` | `/subscriptions/partner/order_activation` | 合作伙伴激活订单 |
| `POST` | `/payments/checkout` | 发起结账 |
| `POST` | `/payments/checkout/confirm` | 确认结账 |
| `GET` | `/payments/checkout/preview_renewal` | 预览续期费用 |
| `POST` | `/payments/checkout/update` | 更新结账信息 |
| `POST` | `/payments/checkout/update_email` | 更新账单邮箱 |
| `POST` | `/payments/checkout/update_tax_id` | 更新税号 |
| `POST` | `/payments/checkout/custom_payment_method/continue` | 自定义支付继续 |
| `POST` | `/payments/checkout/custom_payment_method/start` | 自定义支付开始 |
| `GET` | `/payments/checkout/{processor}/{session_id}` | 结账 Session 状态 |
| `GET` | `/payments/customer_portal` | 客户自助门户 |
| `GET` | `/payments/billing_info` | 账单信息 |
| `GET/POST` | `/payments/payment_method` | 支付方式管理 |
| `DELETE` | `/payments/payment_method/{id}` | 删除支付方式 |
| `GET` | `/payments/stripe_client_bootstrap` | Stripe 客户端 Bootstrap |
| `GET` | `/checkout_pricing_config/countries` | 支持的支付国家列表 |
| `GET` | `/checkout_pricing_config/configs/{country}` | 指定国家定价配置 |
| `GET` | `/finances` | 财务总览 |
| `GET` | `/invoices` | 发票列表 |
| `POST` | `/promotions/metadata/{code}` | 促销码元数据 |
| `POST` | `/promotions/{code}/claim` | 领取促销优惠 |
| `POST` | `/promo_campaign/check_coupon` | 检查优惠券有效性 |
| `GET` | `/credits/pleas` | 积分申请 |
| `GET` | `/accounts/{id}/remaining_balance` | 账户余额查询 |

### 5.13 工作区 & 团队管理

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET/PATCH` | `/accounts/{id}/settings` | 工作区设置 |
| `PATCH` | `/accounts/{id}/settings/allow_external_domain_invites` | 允许外部域邀请 |
| `PATCH` | `/accounts/{id}/settings/auto_accept_requests` | 自动接受加入请求 |
| `PATCH` | `/accounts/{id}/settings/auto_provision` | 自动配置账号 |
| `PATCH` | `/accounts/{id}/settings/default_seat_type` | 默认席位类型 |
| `PATCH` | `/accounts/{id}/settings/workspace_discoverable` | 工作区可被发现 |
| `GET` | `/accounts/{id}/domains` | 域名列表 |
| `GET` | `/accounts/{id}/domains/{domain_id}` | 单域名详情 |
| `POST` | `/accounts/{id}/domains/{domain_id}/check` | 域名所有权验证 |
| `GET` | `/accounts/{id}/identity` | 工作区身份 |
| `GET` | `/accounts/{id}/metadata` | 工作区元数据 |
| `GET` | `/accounts/{id}/groups` | 用户组列表 |
| `GET` | `/accounts/{id}/invites` | 邀请列表 |
| `POST` | `/accounts/{id}/invites/accept` | 接受邀请 |
| `POST` | `/accounts/{id}/invites/accept_all_requests` | 接受所有加入请求 |
| `GET` | `/accounts/{id}/invites/{invite_id}` | 邀请详情 |
| `GET` | `/accounts/{id}/users` | 成员列表 |
| `GET` | `/accounts/{id}/users/{user_id}` | 成员详情 |
| `GET` | `/accounts/{id}/users/owner_count` | Owner 数量 |
| `GET` | `/accounts/{id}/users/{user_id}/onboarding_information` | 成员引导信息 |
| `GET/PATCH` | `/accounts/{id}/workspace_policy` | 工作区策略 |
| `POST` | `/accounts/{id}/workspace_policy/acknowledge` | 确认已读策略 |
| `GET/PATCH` | `/accounts/{id}/workspace_policy/settings` | 策略详细设置 |
| `POST` | `/accounts/{id}/workspace_contrast_mode` | 对比模式设置 |
| `GET` | `/accounts/{id}/connectors/{conn_id}/workspace_permissions` | Connector 工作区权限 |
| `GET` | `/accounts/{id}/sso/connections/workos` | WorkOS SSO 连接 |
| `GET` | `/accounts/{id}/sso/workos/connections/list` | SSO 连接列表 |
| `POST` | `/accounts/{id}/sso/workos/connections/toggle_enabled` | 切换 SSO 状态 |
| `POST` | `/accounts/{id}/sso/workos/connections/workos_enforcement` | WorkOS 强制执行 |
| `POST` | `/accept-invite` | 接受工作区邀请 |
| `GET` | `/workspace/deactivated` | 工作区停用状态 |
| `POST` | `/team/checkout` | 团队结账 |
| `POST` | `/quorum/workspace/{id}/sign_baa` | 签署 BAA（企业合规） |
| `GET` | `/quorum/get_trusted_sites_list` | 可信站点列表 |

### 5.14 Connectors & MCP & AIP

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/aip/connectors/list_accessible` | 可访问 Connector 列表 |
| `GET/POST` | `/aip/connectors/links` | Connector 链接 |
| `POST` | `/aip/connectors/links/api_key` | API Key 方式连接 |
| `GET` | `/aip/connectors/links/list_accessible` | 可访问链接列表 |
| `POST` | `/aip/connectors/links/noauth` | 无认证连接 |
| `POST` | `/aip/connectors/links/oauth` | OAuth 方式连接 |
| `POST` | `/aip/connectors/links/oauth/reauth` | OAuth 重新认证 |
| `POST` | `/aip/connectors/links/oauth/verification` | OAuth 验证 |
| `GET` | `/aip/connectors/links/{id}` | 链接详情 |
| `DELETE` | `/aip/connectors/links/{id}` | 删除链接 |
| `GET` | `/aip/connectors/mcp` | MCP Connectors 列表 |
| `GET` | `/aip/connectors/mcp/tunnels` | MCP 隧道列表 |
| `POST` | `/aip/connectors/mcp/oauth_config` | MCP OAuth 配置 |
| `POST` | `/aip/connectors/mcp/refresh_actions` | 刷新 MCP Actions |
| `GET` | `/aip/connectors/oauth/callback_id` | OAuth 回调 ID |
| `GET` | `/aip/connectors/oauth_clients` | OAuth 客户端列表 |
| `GET` | `/aip/connectors/product_specific` | 产品专属 Connector |
| `POST` | `/aip/connectors/templates/{id}/instantiate` | 实例化 Connector 模板 |
| `GET` | `/aip/connectors/{id}` | Connector 详情 |
| `GET` | `/aip/connectors/{id}/actions` | Connector Actions 列表 |
| `POST` | `/aip/connectors/{id}/link` | 链接 Connector |
| `GET` | `/aip/connectors/{id}/logo` | Connector Logo |
| `GET` | `/aip/connectors/{id}/name` | Connector 名称 |
| `GET` | `/aip/connectors/{id}/mfa_requirement` | MFA 要求检查 |
| `GET` | `/aip/connectors/{id}/siwc` | Sign-in with Connector |
| `GET` | `/aip/connectors/{id}/tos` | Connector 服务条款 |
| `POST` | `/aip/connectors/github/has_installations` | GitHub 安装检查 |
| `POST` | `/aip/connectors/github/search_repos` | 搜索 GitHub 仓库 |
| `GET` | `/aip/connectors/github/list_repos` | GitHub 仓库列表 |
| `GET` | `/aip/connectors/github/search_repos_v2` | GitHub 仓库搜索 V2 |
| `GET` | `/aip/p/{id}/user-settings/oauth/redirect` | 用户设置 OAuth 重定向 |
| `GET` | `/aip/workspace/connector-stats` | 工作区 Connector 统计 |
| `POST` | `/ecosystem/call_mcp` | 调用 MCP 工具 |
| `POST` | `/ecosystem/file_authorize_app` | 文件授权 App |
| `GET` | `/ecosystem/file_download_url` | 获取文件下载 URL |
| `GET` | `/ecosystem/file_metadata` | 文件元数据 |
| `POST` | `/ecosystem/launch_widget` | 启动 Widget |
| `POST` | `/ecosystem/launcher/bootstrap` | Launcher Bootstrap |
| `POST` | `/ecosystem/upload_widget_file` | 上传 Widget 文件 |
| `GET/POST` | `/ecosystem/widget_state` | Widget 状态 |
| `POST` | `/ecosystem/widget_close` | 关闭 Widget |
| `GET` | `/ecosystem/widget` | 获取 Widget 信息 |
| `GET` | `/connectors/directory/list_installed` | 已安装 Connector 目录 |
| `GET` | `/connectors/directory/{app_id}` | Connector 目录 App |
| `GET` | `/apps/content` | App 内容 |
| `GET` | `/apps/directory/details/{app_id}` | App 目录详情 |
| `GET` | `/apps/directory/manage` | 管理 App 目录 |
| `GET` | `/apps/directory/search` | 搜索 App 目录 |
| `GET` | `/apps/directory/workspace` | 工作区 App 目录 |
| `GET` | `/apps/sources_dropdown` | 来源下拉选项 |
| `GET` | `/apps/workspace/content` | 工作区 App 内容 |

### 5.15 AIP Ledger 金融连接器

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/aip/ledger/chats` | 账本对话历史 |
| `GET` | `/aip/ledger/financial_memories` | 财务记忆列表 |
| `GET` | `/aip/ledger/financial_memories/{id}` | 单条财务记忆 |
| `GET` | `/aip/ledger/items/{item_id}/accounts/{account_id}` | 账本项目账户 |
| `POST` | `/aip/ledger/items/{item_id}/sync` | 同步账本项目 |
| `GET` | `/aip/ledger/links` | 账本连接列表 |
| `GET` | `/aip/ledger/links/{id}` | 账本连接详情 |
| `POST` | `/aip/ledger/oauth/start` | Ledger OAuth 开始 |
| `GET` | `/aip/ledger/oauth/state/{id}` | OAuth 状态查询 |
| `GET` | `/aip/ledger/widget_preferences` | Widget 偏好设置 |
| `GET` | `/aip/ledger/widgets` | Ledger Widgets 列表 |
| `GET` | `/aip/ledger/widgets/metadata` | Widget 元数据 |

### 5.16 CA 知识连接器/文件同步

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/ca/v2/admin/connect_and_quickstart` | 管理员快速连接 |
| `GET` | `/ca/v2/admin/list_connection_instances` | 连接实例列表 |
| `GET` | `/ca/v2/admin/list_knowledge_connectors` | 知识连接器列表 |
| `POST` | `/ca/v2/admin/request_connect_quickstart` | 请求快速连接 |
| `GET` | `/ca/v2/admin/connection_instance/{id}` | 连接实例详情 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/activate` | 激活连接实例 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/allow_user` | 允许用户访问 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/block_items` | 封锁数据项 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/disallow_user` | 取消用户访问 |
| `GET` | `/ca/v2/admin/connection_instance/{id}/get_access_policy` | 获取访问策略 |
| `GET` | `/ca/v2/admin/connection_instance/{id}/list_item_scopes` | 列出项目范围 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/unblock_items` | 解除项目封锁 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/update_access_policy` | 更新访问策略 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/update_credential` | 更新凭证 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/update_item_default_scope` | 更新默认范围 |
| `POST` | `/ca/v2/admin/connection_instance/{id}/update_name` | 更新连接名称 |
| `POST` | `/ca/v2/user/connect_and_activate` | 用户连接并激活 |
| `POST` | `/ca/v2/user/activate_workspace_connection_and_user` | 激活工作区连接 |
| `GET` | `/ca/v2/user/connection_status` | 连接状态查询 |
| `POST` | `/ca/v2/user/delete_synced` | 删除已同步数据 |
| `POST` | `/ca/v2/user/disconnect` | 断开连接 |
| `POST` | `/ca/v2/user/request_connect` | 请求建立连接 |
| `POST` | `/ca/v2/user/upgrade_to_sync` | 升级为同步模式 |
| `POST` | `/ca/v2/user/connection_instance/{id}/block_items` | 用户封锁项目 |
| `POST` | `/ca/v2/user/connection_instance/{id}/unblock_items` | 用户解除封锁 |
| `GET` | `/ca/v2/user/connection_instance/{id}/list_item_scopes` | 用户项目范围 |
| `GET/POST` | `/ca/v2/user/connection_instance/{id}/user_configuration` | 用户个人配置 |
| `GET` | `/ca/v2/user/connection_instance/{id}/file_picker_token` | 文件选择器 Token |
| `GET` | `/ca/feedback` | CA 反馈收集 |

### 5.17 Agents（Hermes）

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET/POST` | `/agents` | Agent 列表/创建 |
| `GET` | `/hermes/agent/{id}/analytics/runs` | 运行分析 |
| `GET` | `/hermes/agent/{id}/analytics/runs/timeseries` | 运行时序图 |
| `GET` | `/hermes/agent/{id}/conversations` | Agent 对话历史 |
| `GET` | `/hermes/agent/{id}/files/folders` | Agent 文件夹 |
| `GET` | `/hermes/agent/{id}/files/nodes` | 文件节点列表 |
| `GET` | `/hermes/agent/{id}/files/nodes/{nid}` | 节点详情 |
| `GET` | `/hermes/agent/{id}/files/nodes/{nid}/download-url` | 节点下载 URL |
| `GET` | `/hermes/agent/{id}/files/tree` | 文件树结构 |
| `POST` | `/hermes/agent/{id}/files/upload-sessions` | 创建上传会话 |
| `POST` | `/hermes/agent/{id}/files/upload-sessions/{sid}/complete` | 完成文件上传 |
| `GET` | `/hermes/agent/{id}/list-connector-readiness` | Connector 就绪状态 |
| `GET` | `/hermes/agent/{id}/permissions` | Agent 权限列表 |
| `POST` | `/hermes/agent/{id}/pin` | 固定 Agent |
| `GET` | `/hermes/agent/{id}/skills/{skill_id}/definition` | Skill 定义 |
| `GET` | `/hermes/agent/{id}/skills/{skill_id}/files/folders` | Skill 文件夹 |
| `POST` | `/hermes/agent/{id}/skills/{skill_id}/files/upload-sessions/{sid}/complete` | Skill 上传完成 |
| `POST` | `/hermes/agent/{id}/slack_handle` | 绑定 Slack 句柄 |
| `GET/POST` | `/hermes/agent/{id}/triggers` | 触发器列表/创建 |
| `GET` | `/hermes/agent/{id}/triggers/{tid}` | 触发器详情 |
| `DELETE` | `/hermes/agent/{id}/triggers/{tid}` | 删除触发器 |
| `POST` | `/hermes/agent/{id}/triggers/{tid}/run_now` | 立即触发运行 |
| `GET` | `/hermes/apps/browse` | 浏览 Apps |
| `GET` | `/hermes/apps/content` | App 内容 |
| `POST` | `/hermes/pluto/threads/{tid}/attach-agent` | 附加 Agent 到 Thread |
| `POST` | `/hermes/skills/upload` | 上传 Skill |
| `GET` | `/hermes/skills/{skill_id}/download-url` | Skill 下载 URL |
| `POST` | `/hermes/slack/join_channel` | 加入 Slack 频道 |
| `GET` | `/hermes/slack/linked_agents` | Slack 关联的 Agents |
| `GET` | `/hermes/slack/readiness` | Slack 集成就绪状态 |

### 5.18 Wham 代码审查Agent

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/wham/analytics/agent-usage` | Agent 使用分析 |
| `GET` | `/wham/analytics/api-reference` | API 参考分析 |
| `GET` | `/wham/analytics/user-agent-usage` | 用户 Agent 使用统计 |
| `GET` | `/wham/config/requirements/groups` | 需求配置组 |
| `POST` | `/wham/environments/test/{id}/command` | 测试环境执行命令 |
| `POST` | `/wham/github/installations/{inst_id}/repositories/{repo_id}/pull-request/{pr}/task` | 创建 PR 任务 |
| `POST` | `/wham/github/installations/{inst_id}/repositories/{repo_id}/pull-requests/review` | PR 代码审查 |
| `GET` | `/wham/github/list-repositories` | 列出 GitHub 仓库 |
| `GET` | `/wham/github/repositories/search` | 搜索 GitHub 仓库 |
| `GET` | `/wham/github/repositories/search/all-installations` | 跨安装搜索仓库 |
| `GET` | `/wham/github/repositories/{repo_id}` | 仓库详情 |
| `GET/PATCH` | `/wham/settings/code_review` | 代码审查全局设置 |
| `GET/PATCH` | `/wham/settings/code_review/{repo_id}` | 仓库代码审查设置 |
| `GET` | `/wham/settings/code_review_search` | 代码审查搜索设置 |
| `GET/PATCH` | `/wham/settings/configs/user-preferences` | 用户偏好配置 |
| `GET` | `/wham/settings/user` | Wham 用户设置 |
| `GET` | `/wham/tasks/{task_id}/turns` | 任务对话轮次 |
| `GET` | `/wham/tasks/{task_id}/turns/{turn_id}/logs` | 轮次详细日志 |
| `GET` | `/wham/usage/approximate-credit-usage` | 约略积分使用量 |

### 5.19 CME 积分/企业管理

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/cme/account` | CME 账户信息 |
| `GET` | `/cme/claims` | CME 理赔记录 |
| `GET` | `/cme/conversations` | CME 对话列表 |
| `POST` | `/cme/conversations/{id}/remove` | 删除 CME 对话 |
| `GET` | `/cme/credits` | CME 积分余额 |
| `GET` | `/cme/credits/{year}/artifact` | 年度积分凭证 |

### 5.20 Hive 直播/实时

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/hive/prompts` | Hive 提示词列表 |
| `GET` | `/hive/{hive_id}/speakers` | Hive 演讲者信息 |

### 5.21 会议录制

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/record/meetings/{meeting_id}/transcripts` | 会议录音转写文本 |

### 5.22 自动化 & 计划任务

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/automations` | 自动化列表 |
| `POST` | `/automations/save` | 保存自动化 |
| `POST` | `/automations/remove` | 删除自动化 |
| `POST` | `/automations/set_status` | 设置自动化状态 |
| `GET` | `/automation/{id}` | 自动化详情 |
| `GET` | `/automation/{id}/next_run_times` | 下次运行时间 |
| `GET` | `/agent_automations` | Agent 自动化列表 |
| `GET` | `/agent_automation/{id}/conversations` | Agent 自动化对话 |
| `GET` | `/tasks` | 任务列表 |
| `GET` | `/schedules` | 计划列表 |
| `GET` | `/skills` | Skills 列表 |

### 5.23 TextDoc / Canvas

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/textdoc/{id}/diff/{version}` | 文档版本 Diff |
| `POST` | `/textdoc/{id}/restore` | 恢复文档版本 |
| `POST` | `/textdoc/{id}/{v}/comment/{comment_id}` | 文档注释操作 |
| `POST` | `/textdoc/{id}/code/hint` | 代码智能提示 |
| `POST` | `/export_doc/deep_research` | 导出深度研究文档 |
| `POST` | `/export_doc/writing_block/file` | 导出写作块文件 |
| `POST` | `/slides/user/templates` | 幻灯片用户模板 |

### 5.24 社交 & Calpico

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/calpico/chatgpt/profile/{uid}` | 用户 Profile |
| `POST` | `/calpico/chatgpt/profile/{uid}/bio` | 设置个人简介 |
| `POST` | `/calpico/chatgpt/profile/{uid}/bio/generate` | AI 生成个人简介 |
| `POST` | `/calpico/chatgpt/profile/{uid}/username` | 设置用户名 |
| `GET` | `/calpico/chatgpt/feedback` | 反馈收集 |
| `GET` | `/calpico/chatgpt/links` | 社交链接 |
| `GET` | `/calpico/chatgpt/rooms` | 聊天室列表 |
| `GET` | `/calpico/chatgpt/rooms/summary` | 聊天室摘要 |
| `GET` | `/calpico/chatgpt/rooms/{id}` | 聊天室详情 |
| `DELETE` | `/calpico/chatgpt/rooms/{id}` | 删除聊天室 |
| `GET` | `/calpico/chatgpt/rooms/{id}/messages` | 消息列表 |
| `POST` | `/calpico/chatgpt/rooms/{id}/messages` | 发送消息 |
| `GET` | `/calpico/chatgpt/rooms/{id}/messages/{mid}` | 消息详情 |
| `POST` | `/calpico/chatgpt/rooms/{id}/messages/{mid}/reactions` | 消息表情反应 |
| `POST` | `/calpico/chatgpt/rooms/{id}/read` | 标记已读 |
| `DELETE` | `/calpico/chatgpt/rooms/{id}/members/{uid}` | 移除成员 |
| `POST` | `/calpico/chatgpt/rooms/{id}/leave` | 离开聊天室 |
| `GET` | `/calpico/chatgpt/rooms/{id}/group_link` | 群组邀请链接 |
| `GET` | `/calpico/chatgpt/rooms/{id}/files` | 聊天室文件 |
| `GET/POST` | `/calpico/chatgpt/projects/{pid}/rooms` | 项目聊天室 |
| `GET` | `/calpico/chatgpt/projects/{pid}/rooms/{rid}` | 项目聊天室详情 |
| `GET` | `/calpico/chatgpt/projects/{pid}/rooms/{rid}/messages` | 消息列表 |
| `POST` | `/calpico/chatgpt/projects/{pid}/rooms/{rid}/messages` | 发送消息 |
| `POST` | `/calpico/chatgpt/projects/{pid}/rooms/{rid}/read` | 标记已读 |
| `GET` | `/calpico/chatgpt/user_attributes` | 用户属性 |
| `POST` | `/calpico/chatgpt/user_attributes/onboarding_completion` | 引导完成上报 |

### 5.25 Feed & 通知 & Amphora

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/feed/mixed` | 混合 Feed |
| `GET` | `/feed/mixed/{variant_id}` | 变体 Feed |
| `GET` | `/feed/history` | Feed 历史 |
| `GET` | `/feed/entrypoint` | Feed 入口点 |
| `POST` | `/feed/interactions` | Feed 交互上报 |
| `GET` | `/feed/card/{id}` | Feed 卡片详情 |
| `POST` | `/feed/card/{id}/conversation` | 基于卡片发起对话 |
| `POST` | `/feed/card/{id}/dismiss` | 关闭 Feed 卡片 |
| `POST` | `/feed/card/{id}/reaction` | 卡片表情反应 |
| `POST` | `/feed/card/{id}/save` | 保存卡片 |
| `POST` | `/feed/onboarding/preferences` | 引导偏好设置 |
| `POST` | `/feed/feedback/conversation` | Feed 对话反馈 |
| `DELETE` | `/feed/feedback/conversation/delete` | 删除 Feed 反馈 |
| `POST` | `/feed/task-pause-survey/submit` | 任务暂停调查提交 |
| `GET` | `/feed/{feed_id}` | 指定 Feed 详情 |
| `GET` | `/notifications/feed` | 通知 Feed |
| `POST` | `/notifications/campaign_landing_modal` | 推广弹窗展示 |
| `GET` | `/amphora/notifications` | Amphora 通知 |
| `POST` | `/amphora/notifications/{id}/reacted` | 通知反应 |
| `GET` | `/amphora/settings_layout` | Amphora 设置布局 |
| `POST` | `/amphora/clear_settings_cache` | 清除设置缓存 |
| `POST` | `/amphora/{id}/members/resend` | 重发成员邀请 |
| `PATCH` | `/amphora/{id}/members/{uid}/permissions` | 更新成员权限 |
| `PATCH` | `/amphora/{id}/members/{uid}/settings` | 更新成员设置 |
| `DELETE` | `/amphora/{id}/remove` | 删除 Amphora |

### 5.26 邀请/推荐

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/referrals/create_referral_code` | 创建邀请码 |
| `POST` | `/referrals/validate_email` | 验证邀请邮箱 |
| `POST` | `/referrals/send_verification_code` | 发送验证码 |
| `POST` | `/referrals/validate_verification_code` | 验证码校验 |
| `POST` | `/referrals/track_referral_signup` | 追踪邀请注册 |
| `GET` | `/referrals/enrollment_details` | 注册详情 |
| `GET` | `/referrals/is_eligible_for_referrals` | 邀请资格检查 |
| `GET` | `/referrals/available_referral_discount` | 可用邀请折扣 |
| `GET` | `/referrals/upsell_announcement_banner_info` | 追加销售公告信息 |
| `GET` | `/referrals/{program}` | 邀请项目详情 |
| `GET` | `/referrals/{code}/metadata` | 邀请码元数据 |
| `POST` | `/referrals/{code}/redeem` | 兑换邀请码 |
| `POST` | `/accept-referral` | 接受邀请 |

### 5.27 合规 & 其他

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `GET` | `/healthcheck` | 服务健康检查 |
| `GET` | `/g/health` | G 服务健康检查 |
| `POST` | `/beacons/event` | 信标事件上报 |
| `GET` | `/beacons/home` | 信标主页数据 |
| `POST` | `/pulse` | 在线心跳（Pulse） |
| `GET` | `/celsius/ping` | Celsius 服务 Ping |
| `GET` | `/celsius/ws/user` | Celsius WebSocket 用户端 |
| `POST` | `/lat/r` | LAT 上报 |
| `POST` | `/lat/retrieval` | LAT 检索 |
| `POST` | `/zL/ev` | 内部日志事件 |
| `GET` | `/compliance` | 合规信息查询 |
| `POST` | `/compliance/cookie_consent` | Cookie 同意设置 |
| `POST` | `/compliance/age_verification/persona/inquiries` | 年龄验证请求 |
| `POST` | `/enterprise_surveys/{survey_id}/complete` | 企业调查完成 |
| `POST` | `/trusted_contact` | 设置可信联系人 |
| `GET` | `/trusted_contact/enabled` | 可信联系人状态 |
| `GET` | `/pins` | 固定项目列表 |
| `POST` | `/pins/{type}/{id}` | 固定/取消固定 |
| `GET` | `/saved-prompts` | 已保存提示词 |
| `GET/POST` | `/templated_prompts/` | 模板提示词列表 |
| `GET` | `/templated_prompts/search` | 搜索模板 |
| `POST` | `/templated_prompts/suggest_name` | AI 建议提示词名称 |
| `POST` | `/templated_prompts/suggest_save` | 建议保存提示词 |
| `GET` | `/templated_prompts/{id}` | 获取模板详情 |
| `POST` | `/templated_prompts/{id}/increment_invocation` | 增加调用计数 |
| `GET` | `/venus_suggested_prompts` | Venus 建议提示词 |
| `GET` | `/prompt_library/` | 提示词库 |
| `POST` | `/widget_server_action` | Widget 服务器 Action |
| `GET` | `/sidebar/conversation_context_sources` | 对话上下文来源 |
| `GET` | `/sidebar/conversation_context_citation_feedback` | 引用反馈 |
| `GET` | `/placeholders/composer` | 编辑器占位符文案 |
| `POST` | `/ada/parse_xls/{file_id}` | Excel 文件解析（ADA） |
| `POST` | `/stride/sync_progress` | 文档同步进度 |
| `GET` | `/atlas` | Atlas 知识图谱 |
| `GET` | `/aura/prompts/sidechat` | Aura 侧边提示 |
| `GET` | `/aura/suggestions/sidechat` | Aura 对话建议 |
| `GET` | `/custom_source_lists/default` | 默认自定义来源列表 |
| `POST` | `/continue_from_api` | 从 API Token 继续会话 |
| `POST` | `/dev/poll` | 开发者轮询接口 |
| `POST` | `/report_flow/report` | 举报有害内容 |
| `POST` | `/feedback/turns` | 对话轮次反馈 |
| `POST` | `/feedback/links` | 链接反馈 |
| `GET` | `/bazaar/feedback-form` | Bazaar 反馈表单 |
| `POST` | `/bazaar/feedback-form/submit` | 提交 Bazaar 反馈 |

---

## 六、backend-anon（匿名）

> 前缀：`https://chatgpt.com/backend-anon`
> 无需登录，使用 `oai-device-id` UUID 标识匿名用户

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `/sentinel/chat-requirements` | **匿名 Chat Requirements Token**（反bot验证） |
| `POST` | `/f/conversation/prepare` | **匿名 conduit_token**（灰度分桶） |
| `POST` | `/f/conversation` | **匿名主对话流（SSE 流式）** |
| `POST` | `/files` | 匿名文件上传（返回 Azure SAS URL） |
| `POST` | `/files/process_upload_stream` | 匿名处理上传流 |
| `GET` | `/models` | 匿名可用模型列表 |
| `POST` | `/conversation/experimental/generate_autocompletions_anon` | 匿名输入自动补全 |

---

## 七、CES / 遥测 / AB测试

| 方法 | 端点 | 说明 |
| --- | --- | --- |
| `POST` | `https://chatgpt.com/ces/v1/telemetry/intake` | CES 遥测数据收集 |
| `POST` | `https://chatgpt.com/ces/statsc/flush` | CES 统计数据刷新 |
| `POST` | `https://chatgpt.com/ces/v1/log_event` | CES 日志事件上报 |
| `POST` | `https://chatgpt.com/ces/v1/rgstr` | CES 用户注册事件上报 |
| `POST` | `https://chatgpt.com/v1/rgstr` | V1 用户注册事件 |
| `POST` | `https://chatgpt.com/v1/log_event` | V1 日志事件 |
| `POST` | `https://ab.chatgpt.com/v1` | AB 实验测试上报 |

---

## 八、静态资源 / 文件预览器

| 路径 | 说明 |
| --- | --- |
| `/cdn/assets/file/previewer/pdf-viewer.html` | PDF 文件预览器 |
| `/cdn/assets/file/previewer/docx-viewer-v2.html` | DOCX 文件预览器 V2 |
| `/cdn/assets/file/previewer/pptx-viewer.html` | PPTX 文件预览器 |
| `/cdn/assets/file/previewer/xlsx-viewer.html` | XLSX 文件预览器 |
| `/cdn/assets/calculate-worker-BUs8khYL.js` | 工作量证明（PoW）计算 Worker |
| `/cdn/assets/pcm-player-processor--tsHzROS.js` | 音频 PCM 处理器 |
| `/cdn/assets/rtp-transform-worker.client-DttCz1o5.js` | RTP 变换 Worker（实时语音） |
| `/v1/docx.html` | DOCX 预览器 V1 |
| `/v1/pptx.html` | PPTX 预览器 V1 |
| `/v1/xlsx.html` | XLSX 预览器 V1 |

---

## 九、反Bot 安全链路

### 9.1 完整安全链路

```markdown
┌─────────────────────────────────────────────────────────────────────────────┐
│                        ChatGPT 反Bot 安全链路                               │
│                                                                             │
│  Layer 1: Cloudflare                                                        │
│  ├── WAF（Web应用防火墙）                                                   │
│  ├── Bot Fight Mode                                                         │
│  ├── Turnstile CAPTCHA（cf-turnstile）                                      │
│  └── DDoS防护                                                               │
│                                                                             │
│  Layer 2: oai-device-id                                                     │
│  ├── 客户端生成 UUID v4                                                      │
│  ├── 持久化存储（localStorage）                                              │
│  └── 每个请求携带在请求头中                                                  │
│                                                                             │
│  Layer 3: OpenAI Sentinel                                                   │
│  ├── SDK: https://sentinel.openai.com/backend-api/sentinel/sdk.js           │
│  ├── 验证端点: https://sentinel.openai.com/backend-api/sentinel/req         │
│  ├── 收集环境信息: 屏幕分辨率、时区、CPU核数、GPU信息、Canvas指纹等          │
│  ├── 工作量证明（PoW）: hash(seed + nonce) 满足 difficulty 前缀条件         │
│  └── PoW Worker: /cdn/assets/calculate-worker-BUs8khYL.js                  │
│                                                                             │
│  Layer 4: Arkose FunCaptcha（可选，高风险操作触发）                          │
│  └── 在 chat-requirements 响应中动态下发是否需要                            │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 9.2 对话发起安全请求头

```http
POST /backend-anon/f/conversation HTTP/2
Host: chatgpt.com
Authorization: Bearer <access_token>         # 已登录用户
oai-device-id: <UUID v4>                     # 设备唯一标识
oai-client-version: 1.2025.xxx               # 客户端版本号
openai-sentinel-chat-requirements-token: <token>  # Step3 获得
openai-sentinel-proof-token: <PoW_token>     # 工作量证明结果
openai-sentinel-turnstile-token: <cf_token>  # Cloudflare Turnstile
x-conduit-token: <conduit_token>             # Step4 获得
oai-echo-logs: <行为时序数据>                # 用户行为数据
```

### 9.3 Sentinel 端点

| 端点 | 说明 |
| --- | --- |
|  | Sentinel SDK 脚本 |
| `https://sentinel.openai.com/backend-api/sentinel/req` | Sentinel 验证请求 |

---

## 十、注册流程完整时序图

```markdown
用户                    chatgpt.com               auth.openai.com        auth0.openai.com
 │                          │                           │                      │
 │─── GET /auth/login ──────►│                           │                      │
 │◄── 302 → /authorize ─────│                           │                      │
 │                          │                           │                      │
 │─── GET /authorize ───────────────────────────────────►│                      │
 │    (PKCE code_challenge)  │                           │                      │
 │◄── 返回登录页 + state ─────────────────────────────────│                      │
 │                          │                           │                      │
 │─── 输入邮箱 ─────────────────────────────────────────►│                      │
 │    POST /api/accounts/authorize/continue              │                      │
 │◄── { type: "email_otp" } ──────────────────────────── │                      │
 │                          │                           │                      │
 │─── 设置密码 ─────────────────────────────────────────►│                      │
 │    POST /api/accounts/user/register                   │                      │
 │◄── OK ─────────────────────────────────────────────── │                      │
 │                          │                           │                      │
 │─── 请求发送验证码 ────────────────────────────────────►│                      │
 │    GET /api/accounts/email-otp/send                   │                      │
 │◄── 邮件发送成功 ───────────────────────────────────── │                      │
 │                          │                           │                      │
 │─── 提交OTP ──────────────────────────────────────────►│                      │
 │    POST /api/accounts/email-otp/validate              │                      │
 │◄── { code: "xxx" } ────────────────────────────────── │                      │
 │                          │                           │                      │
 │─────────────────────────────────────────────────────────── POST /oauth/token ►│
 │                          │     code + code_verifier  │                      │
 │◄─────────────────────────────────────────────────────────── { access_token,  │
 │                          │                           │      refresh_token,  │
 │                          │                           │      id_token }      │
 │                          │                           │                      │
 │─── GET /api/auth/session ►│                           │                      │
 │◄── { accessToken: JWT } ─│                           │                      │
 │                          │                           │                      │
 │═══════════════ 注册完成，开始使用 ════════════════════│                      │
```

---

## 附录：关键请求头汇总

| 请求头 | 说明 | 必填 |
| --- | --- | --- |
| `Authorization: Bearer <token>` | JWT 访问令牌 | 已登录必填 |
| `oai-device-id: <UUID>` | 设备唯一标识符 | 所有请求 |
| `oai-client-version: <version>` | 客户端版本号 | 所有请求 |
| `oai-language: <lang>` | 客户端语言 | 推荐 |
| `openai-sentinel-chat-requirements-token` | Sentinel Requirements Token | 对话必填 |
| `openai-sentinel-proof-token` | 工作量证明 Token | 对话必填 |
| `openai-sentinel-turnstile-token` | Cloudflare Turnstile Token | 对话必填 |
| `x-conduit-token` | Conduit 路由 Token | f/conversation 必填 |
| `oai-echo-logs` | 用户行为时序数据 | 对话推荐 |

---

*本文档通过 JS Bundle 静态分析（568个JavaScript模块，18MB代码量）自动提取生成，仅供学术研究与技术分析参考。*
