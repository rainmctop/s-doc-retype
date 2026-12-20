# STV 中文还原与章节抓取

[!badge variant="info" text="汉化器 v8.4"]
[!badge variant="success" text="抓取器 v1.1.0"]
[!badge variant="secondary" text="汉化全自动"]
[!badge variant="warning" text="合并器预留中"]

这套工具用在小说站 sangtacviet 上，把网站里以越南语转写显示的小说还原成中文原文，并可把整本书逐章下载到本地。

!!!info 它做的是什么
按脚本说明，它做的是「还原为中文原文」，不是逐句机器翻译。本身没有中文原文的内容不在还原范围内。脚本只在 sangtacviet 的几个域名上运行，不影响其他网站。
!!!

## 两个脚本，按需安装

| 脚本 | 版本 | 做什么 | 有没有界面 |
| --- | --- | --- | --- |
| **STV Auto-Chinese (Pro)**（汉化器） | 8.4 | 正文、目录、章节标题自动还原中文；清理中文间多余空格与越南语提示 | 无界面，装好即用 |
| **STV Chapter Grabber**（抓取器） | 1.1.0 | 目录解析、范围筛选、模糊搜索、逐章下载为 `.stv.json`、断点续传 | 有控制台抽屉 |

+++ 只想看中文
只装 **汉化器** 就够了。打开页面就是中文，不需要点任何按钮。
+++ 想把整本存下来
装 **抓取器**。它内置了同一套还原引擎，**单独安装也能汉化**；如果两个都装，抓取器会自动复用汉化器的引擎，不会重复处理。
+++

[!button 手机安装（推荐 Edge）](install-mobile.md)
[!button 电脑安装](install-desktop.md)
[!button 抓取器控制台](grabber.md)

## 手机请用 Edge，不要用 X浏览器

!!!warning X浏览器可能出现章节混乱
X浏览器 的「下一章」预读与内置脚本注入时机配合不稳定，实测可能出现**标题与正文错位、上一章内容残留**。抓取器依赖逐章跳转，受此影响更大。
**手机端请改用 Microsoft Edge + 篡改猴（Tampermonkey）**，详见[手机安装](install-mobile.md)。
!!!

## 脚本下载地址

两篇安装教程都会用到，可以先复制备用：

```
汉化器
https://cdn.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv.js

抓取器
https://cdn.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv-grabber.js
```

!!!secondary 旧链接
`stv74.js` 是 v7.4 的固定入口，**不再更新**。请改用上面的 `stv.js`。文件名以仓库实际发布为准，见[文档维护](maintain.md)。
!!!

[!button 直接打开汉化器](https://cdn.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv.js)
[!button 直接打开抓取器](https://cdn.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv-grabber.js)

## 安装前自查

- [ ] 手机上有 **Microsoft Edge**，或电脑上有 Chrome / Edge
- [ ] 能正常打开 sangtacviet.com
- [ ] 已复制上面的脚本链接
- [ ] 已读过[手机安装](install-mobile.md)里关于 X浏览器 的提示

## 生效范围

来自脚本头部的 `@match` 规则，两个脚本一致：

| 匹配规则 | 说明 |
| --- | --- |
| `*://sangtacviet.com/*` | 主站全部页面 |
| `*://*.sangtacviet.com/*` | 主站的子域名 |
| `*://sangtacviet.vip/*` | .vip 域名全部页面 |
| `*://*.sangtacviet.vip/*` | .vip 的子域名 |
| `*://sangtacviet.app/*` | .app 域名全部页面 |
| `*://*.sangtacviet.app/*` | .app 的子域名 |

## 权限说明

| 脚本 | 特殊权限 | 用途 |
| --- | --- | --- |
| 汉化器 | 无，`@grant none` | 只在页面内改写文本 |
| 抓取器 | `GM_getValue` / `GM_setValue` / `GM_deleteValue` | 保存任务队列与断点进度 |
| 抓取器 | `GM_download` | 把章节保存为本地文件 |
| 抓取器 | `GM_registerMenuCommand` | 提供菜单快捷操作 |
| 抓取器 | `unsafeWindow` | 读取站点目录数据、与汉化器协同 |

抓取器**不连接任何第三方服务器**，所有数据留在本地。

==- 脚本技术信息（可跳过）
| 项目 | 汉化器 | 抓取器 |
| --- | --- | --- |
| 运行时机 | document-start | document-start |
| 子框架 | 运行 | `@noframes` 不运行 |
| 工作方式 | 拦截正文/目录响应与 DOM 写入，还原后再显示 | 拦截目录响应取数据，逐章跳转抓取正文并下载 |
| 任务期行为 | 自动进入[兼容模式](compat.md)，暂停章节渲染优化 | 就绪校验通过后落盘，每章间隔 ≥500ms |
| 章节文件 | — | `stv-chapter/2`，见[文件格式](file-format.md) |
===

## 下一步

[手机安装](install-mobile.md) ｜ [电脑安装](install-desktop.md) ｜ [日常使用](usage.md) ｜ [抓取器](grabber.md) ｜ [文件格式](file-format.md) ｜ [合并器（预留）](merger.md) ｜ [兼容模式](compat.md) ｜ [常见问题](faq.md) ｜ [更新日志](changelog.md) ｜ [文档维护](maintain.md)