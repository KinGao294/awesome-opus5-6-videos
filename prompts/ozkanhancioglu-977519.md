# Opus 5.6 video by @ozkanhancioglu

[Original post](https://x.com/ozkanhancioglu/status/2135313198894977519)

- **Author:** [@ozkanhancioglu](https://x.com/ozkanhancioglu)
- **Followers:** 1043
- **Posted:** 2026-12-22 17:55 (北京时间)
- **Metrics:** 626 views · 19 likes · 0 reposts · 15 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The menu, translations and the India and Germany scenes come from the frames; the full list of new stops (Paris, Dubai, India, Germany) comes from the post. The Paris and Dubai artwork is not visible in the samples and is described by guess.

## 反推 prompt

~~~text
Improve the dropdown menu in my website header so that changing language feels like travelling. When the user picks a language, a small illustrated scene of a matching place slides into the top half of the menu. Add four new stops: Paris for Français, Dubai for العربية, India for हिन्दी, Germany for Deutsch. Build in React with CSS and SVG or canvas, and keep it light.

Base component, white and minimal:
- Header row: a text link (Pricing), a black pill button (Sign in), and a round light-grey button with a two-line menu icon
- Menu card below, about 320 px wide, large radius, hairline border, very soft shadow
- Three links with thin outline icons: MCP, Feedback, Follow on X
- A divider, then three setting rows with grey labels: Theme (sun/moon segmented switch), Columns (two or three bars segmented switch), Language (a pill with the current language and a globe icon)
- Clicking Language expands that pill into a floating list: English, Deutsch, Español, Français, العربية, हिन्दी, 日本語, with a tick on the active one and a grey highlight that glides between rows to follow the cursor

On selection: the list collapses back into its pill, the chosen name rolling into place. All labels change at once with a quick blur-and-slide, and the button widths animate to fit the new words. Then the scene builds behind the three links.

Scenes, all sharing one style: finely detailed miniature illustrations, like small painted architectural models, on white. They sit on a ground line where the divider was, with the landmark on the right and empty space on the left behind the text.
- India: a white marble Taj Mahal with minarets, green parrots flying, kites in the air, orange petals, and yellow-green auto rickshaws and a decorated truck driving along the road
- Germany: a fairytale castle with blue-grey turrets and a red gatehouse on a forested rock, pale Alps behind, half-timbered houses, a small church, a red vintage car passing, autumn leaves drifting
- Paris: the Eiffel Tower with cream Haussmann buildings, plane trees and a small classic car
- Dubai: a slender glass skyscraper and a sail-shaped tower with palms, dunes and a passing 4x4

Entry: the ground line draws, the landmark rises with a soft spring, smaller elements follow in sequence, then traffic, birds and leaves keep moving quietly in a loop. When switching countries, the old scene sinks away while the new one rises.

Rules: the menu's height and rows never jump. Link text must stay fully readable over the art, so fade the art out near the words. Arabic switches the menu to right-to-left and mirrors the scene. Provide dark theme night versions, lazy-load each scene, pause motion when the menu is closed, respect reduced-motion, and support full keyboard navigation.
~~~
