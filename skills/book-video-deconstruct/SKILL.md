---
name: book-video-deconstruct
version: 1.0.4
display_name: 图书带货爆款视频拆解+套用方案｜孙三野出版skill
display_name_en: Book Video Deconstruction and Adaptation
description: "孙三野的图书带货视频拆解技能。拆解图书带货短视频（支持分享链接与视频文件两种输入），自动识别付费投流跑量素材与达人带货视频两种场景并分别套用两套判断标准，再用「套用六问」判断结构能否套用在用户在操盘的图书上，场景不一致时输出迁移损耗评估，最终给出带书稿页码证据的套用评估与定制脚本骨架的 HTML 报告。当用户要求拆解带货视频、跑量素材、投放素材、爆款视频结构，或问「这条能不能套在我的书上」、提供视频和书稿要求出适配脚本时使用。"
description_zh: "孙三野的图书带货视频拆解技能。拆解图书带货短视频（支持分享链接与视频文件两种输入），自动识别付费投流跑量素材与达人带货视频两种场景并分别套用两套判断标准，再用「套用六问」判断结构能否套用在用户在操盘的图书上，场景不一致时输出迁移损耗评估，最终给出带书稿页码证据的套用评估与定制脚本骨架的 HTML 报告。当用户要求拆解带货视频、跑量素材、投放素材、爆款视频结构，或问「这条能不能套在我的书上」、提供视频和书稿要求出适配脚本时使用。"
description_en: "Sun Sanye's book e-commerce video deconstruction skill. Deconstructs short selling videos for books (via share links or video files), distinguishes paid traffic creatives from influencer videos with two separate judgment standards, then applies the 'Six Adaptation Questions' to assess whether the structure fits the user's own book, with migration-cost assessment when scenarios differ. Delivers an HTML report with page-cited evidence and a ready-to-shoot script skeleton. Use when the user asks to deconstruct a book selling video, analyze top-performing ad creatives or viral video structures, asks whether a video structure can be adapted to their book, or provides a video plus manuscript for adaptation scripting."
---

# 图书带货视频拆解 + 套用评估

## 概述

本技能用于深度拆解图书带货短视频（重点覆盖付费投流跑量素材），并判断拆出的结构能否套用在用户自己操盘的图书上。核心流程分两段：

**第一段：拆解**——获取视频与数据（有公开网页版的主流平台全自动：真实浏览器绕过反爬，获取视频元数据与 CDN 直链；其余平台：用户提供视频文件），下载原视频并抽帧；逐帧还原脚本结构、钩子类型、情绪曲线与转化设计。

**第二段：套用**——用"套用六问"框架（见 `references/book_adaptation.md`）把拆解结果与用户的图书资料交叉比对，输出套用结论（直接套用/改造套用/不建议）、改造要点和可直接拍摄的定制脚本骨架。

适用对象：图书操盘手、出版营销、内容投放；尤其适合分析出版社自播号或图书达人的带货跑量素材，并转化为自己书的内容策略。

## 平台支持矩阵

| 平台情况 | 获取方式 | 说明 |
|------|---------|------|
| 有公开网页版的主流平台 | ✅ 全自动（分享链接） | 走步骤 1-8 完整链路，实战验证 |
| 无公开网页版的平台 | 📁 用户提供视频文件 | 浏览器进不去；用户给录屏/下载的 mp4 后，从步骤 5 起全链路支持 |
| 其余有网页版的平台 | 📁 优先给链接尝试，失败则降级为文件 | 反爬强度未逐一验证；失败不硬刚，直接请用户提供文件 |

**文件输入模式**（跳过步骤 1-4）：用户给出视频文件路径后，从步骤 5（抽帧）开始执行全部流程。无网页数据来源的平台，向用户要：点赞/收藏/评论数的截图（用户手机截屏即可），报告中标注"用户提供，未独立核实"。

## 触发场景

- 用户发送短视频分享链接，要求拆解某条图书带货视频结构
- 用户提到"跑量素材""投放素材""图书带货视频"
- 用户希望从竞品视频中提取可复用的爆款模板
- 用户需要核实某条视频的真实数据（点赞/收藏/转发/评论数、发布时间、时长等）
- 用户问"这条结构能不能套在我的书上""我的书能不能这么拍"（触发第二段套用评估）
- 用户提供了视频链接 + 自己书的资料（书名/目录/卖点表/样章），要求出适配脚本

## 工作流程

### 步骤 1：加载浏览器自动化能力

调用 `agent-browser` skill，确保 Chrome 已安装。若未安装，执行其 setup 脚本或 `npm install -g agent-browser && agent-browser install`。

### 步骤 2：打开视频页面并提取元数据

以有公开网页版的主流平台为例（分享短链接先用 curl 跟踪重定向拿到视频 ID）：

```bash
export PATH="/Users/sunye/.workbuddy/binaries/node/versions/22.22.2/bin:$PATH"
agent-browser open "https://www.douyin.com/video/<VIDEO_ID>"
agent-browser wait --load networkidle
agent-browser snapshot
```

从 snapshot 中读取：
- 视频标题（h1）
- 作者名（页面 JSON-LD 或账号链接）
- 点赞 / 评论 / 收藏 / 转发数
- 发布时间
- 视频时长

### 步骤 3：获取视频 CDN 直链

在浏览器页面内执行 JS，从 `performance.getEntriesByType('resource')` 中过滤包含 `douyinvod` 或 `iesdouyin` 的视频/音频 URL：

```js
(() => {
  const res = performance.getEntriesByType('resource').map(r => r.name)
    .filter(u => /douyinvod|iesdouyin/i.test(u) && /media-(video|audio)/i.test(u));
  return JSON.stringify(res);
})()
```

通常会返回两条链接：
- `media-video-avc1`：视频流
- `media-audio-und-mp4a`：音频流

### 步骤 4：下载视频与音频

使用 curl 下载（注意引号，URL 含大量参数）：

```bash
curl -s -A "Mozilla/5.0" -H "Referer: https://www.douyin.com/" -o video.mp4 "<VIDEO_URL>"
curl -s -A "Mozilla/5.0" -H "Referer: https://www.douyin.com/" -o audio.m4a "<AUDIO_URL>"
```

### 步骤 5：抽帧与音频处理

使用 imageio-ffmpeg 获取静态 ffmpeg，执行：

```bash
# 安装 imageio-ffmpeg
/Users/sunye/.workbuddy/binaries/python/envs/default/bin/pip install imageio-ffmpeg
FF=$(/Users/sunye/.workbuddy/binaries/python/envs/default/bin/python -c "import imageio_ffmpeg; print(imageio_ffmpeg.get_ffmpeg_exe())")

# 提取元信息
$FF -hide_banner -i video.mp4 2>&1 | grep -E "Duration|Stream"

# 每 4 秒抽一帧
$FF -y -i video.mp4 -vf "fps=1/4,scale=540:-1" frames/f_%03d.jpg

# 音频转 wav（如需转写）
$FF -y -i audio.m4a -ar 16000 -ac 1 audio.wav
```

### 步骤 6：逐帧还原结构

- 读取每张帧图，记录画面内容（书籍页面、章节、截图）
- 读取画面内烧录字幕
- 按时间轴整理为：时间 → 画面 → 字幕 → 结构作用

### 步骤 7：识别视频场景 + 拆解爆款因子

**7a 场景识别**（先做——它决定拆解权重和后面整套套用判断标准）：

| 识别信号 | 付费投流跑量素材 | 达人带货视频 |
|---------|---------------|------------|
| 发布账号 | 出版社/品牌自播号 | 达人个人号 |
| 制作质感 | 粗糙但数据好（流量是买来的） | 精致或有明显个人风格 |
| 开场 | 暴力钩子（反话/冲突/利益直给） | 人格化开场（"这本书我读了三遍"） |
| CTA | 强导购（点击购物车/链接） | 软引导，或种草不挂车 |
| 评论区 | 广告味浓、真实咨询少 | 真实互动（"适合我家孩子吗"） |
| 数据特征 | 高收藏比、发布密度高（日更多条） | 完播和互动导向 |
| 素材寿命逻辑 | 短（数周衰退），靠变体矩阵续命 | 长，一条爆了持续带 |

两类信号都有 → 标注**混合场景**（达人素材被拿去投流是常见操作），两套标准都跑、分别给结论。

**7b 按场景选权重，拆解 7 大因子**：

| 维度 | 投流素材权重 | 达人视频权重 | 评估重点 |
|------|------------|------------|---------|
| 前 3 秒钩子 | 30% | 15% | 悬念/反差/痛点/利益型？投流素材要求暴力直给；达人视频可人格化 |
| 黄金 5 秒 | 20% | 15% | 第 2-5 秒是否留人、建立信任 |
| 情绪曲线 | 10% | 20% | 好奇→焦虑→希望→轻松的起伏；达人视频重情绪共鸣 |
| 内容结构 | 10% | 15% | 起承转合是否完整 |
| 节奏编排 | 10% | 10% | 翻页/切换/字幕密度是否紧凑 |
| 互动引导 | 5% | 15% | 投流素材看收藏/转化驱动；达人看评论质量 |
| 转化设计 | 15% | 10% | 投流素材看转化路径与承诺兑现；达人看信任背书 |

### 步骤 8：输出 HTML 拆解报告

按 `references/report_template.md` 的结构输出，报告应包含：
1. 视频基础数据（已核实）+ 场景识别结论（付费投流跑量素材 / 达人带货 / 混合 + 识别依据）
2. 关键指标与信号分析
3. 内容时间轴（嵌入关键帧图）
4. 7 大爆款因子评分表
5. 可复用模板（标题公式、脚本结构、视觉模板、情绪曲线）
6. 投放启示与可测试方向
7. 数据核实与局限说明

---

## 第二段：套用评估（判断能否用在你的书上）

### 步骤 9：收集"你的书"的资料

套用评估需要图书资料作交叉输入。最优先确认一件事：**目标投放场景**——你的书是用于跑量素材（团队自拍/投流）还是找达人合作？用户没说时问一句，两个场景都要则分别出结论。然后按优先级获取资料：

1. **卖点表**（最佳）：若用户曾用 `book-selling-points` / `children-book-selling-points` 技能生成过卖点表，直接引用
2. **PDF 书稿/样章**：按 `references/pdf_manuscript_analysis.md` 的方法提取——目录、前言价值承诺、工具页/表格页坐标、痛点钩子素材，全部产出带 PDF 页码的证据（实战验证流程）
3. 书名 + 目录 / 样章 / 书稿
4. 只有书名和一句话定位时，先拆解视频，再向用户追问书的三个信息：目标人群、核心卖点（1-3 个）、这本书对读者的"承诺"是什么
5. 童书必须额外确认：适读年龄、决策人（家长）最在意的点

### 步骤 10：套用六问评估

按 `references/book_adaptation.md` 的框架逐问打分：

| 问题 | 判断什么 |
|------|---------|
| 1. 人群重合度 | 爆款钩子喊的人群 vs 你书的读者，是不是同一批人 |
| 2. 钩子可迁移性 | 爆款的钩子逻辑（反话/痛点/悬念/利益）能否被你书的卖点支撑 |
| 3. 证据物盘点 | 爆款展示的书页证据（目录/案例/工具图/金句），你书里有没有对等页面 |
| 4. 价值承诺一致性 | 视频承诺的获得感，你书能否兑现（防高退货） |
| 5. 场景与品类适配 | 视频场景 vs 你的目标投放场景是否一致（不一致必须评迁移损耗）、成人书 vs 童书 |
| 6. 制作可复制性 | 爆款的道具/出镜/剪辑要素，团队能否低成本批量复制 |

结论分三级：
- 🟢 **直接套用**（六问过 5+）：结构、钩子、证据物都对得上
- 🟡 **改造后套用**：明确说改哪一环——换钩子 / 换证据物 / 换渠道玩法
- 🔴 **不建议套用**：通常是人群或价值承诺对不上，说明原因并指出该学什么

### 步骤 11：输出定制脚本骨架

不只给抽象公式，要给**可直接拍摄的填空式脚本**：

- 按 爆款逐段结构（钩子→痛点→展示→承诺→CTA）写对应段落
- 每段标注：时长建议、画面形式（翻书/口播/剧情）、字幕文案、需要用户书里提供的具体页面/卖点填空位
- 附 2-3 个标题备选（沿用爆款标题公式，替换书的卖点词）

### 套用评估的输出结构（并入 HTML 报告新增章节）

1. 套用结论卡片（🟢/🟡/🔴 + 一句话理由）
2. 六问评分表（每问：通过/改造/不适用 + 依据，按目标投放场景的标准评）
3. 可直接搬的元素 / 必须改的元素 / 不能用的元素（三列清单）
4. 场景迁移损耗与补偿（视频场景 ≠ 目标场景时必出：损耗了什么 / 怎么补偿 / 套用等级是否降级，见 `references/book_adaptation.md` 第五节）
5. 定制脚本骨架（填空式，含时长与画面标注）
6. 标题备选 2-3 个

## 常见问题

- **页面打不开/无数据**：平台网页版对未登录用户可能降权。使用 agent-browser 的真实 Chromium 环境通常可渲染；若仍被拦截，尝试从分享短链接（如 `https://v.douyin.com/xxxxx`）跟踪重定向获取 video_id。
- **CDN 链接失效**：media URL 带签名参数（`l=`、`dy_q=`），有效期较短，获取后应立即下载。
- **评论区不可见**：未登录时评论区可能只显示用户名壳子。在报告中明确标注“需登录可见”。
- **音频转写失败**：HuggingFace/Whisper 模型下载可能受网络限制。可跳过完整转写，依赖画面烧录字幕进行结构还原。

## 输出目录约定

建议将报告与素材放在同一目录：

```
output/带货拆解_<视频标题>/
├── report.html
├── video.mp4
├── audio.wav
└── frames/
    ├── f_001.jpg
    └── ...
```

## 参考

- `references/video_patterns.md`：常见图书带货视频结构模式（模式 A-D + 付费投流素材规律）
- `references/book_adaptation.md`：套用六问评估框架、双场景判断标准（付费投流 vs 达人带货）、场景迁移损耗与补偿、品类适配差异（成人书/童书）、脚本骨架模板
- `references/pdf_manuscript_analysis.md`：图书 PDF 书稿分析法——用 PyMuPDF 提取目录/前言承诺/工具页/痛点钩子，产出带页码证据（实战验证于《原子习惯实践版》318 页书稿）
- `references/report_template.md`：HTML 报告结构模板（结论卡 + 六问表 + 三列清单 + 脚本骨架 + 标题备选，实战验证）

## 实战验证记录

2026-08 用《原子习惯实践版》（318 页 workbook）× 人邮社 WorkBuddy 带货视频（925 赞/700 收藏，收藏点赞比 75.7%）完成全流程验证：拆解 → PDF 证据提取 → 六问评估（🟢 直接套用，5 问通过，全带页码）→ 定制脚本骨架 + 标题备选。
