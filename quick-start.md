# Git & GitHub 新手完全指南：从本地同步到团队协作

本指南旨在帮助初学者快速掌握 Git 和 GitHub 的核心用法，内容涵盖从安装配置、创建和同步第一个项目，到日常的代码更新以及邀请团队成员进行协作。

---

## 目录
1.  [准备工作：安装与配置](#1-准备工作安装与配置)
2.  [核心流程：将你的本地项目首次同步到 GitHub](#2-核心流程将你的本地项目首次同步到-github)
3.  [日常使用：更新与同步](#3-日常使用更新与同步)
4.  [团队协作：邀请他人并共同开发](#4-团队协作邀请他人并共同开发)
5.  [常见问题与解决方案 (FAQ)](#5-常见问题与解决方案-faq)

---

### 1. 准备工作：安装与配置

在开始之前，请确保你完成了以下准备工作。

#### **第一步：安装 Git**
-   从 [git-scm.com](https://git-scm.com/downloads) 下载适合你操作系统的 Git 并安装。安装时使用默认选项即可。
-   安装完成后，你将拥有一个名为 **Git Bash** 的命令行工具（Windows 用户强烈推荐使用）。

#### **第二步：注册 GitHub 账号**
-   访问 [github.com](https://github.com) 并创建一个免费账号。

#### **第三步：配置 Git 用户信息**
打开 Git Bash（或你的终端），输入以下命令来配置你的用户名和邮箱。这些信息会出现在你的每一次提交记录中。
```bash
# 设置你的用户名
git config --global user.name "Your Name"

# 设置你的邮箱 (建议使用注册 GitHub 的邮箱)
git config --global user.email "youremail@example.com"
```

---

### 2. 核心流程：将你的本地项目首次同步到 GitHub

这个流程用于将一个**已存在的本地文件夹**上传到一个**全新的 GitHub 仓库**。

#### **第一步：在 GitHub 上创建空的远程仓库**
1.  登录 GitHub，点击右上角的 `+` 号，选择 **New repository**。
2.  填写仓库名，选择 `Public` (公开) 或 `Private` (私有)。
3.  **极其重要**：**不要**勾选任何 “Initialize this repository with...” 的选项（如 README, .gitignore）。我们需要一个完全空的仓库。
4.  点击 **Create repository**。
5.  创建后，复制页面上提供的仓库 URL，形如 `https://github.com/your-username/your-repo.git`。

#### **第二步：在本地文件夹中初始化 Git**
1.  打开 Git Bash，使用 `cd` 命令进入你的项目文件夹。
    ```bash
    cd /path/to/your/project
    ```
2.  初始化本地仓库，并重命名主分支为 `main` (与 GitHub 保持一致)。
    ```bash
    git init
    git branch -M main
    ```

#### **第三步：关联本地与远程仓库**
将你的本地仓库与你在 GitHub 上创建的空仓库连接起来。`origin` 是远程仓库的默认别名。
```bash
# 将下面的 URL 替换为你自己的仓库 URL
git remote add origin [https://github.com/your-username/your-repo.git](https://github.com/your-username/your-repo.git)
```

#### **第四步：添加、提交与推送**
1.  **添加**所有文件到 Git 的暂存区。
    ```bash
    git add .
    ```
2.  **提交**这些文件到你的本地仓库，并附上一条说明。
    ```bash
    git commit -m "Initial commit"
    ```
3.  **推送**你的本地提交到 GitHub 远程仓库。
    ```bash
    # -u 参数会将本地 main 分支与远程 main 分支关联，方便以后操作
    git push -u origin main
    ```
执行完毕后，刷新你的 GitHub 仓库页面，就能看到所有文件了。

---

### 3. 日常使用：更新与同步

项目上传后，日常的开发就是不断地修改、保存和同步。

#### **将本地修改推送到 GitHub (上传)**
当你修改或添加了新文件后，遵循“添加 -> 提交 -> 推送”三部曲。
```bash
# 1. 添加所有修改过的文件
git add .

# 2. 提交修改，并写清楚本次修改的内容
git commit -m "这里写下你的修改说明, 比如: 增加了新功能"

# 3. 推送到 GitHub
git push
```

#### **从 GitHub 拉取最新更改 (下载)**
如果团队其他成员更新了代码，你需要先将最新的代码拉取到本地。
```bash
git pull
```
**最佳实践**：在每天开始工作或准备推送自己的修改前，先执行 `git pull`，确保你的本地代码是最新版本，这可以有效避免冲突。

---

### 4. 团队协作：邀请他人并共同开发

你可以邀请任何人来协作管理你的仓库。

#### **作为仓库所有者：如何添加协作者**
1.  进入你的 GitHub 仓库页面。
2.  点击 **Settings** -> **Collaborators**。
3.  点击 **Add people** 按钮。
4.  输入协作者的 GitHub 用户名、全名或邮箱进行搜索，然后点击邀请。
5.  被邀请者会收到一封邮件，**接受邀请**后，他们就获得了向这个仓库推送代码的权限。

#### **作为协作者：如何参与项目**
如果你被邀请加入一个项目，你的工作流程如下：

1.  **首次参与：克隆仓库**
    你**不需要** `git init`，而是直接将整个远程仓库复制（克隆）到你的本地电脑。
    ```bash
    # 从仓库主页复制 URL
    git clone [https://github.com/owner-username/the-repo.git](https://github.com/owner-username/the-repo.git)
    ```
    这会在当前目录下创建一个与仓库同名的文件夹，里面包含了所有代码和 Git 历史。

2.  **日常开发**
    进入项目文件夹后，你的日常工作流程和仓库所有者一样：
    ```bash
    # 1. (重要) 开始修改前，先拉取最新代码
    git pull

    # 2. 进行你的修改、添加新文件...

    # 3. 提交你的修改
    git add .
    git commit -m "协作者的修改说明"

    # 4. 推送你的修改
    git push
    ```

---

### 5. 常见问题与解决方案 (FAQ)

#### **Q1: `Permission denied (publickey)` 错误**
这个错误意味着你使用了 SSH 方式连接，但你的电脑没有向 GitHub "注册" 过。

-   **快速解决方案**：切换到 HTTPS 连接方式。
    ```bash
    # URL 从你的仓库主页复制
    git remote set-url origin [https://github.com/your-username/your-repo.git](https://github.com/your-username/your-repo.git)
    ```
    之后推送时，会提示你登录。注意：密码处需要输入在 GitHub 设置中生成的 **Personal Access Token (PAT)**，而不是你的账户密码。
-   **推荐解决方案**：配置 SSH 密钥。按照 [GitHub 官方文档](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) 生成密钥并添加到你的 GitHub 账户中。

#### **Q2: 如何删除仓库？**
进入仓库的 **Settings**，滚动到最下方的 **Danger Zone**，点击 **Delete this repository**，并按提示输入仓库全名确认。**此操作不可逆，请谨慎！**