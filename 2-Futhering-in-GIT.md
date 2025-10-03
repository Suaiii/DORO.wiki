# 第二章：Git 核心操作 - 深入理解 Commit 与 Branch 分支管理

在第一章中，我们学习了如何初始化仓库、同步文件以及与他人协作。现在，我们将深入 Git 的心脏地带，学习其最强大、最核心的功能：分支 (Branching)。掌握了分支，你就能在不影响项目稳定版本的同时，安全、并行地开发新功能或修复 Bug。

---

## 目录
2.1. [重新认识 `git commit` - Git 的基石](#21-重新认识-git-commit---git-的基石)

2.2. [分支 `Branch` - Git 的“超能力”](#22-分支-branch---git-的超能力)

2.3. [分支的核心操作命令](#23-分支的核心操作命令)

2.4. [合并分支 `Merge` - 让工作成果回归主线](#24-合并分支-merge---让工作成果回归主线)

2.5. [清理工作：删除分支](#25-清理工作删除分支)

2.6. [完整工作流示例](#26-完整工作流示例)

---

### 2.1. 重新认识 `git commit` - Git 的基石

在深入分支之前，我们必须再次理解 `commit` 的本质。你可以将一个 `commit` 想象成一个**游戏存档点**或**项目快照**。

每一次你执行 `git commit`，Git 都会将你暂存的所有文件内容拍下一个快照，并将其永久保存在数据库中。每个快照都有一个唯一的ID，并且会指向它的上一个快照。

因此，你的项目历史就是一条由这些“快照”串起来的**提交链**：

```
(Commit A) <-- (Commit B) <-- (Commit C)
```
*`Commit C` 是最新的提交，它记录了 `Commit B` 是它的父提交，以此类推，形成了一条清晰的历史线。*

### 2.2. 分支 `Branch` - Git 的“超能力”

#### 2.2.1 为什么需要分支？

想象一下，你的 `main` 分支上运行着项目的稳定版本。现在，你需要同时处理两件事：
1.  开发一个复杂的新功能（例如“用户登录”），预计需要几天时间。
2.  修复一个线上版本突然出现的紧急 Bug。

如果你直接在 `main` 分支上开发新功能，开发到一半时，代码是混乱且不完整的。此时你将无法基于一份干净的代码去修复那个紧急 Bug。

**分支 (Branch) 正是为此而生。** 它能为你创建一个独立的开发环境，让你的所有修改都发生在这条独立的线上，完全不影响 `main` 分支的稳定。

#### 2.2.2 什么是分支？

一个非常关键的概念：**分支本质上只是一个指向某个 `commit` 的、可以移动的轻量级“指针”或“书签”。**

- `main` 分支并非特殊，它也只是一个 Git 默认创建的指针。
- `HEAD` 是另一个特殊的指针，它总是指向你**当前所在的分支**。

当你创建一个新分支时，Git 做的仅仅是新建一个指针，并让它和你当前所在的分支指向同一个 `commit`。这个操作快如闪电。

**例如，我们当前在 `main` 分支的 `Commit C` 上：**
```
(Commit A) <-- (Commit B) <-- (Commit C)  <-- [main] <-- [HEAD]
```
我们创建一个叫 `feature-login` 的新分支，它会立刻指向同一个 `commit`：
```
                                       <-- [feature-login]
                                      /
(Commit A) <-- (Commit B) <-- (Commit C)  <-- [main] <-- [HEAD]
```
*注意：此时我们创建了新分支，但我们所处的位置（`HEAD`）依然在 `main` 分支上。*

### 2.3. 分支的核心操作命令

#### 2.3.1 查看与创建分支
```bash
# 查看所有本地分支
# 当前所在的分支会用星号 * 标记
git branch

# 创建一个名为 "feature-login" 的新分支
# (这个命令只负责创建，并不会自动切换过去)
git branch feature-login
```

#### 2.3.2 切换分支
切换分支就是移动 `HEAD` 指针，让它指向你想要工作的分支。
```bash
# 切换到已存在的 "feature-login" 分支
git switch feature-login

# 也可以使用经典命令: git checkout feature-login
```
*(推荐使用 `git switch`，因为它的功能更专一，不易与其它功能混淆。)*

#### 2.3.3 创建并立即切换到新分支 (常用)
这是一个非常高效的快捷操作：
```bash
# 创建名为 "hotfix-bug" 的新分支，并立刻切换过去
git switch -c hotfix-bug

# 经典命令: git checkout -b hotfix-bug
```

#### 2.3.4 在新分支上提交
切换到新分支后，我们就可以安全地进行开发和提交了。例如，我们在 `feature-login` 分支上做一次新的提交 `Commit D`。
```bash
# (修改文件...)
git add .
git commit -m "Add login button UI"
```
提交后，只有 `feature-login` 这个指针会向前移动，而 `main` 指针保持不动！
```
                                      (Commit D)  <-- [feature-login] <-- [HEAD]
                                     /
(Commit A) <-- (Commit B) <-- (Commit C)  <-- [main]
```
**看，历史开始分叉了！** `main` 分支完全没有受到新功能开发的影响，它依然停留在稳定、干净的 `Commit C`。

### 2.4. 合并分支 `Merge` - 让工作成果回归主线

当 `feature-login` 功能开发测试完成后，你需要将它的代码合并回 `main` 分支，使其正式成为项目的一部分。

1.  **切换到目标分支**
    首先，要切换到**接收**成果的那个分支，通常是 `main` 分支。
    ```bash
    git switch main
    ```

2.  **执行合并命令**
    告诉 Git，把 `feature-login` 分支上的所有修改合并到我**当前所在**的分支 (`main`)。
    ```bash
    git merge feature-login
    ```
    Git 会自动找到两个分支的共同祖先，并将 `feature-login` 分支上的新提交应用到 `main` 分支上，形成一个新的合并提交。

### 2.5. 清理工作：删除分支

一旦一个功能分支被成功合并，它通常就可以被删除了，因为它已经完成了它的历史使命。这能帮助我们保持仓库的整洁。
```bash
# -d 参数 (delete) 会安全地删除一个已经合并过的分支
git branch -d feature-login
```
*如果一个分支上的工作还没有被合并，Git 会阻止你用 `-d` 删除它，以防数据丢失。如果你确定要放弃这个分支的所有工作，可以使用 `-D` (大写) 来强制删除。*

---

### 2.6. 完整工作流示例

让我们将以上所有命令串联起来，模拟一次完整的功能开发流程。

```bash
# 0. 假设我们当前在 main 分支上
git branch

# 1. 为新功能“用户个人资料页”创建并切换到新分支
git switch -c feature-profile

# 2. 在 new-feature 分支上努力工作...
#    (创建 profile.html, 修改 style.css...)
git add .
git commit -m "Feat: Add basic profile page structure"
#    (继续开发，添加头像上传功能...)
git add .
git commit -m "Feat: Implement avatar upload"

# 3. 功能开发完成，准备合并回 main
#    首先，切换回 main 分支
git switch main

# 4. (好习惯) 在合并前，先确保 main 分支是最新版本
git pull origin main

# 5. 将 feature-profile 分支合并到 main
git merge feature-profile

# 6. 将合并后、包含了新功能的 main 分支推送到远程 GitHub
git push origin main

# 7. 删除已经不需要的本地功能分支
git branch -d feature-profile
```

至此，你就完成了一次安全、规范、独立的分支开发与合并。这就是 Git 分支的魅力：**并行开发，互不干扰，按需合并**。它是所有现代软件团队协作的基石。