# Free Web Hub V3.0

## 首次发布（GitHub Pages / 免费公开仓库）
1. 登录 GitHub，新建公开仓库 `free-web-hub`，默认分支 `main`。
2. 解压本包，将以下文件上传至仓库对应路径（不要上传 ZIP 本身）：
   - `index.html`
   - `projects.json`
   - `scripts/capture.cjs`
   - `.github/workflows/pages.yml`
   - `README.md`（可选）
   使用 GitHub 网页的 Add file → Upload files 拖入文件夹内容；如隐藏文件夹未上传，可用 Add file → Create new file，分别输入完整路径并复制对应文件内容。若已有旧版导航站，覆盖同名文件即可。
3. Settings → Pages → Build and deployment → Source 选择 **GitHub Actions**，不是 Deploy from a branch。
4. Actions → Build thumbnails and publish Pages → Run workflow → main → Run workflow。如有首次工作流权限提示，按仓库页面提示启用。确保 build 和 deploy 均成功。
5. 打开 `https://你的用户名.github.io/free-web-hub/`。使用原账号时预计为 `https://xinleiyang007.github.io/free-web-hub/`（只有部署成功后才可访问）。

## 新增项目（以后只更新 JSON）
1. 打开网站，确认底部显示已读取线上数据。
2. 点击管理网页，填写名称、分类、网址和简介，可选上传真实截图。
3. 点击加入草稿，检查预览。点击导出 projects.json。
4. 在仓库根目录 Add file → Upload files，上传同名 projects.json，Commit changes 到 main。不要改成 projects (1).json。
5. Actions 自动生成缩略图并部署。确认成功后打开网站，点击刷新，或直接重新打开。网页每 5 分钟检查数据，恢复标签页时也会检查。GitHub/CDN 仍可能有传播延迟，旧草稿请点击放弃草稿恢复线上内容。

## 缩略图
- 发布工作流使用 Playwright Chromium 访问公开 HTTP/HTTPS 网页，以 1440×900 截取画面，生成 WebP。
- 截图失败（如反爬、登录限制、连接超时）则显示明确标注的占位图。可以在管理界面上传真实截图并导出 JSON 作为替代。
- 截图只在发布工作流执行时重新生成，不是实时直播；可手动运行 workflow 更新。链接较多时构建时间会增加。不要添加私密、登录后或带访问令牌的网址。
- 访客不会被自动跳转到链接，也不会把管理草稿写入仓库。静态网页本身没有写入 GitHub 的权限；公开仓库的项目数据与自定义缩略图均对外公开。

## 本地查看
直接打开 index.html 可以查看内置首个样例及管理界面；浏览器可能阻止本地 JSON 请求，管理界面可导入 projects.json。线上实际截图需要工作流执行成功。

## 验证
已对 JavaScript 进行语法检查，并使用本地 Chromium、模拟 JSON 响应及导出接口，验证初始加载、关键词筛选、新增项目、导出内容及移动端宽度。未验证真实 GitHub Actions 部署或外站截图，当前环境无法直接访问目标网站截图。
