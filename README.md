# 内容引擎 · Content Engine
**你给一个生意目标和每周做得出的量，它告诉你这一档该发什么、发几支、按什么顺序。**
**Give it a business goal and what you can really produce each week; it tells you what to post, how much, and in what order.**

> Saysheji Saysheji OS · saysheji-os-content-engine

## 中文
### 它帮你做什么
- 先诊断你的漏斗卡在哪一段，再提 2 到 3 个主轴角度给你挑一个。
- 按你真实的产能算出这一档要几支视频、几篇图文、上哪几个平台，不抄网上的比例口号。
- 你只审一张 8 到 20 条的 seed sheet，其余的内容地图和稿子它机械推导出来。
- 收客人的原话当真材料，发出后第 3、7、15 天记成绩，6 到 8 周后帮你复盘。
- 覆盖 Facebook、Instagram、短视频（TikTok / Reels）和小红书，写给马来西亚华人小生意老板。

### 适合谁 / 不适合谁
- 适合：自己做内容、想规划一整个月或一次 launch 的老板；内容一直发却没效果、想知道漏在哪里的人。
- 不适合：只要写一篇文案的人；以付费广告为主的人（这里只管 organic）；还在找品牌策略的人（先用品牌策略那个 skill）。

### 装之前要有
- Claude Code 就够了。
- vault 不是必需。如果你有 Boss PA 主程序建的 vault，它会读你的品牌资料，并把你自己校准的数字存回去。

### 怎么装
最简单：打开 Boss PA 训练网站 bosspa.saysheji.my 的「安装」页，复制那段 prompt 贴进 Claude Code。

想自己打指令的话：

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-content-engine
```

### 装好之后怎么开始
开一个新的 Claude Code session，说：

```
帮我规划这个月的内容
```

其他入口：「我的内容为什么没人看」（先诊断）、「客人讲了一句」（收素材）、「记一下成绩」、「复盘一下」。

### 它不会做的事
- 粉丝规模太小时不给配比，改给你一份先去拿触达的任务单。
- 手上没有真材料时不硬写稿，改给你采集指令。「先去拿材料」是正确答案，不是失败。
- 记成绩时只录数字，不下判断；复盘只出提案，结论由你来定。
- 推算出来、不是实测的数字，一律标明是推算。
- 它只出规划和草稿，不会替你发帖。
- 有 vault 时，它会在你现有的 command-base 门铃里加一条「哪几篇到期要记成绩」，不会另开第二个铃。

### 更新
跟其他 Boss PA skill 一起，用 boss-pa-update 更新。

技术细节看 `saysheji-os-content-engine/references/` · Technical detail: `saysheji-os-content-engine/references/`

## English
### What it does for you
- Diagnoses where your funnel is leaking, then offers 2 to 3 mainline angles for you to pick one.
- Works out from your real weekly capacity how many videos and posts this run needs and on which platforms, instead of copying a ratio off a poster.
- You approve one sheet of 8 to 20 content seeds; the content map and drafts are derived from it.
- Takes in real customer words as material, logs results at day 3, 7 and 15, and reviews the run after 6 to 8 weeks.
- Covers Facebook, Instagram, short video (TikTok / Reels) and Xiaohongshu, written for Malaysian Chinese small business owners.

### Who it is for
- For: owners who make their own content and want to plan a month or a launch, or whose posts are not working and who want to know where.
- Not for: writing one caption, paid ad creative testing (this is organic only), or working out brand strategy (use the Brand Strategy skill first).

### Before you install
- Claude Code is enough.
- A vault is optional. If you have one built by the Boss PA core, it reads your brand context and keeps the numbers you calibrate there.

### Install
Simplest: open the Install page on the Boss PA training site bosspa.saysheji.my, copy the prompt, and paste it into Claude Code.

If you prefer the command:

```bash
npx skills add -g Say-Sheji-Group-Sdn-Bhd/saysheji-os-content-engine
```

### Start using it
Open a new Claude Code session and say:

```
plan my content for this month
```

Or in Chinese, 「帮我规划这个月的内容」. Other ways in: 「我的内容为什么没人看」 (diagnose first), 「客人讲了一句」 (capture material), 「记一下成绩」 (log results), 「复盘一下」 (review).

### What it never does
- With too few followers for a ratio to mean anything, it gives you an audience building brief instead of a ratio.
- With no real material, it does not force a draft; it gives you capture instructions. "Go get the material first" is a correct answer, not a failure.
- Logging records numbers only, with no judgement; a review hands you proposals and leaves the conclusions to you.
- Numbers that were reasoned rather than measured are always labelled as such.
- It plans and drafts only; it does not post for you.
- With a vault, it adds one "these posts are due for logging" line to your existing command-base doorbell, never a second doorbell.

### Updates
Update with boss-pa-update together with your other Boss PA skills.

---
MIT License. Derived from an MIT-licensed original; see LICENSE. © 2026 Say Sheji Group Sdn Bhd for the changes.
Saysheji · 说清楚，做到底。
