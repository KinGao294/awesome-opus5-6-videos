# Opus 5.6 video by @Wangxiaoyulrwf

[Original post](https://x.com/Wangxiaoyulrwf/status/2135174732492177450)

- **Author:** [@Wangxiaoyulrwf](https://x.com/Wangxiaoyulrwf)
- **Posted:** 2026-12-22 08:45 (北京时间)
- **Metrics:** 107 views · 0 likes · 0 reposts · 0 bookmarks

> Note: 根据画面推测（非作者公开原文）。Inferred from video frames; not an author-published prompt. 抽帧显示这是 NBC News NOW 对 Anthropic CEO Dario Amodei 的真实采访片段，叠加了中英双语字幕，没有迹象表明视频由 Opus 5.6 生成；原帖文字谈的是 $ANT 股价，与画面内容也不对应。因此下面只还原可由模型完成的后期包装（字幕），并以用户自备原片为前提，不涉及生成或改动真人影像。

## Prompt (inferred from frames)

~~~text
我会提供一段英文新闻采访原片，请用代码（ffmpeg 加字幕渲染）给它做中英双语字幕，输出可以直接发推的 MP4。

先转写英文并生成逐词时间轴，再翻译成中文。译文要口语、准确，不增删观点，不替说话人下结论；人名、机构名和数字逐一核对，听不清的地方列出来给我确认，不要猜。

字幕样式：
- 英文在上，粗圆体白字加黑色描边，每次只出三到五个词，正在说的那个词变成黄色。
- 中文在下，白色粗黑体加黑色描边，单行显示，按语义断句，与英文同步切换。
- 两行都居中，放在画面下部，整段位置保持不变，不要挡住说话人的脸。
- 原片出现人名条或引文卡片时，检查是否重叠；有重叠就把字幕上移，保证两边都能读清。

原片的画面、声音、台标、人名条和引文卡片全部保留，不裁剪、不调换语序、不改变语速，不对人物做任何生成或修改。

保持原始分辨率和帧率。导出后抽查开头、中段、结尾的画面，确认没有错字、错位和音画不同步，再把中英对照字幕文件（SRT）一起给我。
~~~
