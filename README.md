# 从脚下到手尖 · 参考 WaveBall 投篮教学通俗读本

一个自托管的静态投篮知识站点：从封面与目录进入，逐篇读完 14 篇内容，再进入一个交互图表页。

## 站点信息

- **站名**：从脚下到手尖
- **副标题**：参考 WaveBall 投篮教学通俗读本
- **规模**：14 篇内容页（正文 11 章 + 附录 3 篇：量化数据速查 / 科学研究怎么说 / 参考文献与语料说明），另有 1 个交互图表中心页（`pages/charts.html`，含 4 张 ECharts 图表及其原始 CSV 数据）
- **导航**：每篇内容页左侧是全书目录与站内搜索（索引由 `assets/search-index.js` 本地加载，ECharts 与 marked 均已本地化，浏览与搜索无需联网）

## 内容来源与转述声明

本库是对公开视频语料与公开文献的**个人学习整理与转述**，不是原作者的官方发布物：

- **WaveBall 公开视频语料**：抖音 / B 站博主「篮球 WaveBall」及其引用的训练师（布兰登·佩恩、布鲁斯·弗雷泽、纳什、德文·威廉姆斯等）公开发布的教学视频文案与逐字稿，累计 160+ 条。
- **文献综述**：运动生物力学与运动训练方向的公开研究，用于与网络教学主张做证据等级对照。

每条观点均标注来源与日期；属于「教学主张 / 经验主张」的结论与同行评审研究结论分级标注，不混为一谈。转述内容不代表原作者立场，具体表述以作者发布版本为准。

## 构建与再发布

本仓库**同时包含站点产物与完整源码**，换一台电脑 clone 下来就能继续编辑、改完直接发布，网址不变。

### 目录结构

```
index.html          封面与目录（发布产物，GitHub Pages 从仓库根服务）
pages/              14 篇内容页（b01–b14）+ 图表页 charts.html
charts/             4 张 ECharts 图表及 charts/data/*.csv
assets/             style.css、search-index.js、本地 echarts / marked
.nojekyll           静态托管占位文件（空文件）
republish.txt       重建 + 同步脚本（node republish.txt）
source/投篮/        完整可编辑源码（见下）
```

### 源码结构

```
source/投篮/
├── 01-技术原理/            正文源文档（Markdown，5 篇：生物力学总论/一段式对比/瞄准与心理）
├── 02-训练方法/            正文源文档（训练体系/进阶模块/教学手册/身体能力/训练笔记）
├── 03-文献综述/            正文源文档（综述 + 参考文献列表）
├── 04-球员数据分析/        5 份射手档案 + 图表/（4 张图表 HTML 与原始 CSV）
├── 05-WaveBall教学总结/    方法论综述 + 文案汇总库 + 语料备份 192 份逐字稿
└── 网站/
    ├── src-mirror/*.txt    ★ 构建输入：正文纯文本镜像（改这里）
    ├── src-mirror/data-mirror/*.csv   球员逐赛季数据（CSV）
    └── build-run.txt       构建脚本（零依赖，仅需 Node.js）
```

**要改正文，编辑 `source/投篮/网站/src-mirror/*.txt`**（这些是构建脚本真正读取的文件）。
`01`–`05` 下的 `.md` 是同一批正文的 Markdown 归档版，内容与镜像略有出入，作为原始档案保留，不参与构建。

### 换设备继续编辑的完整流程

```bash
git clone https://github.com/whyNot117/waveball-shooting-book.git
cd waveball-shooting-book

# 1. 编辑正文（记事本 / VSCode / 任意 Markdown 编辑器均可）
#    source/投篮/网站/src-mirror/b01.txt ... b14.txt

# 2. 重建并同步到仓库根
node republish.txt

# 3. 提交并推送，GitHub Pages 自动重建
git add -A
git commit -m "更新第 X 章"
git push
```

`republish.txt` 会在 `source/投篮/网站/` 内执行 `node build-run.txt`，再把生成的
`index.html` / `pages/` / `charts/` / `assets/` 覆盖到仓库根。

> **注意事项**
> - 需要 Node.js（构建脚本零依赖，任意较新版本均可）。
> - 构建脚本会同时重新生成 `assets/style.css` 与 `assets/search-index.js`（含全文搜索索引），改完正文无需手动维护索引。
> - 若原始语料（`05-WaveBall教学总结/语料备份-192份/`）有更新，可直接覆盖 `src-mirror/` 中对应文件后重建。
> - 在装有企业透明加密驱动的电脑上，`.csv` 文件在磁盘上可能被加密成不可读内容；提交前请先 `git status` 检查，若数据文件显示为 `Bin` 差异，说明被加密了，需从 `git show HEAD:charts/data/<文件名>` 恢复明文后再提交。

## 说明

本项目为**个人学习整理**，用途是自建一份可离线浏览、可全文检索的投篮知识索引。资料以公开来源为基础，按上文所述分级标注整理成文，仅供个人学习参考。
