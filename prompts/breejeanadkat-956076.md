# Opus 5.6 video by @BreejeAnadkat

[Original post](https://x.com/BreejeAnadkat/status/2135326272154956076)

- **Author:** [@BreejeAnadkat](https://x.com/BreejeAnadkat)
- **Followers:** 12617
- **Posted:** 2026-12-22 18:47 (北京时间)
- **Metrics:** 287 views · 10 likes · 1 reposts · 6 bookmarks

> Note: 反推 prompt（非作者公开原文）。Inferred from video frames; not an author-published prompt. The screens, copy and icons come from the frames. The post says this client-app onboarding was made with Opus 5.5, not 5.6, through design iteration rather than a single prompt; the first two feature pages, animation details and SwiftUI are inferred.

## 反推 prompt

~~~text
Design and build the onboarding for an iPhone app that automatically maps where your week goes: work, transit, food, social, fitness and home. SwiftUI, light mode, iPhone Pro size. Treat it as a crafted sequence, not a set of slides. Work in rounds: build one screen, look at it on the simulator, critique it, refine it, and only then continue.

1. Opening. Full-screen aerial footage of a city warped into a tiny planet, seen upside down, with buildings curving around the edge, clouds drifting across and a bright blue sky below. It rotates slowly and descends through the clouds. The app name and a single button arrive only after the movement calms down.

2. Four feature pages sharing one continuous background, a vertical gradient from sky blue to soft pink. Glass back button at top left, a page indicator whose active dot stretches into a pill, a large centered headline, two lines of grey text and a full-width white "Continue" capsule.
The third page is the reference for quality: headline "See where it all goes", text "Every hour of your week, sorted. Work, yours and the gaps in between." Above it, two tilted white cards overlap:
- "Every hour of the week": Monday to Sunday from 4AM to 4AM as rows of rounded colored blocks, with a legend: magenta work, orange transit, green food and drink, lilac social, red entertainment, pale blue home
- "Breakdown": categories with hours, such as Work 45h 40m, "43m less than usual"
Around the cards float glossy 3D icons: a blue clock, a pink briefcase, a flame and a gold medal.
Animate the cards in with a small rotation and spring, fill the week row by row, and let the icons land last. They tilt slightly with device motion. On Continue, the cards leave in depth while the background stays.

3. Location. Explain in one sentence why location is needed, then trigger the system permission.

4. "Finding you on the map". A pale cream street map fades into white at the bottom. A chunky blue 3D magnifying glass sweeps across it in relaxed curves. Small icons on the map, a dumbbell, a tree and a coffee cup, are faded until the lens passes over them, then become enlarged and fully colored inside the glass.

5. "Found you in Union Square". The magnifier lifts away, the map gains a little color and slides to center the user, a blue dot drops in and a "You're here" bubble with a flag pops above it. Use the real neighborhood name, with a graceful fallback if location is denied.

Details: SF Pro with tight headline tracking, near-black navy text, soft wide shadows, light haptics on every landing, interruptible springs, Reduce Motion support and 60 fps throughout. No generic stock illustrations and no text over busy imagery.
~~~
