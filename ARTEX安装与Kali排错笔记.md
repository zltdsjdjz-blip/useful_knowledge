# ARTEX 安装与 Kali 虚拟机排错笔记

> 整理自今天的对话，涵盖 ARTEX 安装、LLM 接入、中文输入法、终端操作四个主题。每节末尾加了"可以怎么用得更广"的延伸，方便你把这些知识用到别的地方。

---

## 1. ARTEX 安装（Docker 方式，Kali Linux）

### 核心流程
```bash
git clone https://github.com/BaaRai/ARTEX.git
cd ARTEX
./install.sh          # 选①全 Docker
docker compose logs artex | grep "Setup token"   # 取首次登录令牌
```
浏览器打开 `http://localhost:8787`，用令牌完成 `/setup`。

### 遇到的坑与解法

| 问题 | 原因 | 解法 |
|---|---|---|
| `permission denied ... docker.sock` | 用户刚加入 `docker` 组，当前终端未生效 | `sudo reboot`，或当前终端跑 `newgrp docker` 临时生效 |
| 安装中途误按 Ctrl+C 中断 | 终端里 Ctrl+C 是"中断程序"的固定含义 | 重新执行 `./install.sh`，Docker 会复用已下载/构建的层，不会从头来；密码等配置看 `.env` 里是否已生成，有就沿用 |
| `needrestart` 弹窗问要不要重启 NetworkManager | apt 装完检测到服务用了旧库 | 装的过程中不勾选，装完后找空闲时间整体 `reboot` 一次性解决 |
| 两个 build-only 镜像（`artex-worker`、`artex-egress-proxy`）不自动构建 | 它们是按任务临时拉起的服务，普通 `up -d --build` 不会碰 | 必须单独跑一次 `docker compose --profile build-only build artex-worker artex-egress-proxy` |

### 版本号判断
比较版本号要按"段"比，不能当小数比：`0.7.1` 比 `0.3.15` 新，因为第二段 7 > 3；"15"只是 0.3 系列里的第 15 个小版本号，不是"1.5"。

**延伸用法**：这条规则对所有遵循语义化版本（SemVer，`主版本.次版本.修订号`）的软件都适用——npm 包、Python 库、浏览器插件等。以后看到类似 "v2.10 和 v2.9 哪个新" 的疑惑，直接按"段"比较而不是整体当小数读，就不会搞错。

---

## 2. 给 ARTEX 接入大模型（LLM 配置）

### 关键字段含义
- **Base URL**：模型服务的"入口地址"。用官方 Anthropic Key 时留空；用中转站时填它给的地址，且 **Anthropic 格式不带 `/v1`**（ARTEX 会自动补 `/v1/messages`），OpenAI 格式才带 `/v1`。
- **代理**：只影响 ARTEX 发给模型的请求，不影响它对扫描目标的流量，能直连就留空。

### 踩过的坑：`endpoint URL host is not allowed`
ARTEX 出于安全考虑，模型地址的"拉取列表/测试连接"只允许访问公网地址。如果本地有代理把域名解析成内网/保留地址（比如 Clash 的 fake-ip），会被拦。
```bash
getent hosts 目标域名          # 先看解析到了哪里
# 若是内网地址，白名单放行：
echo 'ARTEX_LLM_PRIVATE_ENDPOINTS=域名:443' >> .env
docker compose up -d artex
```

### 踩过的坑：403 "this channel only serves official Claude Code CLI requests"
中转站的某些令牌按**用途分组**（比如专供 Claude Code CLI 用），拿去给别的第三方程序（如 ARTEX）调用会被拒。解法是换一把**通用 API 分组**的令牌，并用对应分组支持的模型名。

**延伸用法**：这个"按渠道限制用途"的做法在很多 AI 中转/代理服务里都常见（有的分"Agent 专用""IDE 插件专用""通用 API"）。以后任何第三方工具接入中转站报 403/401，先怀疑"令牌分组和客户端类型不匹配"，而不是先怀疑 Key 本身失效。

### Claude 模型选型参考（2026 年 9 月发布的 5.5 系列为准）
- **Opus 5.5**：综合能力最强，也最贵（约 $4/$20 每百万 token，输入/输出）。
- **Sonnet 5.5**：能力接近 Opus 5.5（部分任务如终端编程甚至反超），速度快 30%+，价格约 Opus 5.5 的一半（$2/$10）。日常任务性价比最高。
- **Opus 5 / Sonnet 5**：上一代，整体落后于 5.5 系列。

**延伸用法**：这套"旗舰 vs 中档模型"的权衡思路可以用在任何长期跑自动化任务的场景——先用便宜模型（如 Sonnet 5.5）打底，只有复杂度明显超出能力时才切到旗舰模型，能显著省预算。ARTEX 本身也支持给"规划器""执行器"分别配置模型，复杂推理交给贵模型、重复性执行交给便宜模型。

---

## 3. Kali 虚拟机中文输入法

### 安装与启用
```bash
sudo apt install -y fcitx5 fcitx5-chinese-addons fcitx5-frontend-gtk3 im-config
im-config -n fcitx5
sudo reboot
```
`fcitx5-configtool` 里确认"当前输入法"列表为：
1. 键盘 - 汉语（排第一，不激活，只是布局占位）
2. 拼音（排第二，实际用的输入法）

切换快捷键默认 **Ctrl+空格**。

### 常见坑
- 虚拟机里 Ctrl+空格有时被宿主机或 VM 软件拦截 → 在全局选项里改成 Ctrl+Shift 之类的组合键。
- 浏览器里打不出字但终端能 → 重启浏览器，因为浏览器要单独识别系统输入法环境。

**延伸用法**：`im-config` 和 `fcitx5-configtool` 的这套逻辑不只对中文有效，日文（Mozc）、韩文、越南文等输入法在 Linux 上的配置流程几乎一样——装对应的 addon 包，用 `im-config` 切默认框架，重登录生效。以后遇到任何"Linux 打不出某种文字"的问题，都可以按这个思路排查。

---

## 4. 终端基本操作（容易被误解的按键）

| 按键 | 在图形界面里 | 在终端里 |
|---|---|---|
| Ctrl+C | 复制 | **中断正在运行的程序**（装软件/下载时千万别按） |
| Ctrl+V | 粘贴 | 输入"下一个按键的原始字符"（会显示 `^V`，不是粘贴） |
| 终端正确的复制 | — | **Ctrl+Shift+C** |
| 终端正确的粘贴 | — | **Ctrl+Shift+V** / **Shift+Insert** / 鼠标中键 |

清空输错的一整行：**Ctrl+U**。

**延伸用法**：几乎所有基于 libvte 的终端模拟器（GNOME Terminal、Kali 自带终端、Terminator 等）都遵循这套快捷键规则，换一台 Linux 机器也通用。记住"终端的 Ctrl+C/V 和图形界面不是同一套"这一条，能避免以后反复误触中断正在跑的任务。

---

## 延伸想法：把这份笔记用起来的几个方向

1. **做成个人 Kali 速查表**：以后每次重装 Kali 虚拟机，直接照着"1、3"两节的命令跑一遍环境初始化脚本，省掉重新搜索的时间。
2. **写成一个 shell 脚本**：把 Docker 组、输入法安装、`.env` 初始化这几步整理成 `setup.sh`，下次换机器一键跑完。
3. **了解中转站计费和分组逻辑**：遇到 403/401 时，养成"先查分组和用途限制，再查 Key 是否过期"的排查顺序，这对任何 AI API 中转服务都适用。
4. **ARTEX 的下一步**：模型接通后，可以去看 README 里的"预算设置"（`ARTEX_TASK_BUDGET_TOKENS` 等）和"并发 worker 数"，在真正跑渗透测试任务前先把护栏设好，避免一次任务把预算或目标主机打爆。
