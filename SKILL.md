---
name: space-wechat
description: |
  微信聊天记录的三种深度玩法：关系画像（自我与情感分析）、知识沉淀（社群干货周报/月报）、纪念特刊（婚礼/聚会等关键时刻）。
  从本地解密的微信数据出发，让 Claude 读完一段对话之后，输出一份 A3 报纸风的 HTML——
  不是会议纪要，是一份可读、可印、可收藏的内容产品。
  当用户说"分析我和某人的聊天"、"做一份关系报告"、"做这个群的周报/月报"、"沉淀群里的干货"、
  "婚礼/聚会特刊"、"做一份纪念版日报"、"微信关系分析"、"聊天情感分析"时触发。
---

# Space WeChat · 微信聊天三态特刊

把"转瞬即逝的微信对话"变成"值得回看的内容产品"。

`group-daily` 解决"昨天一天的群"，这个 Skill 解决另外三种更长尺度、更深主题的场景：

| 模式 | 关键词 | 时间尺度 | 输出 |
|---|---|---|---|
| **A · 关系画像** | "我和 XX 的聊天"、"情感分析"、"我们半年怎么聊的" | 月 / 半年 / 全部 | 双方关系档案：沟通模式、情绪曲线、话题分布、4 条洞察 |
| **B · 知识沉淀** | "群周报"、"月报"、"沉淀群里的干货"、"知识群周报" | 周 / 月 | 资源合集 + SOP + Q&A + 高光人物 |
| **C · 纪念特刊** | "婚礼当天"、"聚会日"、"生日"、"纪念版"、"打印版" | 单日 / 单事件 | 红色报纸风特刊，可打印装订 |

## 何时使用

主动触发示例：

- 「我和小川半年的聊天，帮我分析一下我们的关系」 → 模式 A
- 「把 AI 研习群上周的干货沉淀成周报」 → 模式 B
- 「老张婚礼那天兄弟群聊了一整天，做一份纪念特刊我打印出来」 → 模式 C
- 「分析我最近三个月的家庭群」 → 看用户意图，偏关系画像走 A，偏沉淀走 B

如果只是「今天群里聊了啥」、「昨天群日报」——**那是 `group-daily` 的活，不要在这里处理**。

## 输入

通用：
- **对话目标**（必填）：群名 / 联系人显示名
- **模式**（必填或可推断）：A 关系画像 / B 知识沉淀 / C 纪念特刊
- **时间范围**（必填）：
  - A 默认全部历史；可指定「近半年」「2026 上半年」等
  - B 默认本周；可改「本月」「Q1」
  - C 必须指定具体日期（事件当天 ±1 天）

可选：
- 主色调（A=朱砂红 / B=深蓝 / C=中国红，默认按模式自动）
- 是否需要打印版 PDF（C 模式默认是）

## 输出

- `~/Desktop/<模式简称>_<对象>_<日期范围>.html`（两版 A3 报纸，浏览器看）
- `~/Desktop/<模式简称>_<对象>_<日期范围>.pdf`（A3 PDF，模式 C 默认产出）
- 同时归档 story.json 到 `~/Documents/SpaceWechat/`

## 工作流总览

每次按顺序跑这 5 步。各模式在 Step 3 调用不同 reference。

### Step 0 · 强制刷新解密

```bash
sudo -n wxrefresh
```

`group-daily` 的硬约束，原样适用。stamp 超 30 秒未刷新就停下排错。

### Step 1 · 判定模式

如果用户语意明确（婚礼、周报、关系分析），直接定模式。否则反问一次：

> 「这次想做关系画像（我们怎么相处）、知识沉淀（群里聊了什么干货）、还是纪念特刊（某天的事打印收藏）？」

确认后**写一行**给用户："好，进入模式 X，开始采集 N 天数据。"

### Step 2 · 拉聊天数据

```bash
# A 模式（单聊或私聊）—— 拉全部历史
vchat history "<对方显示名>" -n 50000 --asc > /tmp/sw_chat.txt

# B 模式（群聊）—— 按时间范围拉
vchat history "<群名>" --since "2026-05-13" --until "2026-05-19" --asc > /tmp/sw_chat.txt

# C 模式（群聊或单聊，事件当天）
vchat history "<群名>" --since "2026-05-18" --until "2026-05-19" -n 5000 --asc > /tmp/sw_chat.txt
```

语音转写按 `group-daily` Step 1.5 走 `vchat voice-transcribe`（C 模式必跑，关键时刻语音含金量高）。

### Step 3 · 按模式调用 reference 写 story.json

| 模式 | 加载 reference | 写到 |
|---|---|---|
| A | `references/relation-portrait.md` | `/tmp/sw_story_A.json` |
| B | `references/knowledge-curation.md` | `/tmp/sw_story_B.json` |
| C | `references/memorial-edition.md` | `/tmp/sw_story_C.json` |

每份 reference 里有完整的字段定义、节制原则、写作风格、反例。**不要靠记忆写 story，必须每次 Read reference**。

### Step 4 · 渲染 HTML

用 `assets/template-<模式>.html` 套 story.json 渲染。三个模板共用一套设计 DNA（见 `references/design-system.md`），只是主色调和栏目结构不同。

简单跑法（AI 直接生成 HTML，无需脚本）：

1. Read 对应 `assets/template-<模式>.html`
2. 用 story.json 字段替换占位符
3. 用 Write 输出到 `~/Desktop/`

进阶跑法（如装了 `scripts/render.py`）：

```bash
python3 ~/.claude/skills/space-wechat/scripts/render.py \
    --mode A --story /tmp/sw_story_A.json --out ~/Desktop/relation_xx.html
```

### Step 5 · 模式 C 出 PDF

```bash
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --headless=new --disable-gpu --no-sandbox \
  --user-data-dir=/tmp/chrome-sw-$(date +%s) \
  --virtual-time-budget=20000 --hide-scrollbars --no-pdf-header-footer \
  --print-to-pdf=~/Desktop/memorial_xx.pdf \
  file://~/Desktop/memorial_xx.html
```

A、B 模式不强制出 PDF（屏幕看就够）。

## 共用设计 DNA（必读）

加载 `references/design-system.md`。三种模式都遵守：

1. **A3 竖版**：1200 × 1697 px，每份固定 2 页
2. **三栏报头**：左报名（巨字主色）+ 中报眼方框（带边框 1px 黑/主色）+ 右大字头条 + 多栏导语
3. **首字下沉 drop cap**：主色，30px，opening 与每段 body 第一段都加
4. **字号金字塔**：报名 64-78px / lead 30-32px / banner 13-16px / body 11px / cite 9.5-10.5px
5. **零虚线零花纹**：1px 实线、2px 主色线、黑底/主色底 banner 三种分隔，禁用 dashed / double / ◆◇✦
6. **微信头像致敬**：用 CSS 渐变色块 + 白字姓氏，模拟微信默认头像，编号 a1-a8 共 8 套配色

## 三个模式核心差异速查

|  | A 关系画像 | B 知识沉淀 | C 纪念特刊 |
|---|---|---|---|
| 主色 | 朱砂红 `#b51d1d` | 深蓝 `#1a3a5c` | 中国红 `#a8181a` |
| 第 1 版 HERO | 一句关系判断 + 三栏正文 + 引语 | 本周最重要讨论 | 当日故事主线 |
| 第 1 版底部 | 6 张高光对话时刻 + 4 个数字 | 3 条产出物 + 4 条金句 | 6 人合影 + 4 个数字 |
| 第 2 版核心 | 情绪曲线柱图 + 话题占比 + 4 条洞察 + 黑话 | 资源卡 + SOP + Q&A + 高光人物 | 长信 + 高光瞬间 + 嫂子/家属寄语 |
| 数据来源约束 | 全部数字来自真实统计，不编 | 资源/SOP/Q&A 必须来自聊天原文 | 引语必须有时间戳出处 |
| 时间跨度 | 月起 | 周起 | 单日 |
| 推荐打印 | 否 | 否 | 是 |

## 红线（每次都要核对）

来自 `group-daily` 的硬约束，全部继承：

- 所有数字 / 引语 / 黑话能在 chat_log 找到出处
- 头像 100% 真实头像或致敬色块，不允许首字 placeholder 当占位
- 不沉淀给个人贴长期标签（"X 是 Y 角色"），人物气质当天判断
- 不给关系下判决式结论（"你们不合适""他不爱你"），只摆数据
- C 模式涉及未到场亲友，引用对方的话必须本人确认或群里原话

## Bundled Resources

### references/

| 文件 | 何时加载 |
|---|---|
| `design-system.md` | **每次必读**。共用色彩、字体、版面骨架、头像色块 |
| `relation-portrait.md` | 模式 A 触发时加载 |
| `knowledge-curation.md` | 模式 B 触发时加载 |
| `memorial-edition.md` | 模式 C 触发时加载 |
| `story-schema.md` | 三个模式 story.json 的完整字段定义 |

### assets/

| 文件 | 作用 |
|---|---|
| `template-A.html` | 关系画像 HTML 模板（朱砂红） |
| `template-B.html` | 知识沉淀 HTML 模板（深蓝） |
| `template-C.html` | 纪念特刊 HTML 模板（中国红） |

### examples/

| 文件 | 作用 |
|---|---|
| `sample-A.html` | 「老友半年报」效果样例 |
| `sample-B.html` | 「AI 研习社周报」效果样例 |
| `sample-C.html` | 「兄弟群婚礼特刊」效果样例 |

## 失败模式

| 现象 | 原因 | 修法 |
|---|---|---|
| 数字像编的 | 没真跑统计就写 story | 用 `wc -l` / `grep -c` 把每条数字算出来再写 |
| A 模式像在分手 | 写成了判决式语气 | 换成"数据显示"句式，去结论留事实 |
| B 模式像 ChatGPT 摘要 | 资源条目不带原话出处 | 每条加 `@xx 推荐 · 时间` |
| C 模式没人哭 | 没引用语音/凌晨长消息 | Step 1.5 转写语音；专门挑深夜消息 |
| 4 版高度不齐 | story 内容太长被截 | 按 `design-system.md` 强制 height:1697px overflow:hidden + 删一两条素材 |
| 头像全是首字 | 没用 a1-a8 渐变色 class | 套 `design-system.md` 里的 avatar 体系 |
