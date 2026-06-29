# GitHub 使用手册 · 进阶卷

> **从熟练工到顶尖高手。**
>
> 本卷接续《GitHub 使用手册》（基础卷），专攻真正拉开差距的 10 个领域：Git 底层原理、历史改写、疑难排查、大/多仓库、工程化、Actions 进阶、发布工程、安全纵深、平台 API、协作文化。
>
> 读法建议：基础卷形成肌肉记忆后再读本卷。每一章都配「为什么」+「怎么做」+「真实场景」。
>
> **读完本卷你将能**：看穿 Git 内部在干什么（对象/refs/三棵树）、安全地改写历史并从任何误操作中恢复、二分定位 bug、驾驭大/多仓库、把 Actions 用到 OIDC 免密钥与供应链加固、按团队规模选对分支策略并写出高质量 PR。
>
> **不想读理论？直接看「第 0 章·日常习惯速成」——7 条用两周就变本能、立刻提升每天效率的技巧。**
>
> 📖 **图例约定**：⚠️ 警告/易错 ｜ 💡 经验/技巧 ｜ 🔴 安全红线 ｜ 📖 概念解释 ｜ ⭐ 重点。

### 两卷学习地图

```mermaid
flowchart TD
    S["基础卷：会用<br/>装 Git→认证→仓库→分支→PR→Actions 入门→国内访问"]
    S --> Z["进阶卷 第0章：7 条日常习惯速成 ⭐<br/>（零门槛，最先练）"]
    Z --> U["理解层：第1-3章<br/>底层原理 / 历史改写 / 疑难排查"]
    U --> C["掌控层：第4-7章<br/>大仓库 / 工程化 / Actions进阶 / 发布"]
    C --> T["顶尖层：第8-10章<br/>安全纵深 / 平台API / 协作文化"]
    T --> R["第11章 心法速查 · 第12章 隐秘技巧 22 招"]
```

- **新手线**：先吃透基础卷 → 进阶卷第 0 章。
- **进阶线**：第 1→3 章建立「看穿 Git」的心智模型，再按需读 4→10。
- **查阅线**：第 11、12 章当辞典随时翻。

---

## 目录

0. [日常习惯速成：7 条立刻见效的技巧 ⭐](#0-日常习惯速成7-条立刻见效的技巧-)
1. [Git 底层原理：一切疑难的解药](#1-git-底层原理一切疑难的解药)
2. [历史改写：rebase / cherry-pick / reflog](#2-历史改写rebase--cherry-pick--reflog)
3. [疑难排查：bisect / blame / rerere](#3-疑难排查bisect--blame--rerere)
4. [大仓库与多仓库：submodule / subtree / monorepo / LFS](#4-大仓库与多仓库submodule--subtree--monorepo--lfs)
5. [工程化：hooks / pre-commit / worktree / 签名提交](#5-工程化hooks--pre-commit--worktree--签名提交)
6. [GitHub Actions 进阶](#6-github-actions-进阶)
7. [发布工程：版本 / Changelog / 自动发布](#7-发布工程版本--changelog--自动发布)
8. [安全纵深：CodeQL / 供应链 / 签名发布](#8-安全纵深codeql--供应链--签名发布)
9. [平台进阶：API / GraphQL / gh CLI / 组织](#9-平台进阶api--graphql--gh-cli--组织)
10. [协作文化：Code Review 方法论与分支策略取舍](#10-协作文化code-review-方法论与分支策略取舍)
11. [高手心法与速查](#11-高手心法与速查)
12. [隐秘技巧：高手都未必知道的 22 招](#12-隐秘技巧高手都未必知道的-22-招)

---

## 0. 日常习惯速成：7 条立刻见效的技巧 ⭐

> 这一章不讲原理，只讲**用两周就能变成本能、立刻提升每天效率**的 7 个习惯。每条配一个真实场景 +「不这么做会怎样」。先把这 7 条练成肌肉记忆，再去读后面的深水区。

### ① `git push --force-with-lease` —— 强推的安全带

**场景**：你在 `feature-报价单` 分支上用 `rebase -i` 把零碎提交 squash 干净了，要更新 PR。改写了历史，必须强推。

```bash
git push --force              # ❌ 旧习惯，危险
git push --force-with-lease   # ✅ 新习惯
```

**对比**：若 rebase 期间同事也往这分支推了提交——
- `--force`：直接碾平同事的提交，工作凭空消失，无人察觉。
- `--force-with-lease`：发现「远程多了你没见过的东西」当场拒绝（`! [rejected] stale info`），你 pull 处理后再推。**一条命令避免一次事故。**

> 习惯：把 `git push --force` 从词典里删掉，永远打 `--force-with-lease`。

### ② 网页按 `.` —— 改小文件不用 clone

**场景**：手机/别人电脑上发现文档一个错别字，clone 整个仓库太重。

**操作**：仓库页面按 `.` 句号键（或网址 `github.com` → `github.dev`），浏览器里瞬间打开完整 VS Code，改完直接 commit 推送，全程不碰本地。

**最适合**：改文档、调一行配置、边审 PR 边搜代码。

### ③ 浏览代码时按 `y` —— 钉死永不失效的链接

**场景**：群里给同事发「看 `pricing.php` 第 88 行」。

- **不按 `y`**：链接指向 `main` 分支实时状态。下周文件一改，第 88 行变成无关代码，同事一脸懵——「链接腐烂」。
- **按 `y`**：URL 自动钉死到当前 commit 哈希（`.../blob/3f2a9c1.../pricing.php#L88`），**这一刻的第 88 行被永久封存**。

> 习惯：任何要分享/写进文档/贴进 issue 的代码行链接，**先按 `y` 再复制**。

### ④ 键盘 `t` —— 仓库内文件秒跳

**场景**：仓库几百个文件，忘了 `order_export.php` 在哪个目录。

**操作**：仓库页面按 `t`，模糊查找框敲 `ordexp`，文件直接跳出回车打开。配套：`l` 跳行、`b` 看 blame、`/` 搜索。

### ⑤ 网址加 `.diff` / `.patch` —— 一秒拿到纯差异

**场景**：想快速扫一眼某 PR 改了什么，或把改动原样搬到另一个项目。

```
https://github.com/happywa147/qianyu-crm/pull/12.diff
```

浏览器直接显示纯文本 diff。进阶搬运到本地，分两种：
- 只要**改动内容**（不带提交记录）：`curl -L <PR的.diff网址> | git apply`
- 要**连提交（含作者/说明）一起**搬过来：`curl -L <PR的.patch网址> | git am`（`.patch` 含提交信息，配 `git am` 才能还原成提交；用 `git apply` 会丢掉这些）

### ⑥ `git add -p` —— 一次提交只做一件事

**场景**：`inventory.php` 里既修了库存 bug，又顺手改了日志格式，这两件事不该混进一个提交。

```bash
git add -p inventory.php   # 逐块 y/n：bug 那几块按 y，日志那几块按 n
git commit -m "fix: 修复库存计算逻辑"
git add -p                 # 再单独提交日志改动
git commit -m "chore: 统一日志格式"
```

**结果**：历史干净、每个提交单一职责，将来回退 bug 修复不会拖累日志改动。

### ⑦ Review 时用 ` ```suggestion ` —— 让对方一键采纳

**场景**：review 同事 PR，发现第 40 行 `if (price = 0)` 应是 `==`。

在那行评论里写：

````
```suggestion
        if (price == 0) {
```
````

同事点一下 "Commit suggestion" 按钮**直接采纳并提交**，零沟通成本。

### 一句话养成清单

| 习惯 | 触发时机 |
|---|---|
| `--force-with-lease` | **每次**要强推时（永久替代 `--force`） |
| 按 `.` | 想改文档/小文件，懒得 clone |
| 按 `y` | **分享任何代码行链接前** |
| 按 `t` | 在仓库里找文件 |
| 加 `.diff` | 想快速看/搬运一个 PR 的改动 |
| `git add -p` | 一次改动里掺了两件事 |
| ` ```suggestion ` | review 时发现具体可改的小错 |

---

## 1. Git 底层原理：一切疑难的解药

**为什么**：90% 的人对 Git 的恐惧来自「不知道它内部在干什么」。一旦理解模型，所有命令都变得可推理，再也不靠背。

### 1.1 Git 的本质是一个「内容寻址的键值数据库」

Git 的**逻辑模型**是快照：每次提交都是对整棵目录树的一张快照（而非「这次改了哪些行」的差异）。四种对象：

| 对象 | 是什么 |
|---|---|
| **blob** | 一个文件的内容（不含文件名、不含权限） |
| **tree** | 一个目录：记录文件名 → blob/子 tree 的映射 |
| **commit** | 一次提交：指向一个 tree + 父 commit + 作者/提交者 + 说明 |
| **tag（对象）** | 一个**附注标签**：指向某个对象（通常是 commit），带打标签者、日期、说明，可被签名 |

> ⚠️ 关于 tag 要分清：上表第四种是 **附注标签（annotated tag）**，它是真正的对象。而**轻量标签（lightweight tag）根本不是对象**，它只是 `refs/tags/` 下一个指向 commit 的指针（和分支一样）。`git tag -a v1` 建附注标签，`git tag v1` 建轻量标签。

**关于「快照 vs 差异」的精确边界**（这是 Git 圈最经典的「半对」陈述，顶尖必须分清两层）：
- **逻辑上是快照**：每次提交是整棵树的快照；但**未改动的文件复用同一个 blob**（内容相同 → 哈希相同 → 不重复存），所以「快照」不等于「每次重存所有文件」。
- **物理上会存差异**：Git 在打包（packfile / `git gc`）时**恰恰用 delta 压缩**，把相似对象存成差异链以省空间。所以「Git 不存差异」只在逻辑模型层成立，物理存储层是反过来的。

每个对象用其内容的哈希作为「地址」。**改动任何内容 → 哈希变 → 是一个全新对象。**
> 关于哈希现状（截至 2025）：Git **默认仍是 SHA-1**（且早已是带碰撞检测的 **SHA-1DC**，可抵御 SHAttered 类攻击）；SHA-256 仓库自 2.29 起可实验性创建，但**与 SHA-1 仓库不可互通，GitHub 等主流平台尚不托管**。另外，哈希保证的是**完整性**（内容一旦改变即可被发现），而非「不可改写」——你完全可以 rebase 改写历史，只是哈希会随之改变。

```bash
git cat-file -p HEAD          # 查看当前 commit 对象的内容
git cat-file -p HEAD^{tree}   # 查看它指向的 tree
git rev-parse HEAD            # 当前 commit 的完整哈希
```

### 1.2 引用（refs）：HEAD、分支、标签都只是「指针」

- **分支**：本质就是一个**指向某个 commit 的可移动指针**（`.git/refs/heads/main` 里就一行哈希）。新建分支几乎零成本，这就是 Git 鼓励多分支的原因。
- **HEAD**：指向「你当前在哪」，通常指向某个分支。
- **detached HEAD（游离头）**：HEAD 直接指向某个 commit 而非分支——不是错误，只是你「站在了没有名字的地方」，此时提交需要新建分支才能保住。

```bash
cat .git/HEAD                 # 看 HEAD 指向谁
git symbolic-ref HEAD         # 当前分支
```

### 1.3 三棵树：理解 reset 的关键

```
HEAD（上次提交） —— Index/暂存区 —— Working（工作区）
```

> 💡 这里的 **Index（暂存区）不只是「待提交清单」**，它本身就是**一棵完整的树**——下一个 commit 的 tree 雏形。`git write-tree` 能直接把当前 Index 固化成一个 tree 对象。理解这点，下面的 reset 就清楚了。

`git reset` 的三种模式，区别就是「动哪几棵树」：

```bash
git reset --soft  <commit>   # 只移动 HEAD；暂存区、工作区都不动（原改动仍在 stage 里）
git reset --mixed <commit>   # 移动 HEAD + 重置暂存区到该 commit；★工作区文件内容不变★
git reset --hard  <commit>   # HEAD + 暂存区 + 工作区三棵全重置（⚠️ 工作区改动真丢失，慎用）
```

> ⚠️ 最易被坑的一点：`--mixed`（默认）**不会改动工作区文件内容**——它只把暂存区重置到目标 commit，于是你之前 `add` 过的改动会在 `git status` 里重新显示为「未暂存」。文件一个字都没动，只是「从暂存区退回了工作区的视图」。只有 `--hard` 才真正覆盖工作区文件。

> **顿悟点**：理解了「分支是指针、reset 是移指针」，你就不再害怕任何「回退/迁移提交」的操作。

### 1.4 物理存储：松散对象 → packfile → delta

理解上面「逻辑快照、物理 delta」后，再看一层存储机制：
- 新对象先以**松散对象（loose object）**形式各存一个文件（`.git/objects/` 下，zlib 压缩）。
- `git gc`（或 `git maintenance`、push/fetch 时）会把大量松散对象**打包成 packfile**，并在包内用 **delta 压缩**：相似对象只存「相对某个基对象的差异」，再串成 delta 链。这就是为什么一个有上万次提交的仓库 `.git` 也不会爆炸。
- 这也解释了第 12 章的 `git maintenance start`（后台自动打包优化）为什么能让大仓库常年流畅。

---

## 2. 历史改写：rebase / cherry-pick / reflog

### 2.1 rebase：把分支「嫁接」到新基底

**merge vs rebase 的哲学**：
- **merge**：保留真实历史，产生一个合并提交，历史呈网状。
- **rebase**：把你的提交「重放」到目标分支顶端，历史呈直线，更干净。

起点：`feature`（X、Y）从 B 分出，之后 main 又前进到 C：

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    commit id: "X"
    commit id: "Y"
    checkout main
    commit id: "C"
```

**收尾方式一 · merge**（`git switch main && git merge feature`）→ 多出一个合并提交 M，保留「曾经分叉」的真实形状：

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    branch feature
    commit id: "X"
    commit id: "Y"
    checkout main
    commit id: "C"
    merge feature id: "M"
```

**收尾方式二 · rebase**（`git switch feature && git rebase main`）→ 把 X、Y「重放」到 C 之后，变成一条直线（注意 X′、Y′ 是**新对象、新哈希**）：

```mermaid
gitGraph
    commit id: "A"
    commit id: "B"
    commit id: "C"
    commit id: "X'"
    commit id: "Y'"
```

```bash
git switch feature
git rebase main      # 把 feature 的提交重新接到 main 最新位置之后
```

**rebase 到底在干什么（机制）**：它 = ①找到两支的共同祖先（`git merge-base feature main`，即上图的 B）→ ②把 feature 上 B 之后的提交**逐个 cherry-pick** 重放到 main 顶端 → ③把 feature 指针移到重放后的最后一个提交。所以 **rebase 本质就是「一串 cherry-pick」**——这也是为什么 rebase 会逐个提交地报冲突、且生成的是全新哈希。

> **关于合并冲突的本质**：merge/rebase 都靠 **三方合并（3-way merge）**——比较「你的版本」「对方版本」和二者的**共同祖先（merge base）**。能自动合就自动合，两边都改了同一处且与祖先都不同时才报冲突。现代 Git 默认用 `ort` 策略（已取代旧的 `recursive`）。理解「冲突 = 相对共同祖先的双向改动打架」，你就知道冲突时该看什么。

> **黄金法则**：**绝不要 rebase 已经推送、别人可能基于它工作的公共分支**（会改写哈希，害惨队友）。rebase 只用于自己的、未分享的本地分支。
> *唯一例外*：团队有明确约定、且所有人都用 `git pull --rebase` 与 `--force-with-lease` 协同时，共享的 feature 分支可以 rebase（很多 stacked-PR 工作流如此）。默认仍遵守此法则。

### 2.1.1 author vs committer：读懂历史改写的关键

每个提交其实有**两组身份和两个时间**：**author（作者 / AuthorDate）** 和 **committer（提交者 / CommitDate）**。正常提交时两者相同；但 **rebase、cherry-pick、amend 会保留原 author，却把 committer 和 CommitDate 换成「现在、你」**。

```bash
git log --format='%h  author=%an %ad  committer=%cn %cd' --date=short
```

这解释了一个常见困惑：为什么 rebase 后 `git log` 顺序看着没变、但 GitHub 上的「贡献时间」变了——因为图表常按 committer 时间算。明白这点，你才看得懂被改写过的历史。

### 2.2 交互式 rebase：整理提交的瑞士军刀

```bash
git rebase -i HEAD~5    # 编辑最近 5 个提交
```

打开的编辑器里把 `pick` 改成：

| 指令 | 作用 |
|---|---|
| `pick` | 保留该提交 |
| `reword` | 保留改动，改提交说明 |
| `squash` | 与上一条合并（合并说明） |
| `fixup` | 与上一条合并（丢弃本条说明，适合「修正上一提交」） |
| `edit` | 暂停，让你修改这个提交 |
| `drop` | 删掉这个提交 |
| 调整顺序 | 直接上下移动行 |

**真实场景**：发 PR 前，把 `wip`、`再改改`、`typo` 这一堆零碎提交 squash 成一个干净的 `feat: 完成导出功能`。

### 2.3 cherry-pick：精准摘取某次提交

```bash
git cherry-pick <提交ID>          # 把某个 commit 复制到当前分支
git cherry-pick <id1> <id2>      # 摘多个
```

**真实场景**：热修复在 `main` 上做完，要把这一个提交单独搬到 `release/1.0` 分支，而不带其他改动。

### 2.4 reflog：后悔药 / 救命稻草

**reflog 记录 HEAD 的每一次移动**，哪怕你 `reset --hard` 删了提交、删了分支，提交对象其实还在，reflog 能找回。

```bash
git reflog                      # 列出 HEAD 的历史轨迹
git reset --hard HEAD@{2}       # 回到两步之前的状态
git branch 救回来 <reflog里的哈希>  # 把"丢失"的提交重新挂上分支
```

> **记住这一条，你就永远不会真正丢东西。** 误删分支、rebase 搞砸、hard reset 后悔——reflog 都能救。
>
> 两个边界要知道：① reflog **仅存于本地、各仓库独立**，`clone` 不会带过来；② 保留期默认是「**可达**条目 90 天、**不可达**条目 30 天」（`gc.reflogExpire` / `gc.reflogExpireUnreachable`）。所以救命要趁早，别等几个月后。

---

## 3. 疑难排查：bisect / blame / rerere

### 3.1 git bisect：二分法定位「哪次提交引入了 bug」

**为什么**：500 个提交里某次引入了 bug，挨个试要试到天亮。bisect 用二分，log₂(500)≈9 次就能锁定。

```bash
git bisect start
git bisect bad                  # 当前是坏的
git bisect good <某个旧的好提交>  # 标记一个已知正常的提交
# Git 自动切到中间点，你测试后回答：
git bisect good   # 或  git bisect bad
# ……重复几次，Git 报出第一个坏提交……
git bisect reset                # 结束，回到原位
```

**进阶**：能写出「测试脚本」（返回 0=好，非 0=坏）就能全自动：

```bash
git bisect run ./test.sh
```

> ⚠️ **前提**：bisect 假设 bug 是「单调」出现的——某次提交后一直坏。若 bug 是**间歇性**的、或在区间内被引入又修复又再引入，二分会给出错误结论。遇到当前提交测不出好坏时用 `git bisect skip` 跳过；间歇性问题需多跑几轮交叉验证。

### 3.2 git blame：逐行追溯「这行是谁、哪次改的」

```bash
git blame 文件名                 # 每行标注最后修改的提交和作者
git blame -L 10,20 文件名        # 只看 10~20 行
```

GitHub 网页上打开文件点 `Blame` 更直观，还能一路点进历史。**用途**：定位某个诡异逻辑的来龙去脉，而非「甩锅」。

### 3.3 rerere：让 Git 记住你怎么解冲突

```bash
git config --global rerere.enabled true
```

开启后，Git **记录你解决某个冲突的方式**，下次遇到同样的冲突自动套用。在长期 rebase、反复合并长寿分支时极省事。

---

## 4. 大仓库与多仓库：submodule / subtree / monorepo / LFS

### 4.1 多仓库协作的三种模式

| 方式 | 适合 | 特点 |
|---|---|---|
| **submodule** | 引用一个**独立维护**的外部仓库（如共享库） | 父仓库只记录子仓库的某个 commit，需 `--recurse-submodules` |
| **subtree** | 把外部仓库**揉进**自己仓库，不想让协作者操心 | 无额外命令负担，但合并上游更复杂 |
| **monorepo** | 多个项目放一个仓库统一管理 | 需配套工具（Nx/Turborepo/Bazel）与 CI 优化 |

```bash
# submodule
git submodule add <仓库地址> 路径
git clone --recurse-submodules <地址>   # 克隆时连子模块一起拉
git submodule update --remote           # 更新子模块到最新
```

> 经验：submodule 的「坑」在于团队成员忘记同步子模块。除非确有强需求，小团队优先考虑包管理（npm/pip 私有包）而非 submodule。

### 4.2 Git LFS：管理大文件

Git 本身不擅长存大二进制文件（视频、模型、设计稿）——每次改动都存全量，仓库迅速膨胀。**LFS（Large File Storage）** 把大文件存到专门服务器，仓库里只留指针。

```bash
git lfs install
git lfs track "*.psd"      # 让 psd 走 LFS
git lfs track "*.mp4"
git add .gitattributes     # 务必提交这个文件
```

### 4.3 巨型仓库提速

```bash
git clone --depth 1 <地址>          # 浅克隆，只要最近一次提交（CI 常用）
git clone --filter=blob:none <地址> # 部分克隆，按需下载文件内容
git sparse-checkout set 目录1 目录2  # 稀疏检出，只签出 monorepo 的部分目录
```

---

## 5. 工程化：hooks / pre-commit / worktree / 签名提交

### 5.1 Git Hooks：在关键时刻自动执行

`.git/hooks/` 下的脚本会在特定时机触发。常用：

- `pre-commit`：提交前自动跑 lint / 格式化 / 测试，不过就拦下。
- `commit-msg`：校验提交信息格式（如强制 Conventional Commits）。
- `pre-push`：推送前跑测试。

**实务**：别手写原生 hook（不跨平台、不进版本库）。用框架：

```bash
# pre-commit 框架（语言无关，配置即生效）
pip install pre-commit
# 在仓库根建 .pre-commit-config.yaml，列出要跑的检查
pre-commit install
```

前端生态常用 **husky + lint-staged**：只对「本次改动的文件」跑检查，快。

### 5.2 git worktree：一个仓库，多个工作目录

**痛点**：正在 feature 分支写到一半，线上来个急 bug 要切 main——`git stash` 来回切很烦。

```bash
git worktree add ../hotfix main    # 在另一个目录签出 main 分支
# 去 ../hotfix 修 bug，原目录的 feature 原封不动
git worktree remove ../hotfix      # 修完移除
```

**两个分支同时存在于两个文件夹**，可同时开两个编辑器/终端，互不干扰。

### 5.3 签名提交：证明「这真的是你提交的」

提交里的作者邮箱可任意伪造。**GPG 或 SSH 签名**给提交盖上密码学印章，GitHub 上显示绿色 `Verified` 徽章。

```bash
# 用 SSH 密钥签名（比 GPG 简单）
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```

再到 GitHub `Settings → SSH and GPG keys` 把同一把公钥额外添加为 **Signing Key**（注意：同一把公钥要分别作为 Authentication Key 和 Signing Key 各加一次）。对开源项目、企业合规尤为重要。

> ⚠️ **本地验证的坑**：只配上面三行后，`git log --show-signature` 在本地会报「无法验证」——因为它需要一份 `allowed_signers` 名单。GitHub 网页能显示 `Verified`，本地却不行，很多人卡在这里。要本地也能验证，需额外配：
> ```bash
> git config --global gpg.ssh.allowedSignersFile ~/.config/git/allowed_signers
> # 文件内每行：你的邮箱 ssh-ed25519 AAAA...（即公钥内容）
> ```

> **Verified 徽章到底证明了什么**：它只证明「这次提交由绑定到该账号的密钥所签」——即**身份/完整性**，**不**证明代码安全、也不证明内容正确。别把 Verified 当成「这段代码可信」。

### 5.4 .mailmap：统一作者身份

大项目里同一个人常有多个 name/email（公司邮箱、私人邮箱、拼写不一）。在仓库根放一个 `.mailmap` 文件做映射，`git shortlog`、`git blame`、`git log` 就会把它们归并成一个人：

```
真名 <主邮箱>  <旧邮箱1>
真名 <主邮箱>  错拼的名字 <旧邮箱2>
```

---

## 6. GitHub Actions 进阶

基础卷讲了 workflow 入门，这里是把它用到极致。

### 6.1 矩阵（matrix）：一次跑多种组合

```yaml
jobs:
  test:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, macos-latest, windows-latest]
        node: [18, 20, 22]
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: ${{ matrix.node }} }
      - run: npm test
```

一份配置 = 3 系统 × 3 版本 = **9 个并行任务**。

### 6.2 缓存：让 CI 快几倍

```yaml
      - uses: actions/cache@v4
        with:
          path: ~/.npm
          key: npm-${{ hashFiles('package-lock.json') }}
```

依赖没变就直接复用缓存，省去每次重装。

### 6.3 可复用 workflow 与 composite action

**别复制粘贴 YAML**。把通用流程抽出来复用——但**别无脑 `secrets: inherit`**（它会把调用方的**全部** secrets 暴露给被调 workflow，等于过度授权）。最佳实践是**显式只传需要的那个**：

```yaml
# 调用可复用 workflow：显式传递所需 secret（最小授权）
jobs:
  deploy:
    uses: ./.github/workflows/deploy.yml
    permissions:
      contents: read
    with:
      environment: production
    secrets:
      DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}   # 只传这一个，而非 inherit
```

> `secrets: inherit` 仅在调用方与被调方**同属一个可信仓库/组织、且确实需要多个 secret** 时才用。

### 6.4 OIDC：免密钥部署到云

**高手做法**：不要把 AWS/云密钥存进 Secrets（会过期、会泄露）。用 **OIDC** 让 Actions 在运行时向云厂商换取**临时凭证**，零长期密钥。最小骨架（以 AWS 为例）：

```yaml
permissions:
  id-token: write        # ← OIDC 换临时凭证的必备权限，缺了就报错
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::123456789012:role/my-ci-role
          aws-region: ap-east-1
      # 此后即可用临时凭证操作 AWS，仓库里零长期密钥
```

> ⚠️ **信任边界**：OIDC 安全的前提是**在云厂商侧**建好 OIDC 身份提供商，并把信任策略**限定到具体仓库/分支/environment**（限定 `sub`）。否则任何仓库都能假冒你的身份。「免密钥」不等于「免配置信任」。
>
> **反例（危险，别这么配）**：信任条件写成 `"sub": "repo:*"`、或只限到组织 `repo:my-org/*` 而不限具体仓库/分支——任何一个该组织下的仓库（甚至被攻陷的某个小仓库）都能换取你的云凭证。**正确**应精确到 `"sub": "repo:my-org/my-repo:ref:refs/heads/main"` 或绑定 environment：`repo:my-org/my-repo:environment:production`。配完到云厂商 IAM 里核对一遍信任策略，确认没用通配。

### 6.5 self-hosted runner

需要特殊硬件（GPU）、访问内网、或想省 Actions 额度时，可在自己的服务器上挂一个 runner，`runs-on: self-hosted`。

> 🔴 **安全红线**：**绝不要在公开（public）仓库上使用 self-hosted runner**。任何人都能 fork 你的公开仓库并提 PR，PR 里的 workflow 会在你的机器上执行任意代码，可借此入侵你的内网/服务器。self-hosted runner 只用于**私有仓库**，且建议用「用完即销毁」的临时虚拟机（ephemeral runner）。

> 💡 顺带一提：`step-security/harden-runner` 是给 **GitHub 托管 runner** 做出站流量审计 / 防数据外泄的（监控网络访问、阻断异常出站），并非 self-hosted 专用——在 self-hosted 上其能力受限。别把它和「加固 self-hosted」混为一谈。

### 6.6 关键安全提醒

- **每个 workflow 顶部声明最小 `permissions`**（默认 `contents: read`，需要写再单独提）——这是 2024 年后 Actions 安全的头号实践。
- 第三方 action 用**完整 commit 哈希**锁版本，而非 `@v4` 标签——防供应链投毒；并配 Dependabot 自动升级哈希（见 8.2），形成闭环：
  ```yaml
  - uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11  # v4.1.1（旁注版本号便于人读）
  ```
- **fork PR 的 secrets 行为**：来自 fork 的 `pull_request` 触发，默认**不暴露 secrets、`GITHUB_TOKEN` 仅只读**——这是保护。而 `pull_request_target` 反过来：它在**基仓库上下文运行、能访问 secrets**；危险点在于若你在其中 `checkout` 了 PR（fork）的代码并执行/构建，等于把 secrets 交给攻击者。**这是 Actions 头号提权投毒路径**，只在确需、且绝不 checkout+执行 PR 代码的场景（如自动打标签）使用。
  ```yaml
  # ✅ pull_request_target 的安全用法：只读 PR 元数据、不 checkout 不执行 PR 代码
  on: pull_request_target
  permissions:
    pull-requests: write     # 只为打标签/评论
  jobs:
    label:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/labeler@v5   # 仅依据文件路径打标签，不跑 PR 里的任何代码
  # ❌ 危险：在 pull_request_target 里 actions/checkout 出 PR 分支再 npm ci / run —— 等于把 secrets 交给 fork
  ```
- 进阶可加 `concurrency`（同一 PR 连推自动取消旧 run 省额度）与 `timeout-minutes`（防卡死烧额度）。

---

## 7. 发布工程：版本 / Changelog / 自动发布

### 7.1 语义化版本（SemVer）

`主版本.次版本.修订号`，例 `2.4.1`：
- **主（major）**：不兼容的破坏性改动。
- **次（minor）**：向下兼容的新功能。
- **修订（patch）**：向下兼容的 bug 修复。

### 7.2 从 Conventional Commits 自动生成 Changelog

如果团队坚持 `feat:` / `fix:` / `BREAKING CHANGE:` 的提交规范，工具能**自动**判定版本号该怎么升、并生成更新日志：

- **semantic-release** / **release-please**：合并到 main 后自动算版本、打 tag、写 Changelog、建 GitHub Release。
- **changesets**：monorepo 多包独立发版的主流方案。

### 7.3 用 Actions 自动发布

```yaml
on:
  push:
    tags: ['v*']        # 打 v 开头的 tag 时触发

permissions:
  contents: read
  id-token: write       # npm Trusted Publishing（OIDC）需要

jobs:
  release:
    runs-on: ubuntu-latest          # ← 必须有，否则 workflow 无法运行
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          registry-url: 'https://registry.npmjs.org'
      - run: npm ci && npm run build
      - run: npm publish --provenance --access public
        # 启用 npm Trusted Publishing（OIDC）后无需在 secrets 里存 NPM_TOKEN；
        # --provenance 自动生成制品溯源，与 8.4 的 SLSA 呼应
      # 或 gh release create 上传产物
```

**真实流程**：`提交规范 → 合并 PR → 工具自动定版本 → 打 tag → Actions 自动构建并发布`，全程无人工。

---

## 8. 安全纵深：CodeQL / 供应链 / 签名发布

### 8.1 代码扫描（CodeQL / SAST）

GitHub 内置 **CodeQL**——把代码当数据库查询，找出 SQL 注入、XSS、路径穿越等漏洞模式。

```
仓库 Settings → Code security → Code scanning → 启用 CodeQL
```

结果直接标在 PR 里，高危可阻断合并。

> 计费提醒：CodeQL 代码扫描与私有仓库的 Secret Scanning **对公开仓库免费**；**私有仓库需 GitHub Advanced Security（GHAS，付费/企业功能）**。私有库开不出来不是 bug，是授权问题。

### 8.2 供应链安全

- **Dependabot**：自动监测依赖漏洞并发升级 PR。**别忘了让它也管 `github-actions` 生态**，自动升级你锁死的 action 哈希（与 6.6 闭环）：
  ```yaml
  # .github/dependabot.yml
  version: 2
  updates:
    - package-ecosystem: "github-actions"
      directory: "/"
      schedule: { interval: "weekly" }
  ```
- **依赖审查（Dependency Review）**：PR 里若引入有漏洞的依赖会告警。
- **SBOM**（软件物料清单）：GitHub 可一键导出项目所有依赖的清单，满足合规。
- **锁定 action 版本**（见 6.6）。

### 8.3 密钥扫描（Secret Scanning）

GitHub 自动扫描提交里疑似的密钥/令牌，并支持 **Push Protection**——在你 push 含密钥的提交时**当场拦下**。强烈建议在组织级开启。

### 8.4 签名发布与制品溯源

- 提交/标签签名（见 5.3）。
- 发布制品用 **artifact attestation / SLSA provenance** 证明「这个二进制确实由这条 CI 流水线构建」，防止被替换。一行即可生成：
  ```yaml
  permissions:
    id-token: write
    attestations: write
    contents: read
  steps:
    - uses: actions/attest-build-provenance@v1
      with:
        subject-path: 'dist/my-app'
  ```
  > 前提：制品溯源 attestation 在**公开仓库免费**；**私有仓库需 GitHub Advanced Security（GHAS）**，与 8.1 的 CodeQL 同理。

> **安全是纵深而非一道墙**：提交签名 + 密钥扫描 + 依赖监控 + 代码扫描 + 分支保护 + 最小 `permissions` + OIDC，层层叠加。

### 8.5 组织级 Actions 加固

`Settings → Actions` 里几项一键提升整个组织的安全基线：
- **Allow select actions**：只允许白名单内的 action 运行，挡住不明第三方。
- **Require approval for fork PR workflows**：fork 来的 PR 需人工批准才跑 workflow。
- **默认 `GITHUB_TOKEN` 设为只读**：从源头落实最小权限。

---

## 9. 平台进阶：API / GraphQL / gh CLI / 组织

### 9.1 gh CLI：命令行操作 GitHub

```bash
gh auth login                      # 登录
gh repo create 名字 --private      # 建仓
gh pr create -t "标题" -b "正文"    # 发 PR
gh pr checkout 123                 # 把某个 PR 拉到本地
gh pr merge --squash               # 合并
gh issue list --label bug          # 列 issue
gh run watch                       # 实时看 Actions 运行
gh release create v1.0 ./dist/*    # 发版并上传产物
```

`gh` 可写进脚本，把重复操作自动化。

### 9.2 REST API 与 GraphQL API

- **REST**：`https://api.github.com/...`，资源直观，适合简单脚本。
- **GraphQL**：`https://api.github.com/graphql`，**一次请求精确拿到所需字段**，避免多次往返，适合做仪表盘、批量数据分析。

```bash
gh api repos/用户/仓库/issues --paginate          # REST，自动翻页
gh api graphql -f query='{ viewer { login } }'   # GraphQL
```

**真实场景**：用 GraphQL 一次性拉取「某组织所有仓库的未关闭 PR + 审阅状态」，生成团队周报。

### 9.3 组织（Organization）与权限治理

- **Teams**：把成员按团队分组，按团队授予仓库权限。
- **角色**：Read / Triage / Write / Maintain / Admin 分级。
- **SAML SSO / SCIM**：企业用身份系统统一登录与账号生命周期管理。
- **CODEOWNERS**：指定目录的强制审阅人（文件放仓库根、`.github/` 或 `docs/`）。
- **组织级策略**：统一要求 2FA、统一 Actions 白名单、统一密钥扫描。

### 9.4 refspec：看懂 push / fetch 的映射规则

讲了远程却不讲 refspec，是个常见的深度断层。`git push origin 本地分支:远程分支` 的冒号语法就是 refspec：

```bash
git push origin feature:review      # 把本地 feature 推到远程的 review 分支（名字可不同）
git push origin :废弃分支            # 冒号左边留空 = 删除远程分支
git push origin +feature            # 前缀 + = 强制（等价 --force，不安全，优先用 --force-with-lease）
git fetch origin                    # 默认按 refspec 把远程分支映射到本地 refs/remotes/origin/*
```

`git clone` 时写进 `.git/config` 的 `fetch = +refs/heads/*:refs/remotes/origin/*` 就是默认 refspec——理解它，你才明白「远程分支」在本地到底存在哪。

---

## 10. 协作文化：Code Review 方法论与分支策略取舍

技术之外，**这一章才是「资深」与「高手」的真正分界**。

### 10.1 写出「好 review」的 PR

- **PR 要小**：一个 PR 只做一件事。300 行以内最易被认真审。巨型 PR = 橡皮图章式「LGTM」。
- **写清楚 PR 描述**：动机（为什么）、做法（怎么改）、影响范围、如何测试。让审阅者不用猜。
- **自审一遍再请人看**：先自己读一遍 diff，往往能当场发现一半问题。

### 10.2 当审阅者：对事不对人

- 区分「**必须改**（must）」与「**建议/可选**（nit:）」，明确标注，别让作者分不清轻重。
- 问问题而非下命令：「这里并发安全吗？」优于「这里写错了」。
- 称赞好代码。Review 不只是挑错。
- 卡住就**当面/语音聊**，别在评论区来回拉锯十几轮。

### 10.3 分支策略取舍

| 策略 | 模型 | 适合 |
|---|---|---|
| **GitHub Flow** | 只有 main + 短命功能分支，随时部署 | 持续部署的 Web 服务、小团队（**多数情况首选**） |
| **Git Flow** | main/develop/feature/release/hotfix 多分支 | 有明确版本发布周期的软件（如桌面/嵌入式） |
| **Trunk-Based** | 几乎都往 main 提，用 feature flag 控制未完成功能 | 高频部署的成熟工程团队、CI 极强 |

> **趋势**：现代高效团队多走 **Trunk-Based + 短命分支 + feature flag + 强 CI**，而非层层叠叠的 Git Flow。**分支越少、合并越频繁，冲突越小。**

### 10.4 高手的协作习惯

- **频繁小步合并**，别让分支活太久（长寿分支 = 冲突地狱）。
- **CI 必须绿**才合并，把质量门禁交给机器。
- **issue 驱动**：先有 issue 讨论清楚，再动手；PR 关联 issue（`Closes #12` 合并即自动关闭）。
- **文档即代码**：README/ADR（架构决策记录）跟代码一起进版本库、一起 review。

---

## 11. 高手心法与速查

### 11.1 三句心法

1. **「分支只是指针，提交不可变，reflog 能救命」**——理解这三点，你不再害怕任何操作。
2. **「能让机器做的，绝不手动」**——hooks、Actions、release 自动化、gh 脚本。
3. **「历史是给人读的」**——干净的提交、小而清晰的 PR，是对协作者最大的尊重。

### 11.2 进阶命令速查

```bash
# —— 历史改写 ——
git rebase -i HEAD~5            # 交互式整理提交
git cherry-pick <id>           # 摘取单个提交
git commit --amend             # 修补上一次提交
git reflog                     # 找回"丢失"的提交

# —— 排查 ——
git bisect start / good / bad  # 二分定位坏提交
git blame -L 10,20 文件         # 逐行溯源
git log --graph --oneline --all # 图形化全局历史
git log -S "某段代码"           # 找哪次提交引入/删除了这段代码（pickaxe）

# —— 救急 ——
git reset --hard HEAD@{1}       # 回到上一步状态
git restore --staged 文件        # 取消暂存（新语法）
git restore 文件                 # 丢弃工作区改动（新语法）
git revert <id>                 # 安全反做已发布的提交

# —— 多工作区/大仓库 ——
git worktree add ../dir 分支
git clone --depth 1 <地址>
git sparse-checkout set 目录

# —— gh CLI ——
gh pr create / gh pr checkout / gh run watch / gh release create
```

### 11.3 继续精进的路径

- 通读官方《Pro Git》（免费，中文版有）——Git 圣经。
- 玩一遍 `learngitbranching.js.org`——可视化练 rebase/分支。
- 给一个真实开源项目发 PR——在真实 review 中成长。
- 把你自己的某个重复劳动（部署/报表/抓数据）改写成 Actions——自动化是高手的日常。

---

## 12. 隐秘技巧：高手都未必知道的 22 招

> 第 0 章挑出了其中最该日常化的 7 条。这一章是**完整清单**，留作查阅。分「Git 命令」和「GitHub 网页」两部分。

### Git 命令里的隐藏神技

1. **`git push --force-with-lease`** —— 永久替代 `--force`，强推时若远程有你没见过的提交会被拒绝，保护队友的工作。（详见第 0 章①）⚠️ 盲区：若你推送前刚跑过 `git fetch`（或 IDE 后台自动 fetch），lease 已被更新，它会误以为远程没变而放行。要绝对稳妥用显式形式 `git push --force-with-lease=<分支>:<你预期的远程旧哈希>`。
2. **`git commit --fixup=<id>` + `git rebase -i --autosquash`** —— 标记「这是对某提交的修补」，rebase 时自动排到正确位置并设为 fixup，不用手动挪行。`git config rebase.autosquash true` 设为默认。
3. **`git log -L :函数名:文件`** —— 只看某个函数从诞生到现在的全部改动史，无视文件其余部分。
4. **`git log -S "某段代码"`（镐子/pickaxe）** —— 找出「哪次提交引入或删除了这段字符串」，能挖出已被删掉的代码是哪次没的。`-G` 则按正则匹配。
5. **`-p` 补丁模式** —— `git add -p` / `git stash -p` / `git checkout -p` 逐块挑选改动，落实「一次提交只做一件事」。（详见第 0 章⑥）
6. **`git stash branch 新分支`** —— **从 stash 创建时所在的那个 commit** 开新分支、应用 stash、并自动把该 stash 丢弃（drop）。比「先建分支再 pop」干净，尤其适合「当时 stash 的基底已经变了、pop 会冲突」的情况。
7. **`ORIG_HEAD`** —— merge/rebase/reset 后，`git reset --hard ORIG_HEAD` 一键回到操作前。
8. **`git range-diff`** —— 对比 rebase 前后两个版本的提交差在哪，确认没改坏。
9. **`git config rebase.updateRefs true`**（2.38+）—— 做堆叠分支(stacked PR)时，rebase 底层分支自动把上层分支一起带着移动。
10. **`.git-blame-ignore-revs`** —— 列入「全项目格式化」那次提交的哈希，本地和 GitHub 网页 blame 都会跳过它，显示真正的逻辑作者。本地需 `git config blame.ignoreRevsFile .git-blame-ignore-revs`。
11. **`git maintenance start`** —— 让 Git 后台定期优化仓库（gc/预取），大仓库常年流畅。
12. **`git config --global help.autocorrect prompt`** —— 敲错命令时提示「是不是想打 status」。
13. **`git grep`** —— 比系统 grep 更快地在仓库（甚至历史版本）里搜代码。
14. **`git shortlog -sn`** —— 一行命令出贡献者排行榜。
15. **`git commit --amend --no-edit`** —— 把刚改的补进上一次提交且不改说明。

### GitHub 网页上的暗门

16. **按 `.` 句号键** —— 仓库页瞬间变云端 VS Code（或网址 `github.com`→`github.dev`）。（详见第 0 章②）
17. **按 `y`** —— 把 URL 钉死到当前 commit 哈希，分享的代码行链接永不腐烂。（详见第 0 章③）
18. **键盘快捷键**：`t`=模糊找文件、`l`=跳行、`b`=blame、`w`=切分支、`s` 或 `/`=搜索、`Cmd/Ctrl+K`=全局命令面板。
19. **网址后缀魔法**：PR/commit 网址加 **`.diff`/`.patch`** 拿纯文本差异；文件网址加 **`?plain=1`** 看带行号的源码；diff 网址加 **`?w=1`** 忽略空白改动。
20. **提交/发布的 RSS**：`仓库/commits/main.atom`、`仓库/releases.atom`，只追你关心的那条线，不必 watch 整个仓库。
21. **Review 的「建议修改」**：用 ` ```suggestion ` 代码块写出建议改法，作者一键采纳提交。（详见第 0 章⑦）
22. **直接粘图 + 跨 fork 比较**：Issue/PR 评论框直接 Ctrl+V 粘截图自动上传；网址 `仓库/compare/main...某人:他的分支` 直接对比任意两个 fork/分支。

---

> **结语**：基础卷让你「会用」，进阶卷让你「掌控」。真正的顶尖不在于记住多少命令，而在于——**理解模型、信任工具、敬畏协作**。剩下的，交给刻意练习。

*本手册可自由修改、打印、分发。与《GitHub 使用手册》（基础卷）配套使用。*
