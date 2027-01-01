---
name: github-workflow
description: 在本机已配置好的 GitHub 环境（账号 shunqitian）里找开源项目、下载并校验 Release 安装包、把软件装到 D 盘、Fork/克隆/修改/提交推送代码、用 GitHub Pages 免费上线。当用户提到 GitHub、开源软件安装、Release / Assets、克隆仓库、Fork、提交推送、gh CLI、GitHub Pages，或"按 GitHub 流程装软件 / 改个项目上线"时使用本技能。
---

# GitHub 工作流（本机已配置，直接用）

## 本机环境（已就绪）

- GitHub 账号：`shunqitian`。`gh` 已登录（令牌存在 Windows 凭据管理器）；git 全局已配 `credential.https://github.com.helper = !D:\Software\gh\bin\gh.exe auth git-credential`。用 `gh auth status` 可确认，应显示 `Logged in to github.com account shunqitian`。
- 工具路径：`D:\Software\Git\cmd\git.exe`（Git 2.56.1.2）、`D:\Software\gh\bin\gh.exe`（gh 2.108.0）。两者已在用户 PATH；如果当前 shell 找不到，先执行 `$env:PATH = "D:\Software\gh\bin;D:\Software\Git\cmd;$env:PATH"`。
- 网络：到 github.com 的 HTTPS 时断时续。`git` 已全局设置 `http.sslBackend=openssl`（**不要改回 schannel**，本机会报 `SEC_E_NO_CREDENTIALS 0x8009030e`）。`gh` / API 偶尔超时：失败就重试 3~5 次（每次休眠 2~3 秒）；`api.github.com` 一般稳定。
- 下载工具：用 Python `urllib` 下载文件（本机 PowerShell/cURL 走 schannel 会报错）；含中文的 .ps1 要存为 UTF-8 with BOM。
- 磁盘规则：**所有软件和大文件只放 D 盘**：软件装 `D:\Software\<软件名>`，项目放 `D:\LobsterAI-Data\projects\<项目名>`，安装包缓存放 `D:\LobsterAI-Data\installers\<软件名>\`。C 盘只剩约 6GB，绝不要往 C 盘（用户目录、桌面、AppData）放大文件。

## 流程一：找项目

1. 用 `gh search repos "<英文关键词>" --sort stars --limit 10 --json fullName,stargazersCount,updatedAt,description`；或看 `https://github.com/trending`。搜索用英文关键词，结果按星标排序。
2. 判断是否靠谱：仓库是否官方（owner/repo 与官网/About 里的地址一致，同名搬运的要小心）、Star 数、最近提交/Release 时间、许可证（Apache-2.0 / MIT 可自用可商用；GPL 类商用先问用户）；用的时候报错先搜 Issues 关键词。
3. 提醒：绿色 `Code` → `Download ZIP` 下的是源码，不是安装包。

## 流程二：下载并安装带 Release 的软件

1. 查最新版资产：
   `gh api repos/<owner>/<repo>/releases/latest --jq '.tag_name, (.assets[] | .name + "  " + (.digest // ""))'`（失败重试）。
2. 选资产，认准「系统名 + 后缀」：
   - Windows：名字含 `windows` 和 `x86-64`、结尾 `.exe`、且**不含 `CLI`**；没有 exe 就用 `windows-x86-64.zip` 便携包。
   - macOS：`.dmg`；Android：含 `android` 和 `arm64` 的 `.apk`；`Source code` 不用管。
3. 下载到安装包缓存目录（Python urllib，失败重试）。直连失败时可临时用 `https://ghfast.top/` 前缀镜像，但**必须用 GitHub API 里的官方 digest 校验 SHA-256**。
4. 校验：SHA-256 与官方 digest 比对；`Get-AuthenticodeSignature` 确认签名 `Valid`。
5. 安装到 D 盘：
   - 能静默安装的用：`Start-Process <exe> -ArgumentList "/VERYSILENT","/SUPPRESSMSGBOXES","/NORESTART","/CURRENTUSER" -Wait`（Inno Setup 参数）。
   - 如果安装器被沙箱挡住写不了目录/注册表：改用同版本官方便携 zip，解压到 `D:\Software\<软件名>`，用 `WScript.Shell` 在开始菜单和桌面建 `.lnk` 快捷方式，在 `HKCU\Software\Microsoft\Windows\CurrentVersion\Uninstall\<软件名>` 写 `DisplayName`、`DisplayVersion`、`InstallLocation`、`DisplayIcon`、`UninstallString`。
6. 验收：核对 exe 版本号、数字签名、快捷方式目标是否存在。

## 流程三：没有安装包的项目（Skill / 脚本 / 源码）

- 先读 README（给用户中文摘要），按 README 操作；如果是给 AI 用的技能（目录里有 `SKILL.md`），放到对应技能目录，不要当普通软件安装。

## 流程四：Fork → 改 → 提交推送

1. Fork：`gh repo fork <owner>/<repo> --clone=false`。
2. 克隆到 D 盘：`git clone https://github.com/shunqitian/<repo>.git D:\LobsterAI-Data\projects\<repo>`。
3. 设提交身份（仓库级）：`git config user.name shunqitian`、`git config user.email 376306792+shunqitian@users.noreply.github.com`（或命令里用 `git -c` 临时传入）。
4. 改完 `git add -A` → 中文提交信息 `git commit -m "..."` → `git push origin <分支>`。老仓库默认分支可能是 `master`，新仓库是 `main`，先用 `git branch --show-current` 确认。
5. PowerShell 会把 git 的 stderr 显示成红字，只要看到 `old..new  branch -> branch` 即推送成功。

## 流程五：GitHub Pages 免费上线

1. 仓库须为 public。启用：
   `gh api -X POST repos/shunqitian/<repo>/pages -f "source[branch]=<分支>" -f "source[path]=/"`。
2. 等约 1 分钟，轮询 `gh api repos/shunqitian/<repo>/pages --jq .status` 变成 `built`；也可直接访问验证。
3. 访问 `https://shunqitian.github.io/<repo>/`，确认 HTTP 200 且内容是新版；用户看到旧内容就提示 `Ctrl+F5`。

## 安全红线

- 不向来历不明的项目填 API Key、账号密码、支付信息；不确定先停下来问用户。
- 不打印、不写文件保存 token；认证统一交给 `gh`。
- 公开动作（push、开 Pages、发链接、删仓库）先跟用户确认；破坏性命令先问。
- 已有项目：`https://github.com/shunqitian/2048`（中文深蓝版 2048），上线地址 `https://shunqitian.github.io/2048/`。

## 详细参考

- 视频解析 + 完整 SOP + 已落地进度：`C:\Users\18585\lobsterai\project\GitHub零基础保姆级教程_深度解析.md`（第七节 SOP、第八节状态）。
