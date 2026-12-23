# StudyOS v0.1

兰州理工大学·焊接技术与工程专业个人学习管理平台。

## 本地预览
直接双击 `index.html`，使用现代浏览器打开即可。

## 发布到 GitHub Pages
1. 在 GitHub 新建仓库 `StudyOS`（建议 Public）。
2. 将本目录中的 `index.html`、`README.md` 上传到仓库根目录。
3. 打开仓库 Settings → Pages。
4. 在 Build and deployment 中选择 Deploy from a branch。
5. Branch 选择 `main`，目录选择 `/ (root)`，保存。
6. 等待 Actions 部署完成，访问 `https://你的用户名.github.io/StudyOS/`。

## 数据说明
当前版本使用浏览器 localStorage 保存数据。不同浏览器/设备的数据不自动同步。请定期使用“数据与备份”导出 JSON。
本版本的间隔复习为简化调度逻辑，不是完整 FSRS 算法。
