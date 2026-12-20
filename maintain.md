# 文档与发布维护

面向维护者。普通用户可以跳过。

## 文档清单

| 文件 | 内容 |
| --- | --- |
| `index.md` | 总览、两个脚本、生效范围、权限、下载链接 |
| `install-mobile.md` | 手机 Edge + Tampermonkey；X浏览器 旧方案与警告 |
| `install-desktop.md` | 电脑 Chrome / Edge + Tampermonkey |
| `usage.md` | 日常使用、更新、暂停卸载 |
| `grabber.md` | 抓取器控制台完整操作参考 |
| `file-format.md` | `stv-chapter/2` 与 `stv-manifest/2` 规范 |
| `merger.md` | 合并器预留页（**含 https://stvmerger.pages.dev/ 占位**） |
| `compat.md` | 双脚本协同、忙状态通道、存储键 |
| `faq.md` | 常见问题 |
| `changelog.md` | 版本历史 |
| `maintain.md` | 本页 |

## 发布流程

### 1. 确认版本号

| 位置 | 当前值 |
| --- | --- |
| 汉化器 `@version` | `8.4` |
| 抓取器 `@version` | `1.1.0` |
| 抓取器 `VER` 常量 | `1.1.0` |
| 抓取器 `SCHEMA` 常量 | `stv-chapter/2` |

改版本号时**三处都要改**（`@version`、`VER`、写入文件的 `generatorVersion` 取自 `VER`）。

### 2. 发布到仓库

仓库：`yingxingsilver/asfaaw12123dasdaw131212`

| 文件名 | 内容 |
| --- | --- |
| `stv.js` | 汉化器最新版（当前 v8.4） |
| `stv-grabber.js` | 抓取器最新版（当前 v1.1.0） |
| `stv74.js` | v7.4 历史入口，**冻结不再更新** |

!!!warning 文件名必须与文档一致
文档里所有安装链接都指向上表文件名。改名会导致全部教程失效，改名时务必全站搜索替换。
!!!

### 3. 刷新 jsDelivr 缓存

`@latest` 有缓存，发布后主动 purge：

```
https://purge.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv.js
https://purge.jsdelivr.net/gh/yingxingsilver/asfaaw12123dasdaw131212@latest/stv-grabber.js
```

### 4. 冒烟测试

- [ ] 目录页：标题中文、无越南语残留
- [ ] 章节页：正文中文、词间无多余空格、无「Vì vấn đề nội dung…」
- [ ] 长章节：滚动流畅，懒渲染正常
- [ ] 抓取器：解析目录秒回，范围 `1-3` 能落盘 3 个文件
- [ ] 就绪校验：人为制造验证码，确认**不写占位文件**
- [ ] 兼容模式：任务运行时 `__stvZhCompat.isBusy()` 为 `true`，正文未被拆块
- [ ] 单实例：两个脚本都装，控制台显示 `引擎 复用汉化器` 或汉化器已让位
- [ ] 断点续传：中途刷新 / 关标签页后能继续
- [ ] 手机端：Edge 安卓底部抽屉可用，连续下载不被拦截

## 占位域名替换清单

合并器上线时，需要替换**全部** `https://stvmerger.pages.dev/`。当前占位集中在 `merger.md`：

| 位置 | 占位 |
| --- | --- |
| 计划入口表 · 首页 | `https://stvmerger.pages.dev/` |
| 计划入口表 · 在线合并 | `https://stvmerger.pages.dev/merger/` |
| 计划入口表 · 使用说明 | `https://stvmerger.pages.dev/docs/` |
| 计划入口表 · 状态检查 | `https://stvmerger.pages.dev/api/health` |
| 计划入口表 · 反馈 | `https://stvmerger.pages.dev/feedback` |
| 按钮 · 合并器首页 | `https://stvmerger.pages.dev/` |
| 按钮 · 在线合并 | `https://stvmerger.pages.dev/merger/` |

替换步骤：

1. 全站搜索 `https://stvmerger.pages.dev/`；
2. 替换为真实域名；
3. 删除 `merger.md` 顶部的「预留页面 / 开发中 / 链接均为占位」徽章与 `!!!danger` 声明；
4. 把「状态与时间」表里的合并器状态改为已上线；
5. 更新 `index.md` 的 `[!badge variant="warning" text="合并器开发中"]`；
6. 在 `changelog.md` 增加上线条目。

## 文档同步清单

改脚本时对照检查：

| 改动 | 需要同步的文档 |
| --- | --- |
| 版本号 | `index.md`、`changelog.md`、`compat.md` 徽章 |
| 新增/删除设置项 | `grabber.md` 设置表、`faq.md` 相关条目 |
| 默认值变化（延迟/等待/字数/重试） | `grabber.md` 设置表 |
| 菜单命令增减 | `grabber.md` 菜单列表、`install-desktop.md` 验证清单 |
| schema 字段变化 | `file-format.md`、`merger.md` 合并规则 |
| 存储键变化 | `compat.md` 存储键表 |
| 忙状态通道变化 | `compat.md` 通道表与优先级 |
| `@match` 变化 | `index.md` 生效范围表 |
| `@grant` 变化 | `index.md` 权限说明表 |
| 文件名变化 | 全部含安装链接的页面 |

## 写作约定

- 沿用 Retype 语法：`[!badge]`、`[!button]`、`[!file]`、`!!!info/warning/danger/secondary`、`+++ 标签页`、`==- 折叠块`（以 `===` 结束）。
- 面向用户的页面**不写实现细节**，实现细节放 `compat.md` 与 `file-format.md`。
- 涉及风险的操作（批量下载、强制刷新、清除任务）必须有 `!!!warning`。
- 不承诺未实现的功能；已上线一律标注占位或开发中。
- 术语统一：**汉化器** / **抓取器** / **合并器**；不要混用「翻译器」「下载器」「爬虫」。

## 已知待办

- [ ] 合并器实现与上线，替换 `https://stvmerger.pages.dev/`
- [ ] 补充 iOS Safari 用户脚本管理器安装指引
- [ ] 抓取器增加「导出整本 TXT」的应急按钮（合并器上线前的过渡）
- [ ] 目录越南语结构词表 `CAT_RULES` 继续扩充
- [ ] 收集 Edge 安卓各版本的扩展入口差异截图

---

返回：[开始之前](index.md) ｜ [更新日志](changelog.md)