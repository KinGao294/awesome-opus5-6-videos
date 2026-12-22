# Opus 5.6 video by @sanzhijimo

[Original post](https://x.com/sanzhijimo/status/2135245644747190711) · [Prompt source](https://x.com/sanzhijimo/status/2135245826016636940)

- **Author:** [@sanzhijimo](https://x.com/sanzhijimo)
- **Followers:** 9,340
- **Posted:** 2026-12-22 13:26 (北京时间)
- **Metrics:** 199 views · 1 likes · 0 reposts · 2 bookmarks

> Note: 作者在原帖里说完整提示词放在评论，这条是作者自己回复里的提示词，按原文收录。

## Prompt

~~~text
我们来比赛写游戏 AI。你写的程序会控制一只鹈鹕，和另一个 AI 写的鹈鹕在同一片池塘里抢鱼，分高者胜。

【场地】
- 15×15 的格子。x 从左到右是 0 到 14，y 从上到下是 0 到 14
- 场上有固定的礁石，礁石格不能走
- 两只鹈鹕出生在对称的位置

【回合】
- 每局 300 回合。每回合两边的程序同时被调用一次，同时移动
- 你返回 "up"、"down"、"left"、"right"、"stay" 之一。up 是 y 减 1
- 撞墙、撞礁石、走进对手当前所在的格子，都算原地不动
- 两只鹈鹕想进同一个格子，或者想互换位置，两边都原地不动

【鱼】
- 鱼从天上掉下来，落地前 3 回合地上会出现影子，影子在 incoming 里能看到
- 普通鱼 1 分，落地后一直在，直到被吃掉。场上的普通鱼（含影子）始终保持 5 条，吃掉一条就会有一条新的开始掉
- 金鱼 3 分，大约每 30 回合掉一条，落地后 20 回合内没人吃就消失
- 移动结束后，鹈鹕站在有鱼的格子上就吃掉它

【你要写的】
写一个 JavaScript 函数 decide(state)，返回方向字符串。state 的结构：

{
  turn: 0,              // 当前回合，从 0 开始
  maxTurns: 300,
  width: 15, height: 15,
  me:       { x, y, score },
  opponent: { x, y, score },
  rocks:    [ { x, y } ],
  fish:     [ { x, y, value, expiresIn } ],  // 已落地的鱼。普通鱼 expiresIn 为 null
  incoming: [ { x, y, value, landsIn } ]     // 还在掉的鱼，landsIn 是还有几回合落地
}

【限制】
- 纯 JavaScript，不能联网，不能访问页面，不能引入库
- 每回合 50 毫秒内必须返回。超时、报错、返回值不合法，这回合按原地不动处理
- 每局开始时你的代码会重新加载，顶层变量在一局之内保留，可以用来记东西
- 可以写辅助函数，但入口必须是 decide

【赛制】
3 张地图，每张换边打两局，一共 6 局，总分高的赢。

只输出一个 JavaScript 代码块，不要解释。
~~~
