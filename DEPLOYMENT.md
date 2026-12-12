# GitHub Pages 部署教程

## 方式一：自动部署（推荐）

仓库已包含 `.github/workflows/deploy-pages.yml`。

1. 在 GitHub 新建仓库并上传本项目全部源代码。
2. 默认分支使用 `main` 并推送代码。
3. 打开仓库 `Settings > Pages`。
4. 在 `Build and deployment` 中将 `Source` 设为 `GitHub Actions`。
5. 打开 `Actions`，等待 `Deploy KMD Yunmeng Xianyu` 工作流完成。
6. 部署地址会显示在工作流的 `deploy` 作业中，也会出现在 `Settings > Pages`。

以后每次推送到 `main` 都会自动重新构建和发布。

## 方式二：手动发布 dist

```powershell
npm ci
npm run build
```

将 `dist/` 目录发布到 GitHub Pages 即可。Vite 已设置 `base: "./"`，因此仓库部署在 `https://用户名.github.io/仓库名/` 时也能正确加载资源。

## 本地验证生产包

```powershell
npm run build
npm run preview
```

浏览器打开终端显示的地址。游戏不需要账号、后端或数据库；存档保存在当前浏览器的 `localStorage` 中。
