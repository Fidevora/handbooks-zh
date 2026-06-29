# GitHub 使用手册

> 一本从零到进阶的 GitHub 实用手册。内容覆盖：基础概念、Git 命令、认证、协作流程，以及「超越软件仓库」的各类用法（写作、自动化、建站、项目管理、个人品牌等）。
>
> 适合：第一次用 GitHub 的新手，也适合想把 GitHub 用到极致的进阶者。
>
> **读完本卷你将能**：独立装好 Git 并完成认证、把项目托管到 GitHub、用分支与 Pull Request 协作、用 Actions 跑自动化、把代码以外的写作/建站/项目管理也搬上 GitHub，并避开新手最常踩的认证与国内访问坑。
>
> 📖 **图例约定**：⚠️ 警告/易错 ｜ 💡 经验/技巧 ｜ ✅ 成功的样子 ｜ 🌏 国内特别提示 ｜ 📖 概念解释。

---

## 目录

1. [GitHub 是什么](#1-github-是什么)
2. [注册与基础设置](#2-注册与基础设置)
3. [Git 基础（必备地基）](#3-git-基础必备地基)
4. [仓库（Repository）操作](#4-仓库repository操作)
5. [认证：PAT 与 SSH](#5-认证pat-与-ssh)
6. [分支与日常工作流](#6-分支与日常工作流)
7. [协作三件套：Issue / Pull Request / Fork](#7-协作三件套issue--pull-request--fork)
8. [团队协作规范](#8-团队协作规范)
9. [超越软件仓库的用法](#9-超越软件仓库的用法)
10. [GitHub Actions：免费云端自动化](#10-github-actions免费云端自动化)
11. [GitHub Pages：免费建站](#11-github-pages免费建站)
12. [安全与最佳实践](#12-安全与最佳实践)
13. [常见报错速查](#13-常见报错速查)
14. [进阶功能一览](#14-进阶功能一览)
15. [命令速查表](#15-命令速查表)
16. [中国大陆访问提示](#16-中国大陆访问提示)

---

## 1. GitHub 是什么

- **Git** 是一个「版本控制工具」，跑在你自己的电脑上，负责记录文件的每一次改动历史。
- **GitHub** 是一个「把 Git 仓库托管到云端」的网站平台，再加上协作、社区、自动化等一整套功能。

一句话：**Git 管版本，GitHub 管协作与托管。** 两者常一起用，但不是一回事。GitHub 的同类竞品还有 GitLab、Gitee（码云，国内）、Bitbucket。

**核心价值：**
- 代码 / 文档有完整的「时光机」，任何一次改动都能回退。
- 多人协作不会互相覆盖。
- 公开托管，全世界都能看到、贡献、引用。

---

## 2. 注册与基础设置

1. 打开 https://github.com ，用邮箱注册账号（用户名会出现在所有仓库地址里，建议起一个稳定、专业的名字）。
2. 建议立刻开启 **两步验证（2FA）**：`Settings(设置) → Password and authentication`。GitHub 自 2023 年起已对**所有在 GitHub.com 上贡献代码的用户**强制开启 2FA。
   - 用一个**身份验证器 App**（如 Microsoft Authenticator、Authy、1Password，或国内的腾讯/阿里身份验证器）扫码绑定，比短信更稳。
   - ⚠️ **绑定后会给你一组「恢复码（recovery codes）」，务必下载/截图存到安全的地方**（密码管理器或离线）。换手机、App 丢失时，恢复码是你唯一能登回账号的钥匙——丢了恢复码 + 丢了手机 = 账号基本锁死。
3. 完善个人资料（头像、简介），这是你的开发者「门面」。

**免费版能干什么：** 无限公开/私有仓库、无限协作者、每月一定额度的 Actions 自动化分钟数、Pages 静态建站。对绝大多数个人和小团队完全够用。

---

## 3. Git 基础（必备地基）

### 3.1 安装与首次配置

**第一步：装 Git（分平台）**

- **Windows**：到 https://git-scm.com 下载安装包，一路「下一步」即可；装完用开始菜单里的 **Git Bash** 敲下面的命令。
- **macOS**：终端输 `git --version`，若没装系统会弹窗提示安装；或先装 [Homebrew](https://brew.sh)（国内可换中科大/清华镜像加速）再 `brew install git`。
- **Linux**：`sudo apt install git`（Debian/Ubuntu）或 `sudo dnf install git`（Fedora）。

✅ **验证成功**：任意终端输 `git --version`，能打印出版本号（如 `git version 2.43.0`）就装好了。

**第二步：一次性配好（国内开发者「第一天 checklist」）**

下面这段**整段复制**到终端跑一遍，一劳永逸（把前两行换成你自己的信息）：

```bash
git config --global user.name "你的名字"          # 提交时记录的作者名
git config --global user.email "你的邮箱"          # 建议与 GitHub 账号邮箱一致
git config --global init.defaultBranch main        # 新仓库默认分支叫 main
git config --global core.quotepath false           # 让 git status 正常显示中文文件名（否则是 \344... 乱码）
git config --global core.autocrlf input            # 换行符：提交转 LF、检出不改（跨 Win/Mac 协作必备）
git config --global pull.rebase false              # 明确 pull 策略，消除新版 git 的 divergent 警告
git config --global credential.helper osxkeychain  # 仅 macOS：令牌存进钥匙串免重复输（Windows 装 Git 时自带 manager）
```

> 💡 这几行专治国内 mac 用户最常踩的三个坑：**中文文件名乱码、换行符 diff 爆红、每次 push 都要重输令牌**。换新电脑或带新人时，直接贴这一段。
>
> 几点说明，别配错：
> - **`credential.helper` 分平台**：macOS 用 `osxkeychain`；**Windows**（装 Git 时自带）用 `git config --global credential.helper manager`；**Linux** 用 `git config --global credential.helper "cache --timeout=3600"`（临时缓存）或装 `libsecret`。注意它**只在用 HTTPS + PAT 时生效**；若你最终用 SSH 认证，这行配了也用不上，可不配。
> - **`core.autocrlf` 只是兜底，真正权威是仓库级 `.gitattributes`**：跨平台团队最稳的做法是在项目根放一个 `.gitattributes` 写 `* text=auto`（必要时对特定二进制写 `-text`），把换行符规则**集中在仓库里**，而不是依赖每个人本地的全局 `autocrlf`（有人没配就会制造「整文件 diff」）。全局 `autocrlf input` 当作个人兜底即可。

### 3.2 理解四个「区域」

```mermaid
flowchart LR
    A[工作区<br/>你正在改的文件] -->|git add| B[暂存区<br/>挑出这次要提交的]
    B -->|git commit| C[本地仓库<br/>记入本地历史]
    C -->|git push| D[远程仓库<br/>GitHub]
    D -->|git pull| A
```

- **工作区**：你正在编辑的文件。
- **暂存区**：用 `git add` 挑出「这次要提交哪些改动」。
- **本地仓库**：`git commit` 后，改动正式记入本地历史。
- **远程仓库**：`git push` 后，同步到 GitHub。

> 上图是 GitHub 原生支持的 Mermaid 图，在 GitHub 网页/支持的编辑器里会自动渲染成流程图。

### 3.3 最常用的 7 个命令

```bash
git status              # 看当前有哪些改动（最常敲）
git add .               # 把所有改动放进暂存区
git add 文件名           # 只暂存某个文件
git commit -m "说明本次改动"   # 提交到本地仓库
git push                # 推送到 GitHub
git pull                # 拉取远程最新代码
git log --oneline       # 简洁查看提交历史
```

**写好 commit 说明**：用一句话概括「做了什么」，例如 `修复登录页空指针` 比 `update` 有用一百倍。

---

## 4. 仓库（Repository）操作

### 4.1 两种起步方式

**方式 A：先在 GitHub 建仓，再克隆到本地（推荐新手）**

1. GitHub 右上角 `+` → `New repository`，填名称、选 Public/Private、勾选生成 README。
2. 复制仓库地址，本地执行：

```bash
git clone https://github.com/用户名/仓库名.git
cd 仓库名
# 之后正常 add / commit / push
```

**方式 B：把已有的本地项目推上 GitHub**

```bash
cd 你的项目目录
git init                       # 初始化为 git 仓库
git add .
git commit -m "首次提交"
git branch -M main
git remote add origin https://github.com/用户名/仓库名.git
git push -u origin main
```

> **`origin` 是什么？** 它只是「远程仓库的默认昵称」，你完全可以起别的名字；`-u` 的意思是「记住本地分支和这个远程分支的对应关系」，设过一次以后直接 `git push` / `git pull` 就行，不用再带参数。`main` 是默认主分支名（旧仓库里可能叫 `master`，是同一角色的旧名）。

### 4.2 Public vs Private

- **Public（公开）**：任何人可见，适合开源、作品集、公开文档。
- **Private（私有）**：只有你和被邀请的人能看，适合商业代码、内部资料。免费版私有库数量不限。

> 经验：拿不准就先建私有，想公开随时可在 `Settings → General → Danger Zone` 切换。

### 4.3 .gitignore（必备）

新建一个 `.gitignore` 文件，列出「不想上传」的内容，例如：

```
node_modules/      # 依赖包，太大且可重装
.env               # 密钥/密码，绝对不能传
*.log              # 日志
.DS_Store          # macOS 系统文件
dist/              # 构建产物
```

GitHub 建仓时可一键选用各语言的标准 `.gitignore` 模板。

---

## 5. 认证：PAT 与 SSH

> ⚠️ 重要：GitHub 早已**不支持用账号密码推送代码**。你必须用下面两种方式之一。

### 5.1 个人访问令牌（PAT，最简单）

GitHub 提供两种 PAT，**新建一律用 Fine-grained（细粒度）**——它能精确到「只对某几个仓库、只给某几项权限」，更安全：

| 类型 | 权限粒度 | 推荐度 |
|---|---|---|
| **Fine-grained PAT** | 可限定到指定仓库 + 指定权限，强制设有效期 | ✅ 默认用这个 |
| **Classic PAT** | 按 scope 粗放授权（勾 `repo` = 你**所有**仓库全读写） | ⚠️ 仅少数旧 API 不支持 fine-grained 时才用 |

**创建步骤**：
1. `Settings → Developer settings → Personal access tokens → Fine-grained tokens` → `Generate new token`。
2. **Repository access** 选「Only select repositories」，只勾你真正要操作的库。
3. **Permissions** 里最小授权：只推代码，给 `Contents` → `Read and write` 即可。
4. 设一个较短的有效期（如 90 天），到期再换。
5. **令牌只显示一次，立刻复制保存。**

**第一次用它 `git push` 时**（新手最容易卡的地方，务必看）：
- 终端提示 `Username` 填 GitHub 用户名；`Password` 处**粘贴这个令牌**（不是你的登录密码）。
- ⚠️ 粘贴令牌时**终端不会显示任何字符**（连星号都没有），这是正常的安全设计，粘完直接回车即可——别以为没粘上而反复重试。
- 若没看到 Username/Password 提示，而是弹出了浏览器或图形登录窗，说明你装了凭据管理器，跟着窗口走即可，首次成功后会自动记住。
- 配过 [3.1 的 `credential.helper`](#31-安装与首次配置) 后，**只需输入一次**，以后自动免输。
- 令牌**过期后**再 push 会报 `Authentication failed`，此时先清掉旧的再重输新令牌：macOS 跑 `git credential-osxkeychain erase`（或在「钥匙串访问」里删掉 github.com 条目）。

> 原则：**一个令牌只为一件事服务，只给够用的最小权限和最短有效期。** 别图省事建一个万能 classic token 到处用——一旦泄露等于交出整个账号。

### 5.2 SSH 密钥（一劳永逸，推荐长期使用）

```bash
# 1. 生成密钥。建议设一个 passphrase（提示输入时别留空），给私钥再加一层保护
ssh-keygen -t ed25519 -C "你的邮箱"

# 2.（可选但推荐）把私钥加进 ssh-agent，这样即使设了 passphrase 也不用每次输
ssh-add ~/.ssh/id_ed25519

# 3. 复制公钥内容（.pub 才是公钥，私钥 id_ed25519 千万别外传）
cat ~/.ssh/id_ed25519.pub
```

4. 到 GitHub `Settings → SSH and GPG keys → New SSH key`，粘贴公钥。
5. 之后克隆改用 SSH 地址：`git clone git@github.com:用户名/仓库名.git`，从此推送免输密码。

```bash
# 测试是否成功
ssh -T git@github.com
```

✅ **成功的样子**：返回 `Hi <你的用户名>! You've successfully authenticated, but GitHub does not provide shell access.`——看到这句就是**成功了**；后半句 "does not provide shell access" 是正常说明，不是报错。

> 🌏 **国内常见坑**：很多网络（公司/酒店/校园）封了 SSH 默认的 22 端口，导致 `ssh -T` 卡死超时，新手误以为密钥配错而反复折腾。解决办法见 [第 16 章](#16-中国大陆访问提示) 的「SSH over 443」。

---

## 6. 分支与日常工作流

**分支（Branch）** 让你在不影响主线（main）的情况下开发新功能。

> 💡 现代 Git（2.23+）把「切分支」和「丢弃改动」拆成了更清晰的新命令：`git switch`（切换/新建分支）和 `git restore`（还原文件）。老命令 `git checkout` 一个人干两件事、容易误用。下面给出新写法，括注旧写法。

```bash
git switch -c feature-登录功能      # 新建并切换分支（旧写法：git checkout -b）
# ……改代码，add，commit……
git push -u origin feature-登录功能  # 把分支推到 GitHub

git switch main                     # 切回主分支（旧写法：git checkout main）
git merge feature-登录功能           # 把功能合并进来（注意：只动本地！）
git push                            # ← 关键：把合并结果同步到 GitHub，否则网页上看不到变化
git branch -d feature-登录功能       # 删掉用完的分支
```

> ⚠️ 新手最常见的困惑：`git merge` **只改本地**，合并完必须 `git push` 才会同步到 GitHub。少了这一步，你去网页看会发现 main 没变化。

**两种工作流，别混用：**
- **自己一个人、单机练习**：可以像上面那样在本地 `merge` 再 `push`。
- **多人协作（强烈推荐）**：**不要本地 merge**，而是把分支推上去，在 GitHub 网页发 **Pull Request（PR，详见 [第 7 章](#7-协作三件套issue--pull-request--fork)）** 让别人评审后再合并。PR 就是「请求把我的分支合并进去、并让人先审一遍」的入口；现在只需知道它是协作合并的标准方式。

**典型协作工作流：**
1. `git pull` 拉最新 → 2. 开分支干活 → 3. 提交并推送 → 4. 在 GitHub 上发 Pull Request → 5. 评审通过后合并 → 6. 删分支。

---

## 7. 协作三件套：Issue / Pull Request / Fork

### 7.1 Issue（议题）
用来记录 bug、提需求、讨论。不限于代码——任何「待办、问题、想法」都能开 Issue。可加标签（label）、指派负责人、关联里程碑。

### 7.2 Pull Request（PR，拉取请求）
把一个分支的改动「请求合并」到另一个分支。这是协作的核心：
- 别人可以 **Review（评审）** 你的代码，逐行评论。
- 可挂接自动测试（Actions），全绿才允许合并。
- 合并方式有三种：**Merge**（保留分支历史、生成合并提交）、**Squash**（把整个 PR 压成一个干净提交，最常用）、**Rebase and merge**（把每个提交逐一重放到主线、不产生合并提交——注意它会**改写每个提交的哈希**，原理见进阶卷 2.1）。

### 7.3 Fork（复刻）
把别人的仓库**复制一份到自己账号**。流程：
1. 在目标仓库点 `Fork`。
2. 克隆你 fork 的副本，改代码。
3. 发 PR 把改动贡献回原仓库。

这是参与开源项目的标准姿势。

### 7.4 ★ 实战合练：30 分钟从 0 到第一次成功

前面的命令都是「零件」，这一节是「装配图」——用一个练习仓库把整条链路一气呵成走一遍。**每步都给了「✅ 成功的样子」**，照着做不会卡。

> ⚠️ **开始前先备齐两样**：① 已按 [3.1](#31-安装与首次配置) 装好 Git 并配好身份；② **已按 [5.1](#51-个人访问令牌pat最简单) 建好一个 PAT 令牌**——第⑤步 `git push` 会立刻要它，没提前建好会卡在那里。先去建，再回来走下面。

```bash
# ① 确认 Git 装好、身份配好（见 3.1）
git --version
# ✅ 打印出版本号即可

# ② 在 GitHub 网页建一个仓库 hello-github（勾上 Create README），然后克隆到本地
git clone https://github.com/你的用户名/hello-github.git
cd hello-github
# ✅ 终端进入了 hello-github 目录，里面有 README.md

# ③ 改点东西
echo "我的第一行改动" >> README.md
git status
# ✅ 看到 README.md 显示为 modified（红色）

# ④ 暂存 + 提交
git add README.md
git commit -m "docs: 我的第一次提交"
# ✅ 显示 1 file changed

# ⑤ 推送（首次会要认证：用户名 + 粘贴 PAT，见 5.1）
git push
# ✅ 到 GitHub 网页刷新，能看到刚才那行改动——你成功了！

# ⑥ 开个分支、做个改动、推上去
git switch -c my-feature
echo "分支里的改动" >> README.md
git commit -am "feat: 分支练习"
git push -u origin my-feature
# ✅ GitHub 网页顶部会冒出黄色提示条 "Compare & pull request"

# ⑦ 点那个按钮发 PR → 在网页点 "Merge pull request" 合并
# ✅ 改动进入 main，分支可删

# ⑧ 把合并后的 main 拉回本地，收尾
git switch main
git pull
git branch -d my-feature
# ✅ 本地 main 也更新了，练习闭环完成
```

> 走通这一遍，你就已经掌握了 GitHub 80% 的日常。剩下的章节都是按需查阅。

---

## 8. 团队协作规范

一套小团队够用的约定：

**分支策略（轻量版 GitHub Flow）**
- `main`：永远保持可用、可发布。
- 每个功能/修复开一个分支，做完发 PR 合回 main。
- 大项目可加 `develop`（开发集成）和 `release/*`（发布）分支。

**Commit 信息规范（Conventional Commits）**

```
feat: 新增导出 Excel 功能
fix: 修复价格计算精度问题
docs: 更新 README 安装说明
refactor: 重构订单模块
chore: 升级依赖
```

**分支保护**：`Settings → Branches` 给 main 设规则——禁止直接 push、PR 必须有人 review、必须通过 CI 才能合并。

**代码所有者**：用 `CODEOWNERS` 文件（放在仓库根、`.github/` 或 `docs/` 目录）指定某些目录改动时自动请谁来 review。

---

## 9. 超越软件仓库的用法

GitHub 远不止「存代码」。凡是**需要「版本历史 + 多人协作 + 公开托管」的文本类工作**，它都能胜任。

### 9.1 写作与知识管理
- 用 Markdown 写博客、笔记、电子书，配 GitHub Pages 免费发布成网站。
- 大量技术书、教程、「awesome-xxx」资源清单整本托管在 GitHub。
- 个人 Wiki、读书笔记、**数字花园（Digital Garden）**。

### 9.2 项目管理（不一定关于代码）
- **Issues + Projects（看板）** 当任务管理工具用，做 bug 跟踪、需求排期。
- 用 PR 流程协作撰写法律条文、公司制度、政府文件——任何需要「版本 + 评审」的文本。冰岛曾用 GitHub 众包起草宪法。

### 9.3 个人品牌与简历
- 建一个**和用户名同名的仓库**，里面的 README 会显示在你的个人主页顶部，做成「个人名片」。
- 贡献绿格子（contribution graph）成了开发者的「软简历」。

### 9.4 数据与学术研究
- 公开数据集、论文复现代码、实验记录，方便引用与复现。
- 配合 **Zenodo** 可给仓库生成 DOI，正式发表数据集/软件。

### 9.5 配置备份（Dotfiles）
- 备份编辑器配置、shell 配置、各种模板，换电脑一键还原。

### 9.6 自动化（最被低估）
本质是**免费的云端定时任务引擎**——见下一章。

---

## 10. GitHub Actions：免费云端自动化

GitHub Actions 让你在云端自动跑脚本，**完全不写传统软件也能用**。常见用途：
- 代码自动测试 / 构建 / 部署（CI/CD）。
- 定时抓数据、爬虫、签到、发邮件、推送通知。
- 自动备份、生成报表。

**怎么用：** 在仓库里建文件 `.github/workflows/任意名.yml`。

**例：每天早上 8 点自动跑一个脚本**

```yaml
name: 每日任务
on:
  schedule:
    - cron: '0 0 * * *'   # cron 一律按 UTC。UTC 00:00 = 北京 08:00（中国全年无夏令时，恒成立）
  workflow_dispatch:       # 也允许手动点按钮触发

permissions:
  contents: read           # 最小权限：默认只读，需要写再单独提（现代 Actions 安全标配）

jobs:
  run:
    runs-on: ubuntu-latest
    timeout-minutes: 10    # 给个超时，防止卡死的任务烧光免费额度
    steps:
      - uses: actions/checkout@v4
      - name: 运行脚本
        run: |
          echo "在这里跑你的命令"
          # python script.py
```

> 📖 **读懂这段 YAML**：`on`=什么时候触发、`permissions`=给这次运行多大权限、`jobs`=要做哪几组活、`runs-on`=用什么系统的云电脑、`steps`=按顺序做哪些步、`uses`=借用别人写好的现成动作。
> **cron 的五个位置**依次是 `分 时 日 月 周`。`0 0 * * *` = 每天 0 点（UTC）。想改成北京每晚 22 点就写 `0 14 * * *`（22−8=14），可用 crontab.guru 可视化校验。注意：Actions 定时**不保证准点**，高峰期可能延迟，别用于精确计时。

**例：每次 push 自动跑测试**

```yaml
name: CI
on: [push, pull_request]

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '20' }
      - run: npm ci          # CI 里用 ci 不用 install：严格按 lock 文件、可复现、更快
      - run: npm test
```

> 密钥放在 `Settings → Secrets and variables → Actions`，在 yml 里用 `${{ secrets.名字 }}` 引用，**绝不要写进代码**。Actions 进阶（矩阵 / 缓存 / OIDC 免密钥部署 / 供应链防护）见进阶卷第 6 章。

---

## 11. GitHub Pages：免费建站

把仓库里的 HTML / Markdown 免费托管成网站。

1. 仓库 `Settings → Pages`。
2. 选择发布来源（某个分支的根目录或 `/docs` 目录）。
3. 访问地址为 `https://用户名.github.io/仓库名/`。

适合：个人主页、项目文档、博客（配合 Jekyll / Hugo / Docusaurus 等静态网站生成器）。**无需服务器、无需备案、完全免费。**

---

## 12. 安全与最佳实践

> 这是最容易踩坑、后果最严重的一章，务必看完。

- **绝不提交密钥**：API key、密码、`.env`、证书一律写进 `.gitignore`。一旦提交并 push，即使后来删除，历史里仍能找回——必须立刻**作废并更换该密钥**。GitHub 的 **Secret Scanning** 会自动告警，**Push Protection** 还能在你推送含密钥的提交时当场拦下（公开仓库免费；私有仓库的 Secret Scanning / 代码扫描 CodeQL 需 **GitHub Advanced Security**，属付费/企业功能）。
- **私有的就建私有库**：商业代码、客户数据用 Private。
- **善用 .gitignore**：从项目第一天就配好。
- **定期 pull**：多人协作前先拉最新，减少冲突。
- **commit 要小而频繁**：一个 commit 只做一件事，方便回退和 review。
- **开启 2FA + 用 SSH 或 fine-grained PAT**：保护账号安全，令牌按最小权限授予。
- **Dependabot**：`Settings → Code security` 开启，自动提醒依赖库的安全漏洞并发 PR 升级。
- 进阶安全（CodeQL 代码扫描、供应链、OIDC 免密钥部署、签名提交）见进阶卷第 8 章。

---

## 13. 常见报错速查

| 报错 | 原因 | 解决 |
|---|---|---|
| `Authentication failed` | 还在用密码推送 | 改用 PAT 或 SSH（见第 5 章） |
| `Updates were rejected` / `non-fast-forward` | 远程有你本地没有的提交 | 先 `git pull`，解决冲突后再 push |
| `Permission denied (publickey)` | SSH 密钥没配好 | 重新生成并添加公钥到 GitHub |
| `merge conflict` | 两人改了同一处 | 打开冲突文件，手动保留正确内容，删掉 `<<<<` `====` `>>>>` 标记，再 add + commit |
| `fatal: not a git repository` | 当前目录不是 git 仓库 | 先 `git init` 或 `cd` 到正确目录 |
| `Failed to connect to github.com port 443` / `Connection timed out` | 被墙 / 代理没生效 | 开代理并给 git 配代理，或 SSH 改走 443 端口（见第 16 章） |
| `ssh -T` 卡住、长时间无响应 | SSH 默认 22 端口被封 | 改用 SSH over 443（见第 16 章） |
| `SSL_ERROR` / `unable to access` | 网络中断或代理设置问题 | 检查代理是否开启，或改用 SSH |
| `warning: LF will be replaced by CRLF` / diff 显示整个文件全变了 | 跨平台换行符不一致 | 配 `core.autocrlf input`（见 3.1）+ 项目根加 `.gitattributes` 写 `* text=auto` |
| `File ... exceeds GitHub's file size limit of 100 MB` | 提交了大文件且已进历史 | 见下方「大文件误传补救」 |
| 误传了密钥 | 已进入历史 | **立刻作废并更换密钥**，再用 `git filter-repo` 清历史 |

**大文件 / 密钥误传补救**（注意：文件已在历史里，单纯删掉再 commit 没用，必须改写历史）：

```bash
brew install git-filter-repo                       # 安装工具（mac）
git filter-repo --strip-blobs-bigger-than 100M     # 从所有历史里剔除超 100M 的大文件
# 之后需要强推
git push --force-with-lease
```

> ⚠️ **改写历史是团队事故级操作**：`filter-repo` 重写后，**所有人的本地仓库都已与远程分叉**。强推后必须通知每一位协作者**重新 clone（或硬重置）**，否则他们下次 push 会把被删的大文件/密钥又带回来。最好选在没人正在改的时间窗做，并提前announce。
>
> 想正常管理大文件（设计稿/视频/模型），用 Git LFS（见进阶卷 4.2），别直接塞进仓库。

**撤销操作速查：**

```bash
git restore 文件名            # 丢弃某文件的未提交改动（旧写法：git checkout -- 文件名）
git restore --staged 文件名   # 把文件移出暂存区（取消 add）
git reset --soft HEAD~1       # 撤销上一次 commit，但保留改动
git revert <提交ID>           # 反做某次普通提交（生成新提交，安全）
git stash                     # 临时收起改动，git stash pop 取回
```

> ⚠️ `git revert` 反做**普通提交**很安全；但反做**合并提交（merge commit）**必须加 `-m` 指定主线父编号（如 `git revert -m 1 <merge>`），且有「之后无法简单地重新合并该分支」的著名陷阱，慎用。

---

## 14. 进阶功能一览

- **Releases**：给项目打版本 tag，发布带说明和附件的正式版本。
- **Wiki**：仓库自带的文档库，适合长篇手册。
- **Projects**：看板式项目管理（卡片、列、自动化）。
- **Codespaces**：云端 VS Code 开发环境，浏览器里直接写代码。
- **GitHub CLI（`gh`）**：命令行操作 PR、Issue，例：`gh pr create`、`gh issue list`。
- **GitHub Copilot**：AI 编程助手。
- **Discussions**：社区论坛式讨论区。
- **Sponsors**：为开源作者收取赞助。
- **Gist**：分享代码片段的轻量「迷你仓库」。

---

## 15. 命令速查表

```bash
# —— 配置 ——
git config --global user.name "名字"
git config --global user.email "邮箱"

# —— 起步 ——
git clone <地址>            # 克隆远程仓库
git init                   # 把当前目录变成 git 仓库

# —— 日常 ——
git status                 # 查看状态
git add .                  # 暂存全部
git commit -m "说明"        # 提交
git push                   # 推送
git pull                   # 拉取

# —— 分支（推荐新命令）——
git branch                 # 列出分支
git switch -c 新分支        # 新建并切换（旧：git checkout -b）
git switch 分支名           # 切换分支（旧：git checkout）
git merge 分支名            # 合并分支（合并后记得 git push）
git branch -d 分支名        # 删除分支

# —— 历史与撤销 ——
git log --oneline          # 简洁历史
git diff                   # 查看改动内容
git restore 文件            # 丢弃工作区改动（旧：git checkout -- 文件）
git restore --staged 文件   # 取消暂存
git reset --soft HEAD~1    # 撤销上次提交保留改动
git revert <提交ID>        # 反做某次提交
git stash / git stash pop  # 临时收起/取回改动

# —— 远程 ——
git remote -v              # 查看远程地址
git remote add origin <地址>  # 添加远程
git fetch                  # 只拉取不合并
git push --force-with-lease   # 安全强推（永远别用裸 --force）
```

---

## 16. 中国大陆访问提示

GitHub 在国内常较慢或不稳定。下面给**可直接复制**的实操，按需取用。

### 16.1 给 Git 配代理（最常用）

前提：本机已开代理工具（Clash/V2Ray 等），下面假设其 HTTP 代理端口是 `7890`。

> ⚠️ **`7890` 只是示例端口**（Clash 旧默认）。较新的 Clash Verge / Mihomo 常是 `7897`，其他工具各不相同。**务必以你代理软件「设置 / 端口」里实际显示的为准**，填错端口会「连不上却不报代理错」，排查半天。

```bash
# 让 git 走代理
git config --global http.proxy http://127.0.0.1:7890
git config --global https.proxy http://127.0.0.1:7890

# 不想用了，取消代理
git config --global --unset http.proxy
git config --global --unset https.proxy

# 更精准：只对 github.com 走代理，不影响访问国内 git 服务
git config --global http.https://github.com.proxy http://127.0.0.1:7890
```

### 16.2 SSH over 443（解决 22 端口被封 / SSH 卡死）

很多公司、酒店、校园网封了 SSH 默认的 22 端口，导致 `ssh -T git@github.com` 卡死超时。把 SSH 改走 443 端口即可解决。编辑 `~/.ssh/config`，加入：

```
Host github.com
  HostName ssh.github.com
  Port 443
  User git
```

配好后再 `ssh -T git@github.com`，看到 `Hi <用户名>!` 即成功。

> **443 直连 vs 走代理，二选一即可**：很多网络只是封了 22 端口，改走 443（上面那段）就能**直连**成功，**不需要再加代理**。只有当 443 也连不上（整个 GitHub 被限制）时，才在上面的 `Host github.com` 块里**再加一行**让 SSH 走代理（端口换成你 16.1 里的实际端口）：
> ```
>   ProxyCommand nc -X connect -x 127.0.0.1:7890 %h %p
> ```
> 别 443 直连能通还硬加代理——多一跳反而更慢更不稳。

### 16.3 认证方式的一句话推荐

> **国内 + 私有库**：嫌配置麻烦就用 **HTTPS + fine-grained PAT + `credential.helper`**（见 5.1、3.1）；想一劳永逸、且常遇 22 端口被封，就用 **SSH over 443**（见 16.2）。

### 16.4 其他

- **GitHub Pages 建站无需 ICP 备案**（服务器在境外）。
- **国内镜像/备份**：可在 **Gitee（码云）** 建一个镜像仓库做国内访问备份；注意 Gitee 公开仓库现在需人工审核、镜像同步多为手动触发或付费，按其当时规则操作。
- clone 大仓库慢时，可加 `--depth 1` 做浅克隆（只取最近一次提交），快很多。

---

> **结语**：GitHub 的学习曲线集中在「Git 命令 + 认证配置」这两道坎，过了就一通百通。建议先按 [7.4 实战合练](#74--实战合练30-分钟从-0-到第一次成功) 完整跑通一遍，形成肌肉记忆，剩下的功能都是按需查阅。
>
> **想更进一步？** 本书还有一本《GitHub 使用手册 · 进阶卷》，专攻 Git 底层原理、历史改写、疑难排查、Actions 进阶、安全纵深与协作文化——从「会用」到「掌控」。

*本手册可自由修改、打印、分发。基础卷 + 进阶卷配套使用。*
