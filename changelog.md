# 更新日志

## 抓取器 STV Chapter Grabber

### v1.1.0

**修复**

- **就绪校验**：验证码 / CF 挑战 / 加载动画未消失时不再落盘。彻底解决保存出
  `{"html":"<center><span class=\"spinner-border\"></span><br>Nhấp vào để tải chương...</center>"}`
  这类占位内容的问题。
- 拦截 `spinner-border` / `spinner-grow` / `fa-spinner` / loading 类名。
- 拦截越南语与中文加载提示：`Nhấp vào để tải chương`、`Đang tải`、`Vui lòng chờ`、「点击加载章节」等。
- 正文**稳定性双校验**：连续两次采样签名一致才算加载完成，避免抓到半截。
- 超时不再写文件，改记为失败章节，可一键重试。

**新增**

- 自动点击站点「点击加载章节」按钮（可关）。
- **schema `stv-chapter/2`**：新增 `merger.standalone`、`requiresManifest:false`、
  `groupBy` / `orderBy` / `dedupeBy` / `titlePath` / `textPath` / `htmlPath` / `separator` / `missingPolicy`。
- 新增 `catalog` 块：`total` / `selected` / `fingerprint` / `prev` / `next`，**无 manifest 也能校验连续性**。
- manifest 降级为**可选**（默认关闭），schema `stv-manifest/2`。
- 新增设置：正文等待上限（10–240s）、正文最少字数（4–500）、自动点击开关。
- 失败原因标签与最近失败列表。

**性能**

- 检测到汉化器已在运行时**完全不安装内置引擎**，避免双份钩子与重复处理。
- **队列与进度分离存储**：队列只写一次，逐章只写小进度对象。
- 模糊搜索标题**预归一化**，范围表达式解析结果缓存。
- 预览签名去抖 + 单次 `innerHTML` 渲染，列表渲染上限 200 行。
- 正文提取改为单遍树遍历生成文本，减少克隆与查询。
- 章节文件改为紧凑 JSON，体积与序列化开销下降。
- 复用同一个下载锚点，Blob URL 定时回收。
- 验证码可见性检测节流，避免频繁强制布局。

### v1.0.0

- 首版：目录秒取（拦截页面响应 + 缓存优先）、范围匹配、标题模糊搜索、预览列表逐行排除。
- 逐章下载，每章抓取后固定延迟 ≥500ms。
- 任务持久化与断点续传、暂停 / 继续 / 清除、失败重试。
- 章节文件 schema `stv-chapter/1`，预留合并器元数据。
- 复用 Saver 控制台视觉与交互，去掉服务端依赖与日志面板，移动端底部抽屉适配。

## 汉化器 STV Auto-Chinese (Pro)

### v8.4

**新增**

- **兼容模式**：检测到下载任务时自动暂停章节懒渲染、正文 DOM 改写、`chaptername` 替换与标题改写；任务结束自动恢复。
- 进入忙状态时**即时还原原始正文 DOM**，在章节页直接开始下载也不会抓到半截。
- 多通道忙检测：`__stvGrabber.state()` / `STV_G1_State` / `STV_DL_BUSY` / `stv-dl-busy` 事件 / `__stvZhCompat.setBusy()`。
- 自写忙镜像 `STV_ZH_BUSY`（8 分钟 TTL + 书号校验），覆盖 `document-start` 早期窗口。
- **单实例守卫**：`__stvZhEngineCount`，与抓取器内置引擎共存时自动让位。
- 对外接口 `window.__stvZhCompat`。

**修复与优化**

- 内部写入改用**原生 setter**，不再经过其它脚本的钩子，杜绝递归改写。
- 修复 `simpleTransform` 在模板解析回退到 `DOMParser` 时返回值取自错误根节点的问题。
- 目录对象遍历跳过已处理的 `oridata` / `data` 键，避免重复重写。
- MutationObserver 每帧处理预算（低端 150 / 常规 400），超出顺延到下一帧。
- 排除抓取器与 Saver 的 UI 容器，避免误改控制台 DOM。

### v8.3

- 目录响应兼容转义斜杠 `\/`。
- 宽松 JSON 提取（BOM、双重编码、前后缀噪声）。
- 阿拉伯序号规整（`123.` / `123、` 等）。
- 中文目录缓存改写 `chaptername`，支持按 ID 与序号回填。
- 自适应懒渲染，低端设备与 iOS 差异化参数。

### v7.4

- 清理中文字符之间的多余空格。
- 清理「Vì vấn đề nội dung, nguồn này không hỗ trợ xem văn bản gốc.」等越南语提示。
- 目录 `<i t="…">` 还原中文。

## 已取代

| 旧组件 | 状态 |
| --- | --- |
| `stv74.js`（v7.4 固定入口） | 不再更新，改用 `stv.js` |
| STV Chapter Saver (Layui) 9.1.1 | 由抓取器取代，不再需要本地调度/文件服务端 |

## 开发中

| 组件 | 状态 |
| --- | --- |
| 合并器 | 页面与契约已定，域名待定，入口预留在[合并器](merger.md)（`https://stvmerger.pages.dev/` 占位） |

---

返回：[开始之前](index.md) ｜ [文档维护](maintain.md)