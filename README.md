# Secretary Board — an open-loops board for a personal AI agent
# 秘书式看板 — 给个人 AI 助手用的开放项看板

**Built for P-types / ENFPs.** If you have more ideas than follow-through,
start five things and finish none, and forget an open loop the moment a new
one opens — this board is for you. The bottleneck for P-types / ENFPs is
rarely perseverance; it's starting, and keeping every open loop visible
without holding it all in your head. So the system holds it for you: one
visual board, maintained by your AI secretary, that watches every open loop
so your brain doesn't have to.

**这是给 P 人 / ENFP 的看板。** 如果你想法很多、开了五件事一件没收尾、
新念头一来就把旧的未闭环事项忘光——这个看板就是为你做的。P 人 / ENFP
卡的通常不是毅力，是启动，以及把所有 open loops 都记在脑子里。所以让
系统替你记：一块视觉化看板，由你的 AI 秘书维护，盯住每一个未闭环
事项，你的脑子不用再当硬盘。

My AI assistant got very good at reminding me. That became the problem.
Every chat pushed its own list of "important things" at me, all in text.
The more complete the information got, the longer the lists got — and my
brain started selectively ignoring the very reminders that were supposed
to matter.

So I had my assistant build a board instead: one visual place that holds
every open loop in my life, sorted so the thing that matters most is the
first thing I see.

我的 AI 助手很会提醒我，后来这成了问题。每个聊天都往我这推自己的
「重要事项」清单，全是文字。信息越全，清单越长，我的大脑开始选择性
忽略那些本来最重要的提醒。

所以我让助手做了一个看板：一个视觉化的地方，装下我生活里所有未
闭环的事项，排好序，让最重要的事第一眼就看到。

This repo is the system behind that board, written up so you can run the
same setup with your own agent. It is a specification + templates, not an
app: your agent maintains a plain-text source file, and renders it however
your platform allows (a web page, a widget, a doc).

这个仓库是看板背后的系统，写成规范+模板，让你能用自己的 agent 跑
同一套。它不是一个 app：agent 维护一个纯文本底稿，按你的平台渲染
成网页、卡片或文档。

## The four zones / 四区

Every open item lives in exactly one zone. 每件事只在一个区。

1. **🔴 Urgent + important / 又急又重** — high importance AND due within
   14 days. 重要度高 + 14 天内到期。
2. **🎯 Important, not yet urgent / 重要推进** — high importance, no near
   deadline. The five opportunities with the tightest deadlines stay
   pinned here so slow, valuable things don't get buried by fast, small
   ones. 重要度高、还不急；机会事项里 deadline 最紧的 5 件常驻，
   让慢而值钱的事不被快而小的事埋掉。
3. **⚡ Quick wins / 速办区** — small transactional items that take
   minutes. They get a red countdown inside their own zone, but they
   never promote to the top zones. A bill due tomorrow should not
   outrank a grant due next month. 几分钟能办完的事务；区内标红倒
   计时，但永远不升到上面两区。明天到期的账单不该压过下个月截止
   的 grant。
4. **Warehouse / 仓库** — everything else, grouped by life category
   (work / school / creative / admin / health, or your own five).
   其余按生活分类沉底。

## Three tags on every card / 每卡三标

- **Importance / 重要度** (high / medium / low) — set by a human, not
  inferred. 人定，不让 agent 猜。
- **Countdown / 倒计时** — computed from the deadline, never typed by
  hand. Urgency is arithmetic, not a feeling. 按 deadline 自动算，
  紧急是算术，不是感觉。
- **Effort / 耗时** — ⚡ minutes / 🕐 an hour or so / 🪑 a sit-down
  session. This lets you pick the next thing based on the time and
  energy you actually have. 按你当下有的时间和精力挑下一件事。

## Every card answers five questions / 每卡五问

1. What is this? 这是什么？
2. Where does it stand right now? 现在到哪一步？
3. What do I need to decide? 要我决定什么？
4. What happens if I don't do it? 不做会怎样？
5. What is the very next step — small enough to start in 25 minutes?
   下一步是什么——小到 25 分钟能开始？

Opportunity-type cards (grants, submissions, applications, outreach)
also carry one extra line. 机会类卡片多一行：

> 🎁 **If this works out / 做成之后:** one concrete sentence about the
> payoff. 一句具体的收益。

"Apply for the scholarship" is admin. "Four years without having to work
for money" is a reason. The payoff line keeps long-horizon opportunities
competing fairly against same-day feedback.
「申请奖学金」是事务，「四年不用为钱打工」是理由。payoff 行让长线
机会能和当天就有反馈的事公平竞争。

## The comment loop / 留言回路

Each card has a comment field. I leave notes on the board itself —
"done", "waiting on her reply", "move this to next month" — and the
agent reads them during reconciliation instead of me re-explaining state
in chat. 每张卡有留言区，我在看板上留「做完了」「等她回复」「挪到
下个月」，agent 对账时读，不用我在聊天里重讲状态。

## Stamps / 朱批盖印

Closed items get stamped — ✅ done, 🟦 approved — and move to a visible
record strip. Progress you can see beats progress you have to remember.
办完盖「已办」、拍板盖「已批」，进战绩条。看得见的进展胜过要靠
记的进展。

## Nightly reconciliation / 每晚对账

Once a night, the agent re-reads the day's conversations and:
每晚 agent 重读当天所有对话，然后：

- closes items I confirmed done (and stamps them),
  关闭我确认做完的（盖章）；
- adds new open loops that came up, 补入新出现的开放项；
- updates statuses — carefully: "started looking at it" is **not**
  "decided to do it", and the board must never upgrade one into the
  other. 更新状态——注意：「开始看」不是「已决定」，看板绝不能把
  前者升级成后者；
- re-sorts zones by the rules above, 按规则重排四区；
- reports what changed, briefly. 简短报告变化。

The board is only trustworthy if it is rebuilt from current state every
night. A stale board is just another list to ignore.
看板只有每晚按当前状态重建才可信。过期的看板只是另一份会被忽略的
清单。

## Status vocabulary / 状态词表

Four statuses, no more. 四个状态，不多加。

- **Needs my decision / 待决定** — waiting on the human.
- **In progress / 进行中** — actively moving.
- **Waiting on someone else / 等别人** — blocked on a reply.
- **Unverified / 未确认** — the agent has not confirmed the current
  state. Saying so honestly beats a confident guess.
  agent 还没核实。诚实标注胜过自信猜测。

## Make it yours / 换成你的风格

The mechanism and the skin are separate. This repo open-sources the
mechanism — zones, tags, payoff lines, nightly reconciliation. The
visual style is yours to choose: my own board uses a SpongeBob /
Bikini Bottom theme, because that makes me want to open it. Yours can
look like anything that makes you want to open yours.

机制和皮肤是分开的。这个仓库开源的是机制——四区、三标、payoff
行、每晚对账。视觉风格你自己选：我自己的看板用的是海绵宝宝 /
比奇堡风格，因为那样我愿意打开它。你的可以是任何让你愿意打开的
样子。

## How to use / 怎么用

1. Give `SKILL.md` to your agent as operating instructions.
   把 `SKILL.md` 给你的 agent 当操作规范。
2. Start your source file from `templates/open-items-template.md`.
   用 `templates/open-items-template.md` 起底稿。
3. See `examples/` for a filled-in fictional board and the nightly
   checklist. `examples/` 里有虚构示例和对账清单。
4. Render it however your platform allows; reconcile nightly.
   按你的平台渲染，每晚对账。

## Files / 文件

- `SKILL.md` — agent operating instructions. agent 操作规范。
- `templates/open-items-template.md` — blank source template. 空模板。
- `examples/board-source-example.md` — fictional filled example
  (all names and items invented). 虚构示例，全部编造。
- `examples/reconcile-checklist.md` — nightly checklist. 对账清单。

## Why this works (for me) / 为什么对我有用

I run many parallel threads and forget one when I start another. Text
reminders made that worse: every reminder competed with every other
reminder. The board gives the whole stack one shape — I can see the
total, the emergencies, and this week's deadlines at a glance, and open
any single item only when I choose to.

我多线并行，开始一件就忘另一件。文字提醒让这更糟：每条提醒都和
其他提醒竞争。看板给整堆事一个形状——总数、急事、本周截止一眼看
清，单件只在我选的时候打开。

The agent holds the state. I hold the decisions.
agent 管状态，我管决定。

## License

MIT
