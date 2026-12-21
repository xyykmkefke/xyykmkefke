- 状态：已冻结（上游 profile-readme-pipeline 于 2026-12-21 封存，自动更新停止）
- 创建日期：2026-11-26
- 最后更新：2026-12-21
- 一句话说明：GitHub 主页 README 的线上产物仓库，只放最终展示内容。
- 归档原因：无

## 这个仓库是什么

本仓库就是 `xyykmkefke/xyykmkefke`，GitHub 用它作为**主页展示入口**：仓库名与账号同名且公开、根目录 `README.md` 非空，主页才会渲染这份 README。

它**只放最终产物**：`README.md` + `assets/*.svg`。生成器源码、快照、内部报告都在另一个私有仓库 `profile-readme-pipeline`，不放这里。

## 内容怎么来的

1. 私有工具仓库 `profile-readme-pipeline` 定期执行 `python -m readmepipe sync`，把公开账户数据写入 JSON 快照；
2. `python -m readmepipe build` 渲染 `out/README.md` 与全部 SVG，并通过 15 项门禁；
3. `python -m readmepipe check` 确认产物逐字节一致；
4. 只把内容有变化的文件通过 Contents API 发到本仓库，不整仓复制。

更新由上游私有仓 `profile-readme-pipeline` 的 GitHub Actions 定时工作流（`.github/workflows/refresh-profile.yml`，每周日 13:00 UTC）触发（2026-12-17 由本机计划任务迁至云端）；**2026-12-21 上游仓归档后定时刷新已停，本仓冻结于该日快照**。页面本身不依赖任何外部图片服务或第三方运行时。

## 人工编辑约定

`README.md` 中 `<!-- BEGIN HUMAN ... -->` 与 `<!-- END HUMAN -->` 之间是人工区，可以直接改，重新生成时会保留。标记区外的内容由生成器接管，手改会在下次 build 时被覆盖。

## 产物说明

| 文件 | 内容 |
|---|---|
| `README.md` | 主页正文：横幅头图、身份、人工区、当前焦点、角色配图、卡片、仓库链接、折叠说明 |
| `assets/banner-dark.png` / `-light.png` | 角色抠图头图（2x 分辨率，明暗各一） |
| `assets/summary-dark.svg` / `-light.svg` | 语言占比卡（按字节聚合；沿用注册表行名 `summary`） |
| `assets/badges-dark.svg` / `-light.svg` | shields 风格徽章行 |
| `assets/repositories-dark.svg` / `-light.svg` | 精选仓库与简介 |
| `assets/ryo-glance.gif`、`ryo-snack.gif`、`ryo-thumbs-up.png` | 人工放置的角色配图素材（经 `image` / `float_image` 区块引用） |

> 旧的 `numbers` / `languages` 单卡 SVG 已随两卡合并退役；此表在 2026-11-27 与实际产物核对后重写，此前停留在 2026-11-26 的三卡结构。

每张卡片都有明暗两套，README 用官方 `<picture>` + `prefers-color-scheme` 选择；深色版同时作为 `<img>` 兜底，供不支持 `<picture>` 的客户端显示。

## 已知约束

- 卡片是仓库内 SVG，用 Markdown 相对路径引用；内联 SVG 会被 GitHub 整块移除，故不内联。
- 不写 `class` / `style` / `id`：实测会被剥离或加前缀，布局只靠 SVG 自身 `width` 属性。
- 数据有时效性，README 页脚标注采集日期；陈旧数据由工具仓库的新鲜度门禁提醒。

## 更新记录

- 2026-11-26：首次发布。数据采集于 2026-11-26，5 个公开仓库、0 关注者、0 获星。
- 2026-11-26：线上验证通过。仓库公开、`master` 分支、根目录 README 非空；服务端渲染 HTML 的 11 项结构门禁全部通过；三张卡片在真实页面中解析为 `/xyykmkefke/xyykmkefke/raw/master/assets/*.svg`，`curl -L` 均返回 `200 image/svg+xml` 且字节数与本地一致（1539 / 2912 / 1318），未走 camo。
- 2026-11-26：加入明暗双主题。每张卡片拆成 `-dark` / `-light` 两套，README 改用 `<picture>` + `prefers-color-scheme` 切换；浅色调色板文字对比度 15.80 / 6.11 / 5.19 / 5.08:1 全部达 AA 以上，功能性图形（进度条轨道）由 1.43:1 提升到 3.41:1。发布前用 `POST /markdown` 确认 `<picture>`、`source`、`srcset`、相对路径 `src`、`alt` 全部保留。

## 同步：两卡合并 + 头像黄蓝配色（2026-11-26）
由 `profile-readme-pipeline` 重新生成后覆盖，提交 `8a630ff`。

- 结构：`numbers` / `languages` 两卡合并为一张 `summary` SVG，纵向从三个图块缩到两个。旧的四张卡 SVG（`numbers-*`、`languages-*`）已删除。
- 配色：藏青 `#102948` 底 + 头像黄 `#f1b014` 点睛，浅色为同色相琥珀 `#a16207`。正文对比度 13.15:1（深色）/ 15.80:1（浅色）。
- `numbers` 卡已关闭：5 / 0 / 0 在数字变好看前只是展示「我没什么数据」，其位置保留在 `layout.sections` 中，改回 `enabled: true` 即可恢复。
- 人工区（`BEGIN/END HUMAN` 之间）与同步前逐字节一致。
- 核验：README 引用的 4 个资源全部存在，磁盘无孤儿文件；远端 4 个 SVG 的 blob sha 与本地全部 MATCH。

## 2026-11-27 接手核验与 STATUS 补账

本日未改变页面产物；记录三件核对结果与文档补账：

- **同步核验**：工具仓库 `out/` 的 `README.md` 与本仓库的逐字节一致（sha256 `f05a8ef6…`），`assets/` 两边目录完全一致。此前三轮改动（主页文案英文化 `4bbe6e1`、头图改 2x `e838895`、版式加留白与分节线 `9b68475`，对应工具仓库 `2d90d9b`/`2a24f8c`/`fb0c07b`/`e9ce1d5`）当时已同步入库，但本文件漏记，现补上。
- **工具侧修复不影响本仓库**：`profile-readme-pipeline` 新增媒体暂存清理（`_prune_staged_media`），本仓库当前 `out/assets/` 无任何 stale 残留，产物零变化。
- **文档修正**：「最后更新」字段与产物说明表此前停留在 2026-11-26 的旧结构，已按当前实际产物重写。

## 2026-11-29 同步：动效增强 P1–P3

由 `profile-readme-pipeline` 重新生成后覆盖，README 未变，6 个资产更新：

- `assets/skyline-dark.svg` / `-light.svg`：贡献城按真实日期点窗灯，最新活跃周塔顶加 7s 呼吸信标。
- `assets/dotmatrix-dark.svg` / `-light.svg`：季节装饰扩为四季（当前快照为 winter），一个引擎四套服装。
- `assets/now_playing-dark.svg` / `-light.svg`：盘旋入后 0.95s 落臂，头部停在盘面不遮文字。

核验：`out/` 与本源 README 逐字节一致；`assets/` 26 个文件哈希全部一致；`build`/`check` 15 项门禁全绿，测试 224 通过。未引入新外部依赖或外链。

## 2026-11-29 同步：印刷样张条 + 走纸

- 新增 `assets/proof-dark.svg` / `-light.svg`（3705 B）：116px 印刷样张分隔条，黄/蓝两版错位后平滑套准，10s 循环；含裁切线、色标条、套准靶。
- `assets/marquee-dark.svg` / `-light.svg`：连续滚动，保持流畅（不使用 `steps()` 帧式步进）；首版加的 68 个齿孔圆点已因卡顿移除，文件回到 1355 B。
- README 在个人叙事与 AT A GLANCE 之间插入样张条。
- 核验：README + 4 个变更资产远端 blob sha 全部 MATCH；jsDelivr 线上文件与本地哈希一致，复跑相位探针 proof 2253 px / marquee 4672 px；`build`/`check` 15 门禁全绿，测试 225 通过。
- 曾加过 `RUN THE PRESS` 折叠块，同日按用户要求移除；README 与 `details` 布局均已回退。
- 新增分区索引条（`index_glance` / `index_shipping`）替换两个纯文字 kicker：44px 高，含页码轮转（01→02→03，15s）、裁切线、版次行、色标刻度、模切拇指标签、条码、folio 与四象限套准灯；仓库卡底部加 8px 色标带（8s 循环）。测试 226，门禁全绿。
- languages / skyline / repositories 左侧加静态装订轨（x=10、孔距 28px）；卡片间保持分页断口，索引条不加。
- 仓库卡目录化：黄描边方框行号 01–06、加粗点线、首行双线 `RELEASE` 印章（12s 轻压）、目录栏走标（每行 2s）；`TEAR HERE` 撕线改为 6 段渐进显现（9s 一轮）；语言条加 20s 墨量扫描线；贡献城加 20s 时间游标与顺序亮灯。测试 228。

## 2026-11-29 换季与信息自动更新

- 点阵卡季节改为 `auto`，按快照日期自动换装，当前为秋季落叶。
- SHIPPING 改由 `sync` 自动抓取，每仓只列最新一条；新增 cs2-schedule 等条目。
- 精选仓库由 `copy.projects` 的键决定，不再随星数排序漂移，并移除了 `.github` 链接。
- 核验：15 门禁全绿，测试 238 通过。

## 2026-11-29 移除页底像素小人

- 删除脚注前的 `portrait-pixel-dark.png` 图片块，页面以侧目 GIF 收尾。
- 素材文件同步删除（产物与源目录），门禁 `orphan_media` 不再报警。
- 核验：15 门禁全绿，测试 233 通过。

## 2026-11-29 索引条图标改用在线上图案

- 四枚乐器图标由手绘改为 IconOven 24×24 线条套件（MIT，Appic Marketing），统一缩放并改色后嵌入 56×44 黄块。
- README 脚注补一行来源署名；20px 下麦克风、吉他、贝斯轮廓比手绘版更清楚。
- 核验：15 门禁全绿，测试 233 通过。

## 2026-11-29 索引条乐器图标

- 页码 01/02/03 换成麦克风、吉他、鼓、贝斯四枚图标，20s 轮播。
- 核验：15 门禁全绿，测试 233 通过。

## 2026-11-29 文案重写与代码审计

- 全站英文改为具体、可核对的表述，去掉格言式和三段排比。
- 唱片背景缺失改为构建报错；门禁补 `<image>` 负向测试。
- 核验：15 门禁全绿，测试 233 通过。

## 2026-11-29 横幅中段标语

- 横幅中段新增 `Quiet code, / loud records.`（21px 斜体）与黄线，name 与头像之间不再空。
- 核验：15 门禁全绿，测试 231 通过。

## 2026-11-29 纸面颗粒减淡

- 全局 grain 覆盖层 0.22 → 0.10 → 0.06，卡片不再整体发灰；颗粒只剩纸纹。
- 核验：15 门禁全绿，测试 231 通过。

## 2026-11-29 唱片卡内嵌专辑图

- `now_playing-*.svg` 以 base64 `data:` 内嵌 852×200 专辑图，旋转、落臂、均衡条等 CSS 动效不变。
- 右侧硬边遮罩按主题取 navy / 纸色，文字对比与原来一致；无图时回退到声波环 + `COVER TBD`。
- 核验：15 门禁全绿，测试 231 通过。

## 2026-11-29 唱片中心改贝斯

- 标签半径 18 → 26，中心几何缺口换成手绘四弦贝斯剪影（左角高、右缺角、四弦、琴桥），旋转仍可辨识。
- 唱片纹路外移至 58 / 45 / 33；卡片背景保持程序绘制的声波环与放射线。
- 核验：`build`/`check` 15 门禁全绿，测试 229 通过。

## 2026-11-29 唱片卡换歌

- 曲目由占位 `Kaze no Toori Michi` 换为「カラカラ」（結束バンド / 山田リョウ CV.水野朔，『ぼっち・ざ・ろっく!』ED2）。
- 卡片链接指向官方 ED 视频 `https://youtu.be/MTPiaDzacSI`；封面仍为绘制的「COVER TBD」占位。
- 核验：`build`/`check` 15 门禁全绿，测试 228 通过。

## 2026-11-29 维护：版本号校正 + 死资产清理

- 主页转入封版维护：不再新增动效、卡片或装饰。
- 走马灯文案由 `now shipping v1.6.28` 校正为 `v1.6.31`，与 releases 最新条目一致。
- 删除无引用的 `assets/genart-dark.png`、`genart-light.png`、`typing-dark.svg`、`typing-light.svg`。
- 核验：`build`/`check` 15 门禁全绿，测试 228 通过。

## 2026-11-29 自动维护与派生版次

- 更新改为本机计划任务驱动：每周日 21:00、登录后 10 分钟补跑、3/6/9/12 月 1 日换季准点；失败不影响线上。
- 走马灯版本号与版次日期改为从快照派生（`{release}` / `{year}` / `{month}` / `{volume}`），修正了 `v1.6.31` 落后于 `v1.6.64` 的陈旧文案。
- 索引条四枚乐器图标改用在线上线条套件（IconOven, MIT）；页底像素小人已移除，对应的 pixel / genart 生成器一并删除。
- 核验：测试 240 通过，`build` / `check` 15 门禁全绿。

## 2026-12-21 冻结点（上游封存）

- 产物由 `profile-readme-pipeline` 用 2026-12-21T15:45:25Z 快照重新生成并同步：公开仓库 9 → 21、贡献总数 565 → 1932；SHIPPING 行更新为最新 release（gameshot-vault v0.1.0、table-diff v0.1.0、cs2-schedule v1.7.0 等）；skyline / summary 等卡片按新数据重绘。
- 上游 `profile-readme-pipeline` 同日归档（只读），其云端定时刷新随归档停止：本仓不再自动更新；解档上游并手动触发 workflow（或本地 `gh auth login` 后按 README 跑 sync/build/check）可继续。
- 人工区（`BEGIN HUMAN` / `END HUMAN` 之间）逐字节未变。
