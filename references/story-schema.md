# story.json 通用 schema

三种模式共享顶层字段，模式相关字段各自定义在对应 reference。

## 通用顶层字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `mode` | string | "A" / "B" / "C" |
| `color` | string | 主色 HEX，跟模式绑定（A `#b51d1d` / B `#1a3a5c` / C `#a8181a`） |
| `masthead` | object | 第 1 版报头 |
| `headline` | object | 第 1 版头条标题 + opening |
| `hero` | object | 第 1 版 HERO 主稿 |
| `timeline` | array | 时间线（A=3 段 / C=6 段；B 单独用 `week_timeline`） |
| `colophon` | object | 第 2 版报尾署名 |

## masthead

```json
{
  "name": "报纸主名（左上巨字）",
  "subtitle": "（C 模式独有）副名",
  "pinyin": "Playfair Display 英文拼音",
  "slogan_lines": ["第一行 slogan", "第二行 slogan"],
  "vol": "VOL.01 / WEEK 20",
  "vol_label": "（C 模式独有，中文）壹版头条",
  "range": "日期范围",
  "box_rows": [["label","value"], ...]  /* 6-8 行 */
}
```

## headline

```json
{
  "kicker": "顶部小字（letter-spacing 6px）",
  "title": "大字标题（30-32px）",
  "opening": "三栏导语，首字 drop cap"
}
```

## hero

```json
{
  "eyebrow": "HERO · XXX",
  "title": "...",
  "deck": "副标 italic 灰字",
  "meta": "时间 / 范围 / 数量",
  "cast": [{"avatar":"a1-a8","char":"单字","name":"...","tag":"...","size":"lg|xl"}],
  "body_paragraphs": ["第一段","第二段","第三段","第四段（可选）"],
  "quotes": [{"text":"...","src":"署名 · 时间"}, ...],
  "produced": "一句总结的产出物 summary"
}
```

## colophon

```json
{
  "banner_chinese": "（C 模式独有）4 字红底白字喜庆词",
  "about": "关于这份报告",
  "next": "下次/下一期",
  "credit": "署名 · 版本"
}
```

## 头像 avatar 字段

`avatar` 取值 `a1` 到 `a8`，对应 `design-system.md` 第 6 节定义的 8 套渐变色。

`char` 是单字（姓 / 昵称首字 / "我"）。

`size` 默认 sm（32px），可选 lg（44-50px）/ xl（64px）。xl 只用于主角。

## 模式专属字段

详见各模式 reference 顶部的 schema 块：
- 模式 A：`relation-portrait.md` § "story.json 字段"
- 模式 B：`knowledge-curation.md` § "story.json 字段"
- 模式 C：`memorial-edition.md` § "story.json 字段"

## 验证

写完 story.json 后用 `jq` 检查：

```bash
jq . /tmp/sw_story_X.json > /dev/null || echo "JSON syntax error"
```

并核对：
- 每个 quote 都能在 chat_log 找到原文
- 每个数字都能在统计输出找到
- 每个 cast 头像的 `char` 都是 1 个汉字
