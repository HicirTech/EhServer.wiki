# 响应判定

本页回答：对 E-Hentai 的每一类请求，凭什么判断它成功了、凭什么判断它失败了，现有的依据和样本有多少，还缺什么。只记事实；EhServer 据此怎么处理，见[对 EhServer 的含义](EhServer-Implications)。

来源标注：【代码】Ehviewer-Lab `16e019db`，路径相对 `app/src/main/java/com/hippo/ehviewer/`；【夹具】Ehviewer-Lab 测试里保存的真实页面；【官方】EHWiki；【社区】第三方客户端 / 用户；【观察】调研时直接看到的；【推断】；【未知】。

## 结论

- **判断成功的依据基本够**：每一类页面或 JSON 都有可以正面识别的结构，大多数有夹具。【代码 + 夹具】
- **判断失败的依据不够**：Ehviewer-Lab 的 33 个解析夹具里没有一个失败页；社区能找到的失败字节样本只有一份封禁页。【夹具 + 社区】
- **客户端今天的做法会让失败看起来像成功**：先解析、后看状态码；列表的外层入口把任何错误吞成空列表；写操作不回读。【代码】
- **有一类失败无法安全地主动复现**：封禁、警告、509、降级、GP 不足、Cloudflare。它们只能靠已有样本，或在真实使用中被动采集。【推断，依据[限额与风控](Limits-and-Anti-Crawling)】

## 1. 跨所有请求的信号

| 信号 | 含义 | 怎么认 | 来源 |
|---|---|---|---|
| 传输错误 | DNS、连接、TLS、超时 | 没有响应 | — |
| HTTP 429 | 限流 | 状态码；eh-downloader 收到后 10 秒内不再请求 | 【社区】 |
| HTTP 403 + Cloudflare 挑战页 | Cloudflare 拦截 | 状态码加挑战页 | 【观察 + 社区】论坛 2025-12 起；主站 2023-07 至 08 出现过 |
| 响应体含 `Backend fetch failed` | 后端故障（503） | 文字 | 【社区】NekoInverter |
| 200 且响应体为空 | 里站：没有权限（不带熊猫图的 Sad Panda）；表站：NekoInverter 当作 IP 被封；`api.e-hentai.org`：请求过快时的软限流 | 长度为 0 | 【社区】 |
| Sad Panda 响应头 | 没有里站权限 | `Content-Disposition: inline; filename="sadpanda.jpg"`、`Content-Type: image/gif`、`Content-Length: 9615` 同时满足 | 【代码】[`client/EhEngine.java:99-101`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhEngine.java#L99-L101) |
| 响应体含 kokomade 图片地址 | 里站拒绝访问 | `https://exhentai.org/img/kokomade.jpg` | 【代码】[`client/EhEngine.java:103`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhEngine.java#L103) |
| 纯文本封禁页 | IP 临时封禁 | 以 `Your IP address has been temporarily banned for excessive pageloads` 开头，结尾以 `The ban expires in` 开头、后接相对时间；整页没有 HTML | 【官方 + 社区样本】 |
| 「打开页面太快」警告 | 封禁前的预警 | LANraragi 匹配前缀 `You are opening` | 【官方（文字说明）+ 社区】 |
| 站点通用错误框 | 各种站点错误 | `<div class="d">\n<p>([^<]+)</p>` | 【代码】[`client/parser/GalleryDetailParser.java:70`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryDetailParser.java#L70) |

## 2. 各类请求

### 列表、搜索、以图搜图、watched

- **成功**：`.itg` 容器里有行，每行能取出 gid 和 token（[`client/parser/GalleryListParser.java:203-229`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryListParser.java#L203-L229)）。夹具：两站各 5 种显示模式（2019）、游标翻页的列表、以图搜图结果。
- **正常的「空」有三种**，客户端都单独识别：
  - 没有结果：响应体含 `No hits found</p>`（[`client/parser/GalleryListParser.java:190`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryListParser.java#L190)）。没有夹具。
  - 被过滤为空：页面显示总结果数，并说明「你的过滤规则从本页排除了 N 本」，结果表里只有一行提示（[`client/parser/GalleryListParser.java:219-227`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryListParser.java#L219-L227)）。夹具 `EmptyGalleryList.html`，没有测试使用它。
  - 没有订阅标签：`<p>You do not have any watched tags`（[`client/parser/GalleryListParser.java:189`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryListParser.java#L189)）。没有夹具。
- **失败**：Sad Panda、kokomade、里站首页 200 空响应【代码】；封禁、Cloudflare【社区】。
- **客户端现状**：外层入口 `parse(String, int)` 把任何异常都吞成空结果（[`client/parser/GalleryListParser.java:93-101`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryListParser.java#L93-L101)），列表和以图搜图都走这个入口，所以调用方分不出「真的没有」和「解析不了」。内层入口在认不出时会抛「解析失败」（[`client/parser/GalleryListParser.java:231-234`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryListParser.java#L231-L234)）。

### 详情、预览

- **成功**：能匹配 `var gid = …; var token = …; var apiuid = …; var apikey = …;`（[`client/parser/GalleryDetailParser.java:71`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryDetailParser.java#L71)），且 `.gm` 存在。夹具 `GalleryDetail.html`（2024-10）。
- **失败**：内容警告、画廊已删除（pining）、画廊不可用、站点错误框【代码，[`client/parser/GalleryDetailParser.java:98-128`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryDetailParser.java#L98-L128)】；`Gallery Not Available - ` 加原因【社区，NekoInverter】。
- **客户端现状**：预览集合解析不到时，内部抛出的异常会被立刻捕获，返回一个空集合，不报错（[`client/parser/GalleryDetailParser.java:675-682`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryDetailParser.java#L675-L682)），阅读时就拿不到 ptoken。

### 单页、`showpage`、图片

- **成功（单页 HTML）**：同时匹配到 `<img … src="…" style` 和 `var showkey="…";`（[`client/parser/GalleryPageParser.java:53-57`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryPageParser.java#L53-L57)）。
- **成功（`showpage`）**：JSON 没有 `error`，`i3` 里能取出图片 URL（[`client/parser/GalleryPageApiParser.java:40-75`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryPageApiParser.java#L40-L75)）。
- **成功（图片字节）**：客户端要求同时满足：状态码小于 400；最后一跳的 URL 等于请求的 URL；响应体不为空；长度等于 `Content-Length`；至少有一个字节大于 126，即不是纯文本（[`spider/SpiderQueen.java:1446-1582`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/spider/SpiderQueen.java#L1446-L1582)）。
- **失败**：
  - 509：只看图片 URL 是否以 `/509.gif` 或 `/509s.gif` 结尾【代码】；JHenTai 精确匹配 `ehgt.org/g/509.gif` 和 `exhentai.org/img/509.gif`【社区】。
  - `showpage` 返回 `error`【代码】。
  - 原图跳转拿不到 `Location`，客户端统一报「GP 不足」，不区分原因【代码】。
  - 本该是图片的响应体里出现下面 6 条文字之一【社区，JHenTai】：高峰时段下载原图 GP 不足、老画廊下载原图 GP 不足、到达限额且 GP 不够买下载配额、`Invalid token`、`Invalid request`、`An error has occurred`。
  - 封禁页也可能出现在这里【社区，gallery-dl #5845】。
- **样本**：单页和 `showpage` 的夹具都是 2019 年的，图片地址还是明文 http 的 H@H 形式；今天的形状未知。
- **降级**：到限额后被降到 1280x 时，没有已知的信号可以识别。【未知】

### `gdata`、`gtoken`

- **成功**：`gmetadata[]`、`tokenlist[]`，字段见 [API](API)。【官方】
- **失败**：token 不对的那一项以错误项的形式返回；`gtoken` 里无效的那一项返回「File not found」【官方】；请求过快时返回空的 200【社区】。
- **客户端现状**：`gdata` 不处理 `error`，一项出错整批 25 个都失败（[`client/parser/GalleryApiParser.java:33-58`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/GalleryApiParser.java#L33-L58)）。

### 评分、评论投票、取待编辑评论

- **成功**：读回的字段（`rating_avg` / `rating_cnt`；`comment_score` / `comment_vote`；`editable_comment`）。
- **失败**：只有通用的 `{"error": …}`；`rategallery` 和 `votecomment` 不检查它。没有样本。

### home.php（限额）与重置

- **成功**：三种写法各有一份夹具：2023-10（旧版上限）、2024-08（账号上限）、2025-06（IP 受限）。
- **失败**：解析失败时返回默认值（[`client/parser/EhHomeParser.java:49-52`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/EhHomeParser.java#L49-L52)）；重置时 GP 不足返回 `Insufficient funds.`【社区】。
- **客户端现状**：发出的按钮值是 `Reset Limit`，而 2024-08 页面上的按钮值是 `Reset Quota`（[`client/EhEngine.java:1437-1440`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhEngine.java#L1437-L1440)）；重置成功与否没有判断。

### 收藏

- **读**：夹具 `FavoritesListParser.html`（2024-09）；没登录时页面出现 `This page requires you to log on.</p>`（[`client/parser/FavoritesParser.java:52-54`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/FavoritesParser.java#L52-L54)）。
- **写**（加入、移出、批量）：客户端只要状态码小于 400 且不是 Sad Panda 就算成功，不看响应体（[`client/EhEngine.java:692`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhEngine.java#L692)）。没有样本。

### 发表评论、订阅标签增删

- 发表评论：只检查 `#chd + p` 里的错误文字（[`client/EhEngine.java:498-501`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhEngine.java#L498-L501)）。
- 订阅标签：解析异常被吞掉，未登录时返回空列表、不报错（[`client/parser/MyTagLitParser.java:47`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/MyTagLitParser.java#L47)）。
- 两者都没有样本。

### 归档、H@H 归档、种子

- **种子列表**：有原始字节的夹具（`torrentList.html`，2026-04）；解析不到时返回空数组。
- **归档页**：夹具没有被测试使用；客户端按 DOM 下标解析，异常全部吞掉（[`client/parser/ArchiveParser.java:61-99`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/parser/ArchiveParser.java#L61-L99)）。
- **失败**：没有 H@H 客户端【代码，[`client/EhEngine.java:109`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhEngine.java#L109)】；余额不足、「已在处理中」【社区】；同一链接被两个以上 /24 网段使用后提示 IP 配额用尽【官方】。

### 登录与会话

- 「已登录」只看两个 cookie 在不在，从不验证（[`client/EhCookieStore.java:53-57`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhCookieStore.java#L53-L57)）。
- 失败信号：论坛返回 403 和 Cloudflare 挑战【观察】；`igneous=mystery`【社区】；收藏页的「需要登录」【代码】；详情页 `apiuid < 0`【代码】。

## 3. 判定顺序：两个客户端的对比

| | Ehviewer-Lab | NekoInverter |
|---|---|---|
| 状态码 | 只在解析失败时看，而且排在「解析失败」分支之后，所以 4xx / 5xx 的 HTML 页面会被报成「Parse error」（[`client/EhEngine.java:117-158`](https://github.com/HicirTech/Ehviewer-Lab/blob/16e019db1b4572a6474bede5d140106d38b5021b/app/src/main/java/com/hippo/ehviewer/client/EhEngine.java#L117-L158)） | 也只在解析失败时看，但排在「解析失败」分支之前，先报状态码 |
| 空响应体 | 交给各个解析器，结果不一 | 里站 = 没有权限，表站 = IP 被封 |
| 纯文本响应体 | 原样当作错误信息 | 同左 |
| 认不出 | 「Parse error」，或者被吞成空结果 | 「Parse error」 |

来源：[NekoInverter EhEngine.kt](https://github.com/EhViewer-NekoInverter/EhViewer/blob/634b281c69/app/src/main/java/com/hippo/ehviewer/client/EhEngine.kt#L81-L125)。【社区】

JHenTai 的图片阶段匹配器给每条特征绑定一个动作：暂停这一本、暂停全部，或重新解析；响应体为空时重新解析；什么都没匹配上时按服务器错误处理并暂停（[eh_image_exception_matcher.dart](https://github.com/jiangtian616/JHenTai/blob/c1470866ef/lib/src/service/gallery_download/eh_image_exception_matcher.dart#L8-L30)）。【社区】

## 4. 样本清单

| 来源 | 数量 | 其中的失败样本 |
|---|---|---|
| Ehviewer-Lab 解析夹具 | 33 个，13 个被测试使用 | 0。对封禁、509、Sad Panda、需要登录、Key missing、pining、unavailable、`"error"`、`You are opening`、`Insufficient` 做 grep，全部没有命中 |
| [EhPanda 测试夹具](https://github.com/EhPanda-Team/EhPanda/tree/37b979965c/EhPandaTests/Resources/Parser) | 27 个 HTML | 1 个：封禁页（纯文本，188 字节） |
| JHenTai 图片匹配器 | 6 条文字特征 | 没有字节样本 |
| NekoInverter | 3 类判断（空响应体、`Backend fetch failed`、`Gallery Not Available - `） | 没有字节样本 |
| [LANraragi](https://github.com/Difegue/LANraragi/blob/adfe9e75cb/lib/LANraragi/Plugin/Metadata/EHentai.pm#L209-L227) | 2 个前缀（`You are opening`、`Your IP address has been`） | 没有字节样本 |

## 5. 缺口

- 没有今天的真实失败样本：需要登录（收藏以外的页面）、`gdata` 错误项、`showpage` 的 `error`、限额和 GP 相关文字、Cloudflare 挑战页、「打开页面太快」警告页。【未知】
- 降级到 1280x 没有可识别的信号。【未知】
- 所有写操作（收藏、评论、评分、订阅标签、重置限额、归档）的成功和失败页面形状。【未知】
- 单页、`showpage`、图片 URL 的当前形状（夹具是 2019 年的）。【未知】
