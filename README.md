# KTV 派对竞技

多人 KTV 派对竞技网页应用（PWA）：同一台手机轮流玩，随机抽歌、手动录入 KTV 评分、按规则判定受罚并随机抽惩罚。移动端优先、简约 UI、完全免费、无账号、无付费 API，数据只存在本机 IndexedDB，添加到主屏幕后可离线运行。

- `index.html`：单文件版应用（CSS/JS 已内嵌），GitHub Pages 直接托管。
- `manifest.webmanifest` / `sw.js` / 图标：PWA 安装与离线缓存。
- `ktv-party-game.zip`：完整多文件源码包（含测试、部署说明、CSV 示例）。

核心规则：没有按分差动态调整受罚范围/等级；连续受罚可降级直至免罚，连续未受罚会累计风险分、降低受罚门槛。详见源码包内 README。
