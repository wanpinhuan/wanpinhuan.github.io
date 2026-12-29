---
title: Hexo 新手写作指南：从新建文章到发布
date: 2026-12-23 12:00:00
cover: /images/hexo-writing-guide.svg
categories:
  - Hexo
tags:
  - Hexo
  - 写作
---

如果你刚开始使用 Hexo，写文章其实只需要记住一件事：文章是一个 Markdown 文本文件，放在博客的 `source/_posts/` 文件夹里。本文带你从打开博客文件夹开始，完成新建、编辑、预览和发布。

## 一、先认识博客文件夹

本文中的博客目录是 Windows 上的 `C:\hexo-blog`。在 VS Code 中选择「文件 → 打开文件夹」，打开这个目录。左侧文件列表里常用的几个位置是：

- `source/_posts/`：博客文章的存放位置。
- `source/images/`：可以自己新建，用来放文章图片。
- `_config.yml`：站点配置，一般不需要为了写一篇文章而修改它。
- `public/`：Hexo 生成的网站文件。它是构建结果，不是文章源文件。

## 二、新建一篇文章

### 方法一：在 VS Code 里新建文件

1. 在左侧文件列表中找到 `source/_posts/`。
2. 右键该文件夹，选择「新建文件」。
3. 输入文件名，例如 `我的第一篇文章.md`，然后按 Enter。
4. 在文件中写入文章内容并保存。

文件名末尾的 `.md` 表示这是 Markdown 文件。文件名尽量简短，建议用英文、数字和短横线，避免空格及特殊符号；文章显示的标题由文件顶部的 `title` 决定。

### 方法二：用 Hexo 命令创建

在 VS Code 中打开「终端 → 新建终端」。确认终端当前目录是 `C:\hexo-blog`，然后运行：

```powershell
npx hexo new post "我的第一篇文章"
```

Hexo 会在 `source/_posts/` 中创建文章文件。你也可以在 VS Code 左侧打开新文件继续编辑。命令只负责创建文件，不会替你写完文章。

## 三、写好文章开头的信息

Hexo 文章开头的 `---` 区域称为 Front Matter，用来设置标题、分类和标签。可以按下面的例子开始：

```markdown
---
title: 我的第一篇文章
date: 2026-12-23 12:00:00
categories:
  - 随笔
tags:
  - 入门
  - 写作
---

这里开始写正文。先用几句话说明这篇文章要分享什么。
```

注意事项：

- `title` 是网站上显示的文章标题。
- `date` 是发布时间。用 Hexo 命令创建文章时通常会自动写入；也可以保留自动生成的日期。
- `categories` 是分类；`tags` 是标签。列表项前面的空格和短横线要保留。
- Front Matter 必须由文件开头的 `---` 开始，并由另一行 `---` 结束。
- `# 一级标题`、`## 二级标题` 和 `### 三级标题` 可以整理文章结构。通常文章标题已经由主题显示，正文从 `##` 开始会更清楚。

## 四、用 Markdown 排版

Markdown 用简单符号表示常用格式：

```markdown
## 一个小标题

这是一段正文。**这一部分会加粗**，*这一部分会倾斜*。

- 清单第一项
- 清单第二项

1. 第一步
2. 第二步

这是一个链接：[Hexo 官网](https://hexo.io/)

> 这是一段引用。
```

代码示例可以用三个反引号包起来，并在开头标出代码语言：

````markdown
```js
console.log('你好，Hexo！');
```
````

保存后，本地预览就能看到排版效果。

## 五、设置首页摘要

如果希望首页只显示文章的开头摘要，在希望截断的位置单独添加 `<!-- more -->`：

```markdown
这是访客在首页先看到的简介。

<!-- more -->

从这里开始是文章的完整内容。
```

它不会显示成网页上的文字，而是告诉 Hexo 在此处分开摘要和正文。

## 六、添加图片

1. 在 VS Code 的 `source/` 文件夹里新建 `images` 文件夹（如果还没有）。
2. 把图片复制到其中，例如 `source/images/tea.jpg`。
3. 在 Markdown 中用路径引用：

```markdown
![桌上的一杯茶](/images/tea.jpg)
```

方括号中的文字是图片说明，也有助于使用屏幕阅读器的访客理解图片。图片名称尽量使用英文和短横线，避免路径中的空格。不要把图片放入 `public/`：下一次构建时 `public/` 会重新生成。

## 七、在本地预览

在博客根目录 `C:\hexo-blog` 打开终端，运行：

```powershell
npm run server
```

首次使用时若提示依赖未安装，先运行 `npm ci`，完成后再运行预览命令。浏览器打开 `http://localhost:4000/`，检查文章、图片、分类和排版。停止预览时回到终端按 Ctrl+C。

## 八、发布到博客

本博客推送到 GitHub 的 `main` 分支后，会自动构建并部署到 GitHub Pages。确认预览无误后，在 `C:\hexo-blog` 的终端运行：

```powershell
git status
git add source/_posts/我的第一篇文章.md
git commit -m "Add my first blog post"
git push
```

把 `git add` 后的文件名换成你实际创建的文件名。`git status` 会先显示哪些文件有更改；只添加本次文章和相关图片，可以避免把其他未完成的修改一并提交。推送完成后，在 GitHub 仓库的 **Actions** 页面查看部署进度；成功后访问 [我的博客](https://wanpinhuan.github.io/hexo-blog/) 查看文章。

以后每篇文章都重复「编辑 → 本地预览 → `git add` → `git commit` → `git push`」即可。

## 常见问题

- **找不到 `source/_posts/`：** 请确认 VS Code 打开的是 `C:\hexo-blog` 这一整个文件夹，而不是只打开了一篇 Markdown 文件。
- **`npx hexo` 提示找不到命令：** 在博客根目录运行 `npm ci`，等它完成后再试。
- **首页没有新文章：** 确认文件放在 `source/_posts/`，Front Matter 中有正确的 `title`，并检查文章日期没有设为未来日期。
- **图片显示不出来：** 确认图片实际位于 `source/images/`，文件名大小写和 Markdown 中的路径完全一致。
- **推送后网站还没更新：** GitHub Actions 部署需要一点时间。先检查 Actions 运行是否成功，再刷新网站。
