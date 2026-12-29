---
title: Windows 新手指南：备份 Hexo 博客并推送到 GitHub Pages
date: 2026-12-23 12:05:00
cover: /images/github-backup-deploy.svg
categories:
  - Hexo
tags:
  - Hexo
  - GitHub
  - 备份
  - 部署
---

把博客放在自己电脑里写作很方便，但电脑故障时，本地文件可能会丢失。把博客的源文件推送到 GitHub，一方面可以保存版本历史、作为一份远程备份，另一方面也可以自动发布成网站。

本文按 Windows 和 `C:\hexo-blog` 目录讲解，适合第一次接触 Git 的读者。这个博客已经配置好 GitHub Actions：以后把内容推送到 `main` 分支，GitHub 会自动构建并部署，不需要手动上传 `public/`。

## 先弄清楚：哪些文件要备份？

Hexo 的文章、设置和依赖清单才是网站的源文件。这个项目的 Git 忽略规则会排除 `node_modules/` 和 `public/`：

- `source/`：文章、页面和图片，**应该保存并推送**。
- `_config.yml`、`package.json`、`package-lock.json`：站点配置和依赖清单，**应该保存并推送**。
- `.github/workflows/`：自动构建及部署设置，**应该保存并推送**。
- `.gitignore`：告诉 Git 哪些本地生成文件不需要提交，**应该保存并推送**。
- `node_modules/`：已安装的程序依赖，可由 `npm ci` 重新安装，通常不提交。
- `public/`：Hexo 生成的网站文件，可由 Hexo 重新构建，通常不提交。

所以，不要因为 GitHub 上看不到 `public/` 就以为网站漏传了。仓库保存的是可重新生成网站的源文件；GitHub Actions 会从这些源文件生成 `public/` 并发布。

## 第一步：准备本地工具

这台博客电脑已经有 Node.js、npm 和 Git。新电脑则需要先安装：

1. 安装受支持的 Node.js LTS。安装包中包含 npm。安装完成后关闭并重新打开终端。
2. 安装 Git for Windows，并在安装过程中保留 Git Credential Manager（Git 凭据管理器）的默认选项。
3. 在 VS Code 中选择「文件 → 打开文件夹」，打开 `C:\hexo-blog`。
4. 选择「终端 → 新建终端」，确认终端路径为 `C:\hexo-blog`。

在终端运行以下命令检查安装：

```powershell
node --version
npm --version
git --version
```

如果提示找不到命令，请确认安装成功，然后重新打开终端。不要把 GitHub 密码、访问令牌或双重验证代码粘贴到文章、命令或聊天中。使用 HTTPS 推送时，按 Git Credential Manager 打开的 GitHub 登录页面授权即可。

## 第二步：确认本地仓库连着正确的 GitHub 仓库

本博客的 GitHub 地址是：

```text
https://github.com/wanpinhuan/hexo-blog
```

在 `C:\hexo-blog` 终端运行：

```powershell
git status
git remote -v
```

`git status` 会显示当前分支和文件改动；`git remote -v` 会显示远程仓库地址。本项目应该能看到名为 `origin` 的远程地址，指向 `https://github.com/wanpinhuan/hexo-blog.git`，当前分支为 `main`。

如果这是已经使用的 `C:\hexo-blog` 文件夹，它已经初始化并连上远程仓库，**不要再次运行 `git init`，也不要再次添加 `origin`**。重复配置容易让新手遇到「remote origin already exists」等错误。

### 换一台电脑时

不要把已有项目直接覆盖到一个不确定的文件夹。可以在 VS Code 中打开一个准备放博客的位置（例如 `C:\Users\你的用户名\Documents`），再打开终端并运行：

```powershell
git clone https://github.com/wanpinhuan/hexo-blog.git
cd hexo-blog
npm ci
```

首次克隆时 Git Credential Manager 可能会打开 GitHub 登录页面。按提示完成登录即可。`git clone` 会下载仓库和历史记录；`npm ci` 会根据锁定文件安装 Hexo 及主题等依赖。以后在这份克隆出来的博客目录里写作和推送。

## 第三步：本地写作并检查

在 VS Code 中编辑 `source/_posts/` 下的 Markdown 文章。图片放在 `source/images/`，不要直接编辑 `public/` 中生成的文件。

在博客根目录运行下面的命令：

```powershell
npm ci
npm run clean
npm run build
```

`npm ci` 根据 `package-lock.json` 安装依赖；`npm run clean` 清除上次生成的网站；`npm run build` 将博客生成到 `public/`。已经安装好依赖时，日常编辑通常不必重复执行 `npm ci`。

也可以运行 `npm run server`，然后打开 `http://localhost:4000/` 在本机预览。按 Ctrl+C 停止预览。构建后的 `public/` 是本地生成结果，GitHub Actions 会在远端重新生成并部署它。

## 第四步：把更改保存到 Git

在文章编辑完成后，先运行：

```powershell
git status
```

阅读显示的文件列表，确认里面是这次要保存的文章、图片或配置。只暂存明确需要提交的文件，例如：

```powershell
git add source/_posts/本次文章文件名.md
git add source/images/图片文件名.jpg
```

把第一行的文件名替换成你刚写的文章文件名。第二行只有在这次确实新增了图片时才需要，并要替换成真实文件名。若改了其他文章、页面或配置，也逐个使用 `git add` 添加对应路径。`git add` 的作用是把选中的修改放入下一次提交。

再次确认：

```powershell
git status
```

如果列表中的改动正确，创建一个本地提交：

```powershell
git commit -m "Add a new blog post"
```

提交信息可以简短说明本次改动，例如 `Add Hexo writing guide`。提交会把已暂存的改动保存为一条本地版本记录；此时还没有把它上传到 GitHub。

## 第五步：推送到 GitHub 并自动部署

第一次将现有本地项目连接到远程仓库时，通常使用 `git push -u origin main`；本项目已经设置好上游分支，以后的日常推送运行：

```powershell
git push
```

如果 Git Credential Manager 要求登录，会打开 GitHub 页面。请在 GitHub 官方登录页面完成授权，不要把密码或令牌写进命令。推送成功后，本地提交和选定的源文件会出现在 GitHub 仓库的 `main` 分支中。

每次推送到 `main`，`.github/workflows/pages.yml` 会自动：

1. 获取 GitHub 上最新的源文件。
2. 安装项目依赖。
3. 执行 Hexo 构建。
4. 将生成的网站发布到 GitHub Pages。

在仓库页面打开 **Actions**，进入最新的 **Deploy Hexo to GitHub Pages** 运行，等待 `build` 和 `deploy` 两项都显示成功。随后访问 [https://wanpinhuan.github.io/hexo-blog/](https://wanpinhuan.github.io/hexo-blog/) 检查网站。首次部署或更新可能需要等待一会儿，并可尝试刷新浏览器。

## 日常更新：记住这几条命令

平常写好文章并本地检查后，在 `C:\hexo-blog` 终端运行：

```powershell
git status
git add source/_posts/本次文章文件名.md
git commit -m "Add a blog post"
git push
```

如果一篇文章附带图片，也用 `git add` 加上那张图片；不要只添加文章而漏掉它引用的图片。每次提交前检查 `git status`，能帮助你发现忘记添加的文章或图片。

## 本地和 GitHub 各自是什么备份？

- **本地项目文件夹**让你能继续写作和预览。
- **GitHub 仓库**保存推送上去的源文件和版本历史。只有执行 `git push` 后的新提交才会上传；仅保存在电脑上的修改不算远程备份。
- **GitHub Pages**是从源文件生成出来的网站，不等于文章源文件备份。

重要文章和图片建议另做一份独立的本地备份，例如定期将 `source/`、`_config.yml`、`package.json`、`package-lock.json` 和 `.github/` 复制到另一块磁盘或可信的备份位置。`node_modules/` 与 `public/` 可以重建，通常无需包含在备份中。独立副本可帮助应对误删、账号无法使用或设备损坏。

## 新手常见问题

### `fatal: not a git repository`

终端不在博客根目录。请运行：

```powershell
cd C:\hexo-blog
git status
```

如果这是刚从 GitHub 下载的项目，确认已经执行 `git clone`，并进入克隆生成的项目文件夹。

### `remote origin already exists`

本地仓库已有名为 `origin` 的远程地址。不要重复添加，先检查：

```powershell
git remote -v
```

如果地址指向本博客的 GitHub 仓库，就可以继续使用。

### 推送时要求先同步，或出现 `non-fast-forward`

远程分支有本地还没有的提交。先运行 `git status` 检查工作区：如果有尚未提交的修改，先完成备份并提交，或者先按自己的习惯妥善保存这些修改；确认工作区干净后，再运行：

```powershell
git pull --rebase
```

如果提示冲突，在 VS Code 中打开冲突文件，选择并整理出正确内容、保存文件，然后运行 `git add` 添加已解决的文件并运行 `git rebase --continue`。如果不确定如何处理，可以用 `git rebase --abort` 取消这次同步，先寻求帮助；不要使用 `git push --force`，也不要删除或重置仓库。

### 推送成功了，但网站还没变化

打开 GitHub 仓库的 **Actions**，检查最新部署是否成功。若构建失败，点开失败步骤阅读错误信息；若仍在运行，请等它结束。确认成功后再刷新网站。

### GitHub 上看不到 `public/`

这是正常的。本仓库的 `.gitignore` 排除了 `public/` 和 `node_modules/`。GitHub Actions 使用仓库中的文章和配置重新生成网站，再将构建结果发布到 Pages。

### 找不到文章或图片

确认文章位于 `source/_posts/`，图片位于 `source/images/`；再运行 `git status`，确认文章和图片都已添加、提交并推送。文章图片应使用例如 `![图片说明](/images/图片文件名.jpg)` 的站内路径。

## 安全提醒

- 不要把账号密码、GitHub 访问令牌、双重验证代码或恢复码写入博客、Git 配置文件、命令行记录或截图。
- 不要对不认识的网站提供 GitHub 授权。
- 不要使用 `git push --force` 覆盖远程历史，除非你清楚后果并确定确有需要。
- 推送前查看 `git status`；不要为了省事把包含密钥或私人资料的文件一起上传。
