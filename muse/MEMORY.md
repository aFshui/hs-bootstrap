# MEMORY.md — 长期记忆

## 用户档案
- 姓名：樊少辉（陕西省韩城市西庄镇下甘谷村会计，2026 年新上任）；称呼偏好：让 AI 叫「爸爸」（2026-12-23 指定）
- 城市：陕西 · 韩城（西庄镇）
- 设备：苹果手机（iPhone，2026-12-30 确认）；华硕 ROG + AMD 平台；装 360 安全卫士、百度网盘、向日葵远程控制、VMware、代理工具；搜狗输入法、QQ 浏览器为主，常开豆包 / 抖音 / 汽水音乐；本机有 Codex、cc-switch、Photoshop，习惯用 AI 工具提效。
- 沟通习惯：喜欢先问原理再动手，问题偏「能力边界」类，注重合规与账号安全。
- 助手称呼：用户在 2026-12-29 初次设置时选定为「Muse」。
- Muse 手机登录（未解决）：2026-12-30 用户已在 iPhone 上装好 Muse App，邮箱登录时弹「出错啦 / 出现错误，请重试」；Wi‑Fi 与手机流量都试过仍失败，手机 Safari 也打不开 muse.ai；同日已核对手机填写邮箱与电脑端 Accounts Center 一致。Muse 公布可用地区不含中国大陆，用户在韩城，先用电脑端。

## 两条主线（同一台电脑上并行）
- 电商铺货 —— 微信小店为主、抖音为辅；品类覆盖男装 / 中老年装、百货、汽车用品、食品、五金。流程：采集整店 / 解析链接 → 标题过滤（违禁词、品牌词）→ 关键词库选品 → 批量上货 → 中通云打印打单发货。常用工具：云上货、小霸王采集、哇塞助手、如来解析、葫芦娃（微店截流）、雷电模拟器、scrcpy。
- 村务 —— 下甘谷村（西庄镇）；低保 / 特困 / 边缘家庭备案、人口动态与农户底册、干部工资、网格员花名册、值班表、土地延包与集体经济地租等材料。自己用 HTML + JS 做了村务综合管理系统。
- 交汇点：在村里组织电商培训（有报名表），把电商经验带回村务工作。

## 交互偏好（2026-11-03）
- 中文、结论先行、表格 / 列表、短句、不寒暄。
- 仓库/代码托管类问题：先自动扫描本机找 git 仓库的远程地址（C:/Users/11 下常见目录），不要求用户先给全名。已知本机仓库：`C:/Users/11/dashi-taskboard` → `chuspeeism/dashi-taskboard`。
- PR / issue 查询默认参数：state=open、按 updated 倒序、结果需含变更规模（additions/deletions/文件数）；列表接口不带变更规模时逐个取详情补齐；结果标注草稿（draft）和冲突（dirty）状态。
- 涨红跌绿、¥（CNY/RMB）。

## AI 个人档案（2026-11-15 安装）
- 唯一真源：GitHub 私有仓库 `aFshui/ai-profile`；本机工作副本 `C:/Users/11/ai-profile`。
- 每次会话开始先读 `AGENTS.md` → `MEMORY.md` → `profile/USER.md`（远端或本地副本），按其中规则工作，不要求用户重新介绍自己。
- 完成实质工作后按 `AGENTS.md` 第 3 节把新经验写回 `log/YYYY-MM.md`、`MEMORY.md`，并在本机 `git commit`；云端同步走 ego 浏览器网页通道（已登录 `aFshui`），连接器恢复后可切回 push。
- 2026-11-15 状态：`aFshui/ai-profile` 已是 Private，档案全部文件均已上云（含 Codex 接入文件、接入台账 `integrations/ENTRIES.md`、经验写回）；本机 `C:/Users/11/ai-profile` 已设 origin。GitHub 连接器为 `server-side` OAuth，当前 token 未登录（读写报 `token authentication failed`）；通道已定型为 ego 浏览器网页操作，不用再等连接器，也不需要用户再点授权。
- **接入版图**：`~/.codex/AGENTS.md`（Codex CLI）、`~/.claude/CLAUDE.md`（Claude Code）、WorkBuddy 用户级 MEMORY.md 都指向这份仓库；详见档案内 `integrations/CODEX.md`。接入新 AI 前先查它现有的全局规则文件，别假设「没接过」。
- **云资料库副本**：WorkBuddy 个人空间根目录存了完整快照文档 `https://www.workbuddy.cn/space/d/VCHE9gYFxCF2ai1DJmdiFz` 与仓库备份包 `https://www.workbuddy.cn/space/d/zHVmUlyfiD8WCaGGjngfv6`；静态镜像不自动更新，唯一真源仍是 GitHub。
- **本机 Codex 登录态**：`codex login status` = `API key configured`；`~/.codex/auth.json` 只有 `OPENAI_API_KEY`、无 OAuth tokens；`config.toml` 走 `127.0.0.1:3425` 本地代理 → 没有绑定 ChatGPT/OpenAI 账号，与网页版 Codex 登录态互不相干。
- **旧档案 `D:\AI-Profile` 已归档**：目录保留不删，但不要再跑它的 `scripts\setup.ps1`（会把全局入口改回 D 盘）；误跑后重跑 `C:\Users\11\ai-profile\scripts\setup.ps1 -Wire all` 修复。
- 本机 PowerShell 执行策略 Restricted 且 PATH 无 git；跑档案脚本需绕过执行策略或用绝对路径。
- **跨项目永久记忆（2026-11-21 起）**：知识库在 `D:\AI知识库`（Obsidian vault），是所有 AI 的日常记忆入口。每轮任务开始先读 `D:\AI知识库\00-入口\AGENTS读取协议.md`，按它读 2-4 页，别全库扫。项目细节在 `02-项目\`，偏好和红线在 `01-身份与偏好\`。每晚 22:00 自动写日记，每周日 23:30 自动复盘。

## 环境事实与通道经验
- **2026-11-16 免登录执行器**：WorkBuddy CLI 的 `/login` 与桌面端登录态不共享；改用本机 Codex CLI（`~/.codex` 凭据）可零登录、零浏览器地写文件并回 5 行回执。Codex `-s workspace-write` 在 Windows 经 `codex-windows-sandbox-service` 代写的文件 ACL 拒绝外部进程读取；用 `-s danger-full-access` + `-C cwd` + prompt 限定写范围。本机默认 `python`（3.13 嵌入式）没有 tkinter，打 GUI exe 必须用 `D:\Tools\python312tk`（Tk 8.6）。
- **2026-11-20 项目归档位置**：`D:\指挥官总文件夹\自动化达人` 放流程包、文档与快捷方式；运行数据仍在 `D:\抖音达人监控`（4.89 GB，运行中，不移动）。
- **本机做视频工具（2026-12-27）**：HyperFrames v0.9.26 `D:\bobovideo\hyperframes\node_modules\.bin\hyperframes.cmd`（HTML + GSAP 暂停时间轴逐帧渲染；`render <dir> -q high -o <mp4>`）；配音 `D:\Tools\python312\python.exe` 的 `edge_tts`；ffmpeg/ffprobe 在 `C:\Users\11\.workbuddy\tools\ffmpeg\bin`；本机没有可用的本地图像/视频生成模型。第一支 10 分钟视频工程 `D:\output\panda-gpt-video`；2026-12-28 短剧版《千禧年电脑往事》8 集 `D:\output\panda-gpt-video\episodes\ep01.mp4 … ep08.mp4`，封面 `episodes\covers_png\`，分集表/文案/发布节奏在 `episodes\分集方案.md`，半个月执行手册 `episodes\半个月计划.md`。HyperFrames `snapshot` 引用的 js 必须放项目目录内（`../` 会被拦截）。
- **抖音账号「心跳」**（抖音号 69122776044，2026-12-28 粉丝 36、获赞 37、关注 166）：头像 = 像素红心+金色心电波；简介「用AI重讲千禧年的电脑故事｜《千禧年电脑往事》连载中｜关注「心跳」追更不迷路」。ego 浏览器已登录 creator.douyin.com；发布走 Orca 自动化「抖音短剧《千禧年电脑往事》半个月计划」（12-29~01-11 每天 19:30）。上传页会弹定位权限，需 CDP 拒绝；描述里写 #AI 会被自动换成 #爱护大自然保护野生动物，AI 话题写 #人工智能。
- **第二个抖音号「旧电脑博物馆」**：ego lite 新配置 `Profile 2`（桌面快捷方式「旧电脑博物馆 - ego (lite)」），与心跳的 `Default` 配置隔离；ego 脚本一律显式 profileId；新号视频工程 `D:\output\old-pc-museum`。
