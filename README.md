# CREATIVE ARCHIVE V0.1

## 免费部署（首次建议使用电脑，之后手机独立使用）
1. 解压项目 ZIP。注册或登录 GitHub（仅部署者需要 GitHub 账号，应用本身无需登录）。
2. 创建名为 creative-archive 的 Public 仓库，默认分支 main。将解压后的文件上传到仓库根目录。不要上传自己的档案备份或图片。网页上传时若隐藏的 .github 文件夹未上传，可直接采用下面的分支部署方式。
3. 仓库 Settings → Pages → Build and deployment → Source 选择 Deploy from a branch，选择 main / (root)，Save。或者选择 GitHub Actions 使用随项目提供的工作流（二选一）。
4. 等待部署完成，在 Pages 页面复制实际网站地址，通常为 https://你的用户名.github.io/creative-archive/。
5. iPhone Safari 打开该地址，分享 → 添加到主屏幕 → 添加。首次联网打开，等待页面加载完成，再重新打开一次，随后开启飞行模式测试。

## 使用
WORKS / REFERENCES 切换；+ ADD 新建；编辑页可创建主题与载体、选择封面、移动图片顺序；SETTINGS 管理共享分类及备份。REFERENCES 编辑页选择 RELATED WORKS 建立关联。FIND INSPIRATION 打开 ChatGPT，需联网。

## 数据安全
所有档案保存在当前浏览器/主屏幕应用的 IndexedDB，不会上传到 GitHub。请始终使用同一个安装入口和网址；Safari 与主屏幕应用可能使用不同存储。清理网站数据、删除应用或系统回收空间可能造成数据丢失。SETTINGS → EXPORT ZIP 将备份保存到文件 App；RESTORE BACKUP 会在校验及确认后替换全部档案。仅支持本应用导出的原始 ZIP，不要重新压缩。备份为无压缩 ZIP，包含原图；大档案导出可能受到手机内存限制。持久化权限由浏览器决定，不能代替备份。HEIC 等图片能否预览取决于浏览器。GitHub 免费公开仓库只公开应用代码，不公开本地数据。

## 技术与验证
原生 HTML/CSS/JavaScript，无第三方运行时依赖，无需 npm 安装或构建。IndexedDB、Service Worker、Manifest、原生 ZIP STORE/CRC32。JavaScript 语法检查已通过。当前环境 Chromium 禁止访问本地 HTTP 地址，端到端测试未能运行；未在真实 iPhone/Safari 或 GitHub Pages 验证。请先使用非重要图片测试上传、筛选、编辑、删除、备份恢复及飞行模式，再导入正式档案。
