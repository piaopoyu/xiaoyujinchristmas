# 🎄 Christmas Album

11 张照片做成的 3D 粒子圣诞树相册（React + Three.js + MediaPipe 手势）。

在线访问地址（部署完成后）：

```
https://<你的用户名>.github.io/<仓库名>/
```

## 部署到 GitHub Pages

1. 在 GitHub 新建一个公开仓库（例如 `christmas-album`），不要勾选初始化 README。
2. 把这个文件夹里的**全部内容**（不是文件夹本身）上传到仓库根目录：
   - 网页端：仓库页 → `Add file` → `Upload files`，把 `index.html`、`assets/`、`photos/`、`vite.svg`、`.nojekyll` 一起拖进去
   - 或命令行：
     ```bash
     cd christmas-web
     git init
     git add -A
     git commit -m "christmas album"
     git branch -M main
     git remote add origin https://github.com/<用户名>/<仓库名>.git
     git push -u origin main
     ```
3. 仓库 → `Settings` → 左侧 `Pages` → `Build and deployment`
   - Source 选 `Deploy from a branch`
   - Branch 选 `main`，目录选 `/ (root)`
   - 保存
4. 等 1–2 分钟，刷新 Pages 页面，顶部会出现 `Your site is live at ...`。

## 说明

- `index.html` 必须在仓库根目录，这是 GitHub Pages 的入口要求。
- `.nojekyll` 用来关闭 Jekyll 处理，避免静态资源被忽略。
- 所有资源都使用相对路径，因此部署在 `/<仓库名>/` 这样的子路径下也能正常加载。
- 手势识别需要摄像头，GitHub Pages 是 HTTPS，浏览器会正常弹出授权；模型文件从 CDN 下载，需要联网。
- 若在某些无 GPU 的环境里打开是黑屏，在网址后加 `?nopost` 关闭辉光后处理。
- 更换照片：修改源工程 `christmas-tree-main/christmas-tree-main/src/data/photos.ts` 与 `public/photos`，重新 `npm run build`，再把 `dist` 里的文件覆盖到本文件夹。

## 交互

- 鼠标：拖拽旋转、滚轮缩放、点击照片推近/再点开大图
- 键盘：`←` `→` 切图，空格暂停，`1` 开始旅程，`2` 结尾，`T` 胶片栏，`R` 重播，`Esc` 返回
- 手势：张开手掌散开、握拳聚合、左右挥手切图、手掌推近聚焦、捏合暂停
