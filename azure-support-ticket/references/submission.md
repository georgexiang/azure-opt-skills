# 当前 Project 的提交与恢复

仅在 `SKILL.md` 的凭据作用域、目标检查和确认条件全部满足后执行写入。以下命令中的占位符必须替换成核验值；除身份发现和登录命令外，所有订阅级 Azure 调用显式指定 subscription。通过平台原生 `execute.credentials` 使用当前 Project 获授权的 Azure 文件登录；缺少身份或用户明确要求重登时，执行下述隔离的 `interactive-login` 流程。Skill 不执行角色分配，也不要求额外的执行环境绑定。

## 工具初始化与统一入口

先完整读取 Skill，记下实际物化的绝对目录 `<skill-dir>` 和宿主 `sandbox_id`。在不带 credentials 的执行中记下持久 HOME 为 `<tools-home>`，再运行：

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --check
```

检查失败时，通过后台/长任务工具运行以下命令，等待安装结束，再重新执行 `--check`；成功后继续同一个请求，不要求用户手动安装：

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --ensure
```

本 bundle 自带固定版本安装器、依赖哈希锁和统一入口，可独立导入。只修复当前 Project 持久 `$HOME/.local` 中的工具，不加载凭据、不修改认证缓存、RBAC 或 Sandbox 镜像。已有安装可幂等复用；安装器用项目内进程锁串行化安装，下载或验收失败保留原安装。下载域名见本 Skill 的 requiredCapabilities；出网或基础依赖被拒绝时报告实际阻塞项，不绕过平台限制。

后续 Azure 命令使用实际绝对入口 `["bash", "<skill-dir>/scripts/azure_cli.sh", "--tools-home", "<tools-home>", ...]`，不改为系统 `az`。下文 `skills/azure-support-ticket` 是物化目录占位符，执行时替换成 `<skill-dir>`。`execute.credentials` 会切换到私有临时 HOME，因此工具目录与认证目录必须分离：`--tools-home` 只定位持久工具，不改变执行器提供的 HOME；原生执行中的 `AZURE_CONFIG_DIR` 只能为该私有 HOME 下的 `.azure`。入口固定扩展目录并关闭动态安装；不依赖上次 execute 的 export，不在带凭据的临时 HOME 内安装工具。

`--check` 使用临时空 profile 验证 CLI、Support 扩展版本及创建命令可加载，不验证 Azure 身份或写权限。`SUPPORT_TOOLCHAIN_NOT_READY` 表示工具未就绪；与凭据授权、401/403、支持计划错误分别报告。普通 Azure 调用不会隐式安装、登录、修复或重试；创建结果不明确时仍只按原稳定名称恢复查询。若运行中发现工具问题，先停止并重新完成工具预检，再核验身份；工具修好本身不构成重新创建授权。

## Project 共享身份选择

将聊天请求者、凭据所有者和 Azure 执行身份视为三个不同角色。Project 共享 grant 的 `audienceScopeId` 为本项目，且长期 purpose 允许项目成员提交 Support 工单时，项目内有访问权限的成员均可使用该 grant；原申请人的姓名或 requesterId 不把它变成个人专属授权。保持平台的项目成员校验，不能用于项目外用户或其他 Project。

用户要求使用项目已有共享 Azure 凭据时，按目标 tenant/subscription、有效 grant、Support 用途和实际 Azure 权限选身份，不要求“George 的 Azure 凭据”或其他与聊天者同名的账号。没有聊天者个人 profile 不是失败条件；已有匹配的项目 standing grant 时，不为每个成员重复申请凭据授权。若 grant 的真实 purpose 另有限定，仍须满足，不能把仅登录成功或数据刷新用途当作 Support 写入授权。

只有用户当前明确要求验证某个具体 Azure 账号或其个人 RBAC 时，才把该身份作为硬性目标；其他共享账号成功不能证明这个指定账号有权限。用户后续明确改为共享项目身份时，以最新选择为准，重新读取实时授权并展示选中的共享身份，不继续沿用旧身份测试条件，也不谎称已验证用户个人权限。

普通工单创建不要求先具备关闭工单能力。当前 Skill 仍不执行关闭操作；若用户明确要求“测试后必须关闭”，先告知这一范围限制，取得允许保持打开的确认或提供已批准的关闭流程后再创建测试单，不把关闭限制泛化为禁止所有正式工单。

## 凭据授权用途与历史限制恢复

在读取或加载凭据前，通过平台的 Keychain/凭据目录读取当前 Project 可见的 credential、grant、audience、status、expiresAt 和 purpose 元数据；不读取 secret 值。认证可用、Azure RBAC 允许和凭据所有者批准本次用途是三个独立条件。

- 当前有效 grant 的 audience 必须覆盖本 Project，purpose 必须允许本次 Support 操作。只有诊断/数据刷新用途的 grant 不足以授权创建工单。
- 如果旧 grant 仍限定另一执行上下文，使用平台的凭据申请流程，请求所有者批准在当前 Project 会话中读取分类、按稳定名称查重并创建用户确认的 Support 工单。说明目标订阅、用途及请求一次性还是持续授权；等待所有者审批。不要修改授权记录、伪造审批或用已有登录缓存绕过 purpose 限制。
- 按当前 Keychain manifest 获取元数据；`GET /v1/keychain/credentials` 只返回当前 owner 的目录，不是全 Project 的共享目录。共享凭据以当前 execution catalog 和 grant 为准。缺少合适授权时调用 `POST /v1/keychain/asks`，body 为 `{credential, purpose, requestedMode}`。平台按凭据、Project 和请求来源去重，不按 purpose 去重：返回 existing/pending ask 时必须核对其冻结的 purpose 是否覆盖本次 Support 用途。相符才复用；不相符则明确报告旧申请用途冲突，请所有者先拒绝/处理旧申请后再按当前用途申请，不能修改原申请、谎称新用途已送审或更换来源绕过去重。返回实际 ask ID 和平台审批入口；等待所有者审批，未收到有效审批时不执行 Azure 操作。
- 批准后重新读取 grant 的 audience/status/expiry/purpose 和当前 execution catalog。credential ID 用于申请、grant ID 用于核验，执行时只使用目录给出的 execution handle。每条 Azure 命令都在同一个 `execute` 中显式填写 `credentials: [所选handle]`，并按目录提供 execution scope 和同一个 `sandbox_id`；在 Project 等共享作用域中，平台会忽略带凭据执行的 `sandbox_id`，改在本轮临时计算机上运行并在工具结果中注明，这是预期行为，不是 scope 不匹配或平台错误，照常继续；后台任务在启动时携带 credentials，随后只观察原 process_id。平台负责暂存和清理登录文件，禁止调用 `/v1/keychain/use` 或 source 凭据脚本。句柄不可用、scope 不匹配或凭据回收失败时报告平台错误，不换身份或回退项目 HOME 的旧缓存。
- Project 中即使是凭据所有者本人，也按实际平台共享授权要求执行；登录成功不自动授权其他项目成员。平台不支持原生文件凭据时报告不兼容，不通过 Admin scopes 私有内容接口寻找替代授权。一次性 grant 的消耗以平台实际语义为准；需要多步预检和提交而平台不能保证一次授权覆盖时，先说明并请求覆盖该工作流的 standing 授权，不擅自升级或重复消耗 once。
- 旧聊天结论和 Memory 中的环境名称只是历史上下文，不是当前授权证明。授权已经更新时以实时元数据为准，重新加载当前 Skill 和 reference，不沿用之前的拒绝结论。报告必须区分“待凭据用途审批”“平台加载拒绝”和“Azure 权限/计划失败”，不能统称为缺少执行环境。

### 持续凭据授权与工单确认

用户说“永久授权”“一直允许”“后续不用重复授权”时，`POST /v1/keychain/asks` 必须使用 `requestedMode: "standing"`，不向申请或最终 grant 添加人为指定的到期时间。平台默认的审批申请 TTL 只限制审批窗口，不等于批准后的持续 grant 到期。向所有者解释：持续授权直到撤销，仅限当前 Project 和明确选定的订阅，允许读取认证上下文、Support 分类与工单、诊断失败，以及提交每次经用户确认的 Support 工单；不允许修改 Azure 资源、RBAC 或在其他 Project 使用。

持续授权的 purpose 应描述上述长期工作范围，不写成“仅本工单”“最多一次创建”或“只重试一次”；否则即使模式是 standing，也不能宣称可用于之后的工单。已存在有效、匹配用途的 standing grant 时直接复用，不再请求一次性 grant。用户明确要求一次性时才申请 once。

所有者批准后核验返回的实际 grant：`mode == "standing"`、`status == "active"`、audience 为当前 Project、purpose 覆盖目标订阅和 Support 工作流、`expiresAt` 未设置。所有者若选择 once，明确说明尚未取得所要求的持续授权，不把它升级或伪装成 standing。原有 pending ask 的冻结 purpose 仅覆盖一次尝试时，先请所有者拒绝/处理旧申请，再在原请求来源发起长期用途的 standing 申请；不能修改原 ask、换来源绕过去重或替所有者审批。若旧申请的 purpose 已覆盖长期用途，所有者可选择 Always/持续允许，最终以返回 grant 为准。

持续 grant 不保证 Azure 登录令牌、凭据本身或 RBAC 永久有效；认证过期仍须重新认证，grant 被撤销或凭据失效时停止。每张新工单以及已确认正文、目标、分类、严重程度或联系人发生变化时，仍需用户确认。明确的参数拒绝不消耗 standing grant；在相同名称下确认未创建、定位并修正字段且用户重新确认后，可执行一次纠正尝试，不重新申请凭据授权。超时、网络中断或创建后 404 等不确定结果仍只恢复查询。

## 多租户身份发现与选择

即使没有 memory 映射，也先检查当前平台可见的 Azure 文件 execution handle。先按上节核验授权，再在带该 handle 的执行中使用下述 `account list`；不把项目持久 `$HOME/.azure`、其他进程的 `AZURE_CONFIG_DIR` 或历史缓存当作可用身份。

再从当前 Project memory 搜索目标 subscription ID、tenant ID、subscription 名称及 `azure-support-profile`。Memory 只提供发现提示；每次使用前重新核对当前目录、grant 和实际 Azure 身份。旧 configDir 或来自其他 Project、Personal scope 的缓存路径不进入候选集。保持 secret 在平台执行器内，不将值放进命令、聊天、memory 或请求记录。

推荐的非敏感 memory 记录格式为：

```text
azure-support-profile tenantId=<tenant-uuid> subscriptionId=<subscription-uuid> profile=<label> handle=<catalog-execution-handle>
```

Memory 是路由提示。每个获授权候选都必须通过自己的 `execute.credentials` 实时执行：

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> account list --all --query '[].{tenant:tenantId,subscription:id,name:name,state:state,cloud:environmentName,isDefault:isDefault}' --output json
```

执行工具暂存该句柄的登录文件，不将临时路径保存到 memory、请求记录或下一次 execute。不得读取、复制或输出 token/cache。对每个候选 subscription，使用同一句柄执行 `account show --subscription <subscription-uuid>`，再执行目标订阅的实际 ARM GET；仅 `account show` 成功不证明令牌有效、Support 写权限或支持计划可用。

向用户展示一张清单：

| 字段 | 内容 |
| ---- | ---- |
| Profile | 非敏感 label 或批准来源 |
| Tenant | tenant UUID |
| Subscription | 名称和 UUID |
| State / Cloud | 必须为 `Enabled` / `AzureCloud` |
| Selected | 本次是否选中 |

选择规则：

1. 用户指定 subscription UUID 时只选择精确匹配项。
2. 用户只指定名称时，唯一精确名称可选；多个匹配必须让用户选择。
3. 用户未指定目标时，先展示清单并让用户选择。
4. 清单无匹配项时进入 tenant-specific 登录；不得切换到当前默认 subscription 继续。
5. Memory 映射与实时结果不一致时，以实时结果为准并报告陈旧映射。

## 缺少匹配身份时登录

先让操作者提供或从受信任的订阅属性中取得目标 tenant UUID。tenant 未知时停止并引导其从 Azure Portal 的 Subscription properties 获取 Directory ID；不要通过 common/organizations 登录猜测 tenant。

完整读取宿主当前的 `interactive-login` Skill，按其流程在同一 `sandbox_id` 创建全新临时 HOME，并把 HOME、XDG 目录和 `AZURE_CONFIG_DIR=<临时HOME>/.azure` 都指向该目录。不带旧 credentials 启动后台登录，命令为绝对 Support CLI 入口，加 `--tools-home <tools-home> login --tenant <tenant-uuid> --use-device-code --allow-no-subscriptions --output none`。临时 HOME 与旧账号隔离；用户明确要求重新认证时可以走此流程，不因旧 `account show` 成功而拒绝，也不先 logout 或清除共享缓存。

只转达 Microsoft 设备登录 URL、一次性代码和进度。后台成功退出后，按 `interactive-login` 的实际绝对路径运行 `save-login.mjs` 保存整个临时 HOME，记录返回的 `credentialHandle`。保存步骤不带旧 credentials，临时目录由保存脚本管理；保存失败按原生 Skill 重试保存，不宣称登录已可跨会话使用。新账号优先使用新的 Azure service slot；同一 service 的保存会替换原记录且保留旧 grants，只有确认同一身份或所有者明确批准更新共享身份后才复用旧 slot。

保存成功不等于授权给 Project。当前用户个人登录可在其 personal 会话使用；Project 继续核验/申请本次 Support 用途的 grant，然后从当前 catalog 重新取得句柄。新保存的句柄与已有共享句柄都使用同一原生执行流程，不读取或复制缓存来迁移身份。

在带新句柄的执行中固定 `--subscription <subscription-uuid>`，重新生成清单，核对 tenant/cloud/Enabled 与实际 ARM GET，再展示选中身份。目标不可见、Conditional Access、身份不匹配或网络错误时停止，不用新的 device code 绕过策略。仅保存非敏感 memory 映射并回读确认 Project scope；不能把当前 `account show` 成功或 memory 保存成功当作整个凭据验收通过。

## 工具与上下文

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> version --output json
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> extension show --name support --query version --output tsv
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> account show --subscription <subscription-uuid> --query '{subscription:id,tenant:tenantId,cloud:environmentName,state:state}' --output json
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> rest --method get --url 'https://management.azure.com/subscriptions/<subscription-uuid>?api-version=2022-12-01' --query '{subscription:id,state:state}' --output json
```

上述命令与后续每条 Azure 命令都显式使用同一个获授权 execution handle 和统一入口。每次执行重新由平台校验句柄，不依赖前次临时 HOME。工具版本由 bundle 内共享配置及安装器维护；工具异常回到“工具初始化与统一入口”处理，不在写入步骤动态安装。验证订阅为 `Enabled`、cloud 为 `AzureCloud`、tenant/subscription 与批准目标一致，且 ARM GET 实际成功。

在读取分类前还要核验：

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> provider show --subscription <subscription-uuid> --namespace Microsoft.Support --query registrationState --output tsv
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> support services list --subscription <subscription-uuid> --query 'length(@)' --output tsv
```

身份返回的有效 actions 必须覆盖 `Microsoft.Support/supportTickets/write`。订阅和可读祖先 scope 的 deny assignment 不得覆盖该 action；祖先 deny 无读取权限时展示为未知，并说明创建调用可能是第一项权威验证。登录成功或服务列表可读本身不证明拥有写权限或有效支持计划。

## 服务与问题分类

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> support services list --subscription <subscription-uuid> --output json
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> support services problem-classifications list --subscription <subscription-uuid> --service-name <service-name-from-list> --output json
```

从服务结果中选取 `name` 和完整 `id`，按显示名筛选但不猜测 ID。分类结果中保存完整 `id`；其 `/providers/Microsoft.Support/services/<service-name>/problemClassifications/<classification-name>` 路径必须属于所选服务。创建 CLI 的 `--problem-classification` 使用完整分类 ID，不额外拼接未经验证的 service ID。

## 执行参数

优先使用执行工具的 argv 数组接口，设置 `shell=False`。如果工具只支持 shell，将每个动态参数分别做 POSIX shell 引用（可使用 Python `shlex.quote`）；引号、换行、反引号和 `$()` 均作为字面数据传递。不要用字符串替换拼接未经引用的命令。用户字段不能增加选项或改变固定命令前缀。

完整复核记录和执行请求仅存放在当前 Project 的受控存储（目录 `0700`、文件 `0600`），联系人资料不写入 Git、公共日志或其他 Scope。下述固定 `--query` 将读取结果限定为恢复和确认所需字段。

## 提交前读取

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> support in-subscription tickets show --subscription <subscription-uuid> --ticket-name <stable-ticket-name> --query '{id:id,name:name,caseId:supportTicketId,title:title,description:description,classification:problemClassificationId,status:status,severity:severity,created:createdDate}' --output json
```

Support extension 的该命令会将 REST `properties` 展平，上述查询使用 CLI 顶层字段。当前项目升级 extension 时核对输出契约；任何必需字段缺失都不能当作成功。

- 已存在：核对请求记录中的资源 ID、标题、描述和分类；匹配则复用，不创建。冲突则停止。
- 明确的 Azure 资源不存在错误（404/`ResourceNotFound`，且指向该 ticket）：允许进入已确认的创建流程。
- 403、401、订阅不存在、网络超时或其他错误：停止；这些错误不证明 ticket 不存在。

防重复以稳定 ticket 名称为准：ARM 在同一 subscription 下保证 ticket 资源名称唯一，同一名称最多对应一张工单。不使用、不等待项目级或跨会话锁，也不因缺少锁而停止提交；提交前读取、创建和提交后核验在选中凭据所在的同一次执行中完成，即使平台把该执行放到本轮临时计算机。并发会话对同一名称创建时，以提交后读取为准：内容与本次确认版本匹配则报告“已存在并核验”，不匹配则报告名称冲突，不覆盖、不换名重试。重复只会来自换名重提，因此确认版本绑定唯一名称，恢复和重试只使用原名称。请求记录包含当前版本、确认状态和提交状态；确认不跨版本复用。

## 技术、计费和订阅管理创建

```text
bash skills/azure-support-ticket/scripts/azure_cli.sh --tools-home <tools-home> support in-subscription tickets create --subscription <subscription-uuid> --ticket-name <stable-ticket-name> --title <confirmed-title> --description <confirmed-description> --problem-classification <verified-full-classification-id> --severity <confirmed-severity> --contact-first-name <first-name> --contact-last-name <last-name> --contact-email <email> --contact-country <country> --contact-language <language> --contact-timezone <api-timezone> --contact-method <email-or-phone> --advanced-diagnostic-consent <Yes-or-No> --require-24-by-7-response <true-or-false> --query '{id:id,name:name,caseId:supportTicketId,status:status,severity:severity,created:createdDate}' --output json
```

按确认内容添加可选参数，每项都是独立的 argv：

| 分支 | 参数 |
| ---- | ---- |
| 技术资源 | `--technical-resource <verified-full-resource-id>` |
| 已知开始时间 | `--start-time <UTC-ISO-8601>` |
| 电话联系或已确认的严重事件电话 | `--contact-phone-number <confirmed-phone-with-country-code>` |
| 用户明确要求附加联系人 | `--contact-additional-emails <confirmed-email> ...` |

不要从例子复制默认 `Yes` 诊断授权。`highestcriticalimpact` 需单独核验 Premium 资格，不把它作为 `critical` 的别名。不要自行添加 `--secondary-consent`、`--file-workspace` 或 enrollment 字段。需要这些功能时使用另行审核的流程。

## 配额分支

先解析正确的配额服务/分类，再按该服务的官方 CLI 示例/API 文档核验请求结构。有些分类只需描述，有些需要：

```text
--quota-change-version <documented-version>
--quota-change-subtype <documented-subtype>
--quota-change-requests <confirmed-JSON-array>
```

`quota-change-requests` 通常含 `region` 与服务特定 `payload`；用 JSON 序列化生成一个参数，不能凭空猜测 payload 的字段、单位、版本或 subtype。展示每个区域及请求目标值供用户确认，再附加到上述创建命令。结构无法核实时停止自动提交并移交 Portal。

## 提交后核验与不确定结果

创建后使用“提交前读取”的同一条 `show` 命令，核对 ARM 资源 ID 中的 subscription 和稳定名称，再验证非空 `supportTicketId`。`ticket-name`、本地请求编号和 ARM ID 都不是 Microsoft case ID。

创建命令退出后，不论成功、报错还是超时，都先执行这条 `show`，按以下分支处理，不另作判断：

- 存在且订阅、名称、标题、描述和分类与本次确认版本匹配：create 成功时报告“已创建”；create 报错（例如另一会话已用同一名称提交）时报告“已存在并核验”。
- 存在但内容不匹配：报告名称冲突，不覆盖、不换名重试。
- 返回 404，且 create 返回了明确的请求拒绝（参数、权限、分类、配额或支持计划错误）：结果为“失败”，按下文“参数错误证据与纠正”处理。
- 返回 404，且 create 成功、超时或响应不明确：按下一段的有界查询处理。

创建超时或响应不明确时，仅查询原名称：最多进行 6 次查询，每次间隔 10 秒；若服务返回明确的重试等待时间，遵从该时间。等待预算耗尽或出现权限/认证错误则停止，返回“待核验”和恢复所需的稳定名称。创建后暂时 404 也不能证明提交未发生；禁止自动重新 PUT/create 或换名。

状态恢复重新执行相同 `show`。已有匹配的工单返回“已存在并核验”；仍无可验证结果时移交运营方核对。只有运营方核实原请求未创建、用户再次确认之后，才允许重新发起创建。

### 参数错误证据与纠正

创建调用的 stderr 必须先捕获到当前 Project 的私有临时文件（目录 `0700`、文件 `0600`），不要在工具输出中直接显示或使用 `--debug` 暴露完整请求。CLI 退出后保留退出码，再用同一 Skill 的 helper 将脱敏证据合并到稳定名称对应的请求记录：

```text
python3 skills/azure-support-ticket/scripts/capture_azure_error.py --record <controlled-request-record.json> --error-file <private-stderr-file> --attempt-time <recorded-attempt-time>
```

helper 只处理本地错误证据，不调用 Azure、不加载凭据、不创建或重试工单。它用记录旁的 `.json.lock` 保证本地写入原子性，并校验 `attemptTime` 仍属于本次调用，避免旧错误覆盖新尝试。成功持久化并回读 `lastError` 后清理原始 stderr 临时文件，异常时将原始文件保留在受控存储用于恢复，不复制到聊天或 Git。错误记录应包含 `code`、脱敏 `message`、`target`、嵌套 `details`（若服务提供）及适用的 request/correlation ID，而不是只保存 `InvalidParameterValue`。

若历史记录只有错误码，先检查该请求既有的私有日志/响应证据；缺少详细信息时明确标记 `detailsMissing`，不能猜测时区、国家、语言或资源字段，也不能再创建一次仅为了获得错误。可在有效且用途匹配的 standing grant 下执行范围内的只读诊断；缺少该授权才请求所有者批准持续用途。

确认服务指出的字段后，按当前 CLI/API 官方契约核验并展示具体修正：联系人 country 使用 ISO 3166-1 alpha-3（如 `CHN`），支持语言使用 API 列表（如 `zh-hans`），时区使用 Windows 时区名称（如 `China Standard Time`）；这三个示例本身是有效格式，不应仅凭错误码修改。检查目标 tenant/subscription、完整服务/分类路径、技术资源 ID 和 UTC 开始时间，不伪造有效值。

明确的请求拒绝、相同名称的权威查重结果及纠正内容均已记录且用户重新确认后，才允许下一次创建；不确定结果按前述恢复流程停止。403 指向权限或策略限制，不自动扩大 RBAC；技术支持计划不满足指向订阅资格，分类失效则重新查询并重新确认。不要静默切换订阅、严重程度或诊断授权。
