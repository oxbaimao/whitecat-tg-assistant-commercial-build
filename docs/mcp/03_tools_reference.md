# 📚 MCP 工具参考（共 74 项）

> 本页由软件里的工具定义自动生成（tools/docs/gen_mcp_reference.py），数量与名称与随安装包发布的软件一致。5.0.0 为 45 项；6.0.5 为 65 项；7.0.3 新增账号授权收银台 `tg_license_billing` 与自有机器人验收 `tg_bot_qa_session`，共 74 项（新增均标 🆕）。
> 每个工具的完整参数以 Agent 里看到的工具说明为准。带「预览」的工具默认 `dry_run=true` 只预览，**不会真正发送 / 加群 / 退群 / 创建群**，确认后需显式传 `dry_run=false`。
> 软件默认以「只读」安全模式启动 MCP：预览 / 查看 / 扫描 / 评估类操作可用，会发消息、加群、改账号的动作需要开启写入权限。

## 账号与网络（13 项）

| 工具 | 说明 |
|---|---|
| `tg_list_accounts` | 列出托管账号及状态。列出当前所有托管的 Telegram 账号、完整手机号、昵称、用户名、连接状态、代理配置与所属分组（账号分组在软件「账号管理」里建，一个账号可属于多个分组）。可用 group 只看某个分组的账号，再把手机号传给其它工具的 phones 参数；返回里的 groups 是各分组的账号数。分组只能在软件界面里编辑，MCP 只读。 |
| `tg_manage_accounts` 🆕 | 账号的载入、登录与检查。 |
| `tg_account_health` | 账号风控阶段与今日剩余配额。查看账号风控阶段与今日剩余配额：号龄分级（隔离 / 养号一二三阶段 / 正常使用）、阶段原因、24 小时内私信/群发言/拉人/进群的已用与上限、最近一次体检结果（出口国家与漂移、专属代理、资料完整度、SpamBot 状态）。超出配额的发送会被软件拒绝，请据此安排任务；解除限制只能由用户在软件界面中操作。 |
| `tg_check_account_status_full` | 核实账号限制状态。检测账号的限制状态（名副其实）：先用 Telegram 自己的冻结信号判断是否被冻结，再向官方 @SpamBot 发 /start 读取本次的新回复（不会读到旧回复），结构化解析 正常无限制 / 临时受限（含 UTC 解封时间）/ 双向受限 / 永久封禁 / 冻结 / 需人工验证，并返回完整回复全文与可用申诉按钮。SpamBot 没回复、被限流、回复看不懂时 status=未核实、verified=false——不当成正常，也不会改动账号原有状态；确认正常会自动解除过时的「受限」标记。 |
| `tg_prune_restricted_accounts` | 清理已核实的失效 / 受限账号。清理失效 / 受限账号并把会话文件隔离归档。只清理「已核实」的：没连上 / 连接失败 / 检查出错的账号不会被清理；双向受限、冻结等软状态必须当场重新检测确认（重新检测为正常则解除标记、不清理）；封禁 / Session失效这类 Telegram 硬错误才凭记录处理。默认移到隔离目录 session_quarantine，quarantine=false 才会直接删除（不可恢复）。prune_types 决定清理哪些类型。 |
| `tg_account_warmup` | 智能养号：模拟阅读。养号：让指定账号在 channels 里模拟真人阅读（分批翻帖、停留、标记已读，会真实计入浏览量），持续 duration_minutes 分钟，后台运行，用 tg_smart_broadcast 的 status 查看、tg_stop_task(task_id=job_id) 停止。必须提供 channels；要先让账号入群请用 tg_join_and_verify。 |
| `tg_update_account_profile` | 修改单个账号资料。修改指定 Telegram 账号的个人资料（昵称、姓氏、Bio 个人简介、公开用户名、个人主页展示频道、静态 / 动态头像）。 |
| `tg_batch_update_account_profile` 🆕 | 改昵称，模板{中文名3}{英文名}{数字4}。批量修改多个 Telegram 账号的昵称：一次调用给 phones 里的每个账号改名。 |
| `tg_export_workspace_file` 🆕 | 导出应用文件到本机目录。把本软件里的应用文件安全地复制 / 打包到桌面或本机指定目录，用于账号迁移、备份或交付：.session 账号文件（按 phones 精准定位，连带同名 .json）、导出的 CSV / XLSX / TXT、备份包、采集归档、日志，或数据目录里的普通文件。默认 dry_run=true 只预览（源文件清单、总大小、最终目标路径），不写任何文件；把清单和目标目录告诉用户并得到明确同意，再传 dry_run=false 才真实写入。同名文件绝不覆盖（自动加 _1 / _2）；写完 fsync 并回读核对大小。 |
| `tg_convert_session` | 会话格式查看与转换。会话格式转换工具：查看会话结构摘要（只给密钥指纹，不泄露密钥），并在 Telethon .session / Pyrogram .session / 字符串 / Telegram Desktop tdata 之间互转（全部离线）。支持万级固定 Worker 池异步批量转换（batch_convert / batch_status / batch_stop）、损坏 SQLite session 自动备份修复与结果 ZIP 打包。 |
| `tg_manage_proxies` | 代理查询、导入、测速与绑定。代理池综合管理：查询当前配置的代理列表、批量导入新代理、快速测试代理连通性与网络延迟、为账号执行一号一IP的智能规划与绑定落盘、解除绑定释放名额（unbind），以及确认「代理变更待确认」账号的新代理线路并重连（confirm_drift）。unbind 与 confirm_drift 默认 dry_run=true 只预览；真实执行需先向用户展示清单并确认后传 dry_run=false。 |
| `tg_takeover_account` 🆕 | 买来的 session / tdata 与卖家共享同一把授权密钥（卖家手里有副本，踢设备杀不掉）。本工具把卖家密钥当一次性「接码桥」：连接卖家会话 → 对同一手机号发起软件自有登录并在卖家会话里取验证码 → 新会话验明是同一个账号（T4 硬门，通过之前绝不对卖家会话做任何终止 / 注销）→ 清掉其他会话（新会话建立之前先由卖家会话清场，用户要保留的会话除外；最后卖家会话 logOut 自毁）并回读设备列表（除保留名单外必须只剩新会话）→ 旧密钥进隔离区、沙盒自检后清除 → 给新会话设置两步验证并转正进账号库。 |
| `tg_benefits` 🆕 | 福利中心：领取合作福利。软件「福利中心」的同源工具。 |

## 发信与触达（13 项）

| 工具 | 说明 |
|---|---|
| `tg_send_message` | 向指定 Telegram 用户、群组或频道发送真实消息（支持文本、图片、表情、Markdown/HTML 格式，支持指定发信账号）。默认发送后回读核实消息确实存在（verified=true / false；false 表示接口没报错但回读没找到，可能被机器人 / 群规则立即删除）；失败时给出人话原因（限流、被限制、对方开启付费消息等）。 |
| `tg_batch_send_messages` | 批量群发消息到目标清单。批量向目标列表（私聊用户或群组清单）发送推广或营销消息，支持多账号轮询发信与间隔限速控制；按错误分类处理限流 / 失效账号（全部冷却则剩余目标标「未执行」并停止）。同步调用，目标多时请改用 tg_unified_send。 |
| `tg_unified_send` 🆕 | 统一群发 / 私信群发。与软件「统一群发 / 私信群发」同一个引擎：多账号发到群 / 频道 / 用户，支持圆形视频（video_note_path）、相册（image_paths）；私信用户时可带「对方的动态」（story_view / story_like / story_reply）和「触达顺序」（预设名或 contact_sequence_steps 自定义）；另有频道评论、投票 / 清单、语音条、转发、定时撤回、多线程、失败重试、循环轮次、限流冷却开关与休息间隔。 |
| `tg_force_invite` | 批量强拉入群 / 频道。批量把目标用户拉进指定的群组 / 频道（与软件里「强拉加群」同一个引擎）：先核实每个账号确实在群里且有拉人权限（若账号尚未进群，可传 auto_join_group=true 自动先进群并尝试过验证）；拉入后回读对方是否真在群里（Telegram 对隐私受限的人不报错而是悄悄不拉，不会再被算成功）；每个账号独立间隔 / 冷却 / 人数上限；隐私受限的人可选改发私信邀请链接（只算「已发邀请」）。后台运行，返回 job_id，用 tg_get_task_status / tg_smart_broadcast 的 status 查看，tg_stop_task 停止。 |
| `tg_repin_messages` | 对已发私信批量二次置顶。对已经发出的私信做「批量二次置顶」：取消旧置顶后带通知地重新置顶我方最后一条消息，唤起对方注意，不重发新消息。action：preview=只统计将处理哪些账号和对象（默认）；start=创建计划（默认 dry_run=true 只预览，真实执行前请把预览结果和风险告诉用户并等确认）；list=查看计划进度与结果；stop=停止；delete=删除计划；retry_failed=只对已结束计划里失败的对象重新执行（默认 dry_run=true 只返回数量；已置顶、对方已回复、已注销等不动；对方会收到提示，执行前请告诉用户并等确认）。 |
| `tg_configure_auto_reply` | 配置私信自动回复规则（支持固定话术应答、AI 智能客服应答、三段式“钩子”破冰私信漏斗、打字延迟与回复概率设定）。 |
| `tg_start_auto_reply` | 启动私信自动回复与智能客服接待服务。传 phones 只在这些账号上监听；不传则绑定全部在线账号（自动跳过冻结 / 封禁 / Session 失效的号；双向受限的号会绑定——它能回复对方先发来的私信），返回里列出实际绑定的账号，以及 readiness：每个账号能否自动回复和原因。 |
| `tg_stop_auto_reply` | 停止私信自动回复。停止运行中的私信自动回复服务。 |
| `tg_manage_visitor_bots` | 管理访客机器人。访客机器人多开管理：配置多个 Bot Token、设定自动回复与广告内容（支持 ChatJoinRequest 入群申请秒私信与自动审批、Telegram Business 商业号托管私信、Mini App write_access_allowed 授权即触达、Guest Mode）、启动或停止所有访客机器人服务。 |
| `tg_voip_call` 🆕 | 让账号像真人一样打 Telegram 语音电话。action：status=只读，看通话组件（py-tgcalls + ffmpeg）是否可用和当前通话；ring=响铃 2~3 秒后挂断留未接来电（不需要通话组件）；dial=真实拨打并等对方接听（需要通话组件）；say=在通话里播放一段音频（你自己做语音合成，传文件路径）；listen=听对方说 N 秒，返回这段录音的 mp3 路径（transcribe=true 时用设置里的语音识别附上文字 text，没配置就如实说明）；hangup=挂断。 |
| `tg_tts` 🆕 | 文字转语音文件。把文字合成为音频文件，再把返回的 path 当作 tg_unified_send 的 voice_path（发成 Telegram 语音条）或 tg_voip_call 的 say（电话里播放）。 |
| `tg_reactions` 🆕 | 给群消息点表情反应。给群的置顶消息（或指定消息）点表情反应，支持 Telegram 会员的高级 emoji。action：probe=只读探查每个目标群的反应设置（全部允许 / 限定表情 / 关闭）、有没有置顶消息、发送账号是不是会员；react=真实点反应（默认 dry_run=true 只预览计划，告诉用户后传 dry_run=false）；cache_list / cache_clear=查看 / 清除群反应权限缓存（24 小时）。 |
| `tg_premium_emoji` 🆕 | 处理 Telegram 会员高级 emoji 与贴纸目录。 |

## 线索与监控（14 项）

| 工具 | 说明 |
|---|---|
| `tg_collect_members` | 群成员采集。从指定的公开或私有 Telegram 群组中采集活跃成员列表（支持按近期活跃天数、会员号 Premium、NFT 用户、+888 匿名号及群内发言次数筛选，导出用户名与 ID）。默认（不传 action）是单群同步调用；批量或消息量大的群用 action=start 起后台任务：立即返回 job_id，多账号并发、边读边落盘，用 status 看进度、stop 停止、resume 续采、results 分页取名单、export 导出 CSV。没读全的群会标「未采完」。后台任务只读取，不会自动加群。 |
| `tg_manage_monitor_rules` | 管理监控规则。管理关键词与群组消息监控规则（支持查询规则列表、新建规则、更新规则、删除规则、查询单条规则或按 ID 删除命中记录）。create / update 还支持 auto_dm_*：命中后自动私信发信人（话术或语音、冷却小时数）——会真实私信陌生人，开启前要告诉用户风险并得到同意；创建后规则默认未启动，用 tg_start_monitor 启动。 |
| `tg_start_monitor` | 启动群组消息监听。启动指定规则或全部已启用规则的群组消息实时监控与线索捕获引擎。 |
| `tg_stop_monitor` | 停止群消息监听。停止指定规则或全部正在运行的群组消息监听引擎。 |
| `tg_get_monitor_hits` | 获取商机线索记录。检索监控引擎捕获到的实时商机线索与历史命中记录，支持按白名单过滤、按规则筛选与限制条数。 |
| `tg_manage_risk_blacklist` | 管理风控黑名单库。管理商机信誉核验与风控黑名单库（查询黑名单列表、单条/批量添加黑名单人员及标签、移除黑名单、清空黑名单、提取纯净白名单目标）。 |
| `tg_start_spy_engine` | 启动间谍获客引擎。启动间谍获客引擎：潜伏在指定竞品或对标群组中，监听群内用户的提问与购买意图，调度账号协同推销与私聊精准截流。 |
| `tg_stop_spy_engine` | 停止间谍获客引擎。停止运行中的间谍潜伏获客引擎。 |
| `tg_get_spy_status` | 获取间谍引擎状态。查询间谍获客引擎当前的潜伏状态、监听群组数以及已成功截流/捕获的商机客户数量。 |
| `tg_desk_leads` | 线索与统一收件箱。会话工作台（线索 + 统一收件箱）。 |
| `tg_pipeline_status` | 查看自动化流水线状态。查看自动化流水线：每条流水线的运行状态、配置、各阶段（去重 / 安全过滤 / 分配账号 / 模拟真人私信）排队与过滤数量、已完成数量与主要过滤/失败原因；传 pipeline_id 时附带最近的线索明细。 |
| `tg_pipeline_control` | 建改启停删自动化流水线。创建、修改、启动、暂停、停止、删除自动化流水线。目前支持 monitor_to_dm（监听即转化：关键词命中后自动去重、过滤机器人与黑名单、分配仍有私信配额的已养号账号、随机延迟并模拟输入后私信）。私信会受账号风控阶段与 24 小时配额约束；默认不使用监听号私信。启动后对真实用户发送消息，请先确认话术与监听规则。 |
| `tg_search_groups` 🆕 | 按关键词搜公开群 / 频道。按关键词到搜索机器人（默认 @myss / @kuai / @soso / @L9Bot，可自己加）和 Telegram 自带搜索里找公开的群组 / 频道，得到可以带去 tg_classify_targets / 批量加群的清单。 |
| `tg_topic_bridge` 🆕 | 会话工作台的「话题群集中接单」。 |

## 群与频道（16 项）

| 工具 | 说明 |
|---|---|
| `tg_batch_create_groups_channels` | 批量建群建频道；personal_*管个人主页频道。批量创建 Telegram 超级群组、广播频道或普通群，支持随机 5 字符公开用户名、全员禁言、慢速模式与一键挂在个人主页。action=personal_* 为个人主页频道批量管理：每号建 / 绑一个公开频道挂到主页，并从来源频道转发同步（原生保留来源或隐藏来源，见 preserve_source；默认关闭、默认预览、不对来源频道做写操作）。 |
| `tg_smart_broadcast` 🆕 | 按群成员关系分配多账号群发。感知群成员关系的多账号群发：先扫描各账号加入了哪些群，只把每个目标交给真正在群里、健康、未被禁言、还有额度的账号（同一目标只发一次，不重复）；账号被封 / 被禁言 / 限流时自动改派给同群其他账号；按账号与代理线路控制并发，适合几十到上千个账号、大量群的场景。action=scan 只扫描；start 默认 dry_run=true 只预览分配方案（不发送任何消息），确认后用 dry_run=false 才真正发送，发送在后台运行，用 status 查看进度、stop 停止（只停这个任务）。目标请用群的 @用户名、t.me 链接或群 ID；邀请链接无法匹配。 |
| `tg_group_funnel` 🆕 | 群质量评估与入群退群。群质量漏斗 + 入群 / 退群：evaluate 只读评估群值不值得加（活跃度、真人比例、广告密度、机器人、重复内容、主题匹配、慢速模式 → 高价值 / 中等 / 低价值 / 待定 / 不可用 + 原因，评分是启发式推荐，不保证转化）；results 查看评估结果；lists 管理黑名单（加群默认跳过）与白名单（永不推荐退群）；join 按账号额度与已入群情况规划并执行加群；leave 推荐并执行退群。 |
| `tg_join_and_verify` 🆕 | 加群并自动过验证。让指定账号加入指定的群 / 频道（公开用户名、t.me 链接、邀请链接都行），并在 pass_gate=true 时自动通过入群验证：按钮 / 算术题 / 跳转私聊机器人 /start 并作答 / 过群知识库 / AI 兜底（设置里配了 AI Key 才用）；通过后还会复查账号是否已解除禁言。后台运行，用 tg_smart_broadcast 的 status 查看每个群的结果（含验证详情）。规则判断不了的验证，会在结果里写明，此时可用 tg_verify_group_join 读出题目，再用 tg_solve_captcha 由你作答。 |
| `tg_create_bot` 🆕 | 用一个已登录的账号和 @BotFather 对话：create 创建机器人并返回 Token；list 列出该账号名下的机器人；token 取回已有机器人的 Token。BotFather 对创建数量 / 频率有限制，被限制时如实返回原因，不重试。Token 是机密，只返回给你，日志里打码。用户名必须以 bot 结尾。注意：BotFather 的回复格式未在真实环境逐项验证，解析不了时会返回（已打码的）原文。 |
| `tg_start_channel_clone` | 启动频道克隆搬运。启动频道克隆搬运引擎：实时监控源频道，自动洗稿净化（过滤源联系方式与外部链接，替换为自己的专属信息）后同步发布到自己的目标频道。 |
| `tg_stop_channel_clone` | 停止频道克隆搬运。停止运行中的频道克隆与内容搬运任务。 |
| `tg_start_ai_hype` | 启动 AI 炒群。external_human：在外部真人群里潜伏，过滤广告与机器人，只和真人自然接话，并把群语感脱敏记在本机；owned_warmup：自有群里多个账号按人设暖场。target_group / target_groups / target_scope=all_joined 三选一。识别到广告群默认只跳过，不退群。需要已配置大模型 API Key；会真实在群里发言。 |
| `tg_stop_ai_hype` | 停止 AI 炒群。传 target_group 只停那个群，不传则全部停止。 |
| `tg_get_ai_hype_status` | 查询 AI 炒群状态与记忆。action：status（默认，逐群指标与告警）/ memory_list / memory_get / ad_groups（识别到的广告群）/ run_logs 只读；memory_clear 清除记忆（传 target_group 或 chat_id 清单个群，都不传清空全部），是写操作。 |
| `tg_script_replay` 🆕 | 按剧本文件多号群内发言。炒群「预设剧本回放」：按话术文件让多个账号在目标群依次发言。单行语法：账号编号:[rN]正文\|\|图片路径<HH:MM:SS>（<HH:MM:SS> 为北京时间，走 Telegram 原生定时发送；[rN] 引用剧本账号 N 最近发出的消息，ref_mode=line 改按行号；\|\|后图片可多张用 \| 分隔，最多 10 张成相册）；另有 @role 名字 \| 人设、{变体A\|变体B}、[wait:60]、[react:👍]。 |
| `tg_chat_manage` 🆕 | 管理指定账号会话，必须传 phone。管理【一个指定账号】的会话，必须传 phone（不自动挑号）。 |
| `tg_wait_message` 🆕 | 只读：等指定会话的新消息。只读：等指定账号在指定会话里收到新消息（长轮询，最多等 120 秒），有新消息立即返回，超时返回 timed_out=true（不是出错）。必须传 phone 和 chat_ids（用户名 / 链接 / ID，最多 20 个）。 |
| `tg_edit_message` 🆕 | 编辑自己已发出的消息（Agent 可先发「处理中」占位，再编辑成结果，或改正发错的内容）。只能改本账号自己发的消息，别人的消息直接拒绝。默认 dry_run=true 只预览（列出原文与改后内容），把内容告诉用户并得到明确同意后再传 dry_run=false 真实修改。parse_mode 支持 none / html / md（加粗 斜体 代码 引用 链接）。真实执行后回读这条消息核对文字与格式实体（返回 verified、text_matches、entities_match、readback_entities），格式没生效会如实写出，不把接口接受当成功。 |
| `tg_delete_message` 🆕 | 删除自己发的单条消息。删除自己发出的单条消息（发错能撤；与删除整个会话的 tg_chat_manage delete_dialog 不同，这里只删一条）。只能删本账号自己发的消息。默认 dry_run=true 只预览（列出将删除的消息内容），真实执行会为双方删除，对方那边也会消失且不可恢复，必须先把内容告诉用户并得到明确同意，再传 dry_run=false。执行后回读确认消息已不存在（deleted、verified）；回读发现仍存在会如实报错 reason=still_exists。失败原因分开返回 reason：no_permission、not_found、read_failed。 |
| `tg_pin_message` 🆕 | 置顶或取消置顶群 / 频道消息。对指定群组或频道里的一条消息置顶 / 取消置顶，不发新消息。默认 dry_run=true 只预览（只解析目标，不核对消息是否存在）；真实执行前先把预览告诉用户并等确认，且必须传 phone。执行后回读该消息的置顶状态，一致才返回 success=true、verified=true；读不到或不一致返回 unverified=true。私聊置顶用 tg_repin_messages。 |

## 验证与风控（11 项）

| 工具 | 说明 |
|---|---|
| `tg_verify_group_join` | 扫描并解答群组入群验证。针对指定群组进行入群人机验证扫描与自动挑战求解（支持 Shieldy、MissRose、数学运算、内联按钮点击、跳转私聊机器人 /start 等）（`--read-only` 模式下 auto_solve 默认的自动求解会点按钮 / 发答案，被拦截；传 auto_solve=false 只扫描则放行）。 |
| `tg_solve_captcha` | 解答群组验证码。向进群验证挑战或人机验证码提交解答（支持通过按钮索引点击指定答案，或向群组/私聊发送计算文本答案）。 |
| `tg_spambot_appeal` 🆕 | 经 @SpamBot 申诉解除限制。与官方 @SpamBot 逐步对话，用于处理「双向限制 / 受限 / 封禁」的申诉。 |
| `tg_check_target_safety` | 查指定用户风险档案。对指定 Telegram 用户做风险信号检查（检测受限状态、查询历史曾用名），并返回全景档案（头像、DC、在线状态、星级、主页音乐、礼物、个人频道；读不到的字段为空）；共同群与群内发言默认用软件里所有在线账号各查一遍并合并（每条带 found_by，查不了的账号写进 accounts_skipped，限流的账号跳过不重试）；也可对一批纯数字 ID 离线估龄。 |
| `tg_classify_targets` | 批量识别目标类型。批量识别并分类目标类型（群组 Group / 超级群 Supergroup / 频道 Channel / 机器人 Bot / 普通用户 User）。 |
| `tg_probe_bot_features` | 探查一个 Telegram 机器人：默认 dry_run=true 只返回计划（将用哪个账号、发什么、最多点多少按钮、会跳过什么），不向机器人发任何消息；dry_run=false 才真实发 /start、读取它声明的指令与简介，逐层点击菜单按钮，返回菜单树与「复现提示词」（有 AI 时由 AI 整理）。默认只读安全模式：跳过购买 / 支付 / 充值 / 提现 / 确认 / 删除类按钮（可用 skip_risky_buttons=false 在用户授权后放开），外链、小程序、支付发票、分享手机号 / 位置按钮无论如何都不点（skipped_buttons 列出原因）。 |
| `tg_bot_qa_session` 🆕 | 验收自有机器人功能。使用软件内已登录的真实 Telegram 账号，对开发者/运营者自己名下运营的 Telegram 机器人（发卡机器人、客服机器人、抽奖机器人及 MiniApp 小程序）进行多轮功能验收、内联按钮原始 callback_data 解包、自定义载荷边界核验、并发点击防双花幂等锁自测与 MiniApp WebView 入口票据核验。 |
| `tg_analyze_group_ecosystem` | 统计群 / 频道运营事实。真实读取目标群 / 频道的资料（成员 / 在线 / 简介 / 置顶）与近期消息样本，返回统计事实（内容构成、发言集中度、回复 / 转发 / 链接占比、高峰时段、外链与机器人、转化信号等）；deep_ai_analysis=true 且已配置 AI 时附带 AI 解读（ai_used / ai_error 说明是否用上）。读不到的数据列在 data_gaps，没有账号时返回 error，不提供示例数据。 |
| `tg_batch_report_target` | 多账号批量举报目标。批量举报目标：调度多个在线账号对 Telegram 上的违规账号、诈骗群组或侵权频道集中提交举报投诉。 |
| `tg_start_ad_clicker` | 批量浏览频道广告、点机器人按钮。自动广告点击引擎：调度账号批量浏览目标频道的赞助商广告（Sponsored Messages），或自动点击机器人内嵌键盘按钮（Inline Buttons）完成任务互动。 |
| `tg_browser` 🆕 | 浏览器打开验证链接 / 读页面。对任意 https 链接调用浏览器，处理需要真人浏览器的验证。**两种模式**：open=【只打开、不驱动】软件自己启动一次性无痕窗口（临时用户目录、不开调试端口）打开链接——Cloudflare Turnstile 会拒绝被程序驱动的浏览器，但不被驱动的无痕窗口能静默通过；所以【遇到 Cloudflare / Turnstile 一律用 open，不要用 read】。 |

## 系统与任务（7 项）

| 工具 | 说明 |
|---|---|
| `tg_get_task_status` | 查看任务状态与结果。查询获客助手当前的后台任务执行状态、活跃并发队列与运行指标；传 job_id 可读取机器人探查的最终结果。 |
| `tg_stop_task` | 停止后台任务。中止当前正在执行的后台获客任务（如群发、采集、强拉、批量建群）。 |
| `tg_get_system_config` | 查看系统全局配置。查询当前系统的全局配置状态（API 凭证配置状态、前置网络代理 dialer_proxy 配置、网络探测结果与界面语言设置，敏感数据已安全打码）。 |
| `tg_update_system_config` | 更新系统全局配置。修改并持久化系统的全局运行配置（如配置前置全局网络代理 dialer_proxy、系统语言、API 凭证，以及账号风控额度 account_guard）。account_guard.mode：stages=按号龄分阶段限额（默认）；custom=自定义全局额度（limits 里填每个账号每 24 小时的 dm 私信 / group_msg 群内发言 / invite 拉人 / join 进群上限，隔离状态的账号仍暂停）；off=关闭额度拦截（不限额，仍记录用量，风险由用户承担）。这是用户的决定权：调整前请向用户确认。 |
| `tg_agent_llm` 🆕 | AI 文字任务交给 Agent。没有配置 AI API Key 时，软件里需要 AI 文字的功能（AI 炒群的发言与剧本生成、AI 接待、入群验证的 AI 兜底）可以改由你——接入的 AI Agent——代答。 |
| `tg_cache_cleanup` 🆕 | 清理账号缓存与临时文件。清理账号 Session 里堆积的「见过的用户 / 群」缓存（entities / sent_files 两张表，登录凭证不动）和软件的临时缓存文件（圆形视频 / 语音转码、头像伪装）。action：scan=只读统计（Session 数量 / 大小 / 缓存条数 / 当前在用而会被跳过的数量 / 临时缓存大小）；clean_sessions / clean_media=默认 dry_run=true 只预览会处理哪些；dry_run=false 才真实清理。 |
| `tg_license_billing` 🆕 | 授权查价、下单、核销与激活。商业授权查询、自助多链 USDT 下单、查单自动核销激活与卡密管理收银台（免未授权拦截：即使当前设备未激活、试用到期或处于 Agent 宿主模式，也可随时正常调用）。 |

## 使用上的几条重要说明

- **账号检测要看「是否核实」**：`tg_check_account_status_full` 先看 Telegram 的冻结信号，再读 @SpamBot **本次**的新回复；没回复 / 被限流 / 看不懂时 `status=未核实`、`verified=false`，不要当成正常。`tg_prune_restricted_accounts` 只清理已核实的账号，没连上的账号不会被清理。
- **机器人探查默认只读安全**：跳过购买 / 支付 / 充值 / 删除 / 确认类按钮，外链 / 小程序 / 支付发票 / 分享手机号 / 位置按钮任何时候都不点；`skip_risky_buttons=false` 需要用户明确授权。群管 / 验证 / 欢迎类机器人会被识别（`group_context.likely`），完整探查请用 `group_mode`（先 `dry_run` 预览，确认后在临时测试群里执行，结束自动清理）。
- **回读核实**：`tg_send_message` 默认发送后回读（`verified`）；统一群发 / 强拉加群同样以回读为准，日志里写明未核实的情况。
- **多轮与自动修复**：`tg_smart_broadcast` 支持 `rounds` 与 `heal`（默认关，会占用入群额度、有风控风险）。

- **账号风控额度由你决定**：默认按号龄分阶段限制每个账号 24 小时内的私信 / 群内发言 / 拉人 / 进群数量以保护新号；你可以在「设置 → 账号风控额度」改成统一的自定义额度或完全关闭拦截（风险自负），Agent 也可通过 `tg_update_system_config` 的 `account_guard` 调整（建议先征得你同意）。先用 `tg_account_health` 查看剩余额度。
- **入群有额度**：默认成熟账号约 20 次 / 24 小时（可自定义）；Telegram 对单个账号加入的群 / 频道总数也有上限。
- **没有 AI API Key 时**：`tg_agent_llm` 可让接入的 Agent 充当「大模型」，为 AI 炒群、AI 接待、入群验证的 AI 兜底代答（`enable` → 循环 `pending` → `respond`）。需要 Agent 在线并持续处理请求，每条回复消耗 Agent 一侧的 Token 且更慢；私信自动回复、频道克隆改写、机器人探查、运营分析仍需 API Key。
- **群质量评估只是推荐**：评分是启发式规则（活跃度、真人比例、广告密度、机器人占比、重复内容、主题匹配、慢速模式），不保证转化；加群 / 退群的决定权在你。
- **@SpamBot 申诉**：`tg_spambot_appeal` 只做逐步对话，不会替你编造任何资料，请如实作答；遇到人机验证需要你在手机上完成。
- **机器人 Token 是机密**：`tg_create_bot` 返回的 Token 只应保存在需要它的地方，泄露后到 @BotFather 里 `/revoke`。BotFather 的回复格式可能变化，解析不了时会返回（已打码的）原文。
- 未在真实 Telegram 环境逐项验证的部分（BotFather / SpamBot 的真实回复文案、千级账号规模下的吞吐与内存、Agent 代答的实际延迟）以实际使用为准，遇到问题请反馈。
