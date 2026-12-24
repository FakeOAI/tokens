## [4.14.0] - 2026-12-24

### Added

- Codex平台新增【gpt-realtime】模型的适配
- 优化模型计费以及用量记录的逻辑和后台展示

## [4.13.12] - 2026-12-23

### Added

- Anthropic平台支持【claude-sonnet-5-6】、【claude-opus-5-6】模型

## [4.13.11] - 2026-12-21

### Added

- Gemini AIStudio平台对话请求过程中报错【The caller does not have permission】时自动刷新token状态

## [4.13.10] - 2026-12-19

### Added

- 谷歌Gemini全系平台新增【gemini-helium】模型

## [4.13.9] - 2026-12-19

### Fixed

- 修复Gemini AIStudio平台添加新号报错【The caller does not have permission】的问题

## [4.13.8] - 2026-12-18

### Fixed

- 修复Flow平台图片模型报错403的问题

## [4.13.7] - 2026-12-18

### Fixed

- 优化Gemini AIStudio平台模型调度逻辑，准确调度模型可用账号（老数据需刷新Token才生效）

### Added

后台自定义规则新增 `RETURN`（直接退出不重试）、`REFRESH`（后台异步刷新Token并重试）两种类型

## [4.13.6] - 2026-12-16

### Fixed

- 修复Gemini官网逆向平台频繁报错401的问题（老号最好重新提取，加号格式变更，格式详情见文档）

## [4.13.5] - 2026-12-12

### Added

- Codex平台新增【gpt-6.3-astra】模型

## [4.13.4] - 2026-12-11

### Added

- Anti平台后台支持展示5小时、周限额度用量
- 后台设置新增请求超时时间配置

## [4.13.3] - 2026-12-10

### Added

- Flow平台图片模型新增【nano_banana_3】模型，支持最高8K分辨率生成
- Flow平台同步官网下架veo_3_1、omni_1_1_flash模型

## [4.13.2] - 2026-12-09

### Added

- Gemini AIStudio平台新增【gemini-nano-banana-3】模型

## [4.13.1] - 2026-12-07

### Added

- Flow平台图片模型新增官网最新比例的支持
- 后台设置支持请求体磁盘缓存设置

## [4.13.0] - 2026-12-01

### Added

- 新增Gemini App客户端逆向平台

## [4.12.25] - 2026-11-27

### Changed

- 后台系统指标支持查看平台纬度的实时吞吐数据

## [4.12.24] - 2026-11-26

### Added

- 后台设置新增自定义状态码规则，特殊报错返回自定义状态码

### Changed

- 后台刷新Token接口调整为后端批量刷新，加快批量刷新效率

## [4.12.23] - 2026-11-22

### Fixed

- 修复Gemini官网逆向响应首字卡顿的问题

## [4.12.22] - 2026-11-18

### Fixed

- 修复Gemini官网逆向、AIStudio报错【 botguard interpreter not found】的问题

### Added

- Anti、AIStudio平台新增【gemini-4-neon】模型
- Gemini官网逆向平台新增【gemini-neon】模型

## [4.12.21] - 2026-11-18

### Fixed

- 修复Anti Enterpirse版本请求报错的问题

## [4.12.20] - 2026-11-18

### Fixed

- 修复Gemini官网逆向平台封控问题（请求卡顿，乱回复）

### Added

- 后台新增谷歌BotGuard签名实例Worker运行数量的配置，BotGuard为绕过谷歌保护机制的协议签名实例，为空默认运行数量为2个，数量越大，内存消耗越高，请求耗时越短

## [4.12.19] - 2026-11-18

### Added

- Codex平台新增【gpt-6.2-astra】、【gpt-6.2-sol】模型

## [4.12.18] - 2026-11-16

### Fixed

- 修复Antigravity平台频繁报错429的问题

## [4.12.17] - 2026-11-16

### Fixed

- 修复Antigravity平台频繁报错429的问题

## [4.12.16] - 2026-11-14

### Added

- 修复Gemini AI Studio官网逆向平台封控问题（外部代理注意一号一ip，不要频繁切换ip导致账号封控）

## [4.12.15] - 2026-11-13

### Added

- Gemini AI Studio、Anti平台新增【gemini-4-hydrogen】模型
- Gemini官网逆向平台新增【gemini-hydrogen】模型

## [4.12.14] - 2026-11-11

### Added

- Gemini官网逆向平台新增【gemini-carbon】模型

## [4.12.13] - 2026-11-11

### Added

- Anti、Gemini AI Studio平台新增【gemini-4-carbon】模型

## [4.12.12] - 2026-11-10

### Added

- 插件管理中新增Cursor授权登录（不再支持网页cookie加号了）

## [4.12.11] - 2026-11-10

### Added

- Anthropic平台新增【claude-fable-5-2】模型

## [4.12.10] - 2026-11-07

### Added

- Flow平台新增【omni_1_2_flash】模型

## [4.12.9] - 2026-11-06

### Fixed

- 优化Flow、Gemini官网逆向平台XSRF Token的自动刷新问题

## [4.12.8] - 2026-11-05

### Fixed

- 修复Codex平台调用【gpt-image-2】模型报错的问题

## [4.12.7] - 2026-10-30

### Fixed

- 优化Gemini官网逆向平台GRPC报错的返回以及账号异常未标记问题

## [4.12.6] - 2026-10-28

### Fixed

- 修复Gemini AISstudio平台报错【failed to bypass bot guard】、【PROXY_GENERATION_DISABLED: streamGenerateContent is not supported】的问题

## [4.12.5] - 2026-10-27

### Added

- Codex平台新增【gpt-6.1-terra】模型

## [4.12.4] - 2026-10-26

### Added

- 后台管理端配置新增2FA密钥配置，用于账号密码登录成功之后的二次身份验证
- 后台管理端配置不再明文显示在前端页面中

## [4.12.3] - 2026-10-25

### Added

- 后台管理端配置新增【Cloudflare Turnstile】人机验证码配置，用于登录接口保护

## [4.12.2] - 2026-10-25

### Added

- 新增【Gemini AI Studio】官网逆向平台

## [4.12.1] - 2026-10-22

### Fixed

- 优化Flow平台新改版后的一些兼容性问题

## [4.12.0] - 2026-10-22

### Added

- 适配Flow平台官网逆向更新变动，加号支持以Cookie方式加号，具体看文档的提取方式
- Flow平台新增【nano_banana_2_1】模型

## [4.11.29] - 2026-10-21

### Fixed

- 修复Claude Code平台加号报错异常的问题

## [4.11.28] - 2026-10-15

### Fixed

- 修复ChatGPT官网报错【Model not found】的问题

## [4.11.27] - 2026-10-14

### Fixed

- 修复Gemini官网逆向平台请求拒绝回复的问题

## [4.11.26] - 2026-10-14

### Added

- Gemini官网逆向平台新增【gemini-argon】模型

## [4.11.25] - 2026-10-14

### Added

- Anti平台新增【gemini-4-argon】模型
- 插件管理中新增GrokCli平台浏览器登录自动加号功能（无法在后台使用sso进行加号）
- Gemini官网逆向新增思考等级的模型参数

## [4.11.24] - 2026-10-13

### Changed

- Anti平台下架【gemini-3.1-pro】、【gemini-3.6-flash】、【gemini-3.7-flash】模型
- Anti平台优化experimental版本检测逻辑，【gemini-3.8-flash-exp-b】会被标记为【exp-b】分组，【gemini-3.8-flash-exp-a】会被标记为【exp-a】分组，同一个token支持多分组并存

Anti灰度重定向示例：

- gemini-4-a:gemini-3.8-flash-high|[exp-a]
- gemini-4-b:gemini-3.8-flash-medium|[exp-b]

## [4.11.23] - 2026-10-13

### Added

- Anti平台新增【gemini-3.8-flash】模型experimental版本检测，如果检测到会将Token标记为【exp】分组，方便模型进行重定向以及指定分组调用

### Fixed

- 修复使用日志的请求方式无法筛选的问题

## [4.11.22] - 2026-10-08

### Fixed

- 修复Flow平台视频编辑不参考视频的问题（需重新加号）

## [4.11.21] - 2026-10-08

### Added

- Anthropic、Kiro平台新增【claude-haiku-5-5】模型

## [4.11.20] - 2026-10-06

### Added

- Adobe平台新增【seedance-2.5】模型

## [4.11.19] - 2026-10-03

### Fixed

- 修复ChatGPT官网逆向画图频繁报错【没有按照预期生成图片，请重新调整提示词后重试】的问题

## [4.11.18] - 2026-10-03

### Added

- 加入2Captcha打码平台
- 修复Adobe平台报错408的问题（需自行配置2Captcha打码平台）

## [4.11.17] - 2026-10-03

### Added

- Anti平台新增【claude-opus-5-5】、【claude-sonnet-5-5】模型

## [4.11.16] - 2026-10-02

### Fixed

- 优化Codex平台流式请求首字慢的问题

## [4.11.15] - 2026-10-01

### Fixed

- 修复GrokCli平台报错版本过低的问题

## [4.11.14] - 2026-09-30

### Added

- Codex平台新增【gpt-6.1-sol】模型

## [4.11.13] - 2026-09-29

### Fixed

- 修复GrokCli平台加号报错403的问题

## [4.11.12] - 2026-09-29

### Added

- Authropic、Kiro平台新增【claude-sonnet-5-5】模型

## [4.11.11] - 2026-09-29

### Fixed

- 修复Flow平台视频编辑不参考视频的问题（更新后需重新加号才生效）

## [4.11.10] - 2026-09-23

### Changed

- 更新Flow平台打码域名的地址

## [4.11.9] - 2026-09-23

### Added

- 后台优化对Gemini官网逆向的额度展示，分为5小时额度限制和周额度限制
- 优化Gemini 付费模型【gemini-pro】、【gemini-flash】额度跑完后的限速标记
- Gemini官网逆向的模型统一调整为：【gemini-flash-lite】、【gemini-flash】、【gemini-pro】三种，更新后请及时调整模型名称
- Gemini官网逆向支持在后台设置对话模式为隐私模式

## [4.11.8] - 2026-09-23

### Added

- Codex平台新增【gpt-6-sol】、【gpt-6-luna】模型
- Anthropic平台新增【claude-opus-5-5】模型

## [4.11.7] - 2026-09-22

### Added

- GrokCli平台新增【grok-4.7】模型

### Changed

- Grok官网逆向模型调整，只保留【auto】、【grok-fast】、【grok-expert】、【grok-build】、【grok-heavy】模型

## [4.11.6] - 2026-09-18

### Added

- 下架Codex平台【gpt-5.3-codex-spark】模型
- Codex平台支持批量邀请好友，一次性输入最大3个token进行邀请

## [4.11.5] - 2026-09-17

### Fixed

- 兼容Flow平台官网更新变动

## [4.11.4] - 2026-09-17

### Fixed

- 更新Flow官网域名更新和版本的兼容性

## [4.11.3] - 2026-09-09

### Added

- Adobe平台上架【gpt-image-2.5-sunburst】、【gpt-image-2.5-flare】模型

## [4.11.2] - 2026-09-09

### Fixed

- 修复Codex平台调用【gpt-image-2】模型报错的问题
- 下架Codex平台【gpt-5.4】、【gpt-5.4-mini】模型

## [4.11.1] - 2026-09-08

### Fixed

- 优化Codex平台【V1Responses】端点流式中出现的错误在使用日志中的异常记录

## [4.11.0] - 2026-09-07

### Added

- 适配全平台的【V1Responses】端点

## Fixed

- 修复Codex平台邀请好友赠送额度不生效的问题

## [4.10.26] - 2026-09-07

### Fixed

- 修复Adobe平台报错408、429的问题

## [4.10.25] - 2026-09-06

### Fixed

- 修复Adobe平台报错408的问题

## [4.10.24] - 2026-09-04

### Added

- Codex平台新增【gpt-6-astra】模型

## [4.10.23] - 2026-09-04

### Fixed

- 修复Adobe平台报错408的问题

## [4.10.22] - 2026-09-03

### Added

- Gemini官网逆向新增【gemini-3.8-flash】模型
- GrokCli平台新增【grok-build-0.1】、【grok-imagine-image-2.0】模型

## [4.10.21] - 2026-09-02

### Added

- Anti平台新增【gemini-3.8-flash】模型
- Claude Code平台新增【claude-fable-5-1】模型

## [4.10.20] - 2026-09-02

### Added

- Adobe平台个人配置请使用【ims_sid----PERSONAL】格式进行加号

## [4.10.19] - 2026-09-02

### Added

- 单Token代理支持配置多个代理地址进行调度（一行一个代理地址）

## [4.10.18] - 2026-09-01

### Fixed

- 精准标记Codex平台并发限速时间（并发限速报错的自定义规则需自行清空）

## [4.10.17] - 2026-09-01

### Changed

- 优化系统代理粘性策略、Codex平台报错429并发的问题

## [4.10.16] - 2026-08-28

### Fixed

- Flow平台新增【omni_1_1_flash】模型，支持360p、720p视频分辨率以及支持首尾帧视频生成，同时下架【omni_flash】模型

## [4.10.15] - 2026-08-28

### Fixed

- 修复Grok官网逆向平台系统提示词不生效的问题

## [4.10.14] - 2026-08-26

### Fixed

- 修复Grok平台报错【This page is out of date. Reload to continue】的问题

## [4.10.13] - 2026-08-25

### Fixed

- 修复ChatGPT平台画图报错上限没有标记限速的问题

## [4.10.12] - 2026-08-24

### Changed

- 优化使用日志中请求耗时颜色的展示逻辑

### Added

- 使用日志中新增请求代理的展示

## [4.10.11] - 2026-08-22

### Added

- Codex平台邀请好友中新增重置积分的使用

## [4.10.10] - 2026-08-20

### Added

- Codex平台新增邀请好友获取额度的功能，同时在额度详情里面展示可用额度，这些额度只有在周限后才会使用

## [4.10.9] - 2026-08-19

### Fixed

- 修复Adobe平台报错408的问题

## [4.10.8] - 2026-08-17

### Fixed

- 修复Codex平台缓存命中下降的问题

## [4.10.7] - 2026-08-17

### Added

- 优化Codex平台额度封控问题

## [4.10.6] - 2026-08-16

### Added

- Codex平台新增 `gpt-daybreak-blue-latest` 模型

## [4.10.5] - 2026-08-15

### Added

- Codex平台新增 `V1AlphaSearch` 端点（Codex内部联网搜索接口）

## [4.10.4] - 2026-08-14

### Added

- Codex平台 `gpt-5.6` 系列模型新增 `wm` 模型参数，使用该参数后会调用 `Work Mode` 模式

## [4.10.3] - 2026-08-14

### Added

- Anti平台新增【gemini-3.7-flash】模型

## [4.10.2] - 2026-08-06

### Added

- 优化Codex平台上游设备指纹检测异常的问题

## [4.10.1] - 2026-08-06

### Added

- Grok官网逆向新增【grok-heavy】和【grok-build】模型
- GrokCli平台新增【grok-4.6】模型

## [4.10.0] - 2026-08-06

### Fixed

- 修复Codex平台报错【System messages are not allowed】的问题

### Changed

- 优化后台批量更新Token的逻辑

### Added

- 后台支持添加Anti企业号，加号格式为【rt----projectId】

## [4.9.25] - 2026-08-03

### Fixed

- 修复Codex的【gpt-image-2】模型报错空指针问题
- 修复Codex平台报错【 Expected an ID that begins with 'xxx'】的问题

## [4.9.24] - 2026-08-03

### Added

- 后台Token管理页面支持Token权重设置，权重越高的Token被随机调度的概率越大

## [4.9.23] - 2026-08-02

### Changed

- 去除Codex内置提示词，优化部分封控问题

## [4.9.22] - 2026-08-02

### Fixed

- 优化Codex平台报错【Our servers are currently overloaded. Please try again later.】的问题

## [4.9.21] - 2026-07-31

### Changed

- 调整Codex平台【gpt-5.6-terra】、【gpt-5.6-luna】模型计费价格与官方价格对齐

## [4.9.20] - 2026-07-28

### Added

- 可以通过【x-tokens-custom-group】请求头指定调用分组
- 优化Adobe平台图片上传失败后的重试逻辑

## [4.9.19] - 2026-07-25

### Fixed

- 修复claude code平台号401没有标记异常的问题

## [4.9.18] - 2026-07-25

### Added

- Anthropi、Kiro、Windsurf平台适配【claude-opus-5】模型
- GeminiCli平台新增【gemini-3.5-flash】模型

## [4.9.17] - 2026-07-24

### Added

- Adobe平台适配Team母子号类型加号

## [4.9.16] - 2026-07-23

### Added

- Adobe平台适配Sora2、Seedance2两个视频模型

## [4.9.15] - 2026-07-22

### Added

- Gemini官网逆向新增【gemini-3.6-flash】、【gemini-3.5-flash-lite】模型，同时下架【gemini-3.5-thinking】模型
- 修复Anti平台部分情况下报错【Request contains an invalid argument】的问题

## [4.9.14] - 2026-07-22

### Added

- Anti平台新增【gemini-3.6-flash】模型

## [4.9.13] - 2026-07-22

### Added

- 后台Token管理页面支持批量设置优先级、分组和自定义代理的搜索

## [4.9.12] - 2026-07-21

### Added

- OpenAI平台支持AgentIdentity认证方式加号，加号格式为【agentRuntimeId----agentPrivateKey】

## [4.9.11] - 2026-07-20

### Added

- 后台设置支持自定义多个APIKEY
- 通过请求头【x-tokens-save-codex-encrypted-content: true】可以穿透Codex平台的思考签名

## [4.9.10] - 2026-07-20

### Added

- 适配Kiro平台新版本的思考参数
- Kiro平台新增国产模型以及GPT-5.6等模型
- 修复Kiro部分情况下首字较慢的问题

## [4.9.9] - 2026-07-17

### Added

- 后台首页新增按平台统计Token状态个数
- 后台新增去除cc平台内置系统提示词的配置，默认关闭
- 优化系统运维面板中RPM统计的准确性

## [4.9.8] - 2026-07-16

### Added

- Kiro平台适配官方的APIKEY加号

## [4.9.7] - 2026-07-15

### Fixed

- 优化大部分平台转发重试逻辑，在高并发重试下大幅度减少内存以及CPU占比
- 优化Grok Cli缓存命中的问题，同时Grok Cli也支持粘性对话

## [4.9.6] - 2026-07-14

### Added

- 优化copilot在cc客户端的使用
- 修复grokcli报错【Invalid or expired credentials】的问题

## [4.9.5] - 2026-07-13

### Added

- copilot平台适配最新的claude模型
- 自定义打码新增clientKey配置

## [4.9.4] - 2026-07-10

### Added

- 适配Codex平台【gpt-5.6】模型的缓存写入以及消耗计费

## [4.9.3] - 2026-07-10

### Added

- Codex平台新增【gpt-5.6】系列模型

## [4.9.2] - 2026-07-09

### Added

- 优化GrokCli在ClaudeCode和Codex终端的兼容性
- Grok官网逆向新增【grok-4.5】系列模型

## [4.9.1] - 2026-07-09

### Fixed

- 优化GrokCli在ClaudeCode和Codex终端的兼容性

## [4.9.0] - 2026-07-09

### Added

- 新增GrokCli平台，token提取和Grok官网逆向一样，具体支持的模型请查看文档

## [4.8.8] - 2026-07-08

### Fixed

- 修复Kiro官方改动导致很多空返的问题

## [4.8.7] - 2026-07-07

### Fixed

- 优化Kiro上下文自动压缩的问题

## [4.8.6] - 2026-07-06

### Added

- OpenAI平台适配【accessToken----accountId】格式加号，如果需要指定账号或空间ID，可以使用该方式进行指定

## [4.8.5] - 2026-07-06

### Added

- ClaudeApi平台适配官Key加号

## [4.8.4] - 2026-07-05

### Added

- OpenAI平台适配PAT（Personal AccessToken）类型Token加号方式

## [4.8.3] - 2026-07-05

### Added

- 修复ChatGPT平台画图报错流数据传输超时的问题
- 后台设置支持自定义配置流响应超时时间
- ChatGPT平台thinking模型适配extended、max思考模式
- 优化kiro IDP认证方式加号容易429的问题

## [4.8.2] - 2026-07-02

### Fixed

- 修复Flow平台报错【网络请求超时，请稍后重试】的问题

## [4.8.1] - 2026-07-01

### Added

- 修复Adobe平台额外扣费问题

## [4.8.0] - 2026-07-01

### Added

- 新增Adobe逆向平台

## [4.7.23] - 2026-07-01

### Added

- Anthropic平台新增【claude-sonnet-5】模型

## [4.7.22] - 2026-06-29

### Added

- 在后台添加OpenAI平台的rt时可以指定clientId

## [4.7.21] - 2026-06-29

### Fixed

- 修复ChatGPT平台画图模型部分情况下卡死在1770秒左右的问题（官方bug）
- 后台通知配置新增飞书渠道

## [4.7.20] - 2026-06-27

### Added

- Codex平台的【gpt-image-2】模型新增【responses】模型参数，使用该参数后会调用V1Responses端点生成图片，其模型限速和文本模型窗口限速一致
- 优化GeminiCli平台模型限速策略，根据官方策略，分为Flash、FlashLite、Pro三个等级的窗口进行单独限速

## [4.7.19] - 2026-06-26

### Fixed

- 根据官方的调整，Codex平台【gpt-image-2】画图模型独立限速，与文本模型的窗口限速分开

## [4.7.18] - 2026-06-23

### Fixed

- 优化ChatGPT官网逆向平台重试耗时过长的问题
- 后台设置S3储存新增区域的配置

## [4.7.17] - 2026-06-23

### Fixed

- 修复Kiro平台报错【The bearer token included in the request is invalid】的问题

## [4.7.16] - 2026-06-18

### Added

- 优化Anti平台模型限速策略，某个账号的任意Gemini任何模型被限速，该账号所有Gemini模型都不被调用（gemini-2.5-flash模型除外），Claude模型也以此类推

## [4.7.15] - 2026-06-18

### Added

- OpenAI的图片接口支持返回size、quality、background等参数
- Kiro平台支持External IdP认证方式加号
- 修复Codex平台Responses端点部分情况下会报错【assignment to entry in nil map】的问题

## [4.7.14] - 2026-06-18

### Fixed

- 修复Codex平台image2模型不参考图的问题

## [4.7.13] - 2026-06-18

### Fixed

- 修复Codex平台image2模型2K、4K分辨率问题，同时Codex画图接口支持n、quality、background等参数

## [4.7.12] - 2026-06-18

### Fixed

- 修复Kiro缓存在某些情况下会出现读写异常的情况

## [4.7.11] - 2026-06-17

### Fixed

- 优化Codex平台邀请Token校验，以免浪费邀请次数

## [4.7.10] - 2026-06-14

### Fixed

- 修复Codex平台Compact接口报错【无可用Token】的问题

## [4.7.9] - 2026-06-14

### Added

- 后台配置新增Codex平台画图模型的内容审核开关，需配置OpenAI的ApiKey才生效

## [4.7.8] - 2026-06-14

### Added

- Codex平台支持重置3次周限制额度

## [4.7.7] - 2026-06-14

### Added

- 优化Codex账号额度重置功能，现在可以储存重置积分，在合适的时候再使用积分

## [4.7.6] - 2026-06-13

### Added

- Codex在Tokens管理页面中新增重置额度按钮

## [4.7.5] - 2026-06-11

### Added

- Grok平台新增【grok-4.3-fast】、【grok-4.3-expert】模型
- Flow平台新增【omni_flash】模型的fl参数，支持生成首帧（不支持尾帧）
- 后台打码配置新增自定义打码地址配置，可以自行搭建外部打码服务
- 后台自定义规则新增一个延时重试规则

## [4.7.4] - 2026-06-11

### Fixed

- 修复后台系统指标中内存读取不准确的问题

## [4.7.3] - 2026-06-07

### Added

- Claude平台新增【claude-fable-5】、【claude-mythos-5】模型
- Windsurf平台新增【claude-fable-5】模型

## [4.7.2] - 2026-06-07

### Added

- 后台运维面板新增硬盘空间显示
- 修复Flow平台加号很快失效报错【interaction_required】的问题
- 后台自定义重试新增【DISABLE】、【RETRY】两种重试逻辑

### Fixed

- 优化系统内存占用
- 修复Gemini官网逆向报错【官网出现异常(200)】的问题

## [4.7.1] - 2026-06-07

### Fixed

- 修复Codex平台触发CF盾封控的问题

## [4.7.0] - 2026-06-07

### Added

- 新增Token消耗统计功能，可在Token管理页面以及首页中查看具体的数据

## [4.6.22] - 2026-06-06

### Fixed

- 修复Kiro报错【User is not authorized to make this call.】的问题

## [4.6.21] - 2026-06-06

### Fixed

- 后台管理段配置新增员工账号配置，员工账号只有加号权限
- 添加Token时支持指定调度的优先级

## [4.6.20] - 2026-06-05

### Fixed

- 优化Codex平台画图模型限速不重试的问题
- 通过请求头【x-tokens-disable-codex-image-generation: true】可以禁用Codex平台的画图能力

## [4.6.19] - 2026-06-02

### Fixed

- 修复Codex平台部分封控问题
- Codex平台下架【gpt-5.2】、【gpt-5.3-codex】模型，新增【codex-auto-review】模型

## [4.6.18] - 2026-06-02

### Fixed

- 修复Codex平台部分封控问题
- 修复Flow平台报错【PUBLIC_ERROR_MODEL_ACCESS_DENIED】的问题

## [4.6.17] - 2026-06-02

### Fixed

- 修复Codex平台部分封控问题

## [4.6.16] - 2026-05-31

### Fixed

- 修复ClaudeCode平台在第三方平台调用报错【Third-party apps now draw from your extra usage, not your plan limits】的问题

## [4.6.15] - 2026-05-29

### Fixed

- 修复Codex平台画图模型在生成过程中网络中断导致NewAPI返回【unexpected end of JSON input】的问题

## [4.6.14] - 2026-05-29

### Fixed

- 修复Codex画图模型违规没处理导致返回图片错误的问题

## [4.6.13] - 2026-05-29

### Fixed

- claude全系平台新增claude-opus-4-8模型
- windsurf平台新增claude-opus-4-8模型，并自动适配客户端传递的思考等级
- 修复flow平台omni_flash模型部分情况下出现【Internal error encountered.】的问题
- OpenAI所有平台的付费Token将在订阅过期后自动刷新订阅类型

## [4.6.12] - 2026-05-26

### Fixed

- 修复ChatGPT官网逆向平台报错【Unusual activity has been detected from your device】的问题

## [4.6.11] - 2026-05-26

### Fixed

- 修复ChatGPT官网逆向平台报错【Unusual activity has been detected from your device】的问题

## [4.6.10] - 2026-05-24

### Added

- 优化ClaudeCode平台对Claude Enterprise类型的账号的类型识别

## [4.6.9] - 2026-05-24

### Added

- 后台Tokens管理页面支持自定义分组配置

## [4.6.8] - 2026-05-23

### Added

- Flow平台的【omni_flash】模型支持上传视频文件

## [4.6.7] - 2026-05-23

### Fixed

- 修复Kiro平台MCP工具函数不规范导致报错【Improperly formed request.】的问题
- 优化Flow平台4K模型报错【connectionerror: FLOW_CONTROL_ERROR】的问题
- 修复Flow平台视频模型传递8s参数导致报错【Internal error encountered.】的问题

## [4.6.6] - 2026-05-20

### Fixed

- 修复Flow平台omni_flash模型超时问题
- 修复ChatGPT平台画图模型并发请求会出现超时的问题

## [4.6.5] - 2026-05-20

### Fixed

- 修复Flow平台omni_flash模型报错【Internal error encountered】的问题

## [4.6.4] - 2026-05-20

### Added

- Flow平台新增全新动态推理的【omni_flash】视频模型，支持生成10秒视频
- Anti平台新增gemini-3.5-flash模型，支持low和high两种思考登记
- Gemini官网逆向平台新增【gemini-3.5-flash】和【gemini-3.5-thinking】模型，原本的【gemini-3.1-fast】和【gemini-3.1-thinking】模型已下架，版本更新后请及时替换模型

## [4.6.3] - 2026-05-19

### Added

- 后台新增平台导出凭证功能，支持分平台、所有平台一键导出凭证
- 系统内部报错支持国际化输出，通过请求头【Accept-Language】进行识别，默认中文

### Fixed

- 修复Grok平台部分封控问题

## [4.6.2] - 2026-05-16

### Fixed

- 优化Claude AWS平台缓存命中问题

## [4.6.1] - 2026-05-16

### Added

- 优化Claude AWS缓存命中问题

## [4.6.0] - 2026-05-16

### Added

- 新增ClaudeAWS平台

## [4.5.11] - 2026-05-14

### Added

- Windsurf平台支持【email----password】的Token添加方式

## [4.5.10] - 2026-05-14

### Fixed

- 修复Kiro平台Token过期刷新频繁导致被标记异常的问题

## [4.5.9] - 2026-05-14

### Fixed

- 修复Codex平台在画图频繁报错【消息流出现异常】的问题

## [4.5.8] - 2026-05-13

### Fixed

- 修复Windsurf平台在调用函数报错【Unable to process request due to an MCP configuration issue】的问题

## [4.5.7] - 2026-05-11

### Added

- Kiro平台的V1Messages端点新增本地缓存Token计算

## [4.5.6] - 2026-05-11

### Added

- 优化Kiro平台在第三方平台中使用由于工具函数定义不标准导致报错【Improperly formed request.】的问题

## [4.5.5] - 2026-05-11

### Added

- Flow平台新增4s、6s的模型参数，veo_3_1模型支持生成4s、6s的视频
- 适配OpenAI平台的新版RT加号

### Fixed

- 修复Kiro平台无法读取文档类型文件的问题

## [4.5.4] - 2026-05-09

### Fixed

- 兼容Codex平台在第三方平台上使用Responses端点会报错【Item with id 'rs_xxx' not found. Items are not persisted when `store` is set to false】的问题

## [4.5.3] - 2026-05-06

### Fixed

- 修复Windsurf平台在ClaudeCode客户端中使用报错【Invalid tool parameters】的问题

## [4.5.2] - 2026-05-06

### Changed

- Windsurf平台对试用谱号进行类型区分，试用谱号统一变成pro类型
- Windsurf平台优化对过期的试用号进行类型的自动刷新

## [4.5.1] - 2026-05-05

### Fixed

- 修复ChatGPT平台官网逆向上传文件的顺序错乱问题
- Windsurf平台新增Auth1 Token的添加方式

## [4.5.0] - 2026-05-05

### Added

- 新增Windsurf客户端逆向平台

## [4.4.6] - 2026-05-04

### Fixed

- 修复ChatGPT平台画图如果带了图片就报错【未接收到上游响应内容】的问题

## [4.4.5] - 2026-05-03

### Added

- ChatGPT平台画图支持多图输出

## [4.4.4] - 2026-05-01

### Changed

- 优化了Codex平台的Token限速策略：现在对账号进行限速，而非按模型维度，只要账号下任一模型被限速，该账号将整体停止轮询
- 优化ChatGPT平台画图超时问题

## [4.4.3] - 2026-05-01

### Fixed

- 修复Anti平台近期频繁报错503、429的问题

## [4.4.2] - 2026-04-29

### Fixed

- 修复ChatGPT官网逆向画图频繁报错【task timeout】任务超时的问题

## [4.4.1] - 2026-04-29

### Changed

- Codex平台的图片接口返回的usage穿透官方返回的计算结果，不再由本地进行计算
- 图片编辑接口适配官方的images字段

## [4.4.0] - 2026-04-27

### Changed

- 优化以及完善Tokens后台安全性防护机制

## [4.3.27] - 2026-04-27

### Fixed

- 对Codex平台画图报错限速做限速标记以及重试处理

## [4.3.26] - 2026-04-25

### Fixed

- 优化ChatGPT官网逆向平台图片部分报错的重试逻辑
- Codex平台的V1Responses端点仅在【Codex Desktop App】上面使用才会触发画图（newapi需把请求头穿透打开），不然会影响输入不准确的问题

## [4.3.25] - 2026-04-25

### Fixed

- 修复Grok平台加Pro号类型判断错误的问题
- Codex平台对【{"detail":"Rate limit exceeded"}】报错默认限速1分钟

## [4.3.24] - 2026-04-24

### Fixed

- 修复Codex平台Compact接口在指定Token调度类型的情况下会报错422的问题

## [4.3.23] - 2026-04-24

### Added

- Codex平台新增【gpt-5.5】模型

## [4.3.22] - 2026-04-23

### Changed

- 优化Codex平台的【gpt-image-2】模型对话接口支持返回的提示词以及具体大小

## [4.3.21] - 2026-04-23

### Added

- Codex平台的画图接口适配output_format参数，用于指定图片的输出格式
- V1Images接口与官方保持一致，b64类型下只返回base64编码的图片数据，不再返回编码类型头

## [4.3.20] - 2026-04-23

### Fixed

- 修复Codex平台在V1Responses端点无法画图的问题

## [4.3.19] - 2026-04-22

### Fixed

- 优化ChatGPT官网逆向平台异常Token的标记重试以及报错服务内部异常等问题

## [4.3.18] - 2026-04-22

### Added

- Codex平台新增【gpt-image-2】模型
- 全平台的画图接口支持返回usage用量计算

## [4.3.17] - 2026-04-22

### Fixed

- 优化ChatGPT官网逆向image2模型的画图提示词，提高触发画图的概率

## [4.3.16] - 2026-04-21

### Fixed

- 修复ChatGPT官网逆向图片接口由于提示词如果与画图不相关或者违规会出现空返的情况

## [4.3.15] - 2026-04-21

### Added

- ChatGPT官网逆向已经内置网关，但不保证网关是否会出现降智行为

## [4.3.14] - 2026-04-21

### Fixed

- 修复ChatGPT官网逆向画图返回的JSON格式异常的问题

## [4.3.13] - 2026-04-21

### Added

- ChatGPT官网逆向平台适配【gpt-image-2】的图片返回，同时支持【V1Images】图片接口格式的返回

## [4.3.12] - 2026-04-21

### Added

- 修复Gemini官网逆向经常报错【internal(13)】的问题

## [4.3.11] - 2026-04-20

### Added

- 后台设置新增打码备用渠道【CaptchaRun】渠道

## [4.3.10] - 2026-04-19

### Added

- GeminiCli平台新增【search】模型参数，用于开启模型的联网搜索能力

### Changed

- Codex、Anti平台删除所有被官方下架的模型，具体剩余模型可以查看对应平台的文档模型列表

## [4.3.9] - 2026-04-19

### Added

- Grok平台新增【grok-4.3】模型

## [4.3.8] - 2026-04-18

### Fixed

- 修复Copilot平台Claude模型在cc客户端中如果切换思考等级就会报错的问题

## [4.3.7] - 2026-04-17

### Added

- 后台设置新增Copilot平台新增不扣额度模式，默认关闭（之前的版本默认打开的）
- 优化Copilot平台账号部分封控问题

## [4.3.6] - 2026-04-17

### Added

- 修复Copilot平台的【claude-opus-4.7】模型在ClaudeCode老版本中使用会报错的问题
- 修复Copilot平台报错签名不兼容的问题

## [4.3.5] - 2026-04-17

### Added

- Copilot、Kiro平台新增【claude-opus-4.7】模型

## [4.3.4] - 2026-04-16

### Added

- Claude官网逆向、ClaudeCode平台新增【claude-opus-4-7】模型

## [4.3.3] - 2026-04-16

### Fixed

- copilot平台新增gemini全系模型，只支持openai对话接口
- 兼容copilot在cc客户端中的使用体验
- copilot自动识别邮箱、多种订阅类型的准确识别

## [4.3.2] - 2026-04-15

### Fixed

- 修复Copilot平台部分兼容性问题
- 修复Copilot平台加pro类型的账号查询识别成free的类型问题

## [4.3.1] - 2026-04-15

### Fixed

- 修复Copilot平台部分兼容性问题

## [4.3.0] - 2026-04-15

### Added

- 新增Copilot逆向平台

## [4.2.3] - 2026-04-14

### Fixed

- 修复Codex平台报错【The encrypted content gAAA...MQ== could not be verified.】的问题

## [4.2.2] - 2026-04-12

### Fixed

- 修复Gemini官网逆向平台加号经常报错502的问题，加号方式已更新在文档【https://docs2.tokens-pool.top/others/extract-token.html#gemini-%E5%AE%98%E7%BD%91】
- 后台Tokens管理页面的邮箱支持忽略大小写的模糊搜索

## [4.2.1] - 2026-04-10

### Added

- 修复Anti、GeminiCli等谷歌平台中工具函数定义中如果存在$ref引用可能会导致程序崩溃的问题

## [4.2.0] - 2026-04-09

### Added

- 支持控制单个Token的并发请求频率，同时也支持批量修改限速规则

## [4.1.25] - 2026-04-08

### Fixed

- 修复ClaudeCode、Anti平台部分封控问题

## [4.1.24] - 2026-04-08

### Fixed

- 修复Anti平台的图片接口报错【未接收到上游响应内容】的问题

## [4.1.23] - 2026-04-07

### Fixed

- 修复Codex平台【V1Responses】端点流和非流方式请求最后的output为空的问题

## [4.1.22] - 2026-04-07

### Fixed

- 修复Codex平台【V1ChatCompletions】端点工具函数调用出现空返的情况

## [4.1.21] - 2026-04-07

### Fixed

- Flow平台新增对【PUBLIC_ERROR_UNUSUAL_ACTIVITY】、【PUBLIC_ERROR_UNUSUAL_ACTIVITY_TOO_MUCH_TRAFFIC】报错进行重试处理

## [4.1.20] - 2026-04-04

### Changed

- 更新Anti默认的客户端版本为【1.21.9】

### Fixed

- 修复Anti平台部分模型报错【This version of Antigravity is no longer supported. Please upgrade to receive the latest features.】的问题

## [4.1.19] - 2026-04-02

### Fixed

- 修复Codex平台team号额度查询不准确的问题

## [4.1.18] - 2026-04-02

### Fixed

- Flow平台的Veo3.1模型新增lite版本的模型参数，此模式下只需5积分即可调用veo3.1模型
- Claude官网逆向在Token展开后可查询剩余用量额度

## [4.1.17] - 2026-04-01

### Fixed

- 后台配置新增检验ClaudeCode终端流量的请求，开启后ClaudeCode平台只能V1Messages端点请求
- 优化ClaudeCode平台部分封控逻辑的处理
- Codex平台展开Token支持用量额度查询

## [4.1.16] - 2026-03-31

### Fixed

- Anti平台在模型额度到达限制后自动开启【AI Credit】积分模式继续进行请求

## [4.1.15] - 2026-03-30

### Fixed

- 优化Flow平台打码封控问题，提高打码的成功率

## [4.1.14] - 2026-03-30

### Fixed

- 修复ClaudeCode平台单号并发报错【Rate limited】没有自动标记限速重试的问题
- 修复Codex平台的team号报错【invalid_workspace_selected】没有自动标记异常重试的问题

## [4.1.13] - 2026-03-29

### Fixed

- 修复GeminiCli平台429的某些封控问题

## [4.1.12] - 2026-03-28

### Fixed

- 再次优化Flow平台打码封控问题，提高打码的成功率

## [4.1.11] - 2026-03-28

### Fixed

- 优化Flow平台打码封控问题

### Added

- GeminiCli平台加号自动识别具体的Token类型

## [4.1.10] - 2026-03-26

### Added

- 系统运维中新增上下行带宽的监控

### Fixed

- 修复Codex平台报错走自定义异常和限速规则后不清空粘性会话导致用户一直卡在一个号上面的问题
- 修复Codex平台OpenAI对话补全接口的PromptTokens中未包含缓存Tokens的问题
- 优化系统内存在部分情况下过大的问题

## [4.1.9] - 2026-03-24

### Added

- OpenAI平台适配开头为【oaistb】的RefreshToken加号

## [4.1.8] - 2026-03-24

### Fixed

- 修复由于Grok官网画图逻辑调整导致无法正常出图的问题

## [4.1.7] - 2026-03-24

### Fixed

- 兼容CC平台客户端新版本【metadata.user_id】字段结构的调整

## [4.1.6] - 2026-03-24

### Fixed

- 修复Sora2模型部分情况下封控问题

## [4.1.5] - 2026-03-23

### Fixed

- 修复Sora2模型封控问题

## [4.1.4] - 2026-03-20

### Fixed

- Anti平台去除内置的提示词，并且官方再次开放原生非流请求

## [4.1.3] - 2026-03-20

### Fixed

- 修复Grok平台官方接口变动导致429报错Token没有标记限速状态的问题

## [4.1.2] - 2026-03-19

### Fixed

- 修复V1Messages端点在ClaudeCode客户端报错【Invalid tool parameters】的问题
- 修复程序流处理用到的一个库出现内存泄露的问题

### Added

- Anti模型加入thinking模型参数，claude的所有模型都可以选择加或不加thinking参数，具体可以看文档

## [4.1.1] - 2026-03-19

### Fixed

- 修复Codex平台V1Responses端点流式请求会出现中断的问题（其实是内容违规被官方截停了，程序没有穿透报错导致的）

## [4.1.0] - 2026-03-18

### Added

- 侧边栏新增【对话广场】模块，同时号池/单Token测试的弹窗也将在对话广场内进行

## [4.0.33] - 2026-03-18

### Added

- Codex平台新增【gpt-5.4-mini】模型

## [4.0.32] - 2026-03-17

### Added

- ClaudeCode平台支持以AccessToken（sk-ant-oat开头）、RefreshToken（sk-ant-ort开头）的Token进行加号

### Changed

- 优化ClaudeCode平台封控策略（参照开源的Sub2API）
- ClaudeCode平台额度查询接口改为客户端接口，不走网页接口查询

## [4.0.31] - 2026-03-17

### Fixed

- 修复Codex、Anti、GeminiCli平台在ClaudeCode终端中联网搜索能力不生效的问题

### Added

- 插件管理中新增ClaudeCode平台的插件加号的功能

## [4.0.30] - 2026-03-13

### Fixed

- 优化ClaudeCode平台部分封控策略

### Added

- 后台新增自定义异常和限速规则的专项配置，可以针对不同平台自定义异常和限速规则
- 新增Vertex渠道，插件加号支持自动绑定计费账号、自动创建gcp的JSON凭证并加入号池中，目前该渠道不对外开放使用先

## [4.0.29] - 2026-03-12

### Fixed

- 修复Gemini官网逆向平台Ultra获取的原图分辨率不是2K的问题

### Added

- Flow平台图片模型的Gemini原生接口兼容Gemini原生API的图片大小、比例参数的指定

## [4.0.28] - 2026-03-11

### Fixed

- 修复Codex平台Repsonses端点超长上下文非流请求出现空返没有报错500的问题
- 修复Anti、GeminiCli平台的Gemini原生API格式返回流中模型名称与重定向模型不一致的问题

## [4.0.27] - 2026-03-09

### Added

- Flow平台新增【extend】模型参数，用于视频延长，仅在remix模式下使用改参数
- Sora2模型内置去除所有token类型的水印（网页或App的Token都内置去除水印）

### Changed

- 优化以往版本Token优先级调度策略不生效的问题

## [4.0.26] - 2026-03-07

### Fixed

- CC平台新增对【Invalid authentication】报错的异常标记并重试

## [4.0.25] - 2026-03-06

### Fixed

- 修复Flow平台画图模型的【4/3】和【3/4】模型参数不生效的问题

## [4.0.24] - 2026-03-05

### Added

- Codex平台新增【gpt-5.4】模型

## [4.0.23] - 2026-03-05

### Fixed

- 修复Sora2模型部分封控问题

## [4.0.22] - 2026-03-05

### Fixed

- 再次优化Gemini官网逆向卡顿封控的问题

## [4.0.21] - 2026-03-04

### Fixed

- 修复Gemini官网逆向卡顿封控的问题

## [4.0.20] - 2026-03-04

### Changed

- 优化Codex插件加号的授权登录流程
- 由于Codex官方不再强校验客户端预设，所以移除Codex平台的默认终端的预设，大幅度减少提示的Token数量
- Codex平台支持clientId为【app_EMoamEEZ73f0CkXaXp7hrann】的rt进行加号
- YesCaptcha平台请求地址更换为国内镜像地址

## [4.0.19] - 2026-03-03

### Added

- CC平台新增对【Invalid authentication credentials】报错的异常标记并重试

## [4.0.18] - 2026-03-02

### Fixed

- 修复Flow平台图片模型部分情况上传图片还是报错500内部异常的问题
- 适配Flow官网全新接口的更新和适配
- 优化后台Tokens管理页面的查询慢的问题
- 修复Sora插件部分账号输入账号密码或填写完邮箱验证码不跳转回Tokens的问题

## [4.0.17] - 2026-03-01

### Added

- 后台的代理配置中新增后台代理配置项，填写并开启后，后台加号、测试通通都在此代理，默认走内置代理
- 新增Codex平台的通过插件获取Token功能

### Fixed

- 修复Flow平台图片模型上传图片后报错500内部异常的问题

## [4.0.16] - 2026-03-01

### Fixed

- 修复Flow打码频繁失败的问题

### Changed

- 程序内置的广告加入【今日不再提示】功能

## [4.0.15] - 2026-03-01

### Fixed

- 修复由于官网变动，获取账号信息失败导致CC平台加号异常的问题

## [4.0.14] - 2026-02-28

### Added

- Flow平台新增【nano_banana_2】模型
- Flow平台新增【square】、【4/3】、【3/4】模型参数，用于指定图片比例

## [4.0.13] - 2026-02-27

### Fixed

- 修复Gemini官网逆向【gemini-3.1-fast-imagen】画图模型报错参数问题
- 修复GeminiCli平台报错返回具体限速时间而程序按照没有按照具体时间限速的问题

## [4.0.12] - 2026-02-26

### Fixed

- 新增Flow平台打码平台YesCaptcha多种备用资源（M1、M1S7、M1S9）,避免YesCaptcha服务资源不足导致打码失败的问题
- 修复Anti平台报错503返回具体限速时间却没有标记的问题

## [4.0.11] - 2026-02-26

### Fixed

- 修复程序内存泄露导致内存过大的问题

## [4.0.10] - 2026-02-25

### Fixed

- 修复官网调整导致ClaudeCode平台加号一直卡着的问题

## [4.0.9] - 2026-02-25

### Added

- Kiro平台的Claude模型新增【thinking】思考模式的模型参数
- 后台使用日志中新增对【缓存创建】以及【缓存读取】的记录

### Fixed

- 修复Curosr平台异常不重试的问题
- 修复系统运维中协程数量统计不准确的问题
- 优化Codex在ClaudeCode终端中缓存读取问题

## [4.0.8] - 2026-02-22

### Added

- 插件管理中新增Kiro平台IDC认证获取Token功能

## [4.0.7] - 2026-02-20

### Added

- Gemini官网逆向平台新增gemini-3.1系列模型

## [4.0.6] - 2026-02-20

### Added

- GeminiBusiness平台新增【gemini-3.1-pro-preview】模型
- Anti平台新增【gemini-3.1-pro-low】和【gemini-3.1-pro-high】模型

## [4.0.5] - 2026-02-19

### Fixed

- cc平台过滤【context-1m-2025-08-07】bet请求头避免触发429导致一直在无效的重试
- 修复grok-420-agents模型不会触发Agent功能的问题
- 修复Anti原生接口空返回不报错的问题

## [4.0.4] - 2026-02-18

### Added

- kiro和anti平台支持claude-sonnet-4.6模型

## [4.0.3] - 2026-02-18

### Added

- claude官逆和cc平台新增claude-sonnet-4-6模型
- 后台新增kiro账户的额度查询

## Fixed

- 修复插件添加sora rt不跳转回tokens的问题

## [4.0.2] - 2026-02-17

### Added

- grok平台的【grok-4-1-thinking-1129】模型已被官网下架，模型报错404
- grok平台新增【grok-420】系列模型

## [4.0.1] - 2026-02-13

### Fixed

- 修复【4.0.0】版本cc平台流式请求会空返的问题

## [4.0.0] - 2026-02-13

### Added

- Codex平台新增【/v1/responses/compact】接口，ClaudeApi平台新增【/v1/messages/count_tokens】接口
- 后台点击版本号即可对程序的版本进行更新或回退，无需在服务器上面执行命令（仅限4.0.0之后的版本）
- 优化后台的实时日志的前端展示以及日志搜索查询等能力
- 后台新增系统运维面板，记录服务器容器的CPU、内存、数据库连接池等状态
- 新增全平台对【Anthropic Messages API】和【Gemini API】协议的接口格式支持

## [3.2.21] - 2026-02-13

### Added

- Codex平台新增【gpt-5.3-codex-spark】模型

## [3.2.20] - 2026-02-12

### Fixed

- 修复CC平台官方返回的限速时间有部号会直接返回周限而不是5小时限的时间，导致限速时间不准确的问题

## [3.2.19] - 2026-02-10

### Fixed

- 修复Anti平台画图模型报错【消息流出现异常】的问题
- 修复cc平台在vscode的cc插件中缓存不断创建的问题

## Added

- Codex平台新增自定义异常和限速功能

## [3.2.18] - 2026-02-08

### Added

- Anti平台新增【claude-opus-4-6-thinking】模型

## Fixed

- 修复flow平台在任务管理中无法查看任务对应的TokenId问题

## [3.2.17] - 2026-02-07

### Fixed

- 修复Sora封控出现403的问题

## [3.2.16] - 2026-02-06

### Added

- 修复Claude官网逆向平台创建会话失败没有重试的问题
- GeminiCli平台新增vertex系列模型

## [3.2.15] - 2026-02-06

### Added

- Codex平台新增【gpt-5.3-codex】模型
- Kiro平台新增【claude-opus-4.6】模型

## [3.2.14] - 2026-02-06

### Added

- ClaudeApi和Claude官网逆向平台新增【claude-opus-4-6】模型

## [3.2.13] - 2026-02-05

### Fixed

- 优化Claude官网逆向Agent回复的文件内容返回

## Added

- Claude官网逆向需要二验的Token系统自动标记异常并进行重试
- Flow平台打码失败后不再返回YesCaptcha平台的报错，具体打码失败原因将会在实时日志中记录或在后台测试也可以查看

### Fixed

- 修复Codex谱号限速会被标记异常的问题
- 修复Sora异步任务在程序重启后恢复任务的过程中报错空指针的问题

## [3.2.12] - 2026-02-04

### Added

- GeminiCli平台自动标记需要设备验证的token为异常状态，同时在此类异常的Token的操作栏中新增验证Token的便捷操作，验证绑定成功之后回到tokens后台测试，状态即可变回正常
- GeminiCli平台的token支持在展开中显示模型用量信息

### Fixed

- 修复Codex谱号限速会被标记异常的问题
- 修复Sora异步任务在程序重启后恢复任务的过程中报错空指针的问题

## [3.2.11] - 2026-02-03

### Added

- Anti平台自动标记需要设备验证的token为异常状态，同时在此类异常的Token的操作栏中新增验证Token的便捷操作，验证绑定成功之后回到tokens后台测试，状态即可变回正常

## [3.2.10] - 2026-02-01

### Added

- Cursor、Kiro平台的OpenAI对话补全接口支持function_call工具函数调用

## [3.2.9] - 2026-02-01

### Added

- Gemini官逆平台的token支持在展开中显示Thinking、Pro模型的用量信息
- Flow平台的token支持在展开中显示剩余积分信息

## [3.2.8] - 2026-02-01

### Added

- Sora平台的token支持在展开中显示Sora2用量剩余信息

## [3.2.7] - 2026-01-31

### Added

- cursor平台的token支持在展开中点击查询按钮查询可用模型

## [3.2.6] - 2026-01-31

### Fixed

- 修复Flow平台veo_3_1模型的relaxed模式生成报错问题

## [3.2.5] - 2026-01-30

### Fixed

- 修复Cursor平台的claude模型第二轮对话出现报错的问题

## [3.2.4] - 2026-01-30

### Added

- 后台配置新增Anti平台版本号的自定义配置

### Fixed

- 修复Anti报错版本太低的问题

## [3.2.3] - 2026-01-30

### Fixed

- 修复Flow平台nano_banana_pro模型2K、4K模型参数生成报错的问题

## [3.2.2] - 2026-01-28

### Fixed

- 修复Flow官网验证码字段调整导致任务失败的问题

## [3.2.1] - 2026-01-28

### Fixed

- 优化Sora2模型报错【sentinel_block】问题

## [3.2.0] - 2026-01-26

### Added

- 系统重启后，后台运行的任务现在支持继续运行
- Sora任务在后台支持设置超时时间，默认为半小时

### Fixed

- 优化Sora2模型负载问题

## [3.1.49] - 2026-01-26

### Fixed

- 优化Sora2模型负载问题

## [3.1.48] - 2026-01-26

### Fixed

- 优化Sora CF封控问题

## [3.1.47] - 2026-01-26

### Fixed

- 优化Sora2模型报错【Unable to process request】问题

## [3.1.46] - 2026-01-25

### Fixed

- 修复Sora画图模型报错问题

## [3.1.45] - 2026-01-25

### Added

- 插件中Sora支持添加安卓Sora RrefreshToken、苹果Sora RrefreshToken以及Sora网页RefreshCookie

### Fixed

- 修复上游返回状态码500，但是程序返回网络请求失败的问题
- 优化Sora2模型负载问题

## [3.1.44] - 2026-01-23

### Fixed

- 优化Sora2模型负载问题

## [3.1.43] - 2026-01-23

### Fixed

- 修复Flow官网调整导致任务打码失败的问题

## [3.1.42] - 2026-01-23

### Fixed

- 修复Sora2模型水印问题（需后台平台配置中打开只轮训客户端Token）

## [3.1.41] - 2026-01-23

### Fixed

- 修复Sora2模型任务卡在90%的问题（目前无水印方案失效，还在寻找替代方案）

## [3.1.40] - 2026-01-22

### Fixed

- 修复Sora官网CF封控问题

## [3.1.39] - 2026-01-22

### Fixed

- 修复Sora2模型封控问题

## [3.1.38] - 2026-01-21

### Fixed

- 修复Sora2模型封控问题

## [3.1.37] - 2026-01-21

### Fixed

- 修复Sora2模型封控问题

## [3.1.36] - 2026-01-21

### Fixed

- 修复Sora2模型封控问题

## [3.1.35] - 2026-01-20

### Fixed

- 修复Sora2模型封控问题

## Added

- 后台设置新增任务保留时间配置，配置之后将在每小时定时清空过期任务

## [3.1.34] - 2026-01-20

### Fixed

- 修复Sora2模型封控问题

## [3.1.33] - 2026-01-20

### Fixed

- 修复Sora2模型封控问题

## [3.1.32] - 2026-01-20

### Fixed

- 修复Sora2模型封控问题

## [3.1.31] - 2026-01-20

### Fixed

- 修复Sora2模型封控问题

## [3.1.30] - 2026-01-19

### Fixed

- 实验性修复ClaudeCode平台封控问题

## [3.1.29] - 2026-01-18

### Added

- Kiro平台新增IDC认证方式的token添加，格式为：【refreshToken----clientId----clientSecret】

### Fixed

- 实验性修复Kiro封控问题

## [3.1.28] - 2026-01-17

### Added

- Codex平台的openai对话补全接口支持工具函数调用
- Codex平台的Responses接口删除tempature温度参数，防止请求发生报错

## [3.1.27] - 2026-01-16

### Fixed

- 修复Anti平台原生非流请求报错429的问题

## [3.1.26] - 2026-01-16

### Added

- ClaudeApi和anti平台的token支持在展开Token详情的时候查看具体用量信息

### Fixed

- 修复Anti平台的Image模型无法正常进行画图的问题

## [3.1.25] - 2026-01-16

### Fixed

- 修复Anti平台报错429的问题

## [3.1.24] - 2026-01-15

### Fixed

- 修复Sora平台部分情况下会出现【服务不可用，请稍后重试】的报错问题

## [3.1.23] - 2026-01-15

### Fixed

- 修复系统在高并发请求下保存系统配置会有概率出现配置丢失的问题

### Changed

- 优化Flow平台官网更新的一系列的调整，1080p、4K模型参数横竖屏都支持

## [3.1.22] - 2026-01-14

### Added

- Flow平台veo_3_1模型新增4K参数

### Fixed

- 修复Flow平台veo_3_1模型的hd参数报错400的问题

## [3.1.21] - 2026-01-14

### Added

- 后台配置新增Sora2模型指定轮训特定邮箱域名的配置

## [3.1.20] - 2026-01-14

### Changed

- 后台Sora2模型的特殊代理支持配置多个代理轮训

## [3.1.19] - 2026-01-14

### Added

- 后台新增Sora2模型的特殊代理配置，此代理只用于Sora2模型视频任务的提交

## [3.1.18] - 2026-01-13

### Fixed

- 修复sora2模型封控问题

## [3.1.17] - 2026-01-13

### Fixed

- 修复sora2模型封控问题

## [3.1.16] - 2026-01-13

### Fixed

- 修复CC无法正常加号问题

## [3.1.15] - 2026-01-12

### Added

- 后台新增更新日志模块，可以在后台查看历史更新记录
- 后台新增更新检测，如果检测到有更新，在版本号的旁边会有更新图标显示
- 新增GeminiCli平台的自定义异常和限速规则配置

## [3.1.14] - 2026-01-11

### Added

- 后台插件支持通过插件添加 Sora 客户端专属 token，可通过此插件直接提取 pro、plus 等类型的 Sora 客户端专属 rt（需安装最新插件）

## [3.1.13] - 2026-01-11

### Changed

- 优化提升 GeminiCLI 加号开启 gemini-3-pro 预览模型的成功率
- GeminiCLI 现在也可通过 rt 的方式加号直接开启预览模型（之前只支持插件加号的方式）

## [3.1.12] - 2026-01-10

### Fixed

- 修复 Sora2 模型使用故事板参数报错【Hmmm something didn't look right with your request】

## [3.1.11] - 2026-01-10

### Fixed

- 修复 CC 平台 token 异常【{"error": "invalid_grant", "error_description": "Refresh token not found or invalid"}】

## [3.1.10] - 2026-01-10

### Fixed

- 修复 Sora 平台客户端 token 封控的问题

## [3.1.9] - 2026-01-09

### Changed

- 优化使用内置代理而非服务器 IP 去访问接码平台获取接码状态的接口
- 优化调整部分接码逻辑

## [3.1.8] - 2026-01-09

### Added

- 后台新增 HeroSms 平台的接码服务配置，用于 Sora 平台绑定手机号码
- 支持加号时自动检测并异步执行绑定操作
- 支持请求 Sora2 模型报错时自动异步执行绑定操作并重试
- 接码超时（2分钟）自动请求退款接口

## [3.1.7] - 2026-01-09

### Fixed

- 修复 Anti 报错 403 的问题

## [3.1.6] - 2026-01-08

### Added

- 后台配置新增是否只轮训验证过手机号码的 token 开关

### Changed

- Sora 报错手机号码验证的 token 不再进行异常标记
- 优化 Sora 加号的速度

## [3.1.5] - 2026-01-08

### Fixed

- 修复 Anti 平台的原生流式请求在 GeminiCLI 客户端中部分情况下报错 429 的问题

## [3.1.4] - 2026-01-08

### Fixed

- 修复 Anti 报错 429 封控问题（目前只有 Gemini 原生接口的非流依旧 429，其他接口均正常）

## [3.1.3] - 2026-01-08

### Fixed

- 修复 Sora 客户端 token 请求报错 Please update your app version and try again

## [3.1.2] - 2026-01-08

### Fixed

- 修复 Flow 平台画图没有返回具体图片的问题（官方格式变动）

## [3.1.1] - 2026-01-07

### Changed

- 自动禁用 Sora2 需要手机验证码的 token，并进行重试

## [3.1.0] - 2026-01-06

### Added

- 新增 Claude 模型逆向渠道 - Kiro 平台（定价 500/月）
- Gemini Business 平台新增 claude-sonnet-4-5 模型

## [3.0.8] - 2026-01-05

### Added

- 日志新增请求端点类型的记录
- 日志配置新增日志存活时间，定时任务自动清理过期日志

## [3.0.5] - 2026-01-03

### Added

- Flow 平台新增 hd、gif 模型参数，用于指定 veo3.1 模型视频分辨率的输出

## [3.0.4] - 2026-01-02

### Fixed

- 修复 v3 版本 CC 粘性对话遇到 429 没有换号重试的问题

### Added

- Sora 平台新增 Sora2 模型是否只轮训 Sora 移动端专属 Token 开关

## [3.0.3] - 2026-01-01

### Fixed

- 修复 GeminiCLI 平台刷新过期 token 不生效导致轮训永远出现 401 的问题

## [3.0.2] - 2025-12-29

### Changed

- 增加 TLS 请求握手的超时时间，避免高并发时因握手超时导致请求失败

## [3.0.1] - 2025-12-29

### Added

- 首页面板显示许可证容器 ID 的绑定信息

### Changed

- Codex 平台对流中 Policy Violation 报错进行 token 禁用以及重试

## [3.0.0] - 2025-12-28

### Changed

- 重构号池底层轮训策略，优化程序内存和 CPU 占用
- 各个平台的对话格式，如果有图片返回，将计算图片补全 token
