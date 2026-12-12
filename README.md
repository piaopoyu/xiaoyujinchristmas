# 🎄 Christmas Album

11 张照片做成的 3D 粒子圣诞树相册（React + Three.js + MediaPipe 手势）。

在线访问地址（部署完成后）：

```
https://<你的用户名>.github.io/<仓库名>/
```

## 部署到 GitHub Pages

1. 在 GitHub 新建一个公开仓库（例如 `christmas-album`），不要勾选初始化 README。
2. 把这个文件夹里的**全部内容**（不是文件夹本身）上传到仓库根目录：
   - 网页端：仓库页 → `Add file` → `Upload files`，把 `index.html`、`assets/`、`photos/`、`bgm.mp3`、`vite.svg`、`.nojekyll` 一起拖进去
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

## 加照片（以后要加就这么做）

照片文件名就是序号，`photos/1.jpg`、`2.jpg`、`3.jpg`…… 数组顺序 = 展示顺序，第 N 条对应 `N.jpg`。

1. 把新图按序号放进源工程的 `christmas-tree-main/christmas-tree-main/public/photos/`，例如 `12.jpg`（竖图 jpg 就行，不用改尺寸/画质）。
2. 生成首屏用的小图（WebP，长边 768px，约 35KB 一张，附 JPEG 兜底，原图不动）：
   ```bash
   D:/anaconda/envs/xia/python.exe tools/make-web-photos.py
   ```
   `public/photos/web/12.webp` 和 `12.jpg` 会自动出现在 `dist` 里；忘了跑也能用，页面会退回原图，只是加载慢些。
3. 打开 `src/data/photos.ts`，在 `PHOTO_META` 数组末尾加一条，只需要标题和描述：
   ```ts
   { title: '新年快乐', date: '', desc: '新的一年也要一起过。' },
   ```
   横图可以顺便加 `aspect: 1.33`，不加也能正常显示。
4. 在源工程执行 `npm run build`，把 `dist` 里的 `index.html`、`assets/`、`photos/` 覆盖到本文件夹，然后 `git add -A && git commit && git push`。

> 如果换图后线上还是旧图（浏览器或 CDN 缓存），把 `src/data/photos.ts` 里的 `PHOTO_VERSION` 加一（现在是 `'7'`，下次改 `'8'`）再重新构建即可，所有照片地址会换成新版本，强制重新加载。

## 交互

- 鼠标：拖拽旋转、滚轮缩放、点击照片推近/再点开大图
- 键盘：`←` `→` 切图，空格暂停，`1` 开始旅程，`2` 结尾，`T` 胶片栏，`R` 重播，`Esc` 返回
- 手势查看照片：只识别左右挥动，一次挥动只切一张，切到第 11 张再往右挥会回到第 1 张（循环）
- 手势其他：张开手掌散开、握拳聚合、手掌推近聚焦、捏合暂停
