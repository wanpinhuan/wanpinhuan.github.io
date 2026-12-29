# wanpinhuan 的博客

基于 Hexo 8 和 [Milo](https://github.com/twhao/hexo-theme-milo) 主题。

## 本地预览

```powershell
npm ci
npm run server
```

访问 `http://localhost:4000/`。新增文章：

```powershell
npx hexo new post "文章标题"
```

## 构建

```powershell
npm run clean
npm run build
```

生成的网站位于 `public/`。

## GitHub Pages

推送到 `main` 分支后，`.github/workflows/pages.yml` 会自动构建并部署。首次部署前，在 GitHub 仓库的 **Settings → Pages → Build and deployment** 中将 Source 设为 **GitHub Actions**。
