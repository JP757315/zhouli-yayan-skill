<div align="center">

# 周礼雅言.skill

> 「现代小事，古法审判。」

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-green)](https://agentskills.io)
[![Runtime](https://img.shields.io/badge/Runtime-Claude%20Code%20·%20Codex%20·%20Cursor%20·%20OpenClaw%20·%20Gemini%20CLI-blueviolet)](#安装)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

把现代口语、吐槽、争吵、尴尬场面或个人想法，改写成“合乎周礼”的文雅劝诫体。

它不是写真正的文言文，而是用现代中文披上一层孔孟礼义的外衣：先引用古人故事，再把现代小事升格成礼义、分寸、本心、信义、进退的问题，最后用劝诫、感叹、自辩或反问一本正经地收束。

[效果示例](#效果示例) · [安装](#安装) · [使用](#使用) · [工作原理](#工作原理) · [非-Skill-Agent-怎么用](#非-skill-agent-怎么用)

</div>

---

## 效果示例

```
用户  ❯ 你都这么大了怎么还不结婚？

周礼  ❯ 我曾听说孔子问弟子志向，子路想治国，冉有想理政，
        公西华愿习礼，唯有曾点说，暮春时节穿着春服，与朋友
        浴乎沂，风乎舞雩，孔子反而叹曰，吾与点也。
        可见人生各有其志，各有其时，并非人人都要在同一个年纪
        赶同一场热闹。如今你见我年岁渐长，便急着问我为何不婚，
        难道婚姻是集市上的烧饼，到了时辰就必须买一个带走吗？
        姻缘有礼，进退有时，不如各安其时，各守其分，也未尝不是好事。
```

```
用户  ❯ 鬼知道等这波本科生读完四年再读研出来是个什么时代

周礼  ❯ 我曾听说孔子困于陈蔡之间，粮食断绝，弟子面有饥色，
        他却仍弦歌讲学，并非不知道世道艰难，而是明白人不能等
        天下风平浪静了才修身立业。如今你说这波本科生读完四年
        再读研出来，鬼知道是个什么时代，此言倒也不假，毕竟时代
        变起来比学校教务系统崩得还快。可若因前路难测，便先把
        书卷合上，把志气收了，岂不是还没出发就向无常递了降表吗？
        时代不可预定，本事却可日日添一分，这其中进退，实在值得想一想啊。
```

```
用户  ❯ 哥们我又充了648，结果还是没抽到

周礼  ❯ 我曾听说孟子讲，求之有道，得之有命，凡事尽其在人，
        而成败不必强夺。如今你为了一个卡池连充六百四十八，
        抽不中便说再来一次，岂不是以钱财叩问天命，又以天命
        反过来折磨自己吗，不如暂且收手，留些银两吃顿好饭，
        这其中得失，实在值得想一想啊。
```

---

## 安装

本仓库采用通用 Agent Skills 结构：仓库根目录就是 skill，核心文件是 `SKILL.md`。

### 方式一：让 Agent 自动安装

在支持安装 GitHub skill 的 agent 里直接说：

```text
帮我安装这个 skill：https://github.com/JP757315/zhouli-yayan-skill
```

如果你的环境支持通用 skills CLI，也可以使用：

```bash
npx skills add JP757315/zhouli-yayan-skill
```

### 方式二：手动安装到常见 runtime

把整个仓库 clone 或复制到对应 runtime 的 skills 目录。

| Runtime | 常见安装路径 |
|---|---|
| Claude Code | `~/.claude/skills/zhouli-yayan-skill/` |
| Codex CLI | `~/.codex/skills/zhouli-yayan-skill/` |
| Cursor | `~/.cursor/skills/zhouli-yayan-skill/` |
| OpenClaw | `~/.openclaw/workspace/skills/zhouli-yayan-skill/` |
| 其他 runtime | 放到该 runtime 文档指定的 `skills/` 目录 |

macOS / Linux:

```bash
git clone https://github.com/JP757315/zhouli-yayan-skill ~/.codex/skills/zhouli-yayan-skill
```

Windows PowerShell:

```powershell
git clone https://github.com/JP757315/zhouli-yayan-skill "$env:USERPROFILE\.codex\skills\zhouli-yayan-skill"
```

装好后重启 agent 或开启新会话，让 skill 被重新发现。

### 方式三：作为普通提示词使用

不支持 Agent Skills 的产品也能用。打开 [UNIVERSAL_PROMPT.md](UNIVERSAL_PROMPT.md)，把里面的提示词复制到 ChatGPT、Claude、Gemini、Kimi、DeepSeek 或其他对话式 AI 里即可。

---

## 使用

安装后，直接点名调用：

```text
Use $zhouli-yayan 把这句话改成合乎周礼的回答：“你都这么大了怎么还不结婚？”
```

也可以让它生成多版：

```text
Use $zhouli-yayan 写三版：
第一版文雅，第二版更好笑，第三版阴阳怪气一点但不要太刻薄。

原句：“你都这么大了怎么还不结婚？”
```

表达自己的想法：

```text
Use $zhouli-yayan 帮我用合乎周礼的方式表达：
“我不想加班了。”

要求：像是在认真讲道理，但保留一点荒诞感。
```

控制输出：

```text
Use $zhouli-yayan 把下面这句话写成合乎周礼文案：
“我又充了648，保底还歪了。”

要求：
- 120 到 200 字
- 引用真实古人故事
- 保留“648”和“保底歪了”
- 结尾不要固定用“你还是好好想想吧”
```

---

## 非 Skill Agent 怎么用

如果你使用的 AI 产品不支持 Agent Skills 自动安装，也可以直接使用本仓库的通用提示词：

1. 打开 [UNIVERSAL_PROMPT.md](UNIVERSAL_PROMPT.md)。
2. 复制其中的完整提示词。
3. 粘贴到 ChatGPT、Claude、Gemini、Kimi、DeepSeek 或其他对话式 AI 的第一条消息里。
4. 继续输入你想改写的现代句子，例如：

```text
请按上面的“周礼雅言”规则，回复这句话：
“你都这么大了怎么还不结婚？”
```

---

## 工作原理

周礼文案不是简单套模板，也不是把句子翻译成文言文。它做四件事：

**1. 抽象现代场景**  
先判断这句话背后的古老人性问题：欲望与节制、义与利、和与争、信与贪、知与妄、进退与执迷、自重与求怜。

**2. 选择古人故事**  
优先使用有具体人物和情节的典故，比如子罕辞玉、子路受牛、子贡赎人、李斯黄犬、孔子观射礼。

**3. 把现代名词放回去**  
保留“抽卡”“648”“保底歪了”“打火机”“加班”“小视频”“教务系统”等现代词，让庄重语气和现代小事发生碰撞。

**4. 一本正经地收束**  
最后落到“分寸、信义、本心、进退、天命”的道理上，再按语境选择劝诫、感叹、自辩、反问或轻轻退场式的结尾。

---

## 它适合什么

- 回复别人抛来的粗俗、冒犯、嘴硬或尴尬发言
- 把自己的想法包装成文雅但有笑点的表达
- 给游戏、抽卡、加班、恋爱、亲戚催婚、朋友占便宜、网友互喷等现代场景写“古法审判”
- 生成多版不同语气的文案，比如文雅版、更好笑版、阴阳怪气版

---

## 诚实边界

- 它追求的是“可信的典故感”和喜剧表达，不是严肃经学注疏。
- 它会优先使用真实古人故事，但生成内容仍建议在公开发布前核查典故出处。
- 它不是文言文生成器，风格应是“现代中文穿古礼外袍”。
- 它适合轻讽和劝诫，不适合人身攻击、霸凌或恶意羞辱。

---

## 仓库结构

```text
zhouli-yayan-skill/
├── README.md              # GitHub 说明
├── SKILL.md               # Agent Skills 通用入口
├── UNIVERSAL_PROMPT.md    # 不支持 skills 的 agent 可直接复制
├── LICENSE                # MIT 许可证
├── agents/
│   └── openai.yaml        # Codex/OpenAI UI 元数据
└── references/
    └── allusions.md       # 典故库与陌生场景抽象法
```

---

## 维护建议

- 新增典故时，优先放进 `references/allusions.md`。
- 不要把所有示例都塞进 `SKILL.md`，避免 skill 变臃肿。
- 如果某个新场景经常出现，给它补充“现代场景 -> 人性问题 -> 可用典故”的映射。
- 修改后可以用 `quick_validate.py` 校验 `SKILL.md` 的 frontmatter 和结构。

---

## License

MIT
