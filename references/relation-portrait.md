# 模式 A · 关系画像

把一段长期对话（单聊为主，也可用于双人为主的群）变成一份关系档案。

参考最终效果：`examples/sample-A.html`（《老友半年报》）。

## 适用判定

- 用户输入对象是**一个具体的人**（昵称/备注）
- 时间尺度 ≥ 1 个月
- 用户语意含「分析」「我们怎么聊的」「这段关系」「情感」「沟通」

## 第一性原则

**摆数据，不下判决**。

- ✅ "你的回复速度比对方快 2.3 倍"
- ❌ "你太迁就对方"

读者自己看完数据会有结论。AI 不替读者做关系判决。

## 必跑统计（写 story 之前）

```bash
CHAT=/tmp/sw_chat.txt
ME=me            # 微信里你的标识
OTHER=<对方昵称>  # 群聊里对方的标识

# 1. 总消息数 / 各自消息数
wc -l $CHAT
grep -cE "] $ME " $CHAT
grep -cE "] $OTHER " $CHAT

# 2. 平均消息长度（按人）
awk -F'] ' -v who="$ME" '$0 ~ who { len+=length($2); cnt++ } END {printf "%s avg: %.1f\n", who, len/cnt}' $CHAT
awk -F'] ' -v who="$OTHER" '$0 ~ who { len+=length($2); cnt++ } END {printf "%s avg: %.1f\n", who, len/cnt}' $CHAT

# 3. 每月活跃度（消息数曲线 → 第 2 版柱图）
awk -F'[][]' '/^\[/ { print substr($2,1,7) }' $CHAT | sort | uniq -c

# 4. 凌晨消息（22:00-02:00）
grep -cE "^\[.{8} (22|23|00|01):" $CHAT

# 5. 发起对话次数（每天第一条是谁发的）
awk -F'] ' '/^\[/ { date=substr($1,2,10); if (!(date in seen)) { seen[date]=1; print $0 } }' $CHAT \
  | awk -v me="$ME" -v other="$OTHER" '{ if($0~me)m++; else o++} END {print "me发起:"m" 对方发起:"o}'

# 6. 自我压抑信号（"没事/我可以/随你/算了/嗯嗯/我懂"等）
grep -cE "(没事|我可以|随你|算了|嗯嗯+|我懂|没关系)" $CHAT

# 7. 候选黑话（重复 3 次以上的特定短语）
grep -oE '"[^"]{3,12}"' $CHAT | sort | uniq -c | awk '$1>=3' | sort -rn | head -20
```

每个数字都写到 story 里，并且引用时附统计口径。

## story.json 字段

```json
{
  "mode": "A",
  "color": "#b51d1d",
  "masthead": {
    "name": "老友半年报",
    "pinyin": "LAOYOU · BANNIAN BAO",
    "slogan_lines": ["与一位老友的 180 天对话", "由 AI 解读后还给你的关系档案"],
    "vol": "VOL.01",
    "range": "2025.11.20 ~ 2026.05.20",
    "box_rows": [["对话天数","148 天"], ["消息总数","3,427 条"], ["语音时长","11h 06m"], ...]
  },
  "headline": {
    "kicker": "HEADLINE · 头版头条",
    "title": "你在这段关系里持续输出价值，却很少表达自己的需求",
    "opening": "..."
  },
  "hero": {
    "eyebrow": "HERO · 核心洞察",
    "title": "沟通模式：你是「情绪稳定器」，小川是「事件触发器」",
    "deck": "你回复速度比对方快 2.3 倍...",
    "meta": "采样区间：...",
    "cast": [{"avatar":"a1","char":"我","name":"你","tag":"情绪稳定器"}, ...],
    "body_paragraphs": ["...", "...", "..."],
    "quotes": [{"text":"...","src":"你 · 2026-03-14 · 22:47"}, ...],
    "produced": "AI 在 3,427 条消息中识别出 412 次..."
  },
  "side_stats": [
    {"num":"2.3×", "label":"你的回复速度 / 对方", "sub":"..."},
    ...
  ],
  "timeline": [
    {"no":"01", "time":"2025.11 — 2025.12 · 蜜月期", "title":"...", "body":"..."},
    ...  /* 3 个阶段 */
  ],
  "photo_strip": [{"avatar":"a1","char":"你","name":"11.27 凌晨","tag":"深夜长信"}, ...],
  "day_stats": [{"num":"148","label":"对话天数"}, ...],

  /* Page 2 */
  "mood_chart": {
    "bars": [{"h":62,"color":"warm"}, {"h":42,"color":"cold"}, ...],  /* 12 个月 */
    "labels": ["2024.06","07","08",...],
    "note": "蓝色 = 状态低谷期。..."
  },
  "topics": [{"pct":"31%","name":"工作压力","desc":"..."}, ...],
  "balance": [
    "发起话题：对方 89 次（68%），你 41 次（32%）",
    ...
  ],
  "insights": [
    {"no":"01","title":"你在用「我没事」来管理对方的情绪","body":"...","quote":"..."},
    ...  /* 4 条 */
  ],
  "lingo": [
    {"term":"\"老地方\"", "def":"三里屯那家关了的咖啡馆，被提到 14 次。"},
    ...  /* 6 个 */
  ],
  "colophon": {
    "about": "由 Claude Code + space-wechat Skill 生成...",
    "next": "AI 给出三条非教条建议：...",
    "credit": "老友半年报 · VOL.01..."
  }
}
```

## 写作风格

借《老友半年报》这份样例的语气：

- 短句、可读
- 数据后接一句"这意味着..."的轻翻译，不下结论
- 引语必须带时间戳
- 第 2 版的 4 条 insight，每条都要从"现象 → 数据 → 一句话翻译 → 一句引语"
- 黑话只挑这段关系真有的特定短语，没有就少写几个，不要硬凑

## 红线

- 不写"他不爱你""你们不合适"这类判决
- 不暴露具体的隐私内容（性事、家人病情、明确地址）做引语
- 涉及第三方（被讨论的人）不用真名
- 报告标题写"老友"或对方昵称首字 + 友，避免暴露全名

## 出报顺序

1. 数据全跑完，把所有数字记到草稿
2. 写 hero（一句话核心判断 + 三段正文 + 三句引语）
3. 写 timeline（按关系阶段分 3 段：蜜月 / 拐点 / 现状）
4. 写 4 条 insight（每条围绕一个具体数据展开）
5. 选 6 个黑话词，写定义
6. 套 `examples/sample-A.html` 的结构生成 HTML
