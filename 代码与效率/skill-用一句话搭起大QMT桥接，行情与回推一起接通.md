周六复盘，查周五的 1 分钟线，接口返回 240 条，最后一条却是 14:59。能直接拿它当收盘价吗？先找 15:00，再看有没有多出 09:30 或盘后记录，最后对照同日、同复权口径的日线。只看条数，很容易漏掉这一分钟。

这篇教程使用 bigqmt-bridge-data 1.1.0 和 Python 3.12。你可以从空目录生成一套大 QMT 桥接项目，也可以接入已有服务，读取 Tick、五档盘口、分钟线和日线。下面用一只股票走一遍先查、按需补线、再核验的过程。

## 先选与你的环境匹配的路线

| 你现在有什么 | 从哪里开始 | 需要的文件 |
| --- | --- | --- |
| 只有 WorkBuddy 和外部 Python | 安装后走路线一，先离线生成项目 | scripts/generate_bridge.py |
| 已运行通用版 1693 | 直接看路线一的健康检查和 CSV 导出 | scripts/qmt_bridge_client.py |
| 已运行兼容的国信 iQuant 1690 模型 | 直接看路线二，先查行情再判断是否补线 | scripts/guoxin_quotes.py |1690 和 1693 的接口及返回格式不同，不能靠改端口互换。三人聚智「大QMT桥接网页」的 1691 是网页入口。下载本包不会获得国信私有模型或网页插件，通用模板也没有国信的补线接口。

只做离线生成和测试，无需登录交易账户。实际取数需要券商允许使用的接口、相应行情权限和已加载的模型。如果你只使用 MiniQMT 或 xtquant，这些大 QMT 内置模型示例不适用。

![大 QMT 行情桥接与委托成交回推](https://xz.sanrenjz.com/image/%E7%94%A8%E4%B8%80%E5%8F%A5%E8%AF%9D%E6%90%AD%E8%B5%B7%E5%A4%A7QMT%E6%A1%A5%E6%8E%A5%EF%BC%8C%E8%A1%8C%E6%83%85%E4%B8%8E%E5%9B%9E%E6%8E%A8%E4%B8%80%E8%B5%B7%E6%8E%A5%E9%80%9A.png?imageSlim)

## 第一步　在 WorkBuddy 里安装并确认技能已加载

1. 打开 [SkillHub 免费下载页](https://skillhub.cn/skills/yuhanbo758/bigqmt-bridge-data)，核对发布者三人聚智和技能标识 @yuhanbo758/bigqmt-bridge-data。下载 ZIP 包，已有程序小店下载包的读者可直接解压。
1. 新建工作目录 qmt-lab。在里面建好 .workbuddy/skills/，把完整的 bigqmt-bridge-data 文件夹放进去。如果解压后直接看到 SKILL.md，先把这些文件装进同名技能文件夹。对照下方目录检查，避免多套一层。
1. 在 WorkBuddy 中新建任务，选择本地文件夹 qmt-lab。如果你在原对话里刚刚解压了技能，新建任务并重新选择同一工作目录。
1. 发送下面的检查提示词，展开工具记录，核对技能名、实际加载目录和完成状态。
```plain text
qmt-lab/
  .workbuddy/
    skills/
      bigqmt-bridge-data/
        SKILL.md
        scripts/
        assets/
        docs/
        references/
        tests/
```

```plain text
请通过 Skill 工具调用 bigqmt-bridge-data，告诉我加载目录，
检查生成器、通用模板和国信行情脚本是否齐全。
只读本地文件，不联网、不启动模型、不生成项目。
```

本次在 Windows 版 WorkBuddy 5.13.2 上，技能放在 .codebuddy/skills/ 时，对话能列出文件，却没有成功注册技能。改放到项目的 .workbuddy/skills/ 后，工具记录显示了实际路径和 Skill completed。其他工具请按各自的技能目录安装。

## 第二步　准备外部 Python

以下命令在 Windows PowerShell 中运行。先进入 qmt-lab，在同一个窗口执行下面的准备命令。技能脚本使用 Python 标准库。

```powershell
python --version
$root = Get-Location
$skill = Join-Path $root '.workbuddy/skills/bigqmt-bridge-data'
Test-Path (Join-Path $skill 'SKILL.md')
$demo = Join-Path $root 'bridge-demo'
$client = Join-Path $skill 'scripts/qmt_bridge_client.py'
$gx = Join-Path $skill 'scripts/guoxin_quotes.py'
```

确认版本为 Python 3.12.x，路径检查返回 True。这里查到的是外部解释器版本，大 QMT 内置解释器需在客户端另行核对。

## 路线一　生成通用项目并读取行情

### 1. 在新目录生成项目

可以直接把这段话交给 WorkBuddy，也可以选择下方命令。两种方式任选一种，避免在同一目录重复生成。

```plain text
调用 bigqmt-bridge-data，在当前项目的 bridge-demo 新目录
生成 Python 3.12 通用桥接。目录非空就停止。
保持账户和实盘开关关闭，不部署、不连接真实终端。
执行离线测试和编码检查，说明哪些文件在大 QMT 内运行，
哪些文件给外部 Python 使用，并列出仍需实机验证的项目。
```

```powershell
python -B -X utf8 (Join-Path $skill 'scripts/generate_bridge.py') --output $demo
```

新目录里应有 14 个模板文件和一份 GENERATED_MANIFEST.json。如果提示目录非空，换一个新的目录名，保留已有代码。

| 文件 | 运行位置和用途 |
| --- | --- |
| qmt_bridge_server.py | 在大 QMT 内加载，接收 HTTP 请求，通过原生回调处理行情和事件 |
| bridge_client.py | 在外部 Python 中调用通用接口 |
| example_data.py | 查看行情请求和返回示例 |
| example_events.py | 在外部监听委托和成交事件 |
| example_order.py | 阅读订单参数预演示例，纯行情任务无需运行 |
| DEPLOYMENT.md、API.md | 核对部署步骤、请求参数和返回字段 |### 2. 先做离线检查，再生成部署副本

```powershell
python -B -X utf8 -m unittest discover -s $demo -p 'test_*.py'
python -B -X utf8 (Join-Path $demo 'validate_source.py')
```

仅当测试结果为 OK 时再继续。本次用 1.1.0 发布包在 Python 3.12.7 下复测，生成项目的 75 项隔离测试和技能自身的 51 项测试均通过。打开 bridge-demo/validation_py312.json，核对 native_python312、passed 和服务端的 gbk_roundtrip 都为 true。报告里的 Python 3.6 语法检查仅用于兼容性验证。

只取行情时，保留普通账户、信用账户和 BRIDGE_ALLOW_LIVE_ORDERS 关闭，账号及数据库路径留空。按 DEPLOYMENT.md 核对本机监听地址和访问控制。配置访问令牌时，服务端和对应客户端要一致，不要把令牌写进网址、截图或提示词。

在生成项目内维护 UTF-8 源码。确认配置后，用下列命令在工作目录生成一个单独的 GBK 文件。目标文件必须尚不存在。

```powershell
$copy = Join-Path $root 'qmt_bridge_server.py'
python -B -X utf8 (Join-Path $demo 'validate_source.py') --deploy-output $copy
```

在支持内置 Python 模型的券商客户端中，按其操作说明新建独立模型，导入这个 GBK 副本并手动加载。不要覆盖已有交易模型。外部 Python 只负责调用接口，直接在 PowerShell 中运行服务端文件缺少大 QMT 的原生上下文。

### 3. 检查通用 1693 服务，导出日线

已有通用服务的读者从这里开始。先确认服务标识是 qmt_bridge_standard，接口版本为 1，具备 market_data 能力，runtime_ready 和 rpc_ready 均为 true。若检查失败，先排查模型和回调，暂停后续请求。

```powershell
python -B -X utf8 $client health
```

```powershell
python -B -X utf8 $client tick 600519.SH
python -B -X utf8 $client history 600519.SH --period 1d --count 60 --dividend-type none --fill-data false --format csv --output .\daily.csv
```

打开 daily.csv 查看实际返回的交易日和价格，再读 daily.csv.meta.json 核对来源、覆盖范围和质量提示。请求 60 根不保证一定有 60 根。检查历史缺口时保留不填充设置。

## 路线二　用国信 1690 查五档和分钟线

### 1. 确认正在运行的模型支持哪些接口

```powershell
python -B -X utf8 $gx health
```

检查 source 为 guoxin.iquant、ready 为 true，再看 build 和 paths。若 /quote_health 返回 404，先核对已加载的模型是否提供纯行情接口。本例的行情入口由 iQuant 内的 手动监控下单.py 模型提供，普通信用账户监控和两份日内交易策略不对外提供行情。查询脚本只使用行情接口。

### 2. 查询快照和历史行情

下面以贵州茅台和平安银行为例。将 20261218 换成你要核对的已收市交易日。周末复盘要明确指定之前的交易日。

```powershell
python -B -X utf8 $gx batch 600519.SH 000001.SZ
$code = '600519.SH'
$day = '20261218'
$from = $day + '090000'
$to = $day + '150000'
python -B -X utf8 $gx history $code --period 1m --count 300 --start-time $from --end-time $to
python -B -X utf8 $gx history $code --period 5m --count 60 --start-time $from --end-time $to
python -B -X utf8 $gx history $code --period 1d --count 2 --start-time ($day + '000000') --end-time ($day + '235959')
```

买卖价看 bidPrice、askPrice，买卖量看 bidVol、askVol。incomplete_depth 表示部分证券的五档不完整。休市时返回的可能是最近快照，先看行情时间，再判断它能否用于当前任务。

看分钟线时，先核对日期、首尾时刻和午休边界，再读 minute_quality。日线必须与分钟线属于同一天且复权口径相同。日线查不到时，先检查日期和终端缓存，不能拿其他交易日的收盘价代替。

| 看到的提示 | 下一步怎么做 |
| --- | --- |
| no_1500_bar | 检查最后一条是否停在 14:59，并对照同日 5 分钟线 |
| after_close_zero_volume | 单独核对盘后零量记录，不把它当成收盘那一分钟 |
| close_mismatch | 对照当日同口径日线，保留原价和差异 |
| close_unverified 或 audit_unavailable | 核实日线是否可读、模型是否提供质量检查 |想让 AI 帮你整理结果，可以复制这段话。

```plain text
用 bigqmt-bridge-data 只读查询国信 1690 上 600519.SH
在 20261218 的 1 分钟线、5 分钟线和未复权日线。
把原始结果分别保存到新目录 quotes-check。
列出首尾时间、缺失和重复时标、收盘价差异及质量提示。
不补下载、不查询账户、不改原始记录。
```

### 3. 确认缺口后再申请补线

下面这一步会请求终端下载历史数据。 仅当用户已授权、运行中的国信模型在 paths 声明 /quotes/backfill，且该日有可核对的日线时执行。一次指定一只沪深股票和一个已收市交易日。终端可能同时补入该股票更早的历史数据。

```powershell
python -B -X utf8 $gx backfill $code --date $day --period both --wait 30
```

both 表示回读 1 分钟和 5 分钟两个周期。客户端先检查缓存，确有缺口才请求下载 1 分钟基础数据，随后从终端重新读取两个周期。普通查询和健康检查不会触发补线。

* state=cached 表示已有数据通过检查，没发起新下载。
* state=submitted 表示已调用下载接口。对照 before 和 after，检查 verified 是否为 true。超时后先只读复查，避免反复申请。
* 若你的程序严格要求分钟时间戳齐全，还要逐周期查看 full_grid。例如，尾盘只缺 14:58 或 14:59 中的一个或两个时标，保留了 15:00 且全部 48 个五分钟窗口的价量都吻合时，可能通过核验但网格仍不完整。保留这些缺失标记，不自行补造记录。
回到开头的例子，若最后一条仍停在 14:59，就算有 240 条记录，也不能把最后一条改成 15:00。在报告中列出缺失时点和日线差异，等拿到可核实的原始数据后再使用。

## 进阶　在通用项目里监听委托和成交回推

通用 1693 模型已加载并具备事件能力后，可以在外部启动一次限时监听。示例使用 SSE，去掉 --sse 则使用长轮询。只想取行情的读者可以跳过。

```powershell
python -B -X utf8 (Join-Path $demo 'example_events.py') --sse --seconds 20
```

收到心跳只能说明连接仍在。监听期间没有新事件时，不需要为了测试而下单。开发自己的监听程序，可以把下面的任务交给 AI。

```plain text
阅读生成项目里的 API.md 和 TRADING_AND_EVENTS.md。
基于现有客户端写一个只读监听程序，区分委托、成交和心跳。
业务处理成功后再保存游标，处理重复事件、断线和游标缺口。
用模拟事件验证部分成交不会重复记账，不连接真实柜台。
```

需要继续开发模型时，从技能目录的 docs/索引.md 查阅 19 个大 QMT 原生专题，再用 references/native-bridge.md 对照原生函数、HTTP 接口和外部调用方法。遇到委托回调和成交归属问题，先查 references/native-trading.md。

## 下载与相关资料

* [SkillHub 免费本地包](https://skillhub.cn/skills/yuhanbo758/bigqmt-bridge-data)
* [程序小店商品页](https://shop.sanrenjz.com/python/skill-%E7%94%A8%E4%B8%80%E5%8F%A5%E8%AF%9D%E6%90%AD%E8%B5%B7%E5%A4%A7QMT%E6%A1%A5%E6%8E%A5%EF%BC%8C%E8%A1%8C%E6%83%85%E4%B8%8E%E5%9B%9E%E6%8E%A8%E4%B8%80%E8%B5%B7%E6%8E%A5%E9%80%9A)
* [B 站实操视频（早期版本，安装路径以本文为准）](https://www.bilibili.com/video/BV1QwYq6GELv/?vd_source=247ac77d4ae7339ea06d0fec09aa8f70)
* [支付宝 SkillPay 订阅版](https://skillpay.alipay.com/shelf/product?productId=P0806000218831073&merchantCode=sanrenjz)
* [余汉波文档](https://docs.sanrenjz.com/)
* 开户开 QMT 可联系微信 yuhanbo758
