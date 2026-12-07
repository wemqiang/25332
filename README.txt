华夏千年·古城探迹 WebAR V3.0

新增：每个朝代弹窗内加入可交互 Three.js 3D 建筑示意模型。模型会自动缓慢旋转；鼠标/单指拖动可旋转，双指可缩放。不同历史时期显示不同建筑组合。

运行：将文件部署到支持 HTTPS 的静态网站（如 GitHub Pages），用手机浏览器打开。摄像头和中文 OCR 需要 HTTPS、网络连接及摄像头权限。也可在 localhost 测试。

依赖：Tesseract.js 中文识别模型、Three.js 从 jsDelivr CDN 加载；图片从 Wikimedia Commons 在线检索。首次加载需要网络。

说明：3D 模型为程序生成的教育性结构示意模型，并非经考古测绘验证的精确复原模型。建筑图片仍按原程序在线检索。请在真实手机设备上测试摄像头权限、WebGL 性能及触控操作。

V4：十类差异化建筑几何模型，含屋面瓦棱、柱网、台基、城墙、石拱与园林。均为教学示意，未按测绘数据复原。需联网加载 Three.js 与 OCR。

V5 PWA：将本目录所有文件上传到 GitHub 仓库根目录，Settings → Pages → Deploy from a branch → main / (root) → Save。通过 Pages 提供的 HTTPS 地址访问。Android Chrome 菜单安装应用；iOS Safari 分享 → 添加到主屏幕。首次访问需联网。离线缓存仅包含本地页面与图标；OCR、Three.js、在线图片仍依赖网络，不保证离线可用。未进行手机实测。


V6 安卓适配：建议使用更新版 Chrome 或 Edge，HTTPS 部署后通过菜单安装。后台切换自动关闭摄像头，返回后手动重新开启。低内存设备降低渲染像素比并关闭阴影。此包不是 APK，未实机测试；OCR、图片和外部3D库仍依赖网络。
