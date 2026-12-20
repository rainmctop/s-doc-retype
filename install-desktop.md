# 电脑安装：Chrome / Edge + Tampermonkey

[!badge variant="info" text="Windows / macOS / Linux"]

电脑上用 Chrome 或 Edge，配合 Tampermonkey（中文名「篡改猴」）扩展安装脚本。其他支持 Tampermonkey 的浏览器做法相同。

## 第 1 步：安装 Tampermonkey 扩展

打开 Chrome 网上应用店的 Tampermonkey 页面，点击「添加至 Chrome」：

[!button Tampermonkey 商店页面](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)

Edge 用户也可以在 Edge 外接程序商店搜索 Tampermonkey 安装，效果一样。

## 第 2 步：给 Tampermonkey 开启运行权限

新版 Chrome 系浏览器要求手动放行用户脚本，否则脚本装了也不会运行。按浏览器版本选一种做法：

+++ Chrome 138 及更新版本
1. 右键点击工具栏上的 Tampermonkey 图标；
2. 选择「管理扩展程序」；
3. 找到并打开「**允许用户脚本**」开关。
+++ Chrome 旧版本 / Edge
1. 地址栏打开 `chrome://extensions`，Edge 打开 `edge://extensions`；
2. 打开页面右上角的「**开发者模式**」开关。
+++

!!!warning 这一步不能省
按 Tampermonkey 官方说明（FAQ Q209），5.3 以上版本在 Chrome 系浏览器里必须打开「允许用户脚本」开关或开发者模式，脚本才能注入页面。
!!!

## 第 3 步：安装脚本

```
汉化器
https://cdn.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv.js

抓取器
https://cdn.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv-grabber.js
```

推荐用「从 URL 安装」，不受文件后缀影响：

1. 点击 Tampermonkey 图标，打开「仪表盘」；
2. 切换到「实用工具」标签页；
3. 找到「通过 URL 安装脚本」输入框，粘贴上面的链接；
4. 点击安装，在弹出的确认页里再点一次「安装」。

也可以直接在地址栏打开脚本链接，Tampermonkey 通常会弹出安装页。没弹出就用上面的方法。

## 第 4 步：两个脚本要不要都装

| 需求 | 装什么 |
| --- | --- |
| 只想页面显示中文 | 汉化器 |
| 只想下载整本 | 抓取器（内置还原引擎，单独装也能汉化） |
| 既要看书又要下载 | 两个都装，抓取器会自动复用汉化器引擎 |

原理见[兼容模式](compat.md)。

## 第 5 步：调好下载设置（装抓取器才需要）

抓取器**每章保存一个文件**，先做两件事：

1. 浏览器设置 → 下载内容 → **关闭「下载前询问每个文件的保存位置」**；
2. 建议指定一个专用文件夹，例如 `D:\novels\书名\`，后续[合并](merger.md)时整目录读取。

首次连续下载时浏览器会询问「是否允许下载多个文件」，选择**允许**。

## 第 6 步：验证效果

打开 `https://sangtacviet.com/`，进入任意小说的章节页：

- [ ] 扩展已安装
- [ ] 「允许用户脚本」或开发者模式已打开
- [ ] 脚本已安装并启用
- [ ] 章节正文显示中文
- [ ] 目录标题显示中文
- [ ] （装了抓取器）右下角出现圆形按钮，点击 Tampermonkey 图标能看到 7 条抓取器菜单

第一次用抓取器建议先跑 `1-3` 章验证。

---

下一步：[日常使用与更新](usage.md) ｜ [抓取器控制台](grabber.md)