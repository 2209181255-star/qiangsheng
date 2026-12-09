强盛操盘 · GitHub Pages 手机 PWA

发布到 GitHub Pages：
1. 把 pwa-deploy 文件夹中的全部文件放到仓库发布根目录（如果 Pages 使用 /docs，则放入 docs/）。保留文件之间的相对路径。
2. GitHub 仓库 Settings → Pages，选择对应分支和目录发布。
3. Pages 部署成功后，用 Android Chrome 打开 https://<账号>.github.io/<仓库名>/。点页面顶部“安装应用”；若没有弹窗，从 Chrome 菜单选择“安装应用”或“添加到主屏幕”。

此版适配 GitHub Pages 仓库子路径，包含手机竖屏布局、PWA 安装、Service Worker 外壳缓存、本地持仓、盈亏估算、阈值扫描、扫描记录、预警和 JSON 备份恢复。数据保存在当前手机浏览器。

行情直接请求东方财富公开接口；跨域策略或接口变更可能导致请求失败，页面会显示中断状态。延迟未知，不保证实时行情。离线时保留界面，但不能获取行情。
