# Opus 5.6 video by @Thorn_luxury

[Original post](https://x.com/Thorn_luxury/status/2135321724388573438)

- **Author:** [@Thorn_luxury](https://x.com/Thorn_luxury)
- **Followers:** 388
- **Posted:** 2026-12-22 18:29 (北京时间)
- **Metrics:** 52 views · 1 likes · 0 reposts · 0 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The desktop layout, day/night looks, labels and character come from the frames; the one-shot build, 45 minutes, max effort and the ComfyUI character art come from the post. The app framework and exact click behaviour are inferred.

## 反推 prompt

~~~text
Build a Windows desktop app in one shot that turns my plain black, icon-filled desktop into the home screen of a polished anime mobile game. It runs fullscreen behind other windows and above the wallpaper, leaving the taskbar visible. I supply a transparent PNG of the character, made in ComfyUI; you build everything else. UI text in Japanese.

Scene:
- A calm bay with a futuristic skyline on the horizon, mirrored in rippling water. One tall crystalline tower stands left of centre with glowing rings floating around it, and huge thin HUD-like circles rotate slowly in the sky behind it.
- The character stands right of centre, cropped at the thighs: short black hair with teal inner colour, cyan eyes, loose pale tunic, and a glowing halo ring overhead. Add subtle breathing, a gentle sway and a slowly bobbing halo.
- At least two time-of-day themes. Evening (夕): violet-to-pink-to-yellow sunset, peach clouds, lavender character tint. Night: deep navy sky, stars, lit windows, cyan accents, cool blue rim on the character. The whole palette, including panels, crossfades smoothly.

Interface, slanted parallelogram panels in frosted translucent glass, thin light borders, soft shadows:
- top left: weekday, large date "12/22", and the seasonal day name "冬至"
- top right: a stamina-style gauge labelled "余裕" showing free memory as a percentage, a striped progress bar and the actual GB free; beside it a square theme button with a sun or moon icon
- left column: rounded buttons お知らせ, ひとこと, BGM, plus a now-playing strip with a play/pause button and track name
- beside the character: a speech bubble that types out short lines about the date, time or system state, e.g. "今日は冬至。一年でいちばん長い夜。", with small page dots
- bottom dock: ブラウザー, フォルダー, ピクチャ, メモ, 持ち物 with circular icons, a red count badge on 持ち物, and a large clock with date

Everything must work: dock buttons open the real browser, folders, pictures and notes; 持ち物 opens an inventory grid of my actual desktop shortcuts, with their icons, and launches them; BGM plays local music; ひとこと makes the character speak; memory and clock are live.

Motion: panels slide in with a short stagger on launch, hover lifts and brightens, clicks give a small ripple, light parallax follows the mouse. Keep idle CPU and GPU use low and pause rendering when a fullscreen app covers it. Test every button before finishing.
~~~
