# 兼容模式：两个脚本如何协同

[!badge variant="info" text="汉化器 v8.4"]
[!badge variant="success" text="抓取器 v1.1.0"]

汉化器为了手机端流畅，会把长章节拆块**懒渲染**——首屏只渲染前几块，其余滚动到视口才填充。这对阅读很好，但对抓取是灾难：抓到的会是半截正文。

兼容模式就是为了解决这个冲突。

## 一句话规则

**有下载任务在跑时，汉化器自动让路；任务停了，自动恢复。**

## 任务运行期间，汉化器会暂停这些

| 行为 | 平时 | 任务期 |
| --- | --- | --- |
| 章节懒渲染（拆块 + IntersectionObserver） | 开 | **关**，原样写入完整 DOM |
| 正文容器 `innerHTML` / `outerHTML` / `insertAdjacentHTML` 改写 | 开 | **关**，直接透传 |
| 响应里的 `chaptername` 替换 | 开 | **关** |
| 标题 DOM 改写 | 开 | **关** |
| 兜底扫描处理正文容器 | 开 | **关** |

仍然保留的：目录响应汉化、目录中文缓存、非正文区域的翻译单元处理。这些不影响抓取，还能让抓取器拿到中文标题。

## 忙状态怎么传递

抓取器同时用多条通道广播，任意一条生效即可：

| 通道 | 键 / 接口 | 说明 |
| --- | --- | --- |
| 简单标志 | `localStorage.STV_DL_BUSY` = `1` / `0` | 最直接的开关 |
| 状态镜像 | `localStorage.STV_G1_State` | `{running, paused, index, total, bookKey}` |
| 页面接口 | `window.__stvGrabber.state()` | 返回完整任务状态 |
| 事件 | `window` 上的 `stv-dl-busy` | `detail` 为布尔值 |
| 直接调用 | `window.__stvZhCompat.setBusy(true/false)` | 抓取器主动通知 |

汉化器这边还有一层**自写镜像** `localStorage.STV_ZH_BUSY`（带 8 分钟 TTL 与书号校验），用于在 `document-start` 阶段、抓取器尚未初始化时就能判定忙状态，避免首屏被懒渲染。

判定优先级：

```
外部强制 setBusy  >  __stvGrabber.state()  >  STV_G1_State / STV_DL_STATE
                  >  STV_DL_BUSY  >  STV_ZH_BUSY 镜像（未过期且书号匹配）
```

探测频率：启动后前 8 秒每 250ms 一次，之后每 1500ms 一次；正文写入等关键时刻按 300ms 节流即时复查。

## 状态切换时会做什么

**进入忙状态**：立刻把已经懒渲染过的正文容器**还原成原始 HTML**（汉化器保留了 raw），断开观察器与定时器。所以在章节页直接点「开始下载」也不会抓到半截内容。

**退出忙状态**：清掉镜像，重新扫描并恢复懒渲染优化。

## 单实例守卫：不会双引擎

抓取器内置了同一套还原引擎。两个脚本都装时：

- 抓取器启动时检测 `window.__stvFixHtml`，若已存在（汉化器先跑），**完全不安装自己的 DOM / 网络钩子**，只做目录捕获与抓取；
- 汉化器用 `window.__stvZhEngineCount` 计数，若发现自己不是第一个，则**静默让位**（standDown），断开观察器、还原 DOM、停止扫描。

结果：无论安装顺序如何，页面上**只有一个引擎**在改写内容。

抓取器控制台的书籍卡片里会显示 `引擎 内置` 或 `引擎 复用汉化器`，可据此确认。

## 对外接口

汉化器暴露：

```js
window.__stvFixHtml(html)        // 正文 HTML 还原
window.__stvFixCatalog(text)     // 目录响应还原
window.__stvFixChapter(text, req)// chaptername 还原
window.__stvCatCache()           // 中文目录缓存

window.__stvZhCompat = {
  version, standby, active(),
  isBusy(), refresh(),
  setBusy(v), release(),
  restoreRaw(), optimize()
}
```

抓取器暴露：

```js
window.__stvGrabber = {
  version, schema, standaloneMerge,
  state(), pause(), resume(), open()
}
```

## 存储键一览

| 键 | 归属 | 内容 |
| --- | --- | --- |
| `STV_G1_Job` | 抓取器 | 任务描述 + 章节队列（**只在开始时写一次**） |
| `STV_G1_Prog` | 抓取器 | 进度与失败列表（每章写一次，很小） |
| `STV_G1_Opts` | 抓取器 | 控制台设置 |
| `STV_G1_Cat_<key>` | 抓取器 | 已解析目录缓存 |
| `STV_DL_BUSY` | 抓取器 | 忙标志 |
| `STV_G1_State` | 抓取器 | 忙状态镜像 |
| `STV_ZH_BUSY` | 汉化器 | 忙状态自写镜像（带 TTL） |
| `stv_zh_cat_v1` | 汉化器 | 中文目录缓存（供 chaptername 回填） |

!!!info 队列与进度分离
早期版本每章都要序列化整个队列，上千章时每章写几百 KB。现在队列只写一次，逐章只写小进度对象，移动端明显更顺。
!!!

## 排查

==- 任务在跑但正文还是被拆块了
1. 确认汉化器已升级到 **v8.4**（v8.3 没有兼容模式）；
2. 确认没有装重复的旧版汉化器；
3. 在控制台执行 `window.__stvZhCompat?.isBusy()`，应为 `true`；
4. 执行 `localStorage.getItem('STV_DL_BUSY')`，应为 `"1"`；
5. 仍异常就刷新页面，镜像会在 `document-start` 生效。
===

==- 任务停了但页面不再懒渲染
执行 `window.__stvZhCompat?.release()`，或刷新页面。镜像有 8 分钟 TTL，也会自动过期。
===

==- 两个脚本会不会互相打架
不会。单实例守卫保证只有一个引擎生效。若看到控制台里 `引擎 内置` 而你确实装了汉化器，说明抓取器先注入，此时汉化器已自动让位，属正常。
===

---

返回：[开始之前](readme.md) ｜ [抓取器控制台](grabber.md) ｜ [常见问题](faq.md)