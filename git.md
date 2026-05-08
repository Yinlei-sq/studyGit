





![img](https://www.runoob.com/wp-content/uploads/2015/02/git-workflow-runoob-1770781044589.svg)

```
main ───●──────────────────────────────●───  （线上发布版本）
         \                            /
dev  ─────●─────●─────●──────●──────●───  （开发集成分支）
              \     \     \     /
feature/A ─────●─────●───●──/  （A做完，合入dev，删除）
                        \
feature/B ───────────────●●────/    （B做完，合入dev，删除）
                                  \
feature/C ───正在开发中，还没合──────  （你的分支，基于最新dev切的）
```



## 第一阶段：项目启动（拉取代码、环境准备）

### 1. 克隆仓库或初始化
```bash
# 场景1：加入已有项目
git clone <仓库地址>
cd <项目名>


git init
# 把你写的代码添加到暂存区
git add .
# 提交到本地仓库
git commit -m "chore: initial project scaffold"
# 绑定远程仓库（只绑一个，叫 origin）
git remote add origin https://github.com/Yinlei-sq/studyGit.git
# 确认你的默认分支名
git branch
# 推送到远程（假设分支是 main）
git push -u origin main
```
 `git init` 后第一件事是创建 `.gitignore`（排除 `.pyc`、`__pycache__`、`.vscode`、模型权重文件等）。

推送新项目

```bash
git init
git add README.md #
git commit -m "first commit"
git branch -M main
git remote add origin 仓库地址 #https://github.com/Yinlei-sq/studyGit.git
git push -u origin main	
```

推送现有仓库

```bash
git remote add origin 仓库地址 #https://github.com/Yinlei-sq/studyGit.git
git branch -M main
git push -u origin main
```



### 2. 了解分支策略
- 查看当前有哪些分支：`git branch -a` 查看远程和本地仓库所有分支

```bash
(base) PS E:\study_git> git branch -a
  dev
* main
  remotes/origin/dev
  remotes/origin/main
```

- 确认主分支和开发分支：通常 `main` 是线上代码，`dev` 是开发集成分支。

---

## 第二阶段：日常开发

### 3. 创建功能分支
```bash
# 从最新的dev分支切出自己的功能分支
git checkout dev
git pull origin dev  拉取最新代码
git checkout -b feature/xxxxxx   #创建新分支
```
分支命名规范，如 `feature/xxx`、`bugfix/xxx`、`hotfix/xxx`。

### 4. 开发过程中的提交
```bash
# 边写代码边提交，粒度要小
git add models/weed_detector.py
git commit -m "feat: add YOLO11 model backbone for weed detection"

git add utils/data_loader.py
git commit -m "feat: implement data augmentation for field images"

git add config/train_config.yaml
git commit -m "chore: update training hyperparameters"
```
- 使用 **约定式提交**（`feat:`、`fix:`、`chore:`、`docs:`），方便后续自动生成变更日志。
- 提交粒度“小而完整”——每个 commit 只做一件事，方便日后 `git bisect` 定位问题。

### 5. 处理临时中断（stash 妙用）
```bash
# 代码写到一半，需要紧急修复一个bug
git stash save "WIP: half-done data preprocessing"
# 切去修bug...
git checkout feature/weed-detection-module
git stash pop   # 回来继续
```
这是真实开发中高频操作，能说出来说明你真的写过协作代码。

### 6. 保持与主分支同步
```bash
# 工作前，先把dev的最新代码合过来，避免最后合并时冲突爆炸
git checkout dev
git pull origin dev
git checkout feature/weed-detection-module
git rebase dev    # 或 git merge dev 团队使用git merge dev
```
| 方面       | `git rebase dev`                                           | `git merge dev`                                       |
| :--------- | :--------------------------------------------------------- | :---------------------------------------------------- |
| **结果**   | 把你 feature 分支的提交“续接”到 dev 最新处，历史是一条直线 | 在 feature 分支上生成一个“合并提交”，历史是分叉再汇合 |
| **优点**   | 提交历史干净，像在最新代码上直接开发                       | 保留完整的时间线，操作安全                            |
| **缺点**   | 如果已推送过，需要强制推送，有风险                         | 多了很多合并提交，历史显得乱                          |
| **何时用** | 个人 feature 分支，还没推送或只有你一个人用                | 多人共用的分支，或者你不确定 rebase 后果              |

个人开发用 `rebase` 保持历史清爽，公共分支用 `merge` 保留记录。

---

## 第三阶段：提交审核（协作核心环节）

### 7. 功能开发完成，整理提交历史
```bash
# 如果开发过程中commit比较乱，整理一下再提PR
git rebase -i HEAD~5   # 交互式合并最近5个提交，把零散的压缩成几个有意义的commit
```
`rebase -i` 是体现 Git 功底的操作，说明你在意提交历史的质量，知道 `squash`（压缩）、`reword`（改注释）、`edit`（拆分）等用法。

### 8. 推送并创建合并请求
```bash
git push origin feature/weed-detection-module
# 然后在GitLab/GitHub网页端创建 Merge Request / Pull Request
```
- 在 MR/PR 描述中写清楚：做了什么、怎么测试的、是否需要关注的地方。
- 指定 Reviewer，等代码审查。

### 9. 处理 Code Review 意见
```bash
# 审查人有修改意见，改完后追加提交
git add models/weed_detector.py
git commit -m "fix: adjust NMS threshold based on review feedback"
git push origin feature/weed-detection-module
```
MR/PR 会自动更新，审查人重新审阅通过后，由有权限的人点击合并。

---

## 第四阶段：合并与上线

### 10. 合并到开发/主分支
- 通过后，通常由维护者在网页端点击 **Merge**（可选择 `merge commit`、`squash merge`、`rebase merge`）。
- 合并后，删除远程功能分支（网页端一般自动勾选），本地也清理一下：
```bash
git checkout dev
git pull origin dev
git branch -d feature/weed-detection-module   # 删除本地分支
```

### 11. 打标签（发布版本）
```bash
# 当dev代码稳定，准备上线/交付时，合入main并打版本标签
git checkout main
git merge dev
git tag -a v1.0.0 -m "release: first production model with 92% mAP"
git push origin v1.0.0
```
**面试亮点**：提到 `git tag` 和语义化版本（如 `v1.0.0`），说明你有发布管理的意识。

---

## 第五阶段：紧急修复

### 12. 线上出bug，紧急热修复
```bash
# 从main拉出热修复分支
git checkout main
git checkout -b hotfix/inference-timeout-fix

# 改完、测试完、提交
git add .
git commit -m "fix: resolve inference timeout by optimizing tensor resize"
git push origin hotfix/inference-timeout-fix

# 紧急合入main，发布 v1.0.1
# 同时把修复同步回dev，避免下次发版带着旧bug上线
git checkout dev
git cherry-pick <hotfix-commit-hash>   # 或直接 merge hotfix 分支
```
**面试亮点**：`cherry-pick` 是进阶操作，能把特定的修复提交“摘”到其他分支，避免把 hotfix 分支上可能还在试验的代码一起带过来。

## 面试模拟回答（串成一段话）



从接到任务开始，我会先 `clone` 仓库或 `init` 新项目，配好 `.gitignore`。然后根据团队的分支策略，从 `dev` 切出 `feature/xxx` 分支开始开发。日常开发中，我会保持提交粒度小而完整，遵循约定式提交规范。遇到临时中断，用 `stash` 暂存；每天用 `rebase` 同步 `dev`，避免最后合并时冲突堆积。

功能完成后，用 `rebase -i` 整理提交历史，然后推到远端，在 GitLab 上创建 Merge Request 等待 Code Review。审查意见修改通过后，由负责人合并到 `dev`，我清理本地和远程分支。

上线时，从 `dev` 合入 `main` 并打 `tag` 做版本标记。如果线上出紧急问题，从 `main` 切 `hotfix` 分支修复后，再 `cherry-pick` 回 `dev`，确保两条线都能收到修复。”









---

## 日常操作三步走（核心节奏）

### 第一步：先同步

```bash
git checkout dev
git pull origin dev
```

**目的**：拿到最新代码。

---

### 第二步：开新分支，写代码

```bash
git checkout -b feature/你要做的事
```

然后正常写代码，写一点就交一点：

```bash
git add 你改的文件
git commit -m "feat: 干了什么"
```

完一个小功能就 `add + commit`。

---

### 第三步：写完了，推上去让人审

```bash
git push origin feature/你要做的事
```

打开GitHub 网页，点“创建 Merge Request”，选审核人。

---

## 未通过让你改

直接在同一个分支继续改：

```bash
git add 改的文件
git commit -m "fix: 按意见改了什么"
git push origin feature/你要做的事
```

MR 页面会自动刷新，师兄再看一次就行。

---

## 师兄通过合并后，你收尾

```bash
git checkout dev
git pull origin dev
git branch -d feature/你要做的事
```

三个命令，清清爽爽回到干净状态。

---

## 速查卡片（可以直接截图存手机）

| 什么时候 | 做什么       | 命令                                                         |
| -------- | ------------ | ------------------------------------------------------------ |
| 每天开始 | 同步最新代码 | `git checkout dev` + `git pull origin dev`                   |
| 开始干活 | 开新分支     | `git checkout -b feature/xxx`                                |
| 写代码中 | 小步提交     | `git add .` + `git commit -m "xxx"`                          |
| 干完了   | 推送         | `git push origin feature/xxx`                                |
| 师兄让改 | 追加修改     | 改完 → `add` → `commit` → `push`                             |
| 合并后   | 清理         | `git checkout dev` → `git pull` → `git branch -d feature/xxx` |











---

## 一、快速对照表

| 场景                          | 命令                          | 一句话                               |
| ----------------------------- | ----------------------------- | ------------------------------------ |
| 改乱了工作区，还没 add        | `git restore 文件名`          | 放弃本地修改，回到上次 commit 状态   |
| 已经 add 到暂存区，想撤回来   | `git restore --staged 文件名` | 从暂存区移除，改动保留在工作区       |
| 已经 commit，想撤销那次提交   | `git reset --soft HEAD~1`     | 撤销 commit，改动回到暂存区          |
| 已经 commit，连改动都不想要了 | `git reset --hard HEAD~1`     | 彻底回到上一次提交，改动全丢         |
| 已经 push 到远程，要安全回滚  | `git revert HEAD`             | 生成一个新 commit 来抵消，不改写历史 |

---

## 二、详细操作

### 1. 还没 add（只在工作区）

```bash
# 单个文件恢复
git restore 文件名

# 所有文件恢复
git restore .
```

**适用**：你写着写着发现思路错了，想全部扔回最近一次 commit 时的样子。

---

### 2. 已经 add 到暂存区

```bash
# 撤出暂存区，改动还在工作区
git restore --staged 文件名
```

**适用**：你 `git add .` 后发现多加了不该提交的文件，想从暂存区移除，但代码不改。

---

### 3. 已经 commit 到本地仓库

这里用到 `git reset`，分三种模式：

```bash
# --soft：只撤销 commit，改动回到暂存区（最安全）
git reset --soft HEAD~1

# --mixed（默认）：撤销 commit 和 add，改动回到工作区
git reset HEAD~1

# --hard：彻底回到上一次 commit，改动全部删除（最危险）
git reset --hard HEAD~1
```

| 模式      | commit | 暂存区 | 工作区 |
| --------- | ------ | ------ | ------ |
| `--soft`  | 撤销   | 保留   | 保留   |
| `--mixed` | 撤销   | 清空   | 保留   |
| `--hard`  | 撤销   | 清空   | 清空   |

**适用**：你刚 commit 完发现注释写错了，或者漏了文件，用 `--soft` 可以重新提交。

---

### 4. 已经 push 到远程（公共分支）

**绝对不能用 `reset`，要用 `revert`。**

```bash
# 撤销上一次提交，生成一个新的 commit 来抵消
git revert HEAD

# 然后推送到远程
git push origin 分支名
```

**为什么不能用 reset？**
- `reset` 是删除历史，push 时需要 `--force` 强制推送
- `main`、`dev` 这类公共分支强制推送会直接搞崩整个团队
- `revert` 是"新增一个反向提交"，保留了所有人的历史记录

---

## 三、结合你实际场景的模拟

### 场景一：你自己 feature 分支上 commit 写错了

```bash
# 没有任何人看到，放心用 reset
git reset --soft HEAD~1
# 重新写注释提交
git commit -m "feat: 正确的提交说明"
```

### 场景二：你 push 到远程 feature 分支后才发现有问题

```bash
# 如果确定只有你一个人用这个分支
git reset --hard HEAD~1
git push --force origin feature/xxx

# 如果不确定有没有别人在用，或者不敢用 --force
git revert HEAD
git push origin feature/xxx
```

### 场景三：不小心在 dev 分支上直接 git merge 了

```bash
# 立刻撤销，用 revert 保持历史干净
git revert HEAD
git push origin dev
```

---

## 四、面试时你可以这样说

> “代码回滚按阶段来：还没 commit 的用 `git restore` 撤销；已经 commit 没 push 的用 `git reset --soft` 重新提交；已经 push 到公共仓库的，必须用 `git revert` 新增反向提交，绝不能 reset 后强制推送。我在日常开发里根据代码的状态来选，保证不对公共分支用 `--force`。”

这样就完整地把回滚的层次和安全性都讲清了。















### 一、 必须滚瓜烂熟的基础操作

-   **配置与初始化**：`git config`，`git init`，`git clone`
-   **日常提交流程**：
    -   `git add` （ `.` 和 `-A` 的区别？）
    -   `git commit` （`-m` 的规范写法？如何修改刚刚提交的注释？）
    -   `git push` / `git pull` （`pull` 其实是 `fetch` + `merge` 的组合）
    -   `git status` / `git log` （`log` 美化输出的参数，如 `--oneline`）
-   **分支操作**：
    -   `git branch` （查看、创建、删除分支）
    -   `git checkout` / `git switch` （切换分支）
    -   `git merge` （合并分支，需理解 **Fast-forward** 是什么）

### 二、 面试高频进阶考点

#### 1. 代码回滚与撤销（必问场景）

面试官常给一个场景，让你说怎么救急。

-   **工作区恢复**：
    -   “改乱了工作区，还没add，想回到最近一次commit的状态。” -> `git checkout -- <file>` 或 `git restore <file>`
    -   “已经add到暂存区了，想撤销出来。” -> `git reset HEAD <file>` 或 `git restore --staged <file>`
-   **版本回退**：
    -   “提交错了，想回到上一次提交，但保留修改。” -> `git reset --soft HEAD~1`
    -   “提交错了，工作区都不要了，彻底回到上一次。” -> `git reset --hard HEAD~1`
    -   **注意**：`reset` 和 `revert` 的区别是高频考点。`reset` 是“穿越”回过去（删掉历史），`revert` 是“新增一个提交”来抵消某次修改（保留历史）。**协作分支通常严禁用 `reset --hard`**。

#### 2. 合并与变基（核心协作能力）

-   **`merge` vs `rebase`**：面试官一定会问你的理解。
    -   `merge`：会生成一个合并提交，完整保留分支历史，但提交线可能很乱。
    -   `rebase`：把你分支上的提交“续接”到主分支最新节点，历史更清爽，像是直接在拉取后的最新代码上开发。
    -   **黄金法则**：**绝不要对已经推送到公共仓库的分支执行 rebase！**
-   **冲突解决**：“出现冲突了怎么办？”（先 `git status` 看冲突文件，手动编辑解决，`git add` 标记已解决，最后 `git commit` 或 `git rebase --continue`）

#### 3. 提交历史规范

结合你“代码规范”的描述，可以提一下 **Conventional Commits**（约定式提交），如 `feat:` 、`fix:` 、`docs:` 等，这能体现你的工程素养。

### 三、 实战场景速查（面试前突击看）

这几种情况在真实项目中很容易碰到，建议记住命令逻辑：

-   **场景：漏提交了文件，又不想多一条Commit记录。**
    -   用 `git commit --amend`，把漏掉的文件 `add` 后合并到上一次提交中。
-   **场景：开发到一半突然要修bug，手头代码又不够提交一次。**
    -   用 `git stash`（暂存工作现场），切分支改完后再用 `git stash pop`（弹出暂存）或 `git stash apply`（取出但不删除）回来继续。可以把 `stash` 想象成一个可倒出的草稿箱。
-   **场景：不小心把不该交的敏感文件（如config）提交并推送了。**
    -   不要只删文件然后提交，因为历史里还在。需要用 `git filter-branch` 或 `git filter-repo` 清理历史，或考虑让泄露的秘钥失效。

