# 章节文件格式

[!badge variant="info" text="schema stv-chapter/2"]
[!badge variant="success" text="免 manifest 合并"]

抓取器**每章保存一个 JSON 文件**，文件本身携带全部合并所需信息。

## 文件名

```
{前缀}_{四位序号}_{章节ID}.stv.json
```

例：

```
绝对之灵_0001_109975832.stv.json
绝对之灵_0002_109999225.stv.json
```

可选的清单文件：

```
{前缀}_manifest.stv.json
```

序号补零到 4 位，直接按文件名排序即为阅读顺序。

## 完整结构

```json
{
  "schema": "stv-chapter/2",
  "schemaVersion": 2,
  "generator": "STV Chapter Grabber",
  "generatorVersion": "1.1.0",
  "exportedAt": "2026-12-20T00:00:00.000Z",

  "book": {
    "source": "ciweimao",
    "bookId": "10009311",
    "key": "ciweimao_10009311",
    "title": "绝对之灵",
    "author": "某作者",
    "host": "sangtacviet.com",
    "bookUrl": "https://sangtacviet.com/truyen/ciweimao/1/10009311/",
    "catalogUrl": "https://sangtacviet.com/truyen/ciweimao/1/10009311/",
    "chapterCount": 1240
  },

  "chapter": {
    "no": 1,
    "id": "109975832",
    "title": "第1章 ……",
    "url": "https://sangtacviet.com/truyen/ciweimao/1/10009311/109975832/",
    "flag": "vip",
    "vip": true,
    "index": 0,
    "total": 120,
    "fetchedAt": "2026-12-20T00:00:00.000Z",
    "chars": 4512,
    "units": 318
  },

  "merger": {
    "mergeKey": "ciweimao:10009311",
    "order": 1,
    "partIndex": 1,
    "partTotal": 1240,
    "fileName": "绝对之灵_0001_109975832.stv.json",
    "checksum": "a1b2c3d4",
    "checksumAlgo": "fnv1a32",
    "contentFormat": "both",
    "encoding": "utf-8",
    "allowMerge": true,

    "standalone": true,
    "requiresManifest": false,
    "groupBy": "merger.mergeKey",
    "orderBy": "chapter.no",
    "dedupeBy": "chapter.id",
    "titlePath": "chapter.title",
    "textPath": "content.text",
    "htmlPath": "content.html",
    "separator": "\n\n",
    "missingPolicy": "warn"
  },

  "catalog": {
    "total": 1240,
    "selected": 120,
    "fingerprint": "120-9f3c1a7b",
    "prev": null,
    "next": { "no": 2, "id": "109999225", "title": "第2章 ……" }
  },

  "content": {
    "html": "<p>……</p>",
    "text": "……"
  }
}
```

## 字段说明

### book — 书籍身份

| 字段 | 说明 |
| --- | --- |
| `source` | 站点来源标识，如 `ciweimao`、`sfacg` |
| `bookId` | 站点书号 |
| `key` | `source_bookId`，本地缓存键 |
| `title` / `author` | 书名与作者 |
| `host` | 抓取时的域名 |
| `bookUrl` / `catalogUrl` | 书籍页与目录页 |
| `chapterCount` | 目录总章数（不是本次下载数） |

### chapter — 章节身份

| 字段 | 说明 |
| --- | --- |
| `no` | **目录顺序号，合并排序就靠它** |
| `id` | 站点章节 ID，去重就靠它 |
| `title` | 已还原的中文标题 |
| `url` | 章节地址 |
| `flag` / `vip` | `vip` / `unvip` / 空 |
| `index` / `total` | 本次任务中的下标与队列长度 |
| `fetchedAt` | 抓取时间（ISO） |
| `chars` | 纯文本字数 |
| `units` | 还原的翻译单元数量，可用于判断内容是否真实 |

### merger — 合并契约

| 字段 | 说明 |
| --- | --- |
| `mergeKey` | `source:bookId`，**分组键** |
| `order` / `partIndex` | 排序序号，等于 `chapter.no` |
| `partTotal` | 目录总章数，用于判断缺章 |
| `fileName` | 本文件的规范文件名 |
| `checksum` | 主内容校验和 |
| `checksumAlgo` | 固定 `fnv1a32` |
| `contentFormat` | `both` / `text` / `html` |
| `standalone` | `true`：本文件可独立参与合并 |
| `requiresManifest` | `false`：**不需要 manifest** |
| `groupBy` / `orderBy` / `dedupeBy` | 合并算法的字段路径 |
| `titlePath` / `textPath` / `htmlPath` | 取标题与正文的字段路径 |
| `separator` | 章节之间的连接符 |
| `missingPolicy` | 缺章处理策略，默认 `warn` |

### catalog — 目录上下文

| 字段 | 说明 |
| --- | --- |
| `total` | 目录总章数 |
| `selected` | 本次任务选中章数 |
| `fingerprint` | 队列指纹，判断是否同一次任务 |
| `prev` / `next` | 相邻章的 `{no,id,title}`，**无 manifest 也能校验连续性** |

### content — 正文

| 格式设置 | 含有的字段 |
| --- | --- |
| HTML + 纯文本（默认） | `html`、`text` |
| 仅纯文本 | `text` |
| 仅 HTML | `html` |

正文已做：中文间空格清理、越南语水印清理、加载占位剔除、`<i t="…">` / `<i id="ran…">` 还原。

## 校验和怎么算

`checksum` 是 **FNV-1a 32 位**，对**主内容字符串**逐 UTF-16 code unit 计算，输出 8 位十六进制。

主内容的取法：

- `contentFormat` 为 `text` → 取 `content.text`；
- 其余（`both` / `html`）→ 取 `content.html`。

参考实现：

```js
function fnv1a32(s) {
  let h = 2166136261;
  for (let i = 0; i < s.length; i++) {
    h = (h ^ s.charCodeAt(i)) >>> 0;
    h = Math.imul(h, 16777619) >>> 0;
  }
  return h.toString(16);
}
```

!!!warning 必须用 Math.imul
`h * 16777619` 最大约 7.2e16，超过 `2^53`，普通乘法会丢精度导致校验和对不上。
!!!

## 无 manifest 合并算法

每个文件自描述，合并器只需要：

1. 读取目录下所有 `*.stv.json`；
2. 过滤 `schema` 以 `stv-chapter/` 开头且 `merger.allowMerge !== false`；
3. 按 `merger.mergeKey` **分组**（不同书自动分开）；
4. 组内按 `chapter.id` **去重**（重复下载保留 `fetchedAt` 较新的）；
5. 按 `chapter.no` **升序排序**；
6. 可选校验：重算 `checksum` 与 `merger.checksum` 比对；
7. 可选连续性检查：用 `catalog.prev/next` 与 `partTotal` 找缺章，按 `missingPolicy` 提示；
8. 用 `merger.separator` 拼接 `content.text` 或 `content.html`，标题取 `chapter.title`。

!!!info manifest 是可选的
`stv-manifest/2` 只是**索引与统计**，方便人工核对进度、缺章、失败列表。删掉它不影响合并。
!!!

## 可选清单文件

开启「额外导出 manifest」后，任务完成时生成 `{前缀}_manifest.stv.json`：

```json
{
  "schema": "stv-manifest/2",
  "schemaVersion": 2,
  "optional": true,
  "note": "章节文件已自描述，可无 manifest 合并；本文件仅作索引。",
  "book": { "...": "同章节文件的 book" },
  "merge": {
    "mergeKey": "ciweimao:10009311",
    "groupBy": "merger.mergeKey",
    "orderBy": "chapter.no",
    "dedupeBy": "chapter.id",
    "filePattern": "*.stv.json",
    "chapterSchema": "stv-chapter/2",
    "contentFormat": "both",
    "fingerprint": "120-9f3c1a7b"
  },
  "stats": { "planned": 120, "done": 118, "skipped": 0, "failed": 2, "catalogTotal": 1240 },
  "chapters": [
    { "no": 1, "id": "109975832", "title": "…", "url": "…", "flag": "vip", "file": "绝对之灵_0001_109975832.stv.json" }
  ],
  "failures": [
    { "no": 57, "id": "110011664", "title": "…", "url": "…", "reason": "not_ready" }
  ]
}
```

## 兼容旧版

| schema | 来源 | 处理建议 |
| --- | --- | --- |
| `stv-chapter/1` | 抓取器 1.0.0 | 缺少 `standalone` / `catalog`，仍可按 `merger.mergeKey` + `chapter.no` 合并 |
| `stv-chapter/2` | 抓取器 1.1.0 起 | 完整自描述 |

合并器应同时接受两者，遇到 v1 时降级为「不校验连续性」。

---

下一步：[合并器（预留）](merger.md) ｜ [抓取器控制台](grabber.md)