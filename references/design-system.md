# 共用设计 DNA

三种模式共享同一套设计语言，只换主色和栏目。

## 1. 画布

- 单版 1200 × 1697 px（A3 竖版等比缩放）
- 每份固定 2 版，每版 `height: 1697px; overflow: hidden;`（不用 min-height）
- padding：上下 28/24px，左右 34px
- 背景：`#fdfcf8`（A 关系）/ `#fdfcf8`（B 沉淀）/ `#fdfaf2`（C 纪念，更暖一点）
- body 外层 padding 30px，背景 `#d9d4c5`（A/B）或 `#c9bea5`（C），给报纸贴桌面的层次感

## 2. 主色

| 模式 | 主色 HEX | 用途 |
|---|---|---|
| A 关系画像 | `#b51d1d` 朱砂红 | 严肃中带情绪 |
| B 知识沉淀 | `#1a3a5c` 深蓝 | 理性、可靠 |
| C 纪念特刊 | `#a8181a` 中国红 | 喜庆、可印刷 |

辅色统一：
- 黑：`#000` / `#111` 标题正文
- 灰：`#555` 注释、`#777-888` cite
- 浅底：`#f3efe2`（A/B） / `#fff5f5`（C）做卡片底色

## 3. 字体栈

```
@import 'Noto Serif SC' (400/500/700/900);
@import 'Noto Sans SC'  (400/500/700/900);
@import 'Playfair Display' (regular/italic/700);
（C 模式加 'Ma Shan Zheng' 做"囍"等装饰字）
```

| 位置 | 字号 | 字体 |
|---|---|---|
| 报名（左上巨字） | 64-78px | Noto Serif SC 900 |
| 拼音/英文 | 11-13px letter-spacing 5px | Playfair Display |
| 头版头条 | 30-32px | Noto Sans SC 900 |
| 第 2 版章节大标题 | 44-46px | Noto Sans SC 900 |
| HERO 主稿标题 | 28-30px | Noto Sans SC 900 |
| HERO 副标 deck | 15-18px italic | Noto Serif SC |
| 副稿 / 时间线标题 | 14-17px | Noto Sans SC 700 |
| 正文 | 11px line-height 1.75-1.8 | Noto Serif SC |
| 注释 / cite | 9.5-10.5px letter-spacing 1.5px | Noto Serif SC |
| banner 标题 | 13-14px letter-spacing 3-5px | Noto Sans SC 700 |

## 4. 报头（masthead）三栏 grid

```
┌─ 报名（mast-name） ─┬─ 报眼方框（mast-box） ─┬─ 头条（mast-right） ─┐
│ 64-78px 主色大字     │ 1px 主色边框 / 8 行表  │ kicker + h1 + 多栏导语 │
│ 拼音 letter-sp 5px   │ align-self: start      │ first-letter drop cap │
│ slogan 两行 11px     │                        │                       │
└────────────────────┴─────────────────────────┴──────────────────────┘
```

mast-box 8 行包含：期号、日期范围、消息数、参与人数 / 互动数、语音时长、表情包数、特殊指标、本期版数。

## 5. HERO 主稿结构

```
hero-eyebrow（10px 主色 letter-spacing 5px）
hero-title（28-30px 黑体 900）
hero-deck（15-18px 灰斜体）
hero-meta（10px 灰）
hero-cast（一排 chip：lg/xl avatar + 角色名 + 一句标签）
hero-body（3 栏 column-count，first-letter drop cap）
quotes-box（flex:1 撑开，左侧 3px 主色竖线 + 3 句金句）
produced（上下 2px 主色线，summary 句）
```

侧栏（hero-row 右 1/3）放数据 tile 或 featured 卡。

## 6. 头像体系（致敬微信默认头像）

8 套渐变色 class，循环使用：

```css
.a1 { background: linear-gradient(135deg,#4a6fa5,#3b5680); } /* 海军蓝 */
.a2 { background: linear-gradient(135deg,#c97064,#a04a3f); } /* 砖红 */
.a3 { background: linear-gradient(135deg,#6b8e6b,#4f6f4f); } /* 苔藓绿 */
.a4 { background: linear-gradient(135deg,#b8924e,#8a6a30); } /* 焦糖 */
.a5 { background: linear-gradient(135deg,#7a6da7,#564a82); } /* 雾紫 */
.a6 { background: linear-gradient(135deg,#3d8f8d,#226b69); } /* 鸭绿 */
.a7 { background: linear-gradient(135deg,#d1854f,#a55f2d); } /* 橘 */
.a8 { background: linear-gradient(135deg,#9a3d5a,#6f2640); } /* 玫红 */
```

模式 C 把 .a1 换成主色红 `linear-gradient(135deg,#a8181a,#7a1011)`，做新郎专属。

尺寸：
- 内联 chip 28-32px
- 大头像 lg 44-50px
- 主角 xl 64px（C 模式新郎新娘用）

内容：白色 700 字，单字（姓 / 昵称首字 / "我"）。

## 7. 分隔线规则

| 线类型 | 允许位置 |
|---|---|
| **8-10px 主色顶部线** | 第 1 版页面顶（仅一次） |
| **2px 主色或黑实线** | 报头 / 章节大 banner 下 |
| **1px 黑或主色实线** | 各模块之间 |
| **3px 主色左竖线** | quotes-box 引语框 |
| **2px 主色上下** | PRODUCED 产出框 |

禁用：dashed 虚线、double 双线、≥3px 非顶部实线、装饰花纹 ◆◇✦❖。

替代分隔：字号差、字体差、颜色块（banner）、留白。

## 8. banner（章节标题块）

三种 banner：

```html
<!-- 黑底白字（最常用，章节大标题） -->
<div class="sec-banner">
  <span>时间线 · TIMELINE</span>
  <span class="en">EN SUBTITLE</span>
</div>

<!-- 主色底白字（次级章节） -->
<div class="side-banner">今日数据 · KEY STATS</div>

<!-- 浅底主色字（卡片内 label） -->
<span class="label">PRODUCED</span>
```

sec-banner: padding 8/14px, 14px letter-spacing 5px 700。

## 9. 第 2 版结构

```
p2-header（左大字章节名 46px + deck 13px italic / 右 PAGE · 第 N 版）
↓
内容块 1（一般是大图表/曲线/网格）
↓
内容块 2（双栏 panel）
↓
内容块 3（4-8 张卡片网格）
↓
内容块 4（小型 banner 区）
↓
colophon（报尾：三栏 meta + 署名 + 版本）
```

每块之间 1px 黑色 border-bottom 分隔。

## 10. 多栏（column-count）

opening 段：`column-count: 3; column-gap: 16px;`
HERO body：`column-count: 3; column-gap: 16px;`
正文 11px line-height 1.75-1.8，text-align: justify。

每个 column 第一段加 first-letter drop cap（22-28px 主色 900）。

## 11. 数据块（stat tile）

两种样式：

**浅底（柔和，A 模式适用）：**
```
.stat-tile {
  background: #f3efe2; padding: 12px 14px;
}
.stat-tile .num { font: 36px 'Playfair Display' 700; color: 主色; }
.stat-tile .label { font: 11px; color: #444; margin-top: 4px; letter-spacing: 1.5px; }
.stat-tile .sub { font: 9.5px; color: #777; margin-top: 6px; }
```

**黑底白字（醒目，第 1 版底部 day-stats 适用）：**
```
.ds-tile { background: #000; color: white; padding: 10px 12px; }
.ds-tile .num { font: 22px 'Playfair Display' 700; }
.ds-tile .label { font: 9.5px; opacity: .85; letter-spacing: 2px; }
```

C 模式把黑底换成主色红底，更喜庆。

## 12. page-foot（每版底部）

```css
.page-foot {
  margin-top: auto;  /* 关键：贴底 */
  padding-top: 8px;
  border-top: 1px solid 主色或黑;
  display: flex; justify-content: space-between;
  font-size: 10-10.5px;
  letter-spacing: 2px;
}
.page-foot .num { font-weight: 700; color: 主色; }
```

C 模式中间加一段 Ma Shan Zheng 风格的"壹版 · 头版"做点缀。

## 13. 写作前置统计（必跑）

写 story 之前，必须先用 vchat / shell 跑出真实数字。**不要凭感觉编**：

```bash
# 消息数
wc -l /tmp/sw_chat.txt

# 双方各自消息数（A 模式）
grep -c "^\[.*\] me " /tmp/sw_chat.txt
grep -c "^\[.*\] <对方名> " /tmp/sw_chat.txt

# 平均消息长度（A 模式）
awk -F'] ' '/^\[/ {len+=length($2); cnt++} END {print len/cnt}' /tmp/sw_chat.txt

# 高频词 / 黑话候选
grep -oE '"[^"]{3,12}"' /tmp/sw_chat.txt | sort | uniq -c | sort -rn | head -20

# 凌晨消息数（A 模式深夜窗口）
grep -cE "^\[.* (22|23|00|01|02):" /tmp/sw_chat.txt
```

写 story 时所有数字都必须能在这些命令的输出里找到对应。

## 14. 验收清单

每次出 HTML 之前过一遍：

- [ ] 两版高度都是 1697px，`overflow: hidden` 已加
- [ ] page-foot 都贴底
- [ ] 没 dashed / double / 装饰花纹
- [ ] 所有数字都跑过统计，不是 AI 编的
- [ ] 所有引语带时间戳出处
- [ ] 头像 100% 用 a1-a8 渐变 class，没有首字 placeholder
- [ ] HERO body 三栏 first-letter 都生效（主色 drop cap）
- [ ] sec-banner 章节标题黑底白字，opacity .7 的英文副标在右
- [ ] 没把今天不该有的角色固化标签写进 story
