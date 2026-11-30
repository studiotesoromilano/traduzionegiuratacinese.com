Studio TesoroMilano | traduzionegiuratacinese.com | Vercel 404 修复版 2026-12-01

本包是在您已上传的完整网站基础上制作。包含 14 个 HTML 页面以及原有 CSS、favicon、sitemap 和 robots。
重要：网站内容集中于 public/ 文件夹，根目录 vercel.json 明确设置 outputDirectory 为 public。

在现有 GitHub 仓库上操作：
1. 解压此 ZIP。
2. GitHub 仓库 > Add file > Upload files。
3. 把 public 文件夹和 vercel.json（不要只上传 ZIP）拖到上传框；可以连同这个 README 上传。
4. Commit changes 到 main。GitHub 原有根目录的 index.html 和其他页面不用删除，部署优先使用 public/ 中的新版文件。
5. Vercel > 新项目 > Deployments：等待 GitHub 自动触发新生产部署；若未自动触发，请在 Deployments 中 Redeploy 最新提交。
6. 打开当前项目 Domains 列出的主域名检查 /、/zh/、/patenti-estere/、/procure-nomine-cina/。
7. 404 仍存在时，请去 Vercel 该次 Deployment 的 Output 标签，检查 public/index.html 是否被包含为网站首页；把部署输出截图发给助理。
8. Vercel 预览正常以后，再去 Namecheap 绑定正式域名；不要提前修改 DNS。

原有 GitHub 根目录 HTML 可留着，但长期建议统一使用 public/，不要在两个位置修改同一个网页。

注意：这次变更针对部署文件位置，并不能保证解决所有 404 原因；实际结果需要以 Vercel 部署输出为准。
