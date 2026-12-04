# Endstone Bot · 发行包

本仓库存放 **Endstone Bot 的官方加密发行包（PyArmor 混淆）**。开箱即用，下载对应 Python 版本的 wheel 放进服务端 `plugins/` 目录即可。

- 插件源码与文档：<https://github.com/BCZZB/endstone-bot>
- 当前版本：**4.3.0**

## 这是什么

一个给 **Minecraft 基岩版专用服务端（BDS + Endstone）** 用的假人机器人插件。假人不是游戏内 NPC，而是走 Bedrock 协议的真实客户端——能登录、出生、聊天、传送、断线重连，坐标持久化。

| 特性 | 说明 |
|------|------|
| 纯协议实现 | RakNet / NetherNet 传输、OIDC 离线登录、AES-GCM 加密会话，不依赖行为包 |
| 双传输自动探测 | BDS 1.26.60 起移除 RakNet 改走 NetherNet，插件自动识别，无需手动切换 |
| 断线自愈 | 每个假人独立线程，服务端重启后指数退避自动重连，原地复活 |
| 命令 + GUI 双通道 | `/bot` 图形表单，也可纯命令操作 |
| 版本自检 | 启动输出一行自检结论，`/bot doctor` 查看逐条明细（版本是否装对、系统是否满足） |
| 加密发行 | PyArmor 混淆，源码不随包分发 |

## 能用范围（重要，先看这里）

### ✅ 支持

| 项目 | 范围 |
|------|------|
| 基岩服务端（BDS） | **1.26.10 ~ 1.26.63**，含 1.26.51.1（协议 2193）、1.26.63.1（协议 2225）；协议号动态探测，不写死 |
| Endstone | **0.11+**（实测 0.11.11 / 0.11.16 均可用） |
| Python | **3.11 / 3.12 / 3.13 / 3.14 / 3.15**，与 BDS 内置 Python 版本一致 |
| 操作系统 | **Windows 与 Linux 均支持**（每个 wheel 同时含两套原生运行时） |
| 架构 | x86_64 |
| 传输 / 依赖 | RakNet 直接可用；NetherNet（BDS ≥1.26.60）需 **Node.js 18+** |
| 加密库 | cryptography ≥ 41 |

### ❌ 不支持

- **基岩版 1.21.x 及更早**（协议 ≤944）：旧版登录链，本客户端只实现 1.26.10+ 的 OIDC 离线登录。
- **Java 版**：仅基岩版。
- **正版验证服务器**：必须在 `server.properties` 关闭 `online-mode` 与 `allow-list`（见下方前置条件）。
- 非 x86_64 架构（如 ARM）未提供编译运行时。

> 判断能否使用最简单的方法：装好后看启动日志的 `版本自检`，全部正常即可；或进服执行 `/bot doctor`。

### 兼容性实测记录

| BDS 版本 | 协议号 | 登录 | 出生 | 聊天 | 传送 | 保活 |
|----------|--------|------|------|------|------|------|
| 1.26.63.1 | 2225 | ✅ | ✅ | ✅ | ✅ | ✅（NetherNet） |
| 1.26.51.1 | 2193 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 1.26.44.3 | 2168 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 1.26.32.2 | 1001 | ✅ | ✅ | ✅ | ✅ | ✅ |
| 1.21.x | ≤827 | ❌ 旧版登录链 | — | — | — | — |

## 安装

### 前置条件

1. 关闭正版验证 —— `server.properties` 中**两项都必须为 `false`**（否则 BDS 不启动）：
   ```properties
   online-mode=false
   allow-list=false
   ```
   > ⚠️ 关闭后任何人都能用任意名称进服，请只在自己的服务器/内网使用。
2. 确认 Python 版本：在服务端执行 `python -V`（必须与 BDS 内置 Python 一致）。
3. 若 BDS ≥ 1.26.60 走 NetherNet，安装 Node.js 18+（推荐 24）。

### 下载对应文件

| 你的 Python 版本 | 下载文件 |
|------------------|----------|
| 3.11 | `endstone_bot-4.3.0-cp311-cp311-manylinux_2_17_x86_64.win_amd64.whl` |
| 3.12 | `endstone_bot-4.3.0-cp312-cp312-…whl` |
| 3.13 | `endstone_bot-4.3.0-cp313-cp313-…whl` |
| 3.14 | `endstone_bot-4.3.0-cp314-cp314-…whl` |
| 3.15 | `endstone_bot-4.3.0-cp315-cp315-…whl` |

每个文件同时支持 Windows 与 Linux，无需再区分系统。装错 Python 版本 pip 会提示 `not a supported wheel`。

### 安装步骤

1. 把对应 wheel 放进 BDS 的 `plugins/` 目录。
2. 重启服务端。
3. 看启动日志出现 `[Bot] 版本自检：全部正常` 即安装成功。

也可手动安装：
```bash
pip install endstone_bot-4.3.0-cp311-cp311-manylinux_2_17_x86_64.win_amd64.whl
```

## 使用方法

进服后输入 `/bot` 打开图形菜单，或直接用命令：

| 命令 | 说明 |
|------|------|
| `/bot` | 打开 GUI 主菜单 |
| `/bot spawn <名称>` | 在脚下召唤假人 |
| `/bot remove <名称\|all>` | 删除假人（`all` 需 OP） |
| `/bot list` | 列出假人、在线状态与坐标 |
| `/bot tp <名称> <玩家>` / `<x> <y> <z>` | 传送到玩家或坐标 |
| `/bot here <名称>` | 传送到你身边 |
| `/bot say <名称> <消息>` | 让假人发言（≤256 字符） |
| `/bot status` / `/bot doctor` | 查看配置、传输方式与版本环境自检 |
| `/bot check` | 重新检测是否关闭正版验证 |
| `/bot reload` | 重载配置（管理员） |

示例：
```
/bot spawn TestBot      # 在脚下召唤
/bot here TestBot       # 传送到身边
/bot say TestBot 你好    # 发言
/bot doctor             # 自检
/bot remove TestBot     # 删除
```

## 常见问题

**启动报缺少 `pyarmor_runtime`？** 说明装到了旧版（4.2.0）或不完整包，重新下载本仓库 4.3.0 的对应版本。

**`/bot doctor` 显示"版本错配"？** 包元数据与插件层版本不一致，重新下载匹配版本的 wheel 覆盖安装。

**假人连不上 / 反复掉线？**
1. 确认 `online-mode=false` 且 `allow-list=false`；
2. 确认 BDS 版本在 1.26.10+；
3. 若 BDS ≥1.26.60（NetherNet），确认 Node.js 18+ 已装。

**NetherNet 卡住？** UDP 7551 可能被防火墙拦截，放行端口或设 `nethernet_signaling: "http"`（配置在 `plugins/bot/config.json`）。

## 版本历史

- **4.3.0**：纯协议客户端；双传输自动探测；新增版本与系统兼容性自检；修复 4 项 bug（协议号写死、坐标不持久化、实体包污染坐标、兜底协议号为 0）。
- 4.2.0：PyArmor 加密发行包（已被 4.3.0 取代）。

## 开源边界

加密发行包不含源码。命令、GUI、配置、假人管理等插件层源码在公开仓库（MIT），闭源协议核心单独分发。只想使用的话，下载本仓库 wheel 即可，无需关心源码。
