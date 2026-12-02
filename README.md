# 大肥鱼 QQ Bot · 部署与运维工具包

> ## ⚠️ 免责声明（先读这一段）
>
> **本项目仅供学习交流与技术研究，不构成任何形式的服务承诺。**
>
> - 使用 NapCat 等第三方客户端接入 QQ，**可能违反《腾讯 QQ 软件许可及服务协议》**，存在账号被限制、封禁、冻结的风险。
> - **请务必使用小号**，不要用主号或任何有重要联系人、资料、支付信息的账号。
> - 本项目作者不对使用过程中产生的**账号封禁、数据丢失、隐私泄露、财产损失或任何法律后果**承担责任。
> - 请勿将本项目用于群发广告、骚扰他人、冒充他人身份、绕过平台风控或其他违法违规用途。
> - 使用者应自行确认所在地区法律法规及平台条款的要求，**风险由使用者自行承担**。
>
> 如果你不能接受以上任何一条，请立即停止使用并删除本仓库相关内容。

把「大肥鱼」这类角色人格接进 QQ，让它像真人一样聊天：有记忆、会发表情包、能自己刷抖音、可以在群里被 @ 回应，还会在节气/节日当天自己发一条 QQ 空间说说、顺手改个签名（v1.1 新增）。

这个仓库不是一个新的聊天框架，而是**一套把现成组件粘起来、并解决它在 Windows 上长期挂机时各种「又掉线了」问题的工具与补丁**。主力运行时是 [DeepSeek Harness](https://github.com/deepseek-ai) 的插件 `dsh-fish-soul`，QQ 通道走 [NapCat](https://github.com/NapNeko/NapCatQQ)（OneBot 11）。

> 只想看费用请翻到 [docs/cost.md](docs/cost.md)；只想部署请直接看 [docs/deploy.md](docs/deploy.md)。

---

## 1. 整体架构

```
┌──────────────┐   OneBot 11 (正向 WS)   ┌──────────────────────────┐
│   NapCat     │ ◀─────────────────────── │  DeepSeek Harness (DSH)  │
│ (注入 QQNT)  │                         │  └─ dsh-fish-soul 插件    │
│  127.0.0.1   │ ──────────────────────▶ │       ├─ 人格卡 / 记忆    │
│  :6099 WebUI │   QQ 消息 / 图片 / 语音   │       ├─ 表情包 _stickers │
│  :6200 WS    │                         │       ├─ 抖音/ B 站      │
└──────────────┘                         │       └─ 主动开口 / 养成  │
        ▲                                └──────────────────────────┘
        │ 守护脚本（计划任务，每 5 分钟）
        │  · 检查 6099 / 6200
        │  · 缺 NapCat 就拉起（单实例保护）
        │  · 全屏游戏时什么都不做
        └─ 开机自启：DSH + 守护脚本
```

- **NapCat** 负责「真的登录 QQ」：把 QQNT 客户端注入，暴露 OneBot 11 接口。
- **DSH + dsh-fish-soul** 负责「她是谁」：人格、按人记忆、好感/养成、表情包、抖音、主动开口。
- **本仓库的脚本** 负责「别死」：开机自启、掉线拉起、扫码页面、每日换会话、表情包导入。

## 2. 目录

| 路径 | 作用 |
|---|---|
| `install.ps1` | **一键安装**：复制脚本、改路径、生成无窗口启动器、注册计划任务（可选打补丁） |
| `AGENTS.md` | 给 AI 代理的安装/运维指南（把它丢给你的 coding agent，能自动跑到扫码那步） |
| `scripts/guard/` | 守护脚本：单次检查、隐藏运行、注册计划任务 |
| `scripts/napcat/` | 启动 NapCat、二维码扫码页面、快速登录与重登 |
| `scripts/session/` | 每天 05:00 换会话（控制 token 成本） |
| `scripts/stickers/` | 把表情包目录导入 `_stickers`（自动改名/压缩大 GIF） |
| `patches/fish-soul/` | 给 `dsh-fish-soul` 打的两个可选补丁：①她自己找表情包（图库优先，再 Bing 搜图）②每天发一条 QQ 空间说说 + 改签名 |
| `examples/` | `fish-soul-config` 示例、NapCat OneBot 示例、人格卡模板（都做了脱敏） |
| `docs/` | 部署步骤、费用估算、故障排查 |
| `requirements.txt` | Python 可选依赖：`qrcode`（扫码页）、`pillow`（压大 GIF） |

## 3. 前置条件

- Windows 10/11（脚本按 PowerShell 5.1 + 计划任务写的，无额外依赖）
- QQ NT 客户端（9.9.x 即可；4.x/旧版 QQ 不适用）
- 一个**小号**（强烈建议，见第 7 节合规说明）
- DeepSeek Harness（跑 `dsh-fish-soul`），或愿意改用 AstrBot + 大肥鱼配置包的等价方案
- Python 3.10+（只给扫码页面、导入脚本用；`pip install -r requirements.txt`）

### 3.1 需要你自己准备的东西（仓库里没有）

| 东西 | 说明 |
|---|---|
| QQ 小号 | 单独养一个，别用主号（见第 7 节合规说明） |
| 大模型 API Key | DeepSeek 或智谱 GLM，填进 DSH 的 provider 配置 |
| 人格卡 | `examples/persona.example.json` 是空壳模板；真正的人格按你的角色写，导入 fish-soul 的设置页 |
| 表情包 | 仓库不打包图片；用 `scripts/stickers/import_stickers.py` 把自己的图导进 `_stickers` |
| NapCat | 从官方 Releases 下（`NapCat.Shell.Windows.OneKey.zip`），本仓库不重复分发 |
| DSH + dsh-fish-soul | `dsh plugin --profile desktop add dsh-fish-soul` 安装 |


## 4. 快速开始

### 4.0 一键安装（推荐）

先把 NapCat 解压到纯英文路径（见 4.1 第 1–2 步），然后：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File install.ps1 `
    -NapCatDir 'D:\NapCat' `
    -QqDir 'C:\Program Files\Tencent\QQNT' `
    -TargetUin '你的小号QQ'
```

它会做：环境检查 → 把 `start_napcat.bat` / `qr_portal.py` / `napcat_relogin.py` / `guard\` 复制到 `-NapCatDir`
→ 改写 bat 里的 QQ 路径 → 生成无窗口启动器 `guard\guard_hidden.vbs`
→ 注册计划任务 `DafeiyuGuard`（每 5 分钟兜底）→ 打印剩下必须人工做的步骤。

加 `-SkipTask` 不注册计划任务、加 `-SkipPatch` 不打 fish-soul 补丁、加 `-PortalPort 6211` 换扫码页端口。

只想让 AI 帮你装？把仓库地址和 `AGENTS.md` 丢给你的 coding agent，它会按里面的清单跑到「扫码」那一步停住。

### 4.1 装 NapCat 并注入 QQ

1. 从 [NapCat Releases](https://github.com/NapNeko/NapCatQQ/releases) 下 `NapCat.Shell.Windows.OneKey.zip`
2. **解压到纯英文路径**（例如 `D:\NapCat`）。中文路径会导致注入失败：
   `Error: Cannot find module '...\resources\app\loadNapCat.js'`
3. 用 `scripts/napcat/start_napcat.bat` 启动（把里面的路径改成你自己的）
4. 浏览器打开 `http://127.0.0.1:6099`，用 QQ 扫码登录

> 启动 NapCat 必须**脱离启动它的终端进程树**。在自动化脚本里直接 `& NapCatWinBootMain.exe` 会「进程活着但 6099 永远不监听」，正确做法是用 WMI 分离启动：
>
> ```powershell
> Invoke-CimMethod -ClassName Win32_Process -MethodName Create -Arguments @{
>     CommandLine = 'cmd.exe /c start "" /min D:\NapCat\start_napcat.bat'
>     CurrentDirectory = 'D:\NapCat'
> }
> ```

### 4.2 让 fish-soul 连上 QQ

1. 在 NapCat 后台的「网络配置」里加一个 **WebSocket 服务器**：`127.0.0.1:6200`，消息格式 `array`（可直接抄 `examples/napcat-onebot.example.json`）
2. 装插件：`dsh plugin --profile desktop add dsh-fish-soul`
3. 填配置（`~/.dsh/fish-soul-config.json` 或设置页）：

```jsonc
{
  "masterQqUin": "你的大号",
  "qq": {
    "enabled": true,
    "wsUrl": "ws://127.0.0.1:6200",
    "accessToken": "",
    "allGroups": false,
    "groupAllowList": ["123456789"],
    "callNames": ["小鱼", "大肥鱼"]
  }
}
```

4. 导入人格卡（见 `docs/deploy.md` 第 5 节；本仓库不附带人格文本，避免版权问题）

### 4.3 开机自启 + 掉线自愈

```powershell
# 1) 计划任务：每 5 分钟跑一次守护（无窗口）
schtasks /Create /TN "DafeiyuGuard" /TR 'wscript.exe "D:\NapCat\guard_hidden.vbs"' /SC MINUTE /MO 5 /F

# 2) 启动文件夹放两个快捷方式：DSH 本体 + 守护
#    （放到 shell:startup 里即可，开机登录后自动跑）
```

`scripts/guard/register-task.ps1` 里有完整参数和说明。

### 4.4 让她自己发说说 / 改签名（可选，v1.1）

`patches/fish-soul/` 里的第二个补丁会每天 9 点后检查一次：如果今天还没发过，就让她按当天的节气/节日（小雪、冬至、立冬、除夕、中秋……）和最近的记忆写 1–2 句，发一条 QQ 空间说说（默认好友可见），同时把个性签名换成同一条里给的那句。

```powershell
python patches\fish-soul\apply_patches.py      # 打补丁
python patches\fish-soul\apply_patches.py --revert  # 还原
```

打完要重启 DSH。想改行为不用改代码，在 `soul.db` 的 `kv` 表里写 `feed.config`：

```json
{"enabled": true, "hour": 9, "ugcRight": 4, "setSignature": true}
```

`ugcRight`：`1` 公开、`4` 好友可见（默认）、`16`/`128` 指定好友可见（需 `target_uins`）。临时关掉就写 `{"enabled": false}`。

注意：她只会**新增**说说，不会删旧的；`get_qzone_msg_list` 这个接口在 NapCat 上不可用（返回「响应不完整」），所以列表要去手机 QQ 空间看。

### 4.5 密码登录（可选，v1.3）：掉线后完全不用扫码

QQ 重建内部子进程会把「快速登录票据」一起清掉，之后只能扫码。存一份小号密码，守护就能在快速登录失效时自动用 `QQLogin/PasswordLogin` 登回去：

```powershell
# 交互式输入密码，不回显；存成 DPAPI 密文
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\napcat\set-qq-password.ps1 -NapCatDir D:\NapCat
```

- 密文位置：`<NapCatDir>\secrets\qq_pwd.dpapi`，**DPAPI 当前用户作用域**，换 Windows 用户/换机器都解不开；已在 `.gitignore` 里。
- 守护顺序：快速登录 → 密码登录 → 整树重启后再试 → 都不行才开扫码页 + 托盘气泡。
- 如果 QQ 风控要求短信验证，密码登录会失败，并把一次性验证链接写到 `<NapCatDir>\last_captcha.txt`；这种情况直接扫码更快。
- 只在**小号**上用。密码登录同样是第三方客户端，违反腾讯协议的风险不变；如果账号被风控要求设备验证，密码登录也会失败，那时仍然要扫码。

### 4.6 开机就自动登上（可选，v1.3.9）

4.5 解决的是「掉了之后能自己爬回来」，但**开机那一轮**仍然会卡在扫码：QQ 重建后快速登录票据表里没有小号，密码登录又常撞风控。

NapCat 在启动 QQ 时会读两个环境变量，直接走快速登录：

| 变量 | 值 |
|---|---|
| `NAPCAT_QUICK_ACCOUNT` | 机器人小号 QQ（纯数字） |
| `NAPCAT_QUICK_PASSWORD_MD5` | 密码明文按 UTF-8 取 MD5，32 位小写 |

`scripts\napcat\start_napcat.bat` 在拉起 `NapCatWinBootMain.exe` 之前，若发现 `<NapCatDir>\secrets\quick_login.env` 就先 `call` 它。生成方式：

```powershell
# 存 DPAPI 密文（守护用）+ 生成快速登录 env（开机用）
powershell -NoProfile -ExecutionPolicy Bypass -File scripts\napcat\set-qq-password.ps1 `
  -NapCatDir D:\NapCat -Uin 1000000000 -QuickLogin
```

- env 里是**明文 MD5**，等同于密码的 API 凭据；脚本会自动把 ACL 收紧到当前 Windows 用户，`secrets/` 也已在 `.gitignore` 里。
- 生效前提：启动前 QQ 必须完全没在跑。`start_napcat.bat` 检测到已有 `QQ.exe` 会直接退出，env 根本不会生效。
- 快速登录仍依赖 QQ 那边的「记住密码」票据；票据被清掉时会自动退到密码登录（见 4.5），再不行才扫码。

## 5. 费用（一句话版）

| 项目 | 费用 |
|---|---|
| 大肥鱼人格 / 表情包 / fish-soul 插件 | 0 元（开源） |
| QQ 通道（NapCat） | 0 元，但违反腾讯协议、有封号风险 |
| 模型（DeepSeek `deepseek-flash`） | 约 **0.002–0.005 元/轮**，50 轮/天 ≈ 0.1–0.25 元/天 |
| 模型（智谱 `glm-5.3-flash`，新用户赠送额度内） | 0 元，2000 万 token ≈ 400–700 轮 |
| 语音（Edge TTS） | 0 元；云端 TTS 按分钟计费 |
| 机器 | 你的电脑得一直开着 |

**真正决定花多少的是「每轮上下文长度」**：同一轮对话，缓存命中 0.001 元、全未命中 0.05 元，差 50 倍。
详细测算见 [docs/cost.md](docs/cost.md)。

## 6. 日常运维

> 她和群里的机器人对刷停不下来？`fish-soul-config.json` 里 `qq.burstLimit` 默认 15（一次接话最多连着说 15 条），`qq.burstCooldownMinutes` 默认 10（说完冷却 10 分钟才能再开口）；改成 `3` 更安静，`0` 表示不限。

> 某个功能突然不吭声了？可能撞上了每日熔断（v1.3.10）。`llm.js` 每次调模型前先查当天 `usage.<date>`：单个功能超 **150 次调用** 或 **20 万 token**，或全天合计超 **50 万 token**，该功能当天就直接不调了（各调用方都有兜底，不报错）。日志里会出现 `[fish-soul] 熔断：…`，`/diagnose` 的 `lastError` 也能看到。阈值在 `fish-soul-config.json` 的 `tokenGuard` 段改，`enabled: false` 可整体关掉。

| 想做的事 | 怎么做 |
|---|---|
| 看她最近说了什么 | DSH 会话列表 → 对应 QQ 聊天 |
| 改人格 | 编辑 `~/.dsh/fish-soul/persona.json`，或调用 `POST /api/plugins/fish-soul/persona/apply` |
| 加表情包 | 把图丢进 `~/.dsh/fish-soul/workspace/_stickers/`，文件名就是她发图时的「名字」 |
| 清缓存/省钱 | 跑 `scripts/session/rotate_session.py`，让她下一条消息开新会话 |
| 看她花了多少 | DeepSeek 控制台的用量页；本地看 `~/.dsh/.dshw-usage.json`（只有余额差） |
| 临时停掉她 | 停 NapCat（她收不到消息），或把 `qq.enabled` 设 false |
| 让她今天别发说说 | `kv` 里写 `feed.config = {"enabled": false}`，或把她当天要发的 `feed.last` 改成今天 |
| 看她发过的说说 | 手机 QQ 空间；本地 `kv` 的 `feed.history` 只留最近 30 条生成记录 |
| 她掉线了 | 看 `<NapCatDir>\guard.log`；v1.2 起需要扫码时会弹**托盘气泡**（不抢焦点），扫码页 http://127.0.0.1:6210 |

## 7. 合规与风险（务必读）

- **个人 QQ 接机器人违反腾讯用户协议**。用协议端/hook 登录有被风控、冻结、封号的可能；本项目默认只建议用小号，且不与重要账号同设备登录。
- **微信同理**：微信没有官方群机器人接口，个人微信自动化同样违规。企业微信/公众号客服是合规路线，但只能覆盖企微群或一对一。
- 人格、表情包素材多为同人二创，**转载/二次分发前请确认原作者许可**。
- 本项目只包含「胶水代码」，不包含任何官方客户端、模型权重、人格文本或表情包素材。

## 8. 已知坑（都踩过）

1. NapCat 目录不能带中文
2. 从脚本子进程启动 NapCat → 6099 不监听；必须 WMI 分离启动
3. PowerShell 5.1 读**无 BOM** 的 UTF-8 脚本会把中文路径读成乱码 → 写 `.ps1` 用 `Set-Content -Encoding UTF8`（带 BOM）
4. 快速登录/扫码卡在 `qrcode_scanned` → 重启一次 NapCat 通常能过
5. 两个 QQ 实例同时跑（重复拉起）→ 登录态被顶掉、频繁要扫码；**启动前必须检查单实例**
6. NapCat 从启动到 6099 监听要 **2–3 分钟**，等待窗口别设太短
7. 群消息收不到 ≠ 白名单问题，先重启一次 QQ 客户端
8. `wscript.exe start_napcat_hidden.vbs` 在 QQ 完全没运行时会把 wscript 挂住、拉不起 NapCat（v1.3.7 踩过，v1.3.8 改回 `cmd /c start "" /min start_napcat.bat`，起来后由 guard 自动隐藏那个控制台窗口）
9. `get_supported_actions` 在 NapCat 的 Debug 适配器上返回 0 条，不要用它判断能力；`send_qzone_msg` / `set_self_longnick` 是实测可用的
10. `send_qzone_msg` 的 `ugc_right` 只认 `1/4/16/64/128`，乱填会失败；`get_qzone_msg_list` 不可用（响应不完整）

## 9. 参考

- [NapCatQQ](https://github.com/NapNeko/NapCatQQ)
- [dsh-fish-soul](https://github.com/Britneycode/dsh-fish-soul)
- [AstrBot](https://github.com/AstrBotDevs/AstrBot)
- [大肥鱼配置包](https://github.com/zexuanw958-svg/dafeiyu-config-pack)（人格/插件，MIT）
- [diwer/ai-biaoqingbao](https://github.com/diwer/ai-biaoqingbao)（表情包，作者声明 AI 二创）

## License

MIT（仅限本仓库脚本）。人格、表情包、QQ 客户端等第三方内容遵循各自许可。

**再次提醒**：MIT 只授予代码的使用许可，**不构成对使用行为的任何担保**。因接入第三方客户端导致的账号风险、平台处罚或损失，由使用者自行承担（详见文首免责声明）。

## 上传到 GitHub

```bash
git init
git add .
git commit -m "init: 大肥鱼 QQ bot 部署与运维工具包"
git branch -M main
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git push -u origin main
```

没装 git 的话，两个替代方案：

1. 到 github.com/new 建空仓库 → 点「uploading an existing file」→ 把本目录所有文件拖进去
2. 用 GitHub Desktop：Add local repository → 选本目录 → Publish repository

提交前建议再跑一遍「有没有把密钥/QQ 号带进去」的自查（见 `docs/troubleshooting.md` 最后一节）。
